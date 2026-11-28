# sessions Specification

## Purpose
Documents therapy sessions: each session is numbered per patient, starts as a draft, holds the clinical documentation and homework, and is finalized once complete. Homework given in one session is reviewed in the next.

## Requirements

### Requirement: Session content
A session SHALL belong to one patient and SHALL hold a date, a per-patient session number, a duration in minutes, a session type, an optional phase, optional mood at start and end, an optional risk level, a list of interventions, optional clinical notes, an optional plan for the next session, an optional therapeut, given homework, reviewed homework, and a status of `draft` or `final`.

#### Scenario: Session documentation
- **WHEN** a user saves a session with notes, interventions and homework
- **THEN** all of it is stored with the session and returned with it

### Requirement: Session classification values
The session type SHALL be one of `Erstgespräch`, `Probatorik`, `Einzelgespräch`, `Telefon` or `Gruppentherapie`; the phase one of `Diagnostik`, `Therapiephase` or `Abschluss`; and the risk level one of `none`, `low`, `moderate` or `high`.

#### Scenario: Invalid risk level
- **WHEN** a session is saved with a risk level outside the allowed values
- **THEN** the request is rejected as invalid

### Requirement: Start a draft session
Starting a new session for a patient SHALL create a draft with the next session number for that patient (one more than the highest existing number, starting at 1), today's date, 50 minutes duration, type `Einzelgespräch`, and empty documentation.

#### Scenario: First session of a patient
- **WHEN** a user starts a session for a patient who has none
- **THEN** a draft with session number 1 is created

#### Scenario: Following session
- **WHEN** a user starts a session for a patient whose highest session number is 4
- **THEN** a draft with session number 5 is created

### Requirement: Homework carries over for review
When a draft is started, the homework given in the patient's previous session (session number minus one) SHALL be copied into the new session's review list with status `open`. Review statuses SHALL be `open`, `done`, `partial` or `not_done`.

#### Scenario: Reviewing last session's homework
- **WHEN** session 3 gave the homework "Gedankenprotokoll führen" and the user starts session 4
- **THEN** session 4 lists "Gedankenprotokoll führen" for review with status `open`

#### Scenario: No previous session
- **WHEN** the user starts a patient's first session
- **THEN** the review list is empty

### Requirement: Open draft per patient
The system SHALL return a patient's open session, which is a draft that has not been deleted, so that the user can continue it instead of starting another.

#### Scenario: Continuing a draft
- **WHEN** a patient has a draft session and the user asks for the open session
- **THEN** that draft is returned

#### Scenario: No draft
- **WHEN** all of a patient's sessions are final
- **THEN** no open session is returned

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

### Requirement: Start or continue from the patient's sessions tab
The patient's sessions tab SHALL list the patient's sessions with date, number, type, phase, risk level and status (drafts marked "Entwurf"), SHALL offer to continue the open draft when one exists, and otherwise to start a new session, which creates a draft and opens it. Selecting a session in the list SHALL open it.

#### Scenario: Draft exists
- **WHEN** a patient has an open draft
- **THEN** the tab offers "Sitzung fortsetzen", which opens that draft, and offers no way to start another

#### Scenario: No draft
- **WHEN** a patient has no open draft and the user chooses "Sitzung starten"
- **THEN** a new draft is created and opened

### Requirement: Session documentation form
The session form SHALL record date, duration, session type, phase, mood at start and end on a scale from 1 to 10, risk level, interventions chosen from the practice's list of interventions, clinical notes, the plan for the next session, homework given, and the status of each homework under review. The patient and the session number SHALL be shown but not editable.

#### Scenario: Recording mood
- **WHEN** a user sets the mood at the start of a session
- **THEN** the value is between 1 and 10

#### Scenario: Reviewing homework
- **WHEN** a user marks a carried-over homework as `partial`
- **THEN** the session stores that homework with status `partial`

### Requirement: Automatic saving
The session form SHALL save changes automatically 2.5 seconds after the user stops editing, and SHALL show whether changes are being saved or have been saved. There is no separate save button.

#### Scenario: Typing notes
- **WHEN** a user types clinical notes and pauses for 2.5 seconds
- **THEN** the notes are saved and the form shows that they were saved

### Requirement: Finalize from the form
The form SHALL let the user finalize a draft once it has a date, a session type and a risk level. Finalizing SHALL save the current values together with status `final`, without waiting for automatic saving.

#### Scenario: Risk level missing
- **WHEN** a draft has no risk level
- **THEN** "Abschließen" is disabled

#### Scenario: Finalizing
- **WHEN** a user finalizes a complete draft
- **THEN** the session is saved with its latest values as `final` and cannot be finalized again

### Requirement: Context while documenting
While documenting a session, the UI SHALL show the patient's treatment plan (therapy form, phase and active goals) and the previous session (its date, its risk level when it was not `none`, and its plan for the next session), when they exist.

#### Scenario: Plan for this session
- **WHEN** a user opens session 5 and session 4 has a plan for the next session
- **THEN** that plan is shown next to the form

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
