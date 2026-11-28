# patients Specification

## Purpose
Keeps the practice's patient records: personal data, address, diagnosis, the billing contact invoices go to, and the password that protects the patient's invoice PDFs.

## Requirements

### Requirement: Patient record
A patient record SHALL hold name, surname, email, birthdate, address (street, city, zip), an optional diagnosis, billing information (name, surname, email and address of the person invoices are addressed to) and an optional invoice password.

#### Scenario: Patient billed to someone else
- **WHEN** a patient is created with billing information that names another person, such as a parent
- **THEN** the record keeps the patient's own data and the billing contact separately

### Requirement: Create a patient
The create patient page SHALL show one form with the patient's personal data (Vorname, Nachname, E-Mail, Geburtsdatum, Diagnose, Straße, PLZ, Stadt), the billing contact, and the invoice password. A new patient SHALL start with "Rechnung an Patienten" selected and without an invoice password. Submitting a valid form SHALL store the patient, confirm with "Patient wurde angelegt", and return to the patients list.

#### Scenario: Creating a patient
- **WHEN** a user fills in all required fields and chooses "Anlegen"
- **THEN** the patient is stored with a new id and the user is back on the patients list with the confirmation shown

#### Scenario: Empty diagnosis
- **WHEN** a user leaves the diagnosis empty
- **THEN** the patient is stored without a diagnosis

### Requirement: Patient form validation
The patient form SHALL require name, surname, birthdate, street and city for both the patient and the billing contact, a valid email address for both, and a five-digit postal code for both. Invalid fields SHALL show a message and the form SHALL NOT be submitted. The diagnosis SHALL be optional.

#### Scenario: Missing surname
- **WHEN** a user submits the form without a surname
- **THEN** the field shows "Dieses Feld ist erforderlich" and nothing is saved

#### Scenario: Invalid postal code
- **WHEN** a user enters `1234` as PLZ
- **THEN** the field shows "Bitte geben Sie eine gültige Postleitzahl ein" and nothing is saved

#### Scenario: Invalid email
- **WHEN** a user enters an email address without a domain
- **THEN** the field shows "Bitte geben Sie eine gültige E-Mail-Adresse ein" and nothing is saved

### Requirement: Edit a patient
Opening a patient SHALL show the same form filled with the patient's data on the "Stammdaten" tab. "Rechnung an Patienten" SHALL be preselected when the billing contact's name, surname, email and address all equal the patient's own, and the invoice password option SHALL be on when the patient has a password. Saving SHALL update all fields of the patient.

#### Scenario: Patient with a separate billing contact
- **WHEN** a user opens a patient whose invoices go to a parent
- **THEN** "Rechnung an Patienten" is not selected and the parent's billing data is shown

#### Scenario: Changing the address
- **WHEN** a user changes a patient's street and chooses "Speichern"
- **THEN** the stored patient has the new street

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

### Requirement: Patients list
The patients page SHALL list patients 10 per page with name, surname, email and birthdate, SHALL offer a search field and a way to create a patient, and SHALL open a patient when it is selected. The search term and page SHALL be kept in the page address, and changing the search SHALL return to the first page.

#### Scenario: Searching from page 3
- **WHEN** a user on page 3 of the list enters a search term
- **THEN** the list shows the first page of matching patients

#### Scenario: Sharing a search
- **WHEN** a user opens the list with `?search=Muster` in the address
- **THEN** the list is filtered by "Muster" and the search field shows it

#### Scenario: Clearing the search
- **WHEN** a user clears the search field
- **THEN** all patients are listed again

### Requirement: Patient tabs
A patient's page SHALL have the tabs "Stammdaten" (the patient form), "Behandlungsplan", "Sitzungen" and "Berichte", each with its own address.

#### Scenario: Opening the sessions tab
- **WHEN** a user selects "Sitzungen" on a patient's page
- **THEN** the patient's sessions are shown and the address ends in `/sessions`
