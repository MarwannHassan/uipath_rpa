<p align="center">
  <img src="images/banner.png" alt="Travel Automation: supplier email to purchase requisition" width="100%">
</p>

# Travel Request to Purchase Requisition Automation

An end-to-end UiPath workflow that turns supplier travel request emails into queue-based purchase requisition transactions. A **Dispatcher** validates the incoming work and loads it into an Orchestrator queue. A **Performer** built on the **REFramework** then processes one queue item at a time through a web-based procurement portal.

![UiPath](https://img.shields.io/badge/UiPath-FA4616?style=flat&logo=uipath&logoColor=white)
![REFramework](https://img.shields.io/badge/REFramework-queue--based-8B6CF0?style=flat)
![Pattern](https://img.shields.io/badge/pattern-Dispatcher%20%2F%20Performer-4A7FC8?style=flat)

> This is a training project. It runs against a local training portal with sample data, and it contains no production data.

## Architecture

<p align="center">
  <img src="images/architecture.png" alt="Architecture: supplier email, Dispatcher, Orchestrator queue, Performer" width="100%">
</p>

## Dispatcher in UiPath Studio

<p align="center">
  <img src="images/dispatcher-studio.png" alt="DispatcherMain workflow in UiPath Studio" width="100%">
</p>

`DispatcherMain` wraps the run in a Try Catch and invokes `InitAllSettings`, `ReceiveEmail`, `ClassifyFiles` and the remaining Dispatcher workflows in order.

## Performer in Action

The Performer opens the local training portal, signs in, enters the company details and the charge code, adds the amount excluding VAT (the portal adds 15% VAT), uploads the matching invoice PDF and submits. It then prints the purchase requisition to PDF and names the file.

<p align="center">
  <img src="images/performer-portal.png" alt="Purchase requisition filled in by the Performer in the training portal" width="100%">
</p>

<p align="center">
  <img src="images/performer-pr-output.png" alt="Generated purchase requisition PDF" width="70%">
</p>

The portal, company and amounts in these screenshots are training sample data.

## Table of Contents

- [Overview](#overview)
- [Business Flow](#business-flow)
- [Process Context](#process-context)
- [Solution Architecture](#solution-architecture)
- [Queue Transaction Data](#queue-transaction-data)
- [Validation and Exception Handling](#validation-and-exception-handling)
- [Project Structure](#project-structure)
- [Running the Demo](#running-the-demo)
- [Current Scope](#current-scope)
- [Future Improvements](#future-improvements)
- [Security Notes](#security-notes)

## Overview

Travel request processing is repetitive: download supplier attachments, check the request data, match invoices, and create purchase requisitions in a procurement portal.

This project automates that flow. It receives the supplier email and its attachments, validates the structured travel request data, creates a transaction for each valid request, and processes the transactions one by one in the portal.

Splitting the solution into a Dispatcher and a Performer separates data preparation from transaction execution. That makes the workflow easier to monitor, retry and scale.

## Business Flow

```text
Supplier Email
  -> Download Attachments
  -> Classify TR Excel and Invoice PDFs
  -> Validate Travel Authorization and Business Rules
  -> Create Queue Transactions
  -> Process Each Transaction in the Procurement Portal
  -> Upload Invoice and Save the Purchase Requisition Output
```

## Process Context

The process comes from a finance and facility-management scenario: travel suppliers send invoices together with a travel reconciliation (TR) workbook, and each invoice is checked against it before a purchase requisition (PR) is raised.

| Item | Value |
| --- | --- |
| Process | Travel supplier invoices to purchase requisitions |
| Trigger | Email from the travel supplier with a TR workbook and invoices (may arrive zipped) |
| Frequency | Daily, weekends included |
| Manual baseline | About 98 invoices a month, about 30 minutes each, two-day SLA |
| Target | Cut processing time per item by 80%, raise data accuracy, standardize reporting from robot logs |
| Applications | Email client, Excel, web browser, procurement portal (a mock Oracle-style portal in this training build) |

The 80% figure is the business target from the process design, not a measured result of this build.

## Solution Architecture

### Dispatcher

The Dispatcher prepares the work before any portal interaction happens.

- Reads supplier emails and downloads attachments
- Separates the travel request workbook from invoice PDF files
- Reads structured travel request data from Excel
- Generates transaction and attachment reference codes
- Validates duplicate Travel Authorization numbers and required fields
- Creates charge codes and transaction data
- Adds one queue item per valid transaction

Transaction codes follow a fixed pattern: one number for the input email, and one per attachment built from the supplier alias, the date and a sequence number. Charge codes are built from the first 12 digits of the cost center plus a general-ledger code looked up from a mapping file by travel type.

### Performer

The Performer processes queued transactions one at a time.

- Retrieves the next available queue item
- Opens the local procurement portal and signs in
- Fills the purchase requisition fields
- Uses the charge code and the amount excluding VAT
- Uploads the matching invoice PDF
- Submits the requisition
- Saves the generated PR output and updates the transaction status

### Queue item states

| State | Meaning |
| --- | --- |
| New | Created by the Dispatcher, waiting to be picked up |
| In progress | Claimed by the Performer |
| Successful | Requisition created and output saved |
| Failed | Business or system exception recorded on the item |

## Queue Transaction Data

Each transaction carries the business data the portal needs:

| Field | Purpose |
| --- | --- |
| `TransactionNumber` | Unique identifier for tracing the request |
| `LPONumber` | Travel Authorization / LPO reference |
| `InvoiceNumber` | Invoice reference used to match the PDF attachment |
| `PassengerName` | Traveler information |
| `CostCenter` | Financial allocation |
| `ChargeCode` | Charge code used in the requisition |
| `AmountExclVAT` | Amount submitted to the portal |
| `VAT` and `Total` | Invoice values retained for validation and audit |
| `TRFilePath` and `SheetName` | Source workbook location and worksheet |

> The portal amount uses **Amount Excluding VAT**, not the invoice grand total.

## Validation and Exception Handling

The workflow separates business problems from technical ones.

| Type | Example | Expected behavior |
| --- | --- | --- |
| Business exception | Duplicate Travel Authorization or missing invoice | Marks the transaction as failed. No duplicate request is created and the item is not retried. |
| System exception | Browser, selector, portal or queue connectivity issue | Records the error and allows a retry according to the queue configuration. |

### Known business exceptions

| Code | Name | Behavior |
| --- | --- | --- |
| BE01 | TR file missing | Logged, and the finance team is told the TR file could not be found for the supplier |
| BE02 | Duplicate Travel Authorization | Logged, and the team is told the TA number was already issued |

## Project Structure

```text
TravelAutomation/
├── TravelAutomation_Dispatcher/
│   ├── DispatcherMain.xaml
│   ├── Dispatcher/
│   │   ├── ReceiveEmail.xaml
│   │   ├── ClassifyFiles.xaml
│   │   ├── GenerateTransactionCodes.xaml
│   │   ├── ExtractTAAndValidate.xaml
│   │   ├── CreateChargeCode.xaml
│   │   └── AddToQueue.xaml
│   └── Data/
│       ├── Config.xlsx
│       └── Mapping Files/
├── TravelAutomation_Performer/
│   ├── Main.xaml
│   ├── Framework/
│   │   ├── GetTransactionData.xaml
│   │   ├── Process.xaml
│   │   └── SetTransactionStatus.xaml
│   ├── Data/
│   │   ├── Config.xlsx
│   │   └── Output/
│   └── PRCreating WebSite/
├── images/
└── Documentation/
```

## Running the Demo

### 1. Prepare the environment

1. Create a queue named `Travel Automation` in the required Orchestrator folder.
2. Update the queue name and folder values in each project's `Data/Config.xlsx`.
3. Configure the email connection used by the Dispatcher.
4. Keep the training portal HTML file inside the Performer project.
5. Make sure the invoice PDFs are available in the input or documentation folder.

### 2. Run the Dispatcher

1. Open the Dispatcher project in UiPath Studio.
2. Run `DispatcherMain.xaml`.
3. Confirm that the queue contains new transactions.

### 3. Run the Performer

1. Open the Performer project.
2. Run `Main.xaml`.
3. The Performer retrieves a queue item, creates the PR in the portal, uploads the matched invoice, and updates the transaction result.

## Current Scope

Implemented in this version: email handling, file extraction and classification, validation, queue loading and processing, and purchase requisition creation.

- Structured Excel travel request processing
- Invoice PDF matching by invoice number
- Email attachment handling
- Queue-based transaction processing
- Procurement portal data entry and invoice upload
- Purchase requisition output saving

## Future Improvements

- Add document-understanding services and invoice data extraction for unstructured invoices
- Add invoice-to-TR line matching with a human review step for mismatches
- Move passwords and sensitive configuration to Orchestrator assets
- Add automated reconciliation and completion emails
- Add reporting for processed, failed and retried transactions
- Support multiple suppliers through dynamic vendor identification

## Security Notes

Do not publish real email addresses, passwords, connection identifiers, portal URLs or production data. Store secrets in Orchestrator assets or environment variables before using this workflow outside a training environment.

---

Built as an RPA training project to demonstrate queue-based email-to-portal automation.
