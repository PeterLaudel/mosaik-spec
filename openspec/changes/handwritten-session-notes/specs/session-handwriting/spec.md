# Spec Delta

## Purpose

Lets therapists write session notes by hand with a pen and turns those notes into text with a local vision model, so handwritten documentation becomes part of the session record without being typed up again.

## ADDED Requirements

### Requirement: Handwritten pages on a session
A session SHALL hold an ordered list of handwritten pages. Each page SHALL store the pen strokes (points with pressure) so that it can be shown and edited again, and, once the session has been ended, a rendered image of each of its written lines. Pages SHALL be retrievable for the session whenever it is opened and SHALL be treated as the session's sensitive data.

#### Scenario: Saving pages
- **WHEN** a user writes on two pages of a draft and the form saves
- **THEN** the session returns both pages in order with their strokes

#### Scenario: Session without handwriting
- **WHEN** a session was documented only with typed notes
- **THEN** its list of pages is empty

### Requirement: Pages are editable only until the session is ended
Pages SHALL be changed only while the session is a draft that has not been ended, so that the transcription always matches the pages. Changing the pages of an ended or final session SHALL be rejected; the pages stay viewable.

#### Scenario: Editing a final session's pages
- **WHEN** a user tries to save pages on a final session
- **THEN** the request is rejected and the stored pages stay unchanged

#### Scenario: Editing after ending
- **WHEN** a user tries to save pages on a draft whose transcription is `pending` or `done`
- **THEN** the request is rejected and the pages are shown read-only

### Requirement: Notes are locked while transcribing
While a session's transcription is `pending` or `failed`, updates that change its clinical notes SHALL be rejected, so that the transcription does not overwrite or get overwritten by notes saved in the meantime. Updates to other fields SHALL still be accepted.

#### Scenario: Autosave during transcription
- **WHEN** a session's transcription is `pending` and an update changes the clinical notes and the mood at end
- **THEN** the request is rejected and the notes stay unchanged

#### Scenario: Other fields during transcription
- **WHEN** a session's transcription is `pending` and an update changes only the plan for the next session
- **THEN** the plan is stored

### Requirement: Lines are found from the strokes
When a session is ended, each written page SHALL be split into lines by the vertical position of its strokes, and each line SHALL be rendered as an image of its own, in reading order from top to bottom. Flat marks such as umlaut dots, full stops, accents, crossbars and underlines SHALL belong to the nearest line and SHALL NOT form a line of their own, however wide they are.

#### Scenario: Two lines on a page
- **WHEN** a page holds two lines of writing and the session is ended
- **THEN** two line images are stored for that page, the upper line first

#### Scenario: Umlaut dots
- **WHEN** a line contains "über" with the dots written as separate strokes
- **THEN** the dots are part of that line's image and no extra line is created

#### Scenario: Top bar written as its own stroke
- **WHEN** the top bar of a capital "F" at the start of a line is written as a separate, wide stroke above the rest of the line
- **THEN** the bar is part of that line's image and no extra line is created

### Requirement: Transcribe handwriting in the background
When a session is ended, the system SHALL transcribe its handwriting to text in the background, page by page and line by line in order, reading each line image separately, and SHALL track a transcription status of `pending`, `done` or `failed`. The lines of a page SHALL be joined with line breaks and pages with a blank line. A session with no pages SHALL NOT be transcribed and its status SHALL stay empty.

#### Scenario: Successful transcription
- **WHEN** a session is ended whose first page has the lines "Pat. berichtet über Schlafprobleme" and "seit 2 Wochen" and whose second page has the line "HA: Schlaftagebuch", and all lines are read
- **THEN** the stored transcription is the two lines of page 1 separated by a line break, a blank line, and the line of page 2, and the status is `done`

#### Scenario: Nothing written by hand
- **WHEN** a session without pages is ended
- **THEN** no transcription is queued and the transcription status stays empty

### Requirement: Transcribed text goes into the clinical notes
On success, the transcribed text SHALL be placed in the session's clinical notes: it SHALL replace empty notes, and SHALL be appended after a blank line to notes that were already typed. The raw transcription SHALL also be kept separately, unchanged by later edits to the notes.

#### Scenario: Notes were empty
- **WHEN** a transcription of "Pat. berichtet über Schlafprobleme" succeeds on a session without notes
- **THEN** the clinical notes are "Pat. berichtet über Schlafprobleme"

#### Scenario: Notes were typed before
- **WHEN** a transcription succeeds on a session whose notes are "Vorgespräch Telefon"
- **THEN** the clinical notes start with "Vorgespräch Telefon", followed by a blank line and the transcribed text

### Requirement: Transcription retries until it succeeds
Transcription SHALL run in the background worker. A failed transcription SHALL set the status to `failed`, stay queued, and be tried again on every check until it succeeds, without a limit on attempts. The clinical notes SHALL NOT change while the status is `failed`.

#### Scenario: Vision model temporarily unavailable
- **WHEN** the local vision model is unreachable while a session is being transcribed
- **THEN** the status becomes `failed` and the notes are unchanged
- **AND** once the model is reachable again, a later attempt succeeds and the status becomes `done`

### Requirement: Handwriting stays on the local system
Line images SHALL be sent only to the local vision model (Ollama) and to no other service. Because handwriting cannot be pseudonymized before it is read, this is the one case in which unpseudonymized clinical content goes to a language model. The vision model SHALL be configured separately from the text model.

#### Scenario: Transcribing a line
- **WHEN** a line is transcribed
- **THEN** its image is sent to the configured local Ollama vision model and nowhere else

### Requirement: Pen canvas in the session form
The session form SHALL offer a writing area for the clinical notes that accepts pen input with pressure, ignores touches from the palm while a pen is in use, and offers pen, eraser, undo and a new page. Strokes SHALL be saved with the automatic saving of the form.

#### Scenario: Writing with the pen
- **WHEN** a user writes on the canvas with a pen and pauses for 2.5 seconds
- **THEN** the strokes are saved and the form shows that they were saved

#### Scenario: Resting the hand on the screen
- **WHEN** the user rests their palm on the canvas while writing with the pen
- **THEN** the palm leaves no stroke

#### Scenario: Reopening a draft
- **WHEN** a user reopens a draft that has handwritten pages
- **THEN** the pages are shown as they were written and can be written on further

### Requirement: Transcription status in the form
While a transcription is `pending`, the form SHALL show that the handwriting is being transcribed and SHALL show the clinical notes as read-only; it SHALL refresh every 2 seconds until the status changes. When it is `done`, the form SHALL show the notes for review side by side with the handwritten pages on screens at least 768 px wide, and below the pages on narrower screens. When it is `failed`, the form SHALL say that transcription is being retried.

#### Scenario: Waiting for the text
- **WHEN** a user ends a session with handwritten pages
- **THEN** the form shows that the handwriting is being transcribed until the status is `done`, then shows the editable notes next to the pages

#### Scenario: Reviewing on a tablet
- **WHEN** a transcription is `done` and the form is shown on a screen 768 px wide or wider
- **THEN** the handwritten pages and the transcribed notes are shown side by side
