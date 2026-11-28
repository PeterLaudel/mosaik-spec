# invoices Specification

## Purpose
Creates and tracks patient invoices: numbered invoices with dated positions from the service catalog, a generated PDF, and a status from pending through sent to paid.

## Requirements

### Requirement: Invoice content
An invoice SHALL hold an invoice number, a total amount, a status of `pending`, `sent` or `paid`, the patient it is for, the generated PDF, and a list of positions. Each position SHALL hold a service date, the billed service, an amount, a factor (`1.0`, `1.8` or `2.3`) and a price.

#### Scenario: Invoice with two positions
- **WHEN** a user creates an invoice with two sessions billed on different dates
- **THEN** the invoice is stored with both positions, each with its own service date

### Requirement: Invoice numbers
The system SHALL generate invoice numbers as the current date in `YYYYMMDD` form followed by the next invoice id.

#### Scenario: Number on a given day
- **WHEN** a number is generated on 28 November 2026 and the highest invoice id is 41
- **THEN** the number is `2026112842`

### Requirement: Invoice inputs
The system SHALL provide the patients an invoice can be addressed to, the catalog services that can be billed, and the issuing therapeut, so that the UI can compose an invoice.

#### Scenario: Composing an invoice
- **WHEN** a user opens the create invoice page
- **THEN** the patients, billable services and issuer are available to choose from

### Requirement: Manage invoices
The system SHALL let users create, update and delete invoices, find one by id, and download an invoice's PDF by invoice number.

#### Scenario: Downloading a PDF
- **WHEN** a user downloads the invoice with number `2026112842`
- **THEN** the stored PDF of that invoice is returned as a file

#### Scenario: Deleting an invoice
- **WHEN** a user deletes an invoice
- **THEN** it no longer appears in lists and cannot be found

### Requirement: Invoice status
The system SHALL let users set an invoice's status to `pending`, `sent` or `paid`.

#### Scenario: Recording a payment
- **WHEN** a user marks a sent invoice as `paid`
- **THEN** the invoice's status is `paid`

### Requirement: Invoice lists
The system SHALL list invoices page by page with the total count, newest first, optionally filtered by status and by a search term that matches the patient's name or surname.

#### Scenario: Open invoices of a patient
- **WHEN** a user searches for a patient's surname and filters by `pending`
- **THEN** only that patient's pending invoices are listed
