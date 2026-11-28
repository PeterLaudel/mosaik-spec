# therapeuts Specification

## Purpose
Keeps the therapist's practice profile: the contact, tax and bank details that appear on invoices and that pseudonymization uses to remove therapist names from notes.

## Requirements

### Requirement: Therapeut profile
A therapeut SHALL hold title, name, surname, street, zip, city, email, phone, tax id, IBAN, BIC, bank name, website and ENR.

#### Scenario: Saving a profile
- **WHEN** a user creates a therapeut with all profile fields
- **THEN** the therapeut is stored and returned with a new id

### Requirement: Manage therapeuts
The system SHALL list all therapeuts and SHALL let users create a therapeut and update an existing one.

#### Scenario: Updating bank details
- **WHEN** a user changes the IBAN of an existing therapeut
- **THEN** the stored profile has the new IBAN and later invoices use it

### Requirement: Single practice profile in the UI
The therapeuts page SHALL edit the first therapeut when one exists, and otherwise SHALL create one.

#### Scenario: First visit
- **WHEN** a user opens the therapeuts page before any therapeut exists and saves the form
- **THEN** a therapeut is created

#### Scenario: Later visits
- **WHEN** a therapeut exists and the user saves the form
- **THEN** that therapeut is updated and no second one is created

### Requirement: Therapeut form validation
Every field of the therapeut form SHALL be required, and the email SHALL be a valid address. Invalid fields SHALL show a message and nothing SHALL be saved. Saving a valid form SHALL confirm with "Therapeut gespeichert".

#### Scenario: Missing IBAN
- **WHEN** a user saves the form without an IBAN
- **THEN** the field shows "IBAN ist erforderlich" and nothing is saved

#### Scenario: Saving the profile
- **WHEN** a user saves a complete form
- **THEN** the profile is stored and "Therapeut gespeichert" is shown

### Requirement: Invoice issuer
The first therapeut (lowest id) SHALL act as the issuer of invoices. While no therapeut exists, the system SHALL report that there is no issuer.

#### Scenario: No therapeut set up yet
- **WHEN** invoices ask for the issuer before any therapeut was created
- **THEN** the system returns no issuer
