# session-lifecycle Specification

## Purpose
Governs how therapy sessions come into being and end: numbered per patient, started as a single open draft, finalized once complete, and listed per patient.

## Requirements

### Requirement: Start a draft session
Starting a new session for a patient SHALL create a draft with the next session number for that patient (one more than the highest existing number, starting at 1), today's date, 50 minutes duration, type `Einzelgespräch`, and empty documentation.

#### Scenario: First session of a patient
- **WHEN** a user starts a session for a patient who has none
- **THEN** a draft with session number 1 is created

#### Scenario: Following session
- **WHEN** a user starts a session for a patient whose highest session number is 4
- **THEN** a draft with session number 5 is created

### Requirement: Open draft per patient
The system SHALL return a patient's open session, which is a draft that has not been deleted, so that the user can continue it instead of starting another.

#### Scenario: Continuing a draft
- **WHEN** a patient has a draft session and the user asks for the open session
- **THEN** that draft is returned

#### Scenario: No draft
- **WHEN** all of a patient's sessions are final
- **THEN** no open session is returned

### Requirement: Start or continue from the patient's sessions tab
The patient's sessions tab SHALL list the patient's sessions with date, number, type, phase, risk level and status (drafts marked "Entwurf"), SHALL offer to continue the open draft when one exists, and otherwise to start a new session, which creates a draft and opens it. Selecting a session in the list SHALL open it.

#### Scenario: Draft exists
- **WHEN** a patient has an open draft
- **THEN** the tab offers "Sitzung fortsetzen", which opens that draft, and offers no way to start another

#### Scenario: No draft
- **WHEN** a patient has no open draft and the user chooses "Sitzung starten"
- **THEN** a new draft is created and opened

### Requirement: Update and finalize a session
The system SHALL let users update any subset of a session's fields. Setting the status to `final` finalizes the session, and finalizing SHALL queue the session for pseudonymization exactly once.

#### Scenario: Saving notes on a draft
- **WHEN** a user updates only the clinical notes of a draft
- **THEN** the notes are stored and all other fields keep their values

#### Scenario: Finalizing a session
- **WHEN** a user changes a draft's status to `final`
- **THEN** the session is stored as final and queued for pseudonymization

#### Scenario: Saving an already final session
- **WHEN** a user updates a session that is already final and keeps it final
- **THEN** it is not queued for pseudonymization again

### Requirement: Finalize from the form
The form SHALL let the user finalize a draft once it has a date, a session type and a risk level. Finalizing SHALL save the current values together with status `final`, without waiting for automatic saving.

#### Scenario: Risk level missing
- **WHEN** a draft has no risk level
- **THEN** "Abschließen" is disabled

#### Scenario: Finalizing
- **WHEN** a user finalizes a complete draft
- **THEN** the session is saved with its latest values as `final` and cannot be finalized again

### Requirement: Session lists
The system SHALL list sessions page by page with the total count, newest first by session date, optionally filtered by patient and by status. Sessions that were deleted SHALL NOT be listed or found.

#### Scenario: Patient's final sessions
- **WHEN** a user lists the sessions of a patient filtered by status `final`
- **THEN** only that patient's final, non-deleted sessions are returned, newest first

### Requirement: Previous session
The system SHALL return the session of a patient with the number directly before a given session number, if it exists and was not deleted.

#### Scenario: Looking back from session 5
- **WHEN** a user asks for the session before number 5 of a patient
- **THEN** that patient's session 4 is returned
