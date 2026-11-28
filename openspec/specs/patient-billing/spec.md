# patient-billing Specification

## Purpose
Decides where a patient's invoices go and how they are protected: the billing contact, which defaults to the patient, and the password that opens the patient's invoice PDFs.

## Requirements

### Requirement: Billing contact defaults to the patient
The patient form SHALL offer to bill the patient themselves ("Rechnung an Patienten"). While that is selected, the billing name, surname, email and address SHALL be copied from the patient's own data, SHALL follow every change to that data as the user types, and SHALL NOT be editable.

#### Scenario: Patient pays their own invoices
- **WHEN** a user selects "Rechnung an Patienten"
- **THEN** the billing fields take the patient's name, surname, email and address and are locked

#### Scenario: Editing the patient's address
- **WHEN** "Rechnung an Patienten" is selected and the user changes the patient's street
- **THEN** the billing street changes to the same value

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
