# session-pseudonymization Specification

## Purpose
Produces pseudonymized copies of finalized session notes, so that clinical content can be used for report generation without identifying the patient or therapist. The therapist reviews and can edit the text before it is used.

## Requirements

### Requirement: Pseudonymize finalized sessions in the background
After a session is finalized, the system SHALL pseudonymize its clinical notes and its next-session plan in the background, store the results separately from the originals, and track a status of `pending`, `done` or `failed`. The original notes SHALL remain unchanged.

#### Scenario: Successful pseudonymization
- **WHEN** a finalized session's notes have been processed
- **THEN** the pseudonymized notes and plan are stored and the status is `done`

#### Scenario: Processing fails
- **WHEN** pseudonymizing a session raises an error
- **THEN** the status is set to `failed`

### Requirement: Background worker retries failed jobs
Pseudonymization SHALL run in a worker process separate from the API, which checks for queued jobs every 2 seconds. A job that fails SHALL stay queued and be tried again on every check until it succeeds; there is no limit on attempts. While a retry is pending, the session's status SHALL remain `failed`.

#### Scenario: Language model temporarily unavailable
- **WHEN** the local language model is unreachable while a finalized session is processed
- **THEN** the status becomes `failed`
- **AND** once the model is reachable again, a later attempt succeeds and the status becomes `done`

#### Scenario: Worker not running
- **WHEN** a session is finalized while the worker process is stopped
- **THEN** the job stays queued and is processed after the worker starts

### Requirement: Identifying data is replaced
Pseudonymization SHALL replace the patient's full name, first name and surname with `[Patient]`, the patient's birthdate (ISO and `DD.MM.YYYY` forms) with `[Geburtsdatum]`, the patient's city and street with `[Ort]`, and the names of all therapeuts with `[Therapeut]`, matching whole words regardless of case. A local language model SHALL then remove remaining identifying details.

#### Scenario: Name and city in notes
- **WHEN** the notes of a patient Anna Muster from Leipzig say "Anna Muster berichtet über ihre Arbeit in Leipzig"
- **THEN** the pseudonymized notes say "[Patient] berichtet über ihre Arbeit in [Ort]" before the language model pass

#### Scenario: Empty notes
- **WHEN** a finalized session has no clinical notes
- **THEN** its pseudonymized notes are empty

### Requirement: Combined pseudonymized text for several sessions
Given a list of session ids, the system SHALL report `failed` if any of them failed, `pending` if any is not yet done, and otherwise `ready` together with the pseudonymized notes and plans of all sessions, separated by `---`.

#### Scenario: All sessions done
- **WHEN** the text is requested for three sessions that are all done
- **THEN** the result is `ready` with the three sessions' pseudonymized text

#### Scenario: One session still running
- **WHEN** one of the requested sessions is still pending
- **THEN** the result is `pending` and no text is returned

### Requirement: Finalized sessions never queued are recovered
When pseudonymized text is requested for a final session that was never queued (its status is empty), the system SHALL queue it once and report it as pending, so it does not stay unresolved forever.

#### Scenario: Session finalized before pseudonymization existed
- **WHEN** the text is requested for a final session with no pseudonymization status
- **THEN** the session is queued exactly once, even if several requests arrive at the same time, and the result is `pending`

### Requirement: Review before report generation
On a patient's reports tab, the UI SHALL list the patient's final sessions with their pseudonymization status, let the user select sessions and a report type (`Verlaufsbericht` or `Konsiliarbericht`), and show the combined pseudonymized text for review. The UI SHALL poll every 2 seconds until the text is ready, SHALL let the user edit the text, and SHALL require the user's confirmation before the text is used.

#### Scenario: Reviewing selected sessions
- **WHEN** the user selects two final sessions and asks to generate a report
- **THEN** a dialog shows that pseudonymization is running until the text is ready, then shows the editable pseudonymized text

#### Scenario: Nothing selected
- **WHEN** no session is selected
- **THEN** report generation cannot be started
