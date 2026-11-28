# treatment-plans Specification

## Purpose
Records the treatment plan of a patient: the form and phase of therapy, its time frame, the number of approved sessions, and the treatment goals with their status.

## Requirements

### Requirement: One treatment plan per patient
Each patient SHALL have at most one treatment plan, read and created under `/patients/{patientId}/treatment-plan`.

#### Scenario: Patient without a plan
- **WHEN** a user opens the treatment plan of a patient who has none
- **THEN** the system returns no plan

#### Scenario: Creating a plan
- **WHEN** a user creates a treatment plan for a patient
- **THEN** the plan is stored for that patient and returned with its id and creation time

### Requirement: Treatment plan content
A treatment plan SHALL hold a start date, an optional end date, a therapy form (`Einzeltherapie`, `Gruppentherapie` or `Probatorik`), a phase (`Diagnostik`, `Therapiephase` or `Abschluss`), an optional number of approved sessions, optional notes, an optional therapeut, and a list of goals.

#### Scenario: Invalid therapy form
- **WHEN** a plan is submitted with a therapy form outside the allowed values
- **THEN** the request is rejected as invalid

### Requirement: Treatment goals
Each goal SHALL have a description, a priority, and a status of `active`, `achieved` or `abandoned`. Saving a plan SHALL store exactly the goals that were submitted.

#### Scenario: Marking a goal achieved
- **WHEN** a user updates a plan and sets one goal's status to `achieved`
- **THEN** the returned plan shows that goal as `achieved` and the other goals unchanged

#### Scenario: Adding a goal in the form
- **WHEN** a user adds a goal on the treatment plan tab
- **THEN** the new goal starts with status `active` and priority 2

#### Scenario: Removing a goal
- **WHEN** a user updates a plan and leaves one goal out
- **THEN** that goal is no longer part of the plan

### Requirement: Update a treatment plan
The system SHALL let users update an existing plan by its id.

#### Scenario: Moving to the next phase
- **WHEN** a user changes a plan's phase from `Diagnostik` to `Therapiephase`
- **THEN** the stored plan has the new phase
