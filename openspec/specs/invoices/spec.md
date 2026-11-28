# invoices Specification

## Purpose
Creates and tracks patient invoices: the therapist composes an invoice from dated positions of the service catalog while watching a live preview of the PDF, saves it as pending, and follows it through sent to paid.

## Requirements

### Requirement: Invoice content
An invoice SHALL hold an invoice number, a total amount, a status of `pending`, `sent` or `paid`, the patient it is for, the generated PDF, and a list of positions. Each position SHALL hold a service date, the billed service, an amount, a factor (`1.0`, `1.8` or `2.3`) and a price.

#### Scenario: Invoice with two positions
- **WHEN** a user creates an invoice with two sessions billed on different dates
- **THEN** the invoice is stored with both positions, each with its own service date

### Requirement: Invoice numbers
The system SHALL generate invoice numbers as the current date in `YYYYMMDD` form followed by the next invoice id, and the create page SHALL use a newly generated number for each new invoice.

#### Scenario: Number on a given day
- **WHEN** a number is generated on 28 November 2026 and the highest invoice id is 41
- **THEN** the number is `2026112842`

### Requirement: Issuer required before invoicing
The create and edit pages SHALL only offer the invoice form once a therapeut exists; otherwise they SHALL ask the user to set up the therapeut first.

#### Scenario: No therapeut yet
- **WHEN** a user opens the create invoice page before any therapeut was saved
- **THEN** the page shows "Bitte legen Sie zuerst den Therapeut vollständig an!" instead of the form

### Requirement: Compose an invoice
To create an invoice, the user SHALL pick the patient from the patients an invoice can be addressed to, and SHALL add one or more positions, each with a service date and a service from the catalog. A patient and, on every position, a service date and a service are required. The form SHALL start with one empty position, SHALL let the user add positions, and SHALL let the user remove positions as long as at least one remains.

#### Scenario: Missing patient
- **WHEN** a user submits the form without choosing a patient
- **THEN** the invoice is not saved and the form asks to choose a patient

#### Scenario: Position without a service
- **WHEN** a position has a date but no service
- **THEN** the invoice is not saved and the position asks for a service

#### Scenario: Removing the last position
- **WHEN** the invoice has only one position
- **THEN** that position cannot be removed

### Requirement: Position pricing
Choosing a service for a position SHALL preselect the service's highest available factor. The factor SHALL be chosen only from the factors the service has prices for, and the amount SHALL be at least 1. The position's price SHALL be the service's price at the chosen factor multiplied by the amount, and the invoice total SHALL be the sum of all position prices, recalculated whenever a position changes or is removed.

#### Scenario: Choosing a service
- **WHEN** a user picks a service that has prices for factors `1.0` and `2.3`
- **THEN** factor `2.3` is preselected and the position's price is the `2.3` price

#### Scenario: Billing a service twice
- **WHEN** a position has a service priced 100.55 at the chosen factor and the amount is set to 2
- **THEN** the position's price is 201.10 and the total includes 201.10

#### Scenario: Removing a position
- **WHEN** a user removes one of three positions
- **THEN** the total is the sum of the two remaining positions

### Requirement: Live PDF preview
While composing an invoice, the UI SHALL show a preview of the invoice PDF next to the form, regenerated shortly after the patient or a complete position changes. Only positions with a service date, service, factor, amount and price SHALL appear in the preview. The PDF that is saved with the invoice SHALL be the last generated preview.

#### Scenario: Adding a position
- **WHEN** the user completes a new position
- **THEN** the preview updates to include it

#### Scenario: Incomplete position
- **WHEN** a position has a service but no date yet
- **THEN** the preview leaves that position out

### Requirement: Save an invoice
Saving a new invoice SHALL store it with status `pending`, confirm that it was saved, and open the saved invoice's page.

#### Scenario: Creating an invoice
- **WHEN** a user submits a complete invoice
- **THEN** it is stored as `pending` and the user sees "Rechnung wurde gespeichert" on the invoice's page

### Requirement: Only pending invoices can be edited
Opening a pending invoice SHALL show the invoice form filled with its patient, positions, total and PDF, and saving SHALL update it. Opening an invoice that is `sent` or `paid` SHALL show its PDF read-only.

#### Scenario: Correcting a pending invoice
- **WHEN** a user opens a pending invoice, changes a position and saves
- **THEN** the invoice's positions, total and PDF are updated

#### Scenario: Opening a sent invoice
- **WHEN** a user opens an invoice with status `sent`
- **THEN** its PDF is shown and cannot be edited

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
