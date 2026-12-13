# Spec Delta

## ADDED Requirements

### Requirement: End a session
The system SHALL let users end a draft session ("Sitzung beenden"). Ending SHALL store the rendered images of the written lines of each handwritten page and, when the session has pages, queue it for transcription exactly once and set the transcription status to `pending`. The session SHALL stay a draft. Ending a final session SHALL be rejected.

#### Scenario: Ending a session with handwriting
- **WHEN** a user ends a draft that has handwritten pages
- **THEN** the line images of its pages are stored, the session is queued for transcription, its transcription status is `pending`, and it is still a draft

#### Scenario: Ending twice
- **WHEN** a user ends a draft whose transcription is already `pending` or `done`
- **THEN** it is not queued for transcription again

#### Scenario: Ending a final session
- **WHEN** a user tries to end a final session
- **THEN** the request is rejected

## MODIFIED Requirements

### Requirement: Finalize from the form
The form SHALL let the user finalize a draft once it has a date, a session type and a risk level, and no transcription of its handwriting is `pending` or `failed`. Finalizing SHALL save the current values together with status `final`, without waiting for automatic saving. A draft with handwritten pages that has not been ended SHALL offer "Sitzung beenden" instead of "Abschließen".

#### Scenario: Risk level missing
- **WHEN** a draft has no risk level
- **THEN** "Abschließen" is disabled

#### Scenario: Finalizing
- **WHEN** a user finalizes a complete draft
- **THEN** the session is saved with its latest values as `final` and cannot be finalized again

#### Scenario: Transcription still running
- **WHEN** a draft's transcription is `pending`
- **THEN** "Abschließen" is disabled

#### Scenario: Handwriting not yet ended
- **WHEN** a complete draft has handwritten pages and has not been ended
- **THEN** the form offers "Sitzung beenden", and "Abschließen" becomes available once the transcription is `done`

### Requirement: Update and finalize a session
The system SHALL let users update any subset of a session's fields. Setting the status to `final` finalizes the session, and finalizing SHALL queue the session for pseudonymization exactly once. Finalizing SHALL be rejected while the session's transcription status is `pending` or `failed`, so that pseudonymization always runs on the reviewed notes.

#### Scenario: Saving notes on a draft
- **WHEN** a user updates only the clinical notes of a draft
- **THEN** the notes are stored and all other fields keep their values

#### Scenario: Finalizing a session
- **WHEN** a user changes a draft's status to `final`
- **THEN** the session is stored as final and queued for pseudonymization

#### Scenario: Saving an already final session
- **WHEN** a user updates a session that is already final and keeps it final
- **THEN** it is not queued for pseudonymization again

#### Scenario: Finalizing during transcription
- **WHEN** a user sets the status of a draft whose transcription is `pending` to `final`
- **THEN** the request is rejected and the session stays a draft
