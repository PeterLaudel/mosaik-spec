# invoice-delivery Specification

## Purpose
Turns an invoice into a document the patient can pay from and sends it to them: a PDF with a SEPA payment QR code and embedded e-invoice data, protected with the patient's password and mailed from the signed-in therapist's Gmail.

## Requirements

### Requirement: Invoice PDF
The system SHALL generate an invoice PDF that shows the practice's details, the recipient's billing address, the invoice number and date, the positions with service date, service and price, and the total. It SHALL state that the services are billed according to GOÄ and are exempt from VAT under § 4 Nr. 14a UStG, and SHALL ask for payment within 7 days quoting the invoice number.

#### Scenario: Generating a PDF
- **WHEN** a user generates the PDF for an invoice with three positions
- **THEN** the PDF lists the three positions and the total amount

### Requirement: Treated patient and diagnosis on the invoice
The invoice PDF SHALL name the treated patient as "Behandelt wurde: <surname>, <name>, geb.: <birthdate>" and SHALL print the patient's diagnosis below it, even when the invoice is addressed to another billing contact. When the patient has no diagnosis, that line SHALL be empty.

#### Scenario: Invoice addressed to a parent
- **WHEN** an invoice for a patient with the diagnosis "F32.1" is addressed to the patient's mother
- **THEN** the PDF is addressed to the mother and states the patient's name, birthdate and "F32.1"

#### Scenario: No diagnosis
- **WHEN** the patient has no diagnosis
- **THEN** the PDF names the patient and shows no diagnosis

### Requirement: SEPA payment QR code
The invoice PDF SHALL contain a SEPA QR code for the total amount, payable to the therapeut's IBAN and BIC, with purpose code `MEDI` and the invoice number as remittance information.

#### Scenario: Paying by banking app
- **WHEN** the patient scans the QR code with a banking app
- **THEN** the transfer is prefilled with the therapist as recipient, the invoice total and the invoice number

### Requirement: Embedded e-invoice
The invoice PDF SHALL embed ZUGFeRD/Factur-X XML describing the invoice.

#### Scenario: Reading the e-invoice data
- **WHEN** accounting software opens the invoice PDF
- **THEN** it finds the embedded ZUGFeRD/Factur-X XML for the invoice

### Requirement: Send an invoice by email
The system SHALL send an invoice to the patient's billing email from the signed-in user's Gmail account, with the subject `Ihre Rechnung <invoice number>` and the PDF attached as `Rechnung_<invoice number>.pdf`, and SHALL then set the invoice's status to `sent`. Sending SHALL always require a signed-in user, even where authentication is otherwise optional.

#### Scenario: Sending an invoice
- **WHEN** a signed-in user sends a pending invoice
- **THEN** the patient's billing contact receives the mail with the PDF attached
- **AND** the invoice's status becomes `sent`

#### Scenario: Sending without a session
- **WHEN** a request to send an invoice has no signed-in user
- **THEN** the request is rejected as unauthorized and no mail is sent

#### Scenario: No therapeut set up
- **WHEN** an invoice is sent before any therapeut exists
- **THEN** sending fails and the invoice's status is unchanged

### Requirement: Password-protected attachment
The PDF attached to the email SHALL be encrypted with AES-256, opening with the patient's invoice password when one is set. Without an invoice password, the attachment SHALL open without a password, and the practice's owner password SHALL still restrict changes to it. Only the emailed copy SHALL be encrypted: the PDF stored with the invoice, and downloaded from the invoice list, SHALL NOT be password-protected.

#### Scenario: Patient with an invoice password
- **WHEN** an invoice is sent to a patient whose invoice password is set
- **THEN** the attached PDF opens only with that password

#### Scenario: Patient without an invoice password
- **WHEN** an invoice is sent to a patient who has no invoice password
- **THEN** the attached PDF opens without a password

#### Scenario: Downloading a protected patient's invoice
- **WHEN** a user downloads the invoice of a patient who has an invoice password
- **THEN** the downloaded PDF opens without a password

### Requirement: Local mail without sending
When the mail transport is set to `json`, the system SHALL build the mail without sending it, so that the flow can be used locally without Gmail.

#### Scenario: Local development
- **WHEN** an invoice is sent with `MAIL_TRANSPORT=json`
- **THEN** no mail leaves the machine and the invoice's status still becomes `sent`
