# Proposal

## Why

Therapists document sessions on an iPad with a pen, but the session form only accepts typed text, so handwritten notes stay outside Mosaik or have to be typed up by hand afterwards. The form is also built for mouse and keyboard: setting the mood means dragging a slider, and the context panel shows only a sliver of the previous session.

## What Changes

- Add a pen canvas to the session form. The therapist writes the clinical notes by hand with the Apple Pencil; the strokes are saved automatically with the draft, across as many pages as needed.
- Add "Sitzung beenden" to a draft. It turns the handwritten pages into text in the background with a **local** vision model (Ollama), reading them line by line. The text is placed in the clinical notes, where the therapist reviews and corrects it.
- Block finalizing while a transcription is still running, so that pseudonymization always runs on the reviewed text. Finalizing and pseudonymization stay as they are.
- Replace the mood sliders with one-tap buttons 1–10 for mood at start and end, and make the risk level one-tap as well, so the form works well with a pen.
- Extend the context panel with a short overview: which session this is and how many sessions the patient has had, and the last session in brief (date, mood start/end, risk, interventions, homework given, plan for this session, first lines of its notes).
- Record an explicit exception to the "pseudonymize first" rule: handwriting can only be pseudonymized after it is read, so the images of the written lines go to the local vision model unpseudonymized. They never leave the system.

## Capabilities

### New Capabilities
- `session-handwriting`: capturing handwritten session notes with a pen, storing the pages, and transcribing them to text with the local vision model, including status, retries and the privacy boundary.

### Modified Capabilities
- `session-documentation`: the form gains the pen canvas, one-tap mood and risk buttons, and a richer context panel (session count and last session in brief).
- `session-lifecycle`: a draft can be ended ("Sitzung beenden") to start transcription, and finalizing is blocked while a transcription is pending.

## Impact

- **mosaik (API)**: sessions feature gains handwriting pages, transcription status, an "end session" procedure and a session-count/overview read; new outbox event `session.ended` handled by the worker; Ollama client gains image input and a separate vision model setting (`OLLAMA_VISION_MODEL`). Contract changes → minor version bump of `@peterlaudel/mosaik-contract`. New migration for pages and transcription columns.
- **mosaik-ui**: session form gets a pen canvas component (Pointer Events, pressure), PNG export of pages on "Sitzung beenden", one-tap mood/risk buttons, transcription status, and an extended context panel. Depends on the new contract version.
- **Deployment**: the Ollama instance needs a vision-capable model pulled (e.g. `qwen2.5vl`). Transcription quality on German handwriting depends on that model and must be checked with real samples.
- **Data**: handwriting pages are health data and are stored like clinical notes.
