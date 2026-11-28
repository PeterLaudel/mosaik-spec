# invoice-tracking Specification

## Purpose
Keeps track of issued invoices: finding them by patient and status, following each from pending through sent to paid, and downloading, sending or deleting them from the list.

## Requirements

### Requirement: Invoice status
The system SHALL let users set an invoice's status to `pending`, `sent` or `paid`; the invoice list SHALL show each invoice's status and let the user change it from there.

#### Scenario: Recording a payment
- **WHEN** a user marks a sent invoice as `paid` in the list
- **THEN** the invoice's status is `paid`

### Requirement: Invoice list
The system SHALL list invoices page by page with the total count, newest first, optionally filtered by status and by a search term that matches the patient's name or surname. The invoices page SHALL show 10 invoices per page with invoice number, the patient's first and last name, amount and status, SHALL offer a search field, a status filter ("Offen", "Gesendet", "Bezahlt") and a way to create an invoice, and SHALL keep search and status in the page address.

#### Scenario: Open invoices of a patient
- **WHEN** a user searches for a patient's surname and filters by "Offen"
- **THEN** only that patient's pending invoices are listed

#### Scenario: Shared filter
- **WHEN** a user opens the list with `?status=paid` in the address
- **THEN** only paid invoices are listed and the filter shows "Bezahlt"

### Requirement: Invoice list actions
From the invoice list the user SHALL be able to download an invoice's PDF, delete an invoice after confirming, and send a pending invoice after confirming the billing email address it goes to.

#### Scenario: Sending from the list
- **WHEN** a user chooses to send a pending invoice
- **THEN** the UI asks for confirmation, naming the billing email address, before sending

#### Scenario: Send for a paid invoice
- **WHEN** an invoice is `paid`
- **THEN** the list offers no send action for it

#### Scenario: Deleting an invoice
- **WHEN** a user confirms deleting an invoice
- **THEN** it no longer appears in lists and cannot be found

#### Scenario: Downloading a PDF
- **WHEN** a user downloads the invoice with number `2026112842`
- **THEN** the stored PDF of that invoice is returned as a file
