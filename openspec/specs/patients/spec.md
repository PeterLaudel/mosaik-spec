# patients Specification

## Purpose
Keeps the practice's patient records: personal data, address, diagnosis, the billing contact invoices go to, and the password that protects the patient's invoice PDFs.

## Requirements

### Requirement: Patient record
A patient record SHALL hold name, surname, email, birthdate, address (street, city, zip), an optional diagnosis, billing information (name, surname, email and address of the person invoices are addressed to) and an optional invoice password.

#### Scenario: Patient billed to someone else
- **WHEN** a patient is created with billing information that names another person, such as a parent
- **THEN** the record keeps the patient's own data and the billing contact separately

### Requirement: Create and update patients
The system SHALL let users create a patient and update all fields of an existing patient.

#### Scenario: Creating a patient
- **WHEN** a user submits a complete new patient
- **THEN** the patient is stored and returned with a new id

#### Scenario: Updating a patient
- **WHEN** a user saves changes to an existing patient
- **THEN** the stored record reflects the changes and is returned

### Requirement: Billing contact defaults to the patient
The patient form SHALL offer to bill the patient themselves ("Rechnung an Patienten"). While that is selected, the billing name, surname, email and address SHALL be copied from the patient's own data and SHALL NOT be editable.

#### Scenario: Patient pays their own invoices
- **WHEN** a user selects "Rechnung an Patienten"
- **THEN** the billing fields take the patient's name, surname, email and address and are locked

#### Scenario: Someone else pays
- **WHEN** a user clears "Rechnung an Patienten"
- **THEN** the billing fields can be filled in separately

### Requirement: Invoice password
The patient form SHALL let the user protect the patient's invoices with a password ("Rechnung mit Passwort schützen"). Turning it on SHALL propose a password made of the first letters of name and surname followed by the birthdate as `YYYYMMDD`, in upper case, which the user can change. Turning it off SHALL clear the password.

#### Scenario: Proposed password
- **WHEN** a user turns on the invoice password for Anna Muster, born 1990-04-12
- **THEN** the proposed password is `AM19900412`

#### Scenario: Turning it off
- **WHEN** a user turns the invoice password off
- **THEN** the patient is saved without an invoice password

### Requirement: Find a patient
The system SHALL return a single patient by id.

#### Scenario: Opening a patient
- **WHEN** a user opens the patient with a given id
- **THEN** the full patient record is returned

### Requirement: Search and paginate patients
The system SHALL list patients page by page together with the total count, and SHALL filter by a search term that matches name, surname or email as a substring.

#### Scenario: Searching by surname
- **WHEN** a user searches for part of a patient's surname
- **THEN** only patients whose name, surname or email contains that term are listed
- **AND** the total reflects the filtered count

#### Scenario: Empty search
- **WHEN** a user lists patients without a search term
- **THEN** all patients are listed, page by page
