# Spec Delta

## ADDED Requirements

### Requirement: One-tap mood and risk level
The form SHALL show each of mood at start and mood at end as the values 1 to 10, and the risk level as its four values, each settable with a single tap. Tapping the selected value again SHALL clear it.

#### Scenario: Tapping a mood
- **WHEN** a user taps 7 for the mood at the start of a session
- **THEN** the mood at start is 7 and 7 is shown as selected

#### Scenario: Clearing mood
- **WHEN** the mood at start is 7 and the user taps 7 again
- **THEN** the mood at start is empty

#### Scenario: Recording risk level
- **WHEN** a user taps "Niedrig" for the risk level
- **THEN** the risk level is `low`

## MODIFIED Requirements

### Requirement: Session content
A session SHALL belong to one patient and SHALL hold a date, a per-patient session number, a duration in minutes, a session type, an optional phase, optional mood at start and end, an optional risk level, a list of interventions, optional clinical notes, an optional plan for the next session, an optional therapeut, given homework, reviewed homework, a list of handwritten pages, an optional transcription of those pages with a transcription status, and a status of `draft` or `final`.

#### Scenario: Session documentation
- **WHEN** a user saves a session with notes, interventions and homework
- **THEN** all of it is stored with the session and returned with it

#### Scenario: Handwritten documentation
- **WHEN** a user saves a session with handwritten pages
- **THEN** the pages are stored with the session and shown again when it is opened

### Requirement: Session documentation form
The session form SHALL record date, duration, session type, phase, mood at start and end on a scale from 1 to 10, risk level, interventions chosen from the practice's list of interventions, clinical notes typed or handwritten, the plan for the next session, homework given, and the status of each homework under review. The patient and the session number SHALL be shown but not editable.

#### Scenario: Recording mood
- **WHEN** a user sets the mood at the start of a session
- **THEN** the value is between 1 and 10

#### Scenario: Reviewing homework
- **WHEN** a user marks a carried-over homework as `partial`
- **THEN** the session stores that homework with status `partial`

### Requirement: Context while documenting
While documenting a session, the UI SHALL show the patient's treatment plan (therapy form, phase and active goals) when it exists, which session this is and how many final sessions the patient has had so far, and, when a previous session exists, that session in brief: its date, mood at start and end, its risk level when it was not `none`, its interventions, the homework given, its plan for the next session, and the first three lines of its clinical notes.

#### Scenario: Plan for this session
- **WHEN** a user opens session 5 and session 4 has a plan for the next session
- **THEN** that plan is shown next to the form

#### Scenario: Session count
- **WHEN** a user opens session 12 of a patient who has 11 final sessions
- **THEN** the context shows that this is session 12 and that the patient has had 11 sessions

#### Scenario: Last session in brief
- **WHEN** a user opens session 5 and session 4 had mood 4 at start and 6 at end, the intervention "Kognitive Umstrukturierung" and long clinical notes
- **THEN** the context shows mood 4 → 6, the intervention, and the first three lines of the notes

#### Scenario: First session
- **WHEN** a user opens a patient's first session
- **THEN** the context shows that this is session 1 and no previous session
