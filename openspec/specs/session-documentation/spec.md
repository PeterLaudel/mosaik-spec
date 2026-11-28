# session-documentation Specification

## Purpose
Describes what the therapist records for a session and how: the clinical documentation, homework given and reviewed, automatic saving, and the context shown while writing.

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

### Requirement: Session documentation form
The session form SHALL record date, duration, session type, phase, mood at start and end on a scale from 1 to 10, risk level, interventions chosen from the practice's list of interventions, clinical notes, the plan for the next session, homework given, and the status of each homework under review. The patient and the session number SHALL be shown but not editable.

#### Scenario: Recording mood
- **WHEN** a user sets the mood at the start of a session
- **THEN** the value is between 1 and 10

#### Scenario: Reviewing homework
- **WHEN** a user marks a carried-over homework as `partial`
- **THEN** the session stores that homework with status `partial`

### Requirement: Homework carries over for review
When a draft is started, the homework given in the patient's previous session (session number minus one) SHALL be copied into the new session's review list with status `open`. Review statuses SHALL be `open`, `done`, `partial` or `not_done`.

#### Scenario: Reviewing last session's homework
- **WHEN** session 3 gave the homework "Gedankenprotokoll führen" and the user starts session 4
- **THEN** session 4 lists "Gedankenprotokoll führen" for review with status `open`

#### Scenario: No previous session
- **WHEN** the user starts a patient's first session
- **THEN** the review list is empty

### Requirement: Automatic saving
The session form SHALL save changes automatically 2.5 seconds after the user stops editing, and SHALL show whether changes are being saved or have been saved. There is no separate save button.

#### Scenario: Typing notes
- **WHEN** a user types clinical notes and pauses for 2.5 seconds
- **THEN** the notes are saved and the form shows that they were saved

### Requirement: Context while documenting
While documenting a session, the UI SHALL show the patient's treatment plan (therapy form, phase and active goals) and the previous session (its date, its risk level when it was not `none`, and its plan for the next session), when they exist.

#### Scenario: Plan for this session
- **WHEN** a user opens session 5 and session 4 has a plan for the next session
- **THEN** that plan is shown next to the form
