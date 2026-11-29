# Design

## Context

See proposal.md for motivation; the requirements are in the three spec deltas.

Current state that shapes the approach:

- **mosaik** (API): the `sessions` feature owns `sessions` and its contract (`src/features/sessions/contract.ts`). Finalizing writes `session.finalized` to the `outbox` table in the same transaction; the worker (`src/worker.ts`) polls every 2 s, dispatches to `OutboxHandler`s and leaves failed events unprocessed so they retry forever. `src/shared/ollama/client.ts` has a single `generateText(system, user)` that streams from `/api/chat` with the one `OLLAMA_MODEL` (default `mistral`).
- **mosaik-ui**: `sessionFormShell.tsx` holds a react-hook-form and autosaves the whole form 2.5 s after the last change via `updateSession`; `sessionForm.tsx` renders MUI fields (mood as two `Slider`s) and a `ContextPanel` with the treatment plan and the previous session (date, risk, next plan). The page already loads `previousSession` through `findPreviousSession`.
- Project constraints: SQLite and Postgres; features own their tables; clinical text goes to a model only pseudonymized and only locally. This change needs a documented exception to the latter (see Decision 6).

Both repos are touched: **mosaik** and **mosaik-ui**, plus a one-line context update in **mosaik-spec**'s `openspec/config.yaml`.

## Goals / Non-Goals

**Goals:**
- Handwriting that feels native on an iPad with Apple Pencil in Safari (pressure, palm rejection, no scroll while writing).
- Transcription that survives a worker or model outage without losing work, reusing the outbox.
- No change to how finalizing and pseudonymization behave once the notes are reviewed.

**Non-Goals:**
- Handwriting for any field other than the clinical notes (plan, homework stay typed).
- Uploading pages written in other apps.
- Showing the handwriting inside reports or exporting it; reports keep using pseudonymized text.
- Offline writing without a connection to the API.
- Re-transcribing after a session was ended (pages lock on end).

## Decisions

### 1. Store strokes as vector JSON in a separate `session_pages` table
Each page row: `id`, `sessionId`, `position`, `strokes` (JSON text: `{ tool: "pen", width, points: [x, y, pressure][] }[]`, coordinates normalized to 0–1 of a fixed A4-portrait page), `image` (base64 PNG text, null until the session is ended), `createdAt`.

*Why:* vectors are small, re-editable and resolution-independent; a separate table keeps the session list queries (`filter`) light. Text columns for JSON and base64 work identically on SQLite and Postgres.
*Alternatives:* a JSON column on `sessions` (every list query would drag megabytes along); storing only PNGs (not editable, larger, blurry when re-rendered); `blob`/`bytea` (dialect-specific handling in Kysely for little gain).

### 2. Pages have their own procedures, not fields on `sessionSchema`
New procedures: `findPages` (`GET /sessions/{id}/pages`) returns strokes per page; `savePages` (`PUT /sessions/{id}/pages`) replaces the whole ordered list; `end` (`POST /sessions/{id}/end`) takes `{ pageImages: string[] }` (one base64 PNG per page, in order). `sessionSchema` gains only `pageCount`, `transcription` and `transcriptionStatus` (`pending | done | failed`, nullable). `updateInput` omits the three server-owned fields.

*Why:* keeps `sessionSchema` and `filter` responses small, and keeps stroke saving independent of the form's autosave payload (which spreads all form values).
*Alternative:* pages on `sessionSchema` — simpler client, but every `filter`/`find` returns all strokes.

### 3. The UI renders the page images; the server never rasterizes
On "Sitzung beenden" the canvas component renders each page from its strokes onto an offscreen canvas (white background, black ink, ~1240×1754 px, i.e. A4 at 150 dpi) and sends the PNGs with `end`.

*Why:* the browser already has a canvas; server-side rendering would need a native dependency (`node-canvas`/`skia`) in the API and worker images.
*Trade-off:* the image is produced by the client — acceptable, it is the same user's own data and the strokes are stored alongside.

### 4. Canvas component built on Pointer Events + `perfect-freehand`
A client component in mosaik-ui: `<canvas>` with `touch-action: none`, Pointer Events with `getCoalescedEvents()` for smooth lines, `pressure` from the Pencil. Palm rejection: once a `pointerType === "pen"` event is seen, `touch` pointers are ignored on the canvas (finger scroll still works outside it). Tools: pen, eraser (removes whole strokes it touches), undo, new page, page switcher. Stroke outlines come from `perfect-freehand` (new small, dependency-free UI dependency).
Strokes are saved through `savePages` on the same 2.5 s debounce and the same save indicator as the form.

*Alternatives:* tldraw/Excalidraw (heavy, whiteboard semantics, license terms for tldraw); a plain `<canvas>` with fixed-width lines (looks poor with a Pencil).

### 5. Transcription via a new outbox event `session.ended`
`end` runs in one transaction: store images, set `transcriptionStatus = "pending"`, enqueue `session.ended { sessionId }` — only if the session has pages and the status is empty (idempotent, spec "Ending twice"). A new `sessionEndedHandler` in `src/features/sessions/transcription/` transcribes each page image in order, joins the page texts with a blank line, then in one update stores `transcription`, merges it into `clinicalNotes` (replace if empty, else append after a blank line) and sets `done`. On error it sets `failed` and rethrows, so the worker retries as it does for pseudonymization.

The service enforces the guards from the specs: `savePages` rejects unless draft and status empty; `update` rejects a change to `clinicalNotes` while `pending`/`failed` (compared against the stored value, so an autosave that resends unchanged notes is accepted) and rejects `status: "final"` while `pending`/`failed`.

*Why:* reuses the proven outbox/retry path; no new infrastructure.

### 6. Local vision model, configured separately — documented exception
`ollama/client.ts` gets an options form: `generateText({ system, user, images?, model? })`; images go into the Ollama message's `images` array. New env var `OLLAMA_VISION_MODEL` (default `qwen2.5vl`), so the text model used for pseudonymization stays independent. The prompt asks for a verbatim German transcription, keeping line breaks and abbreviations, marking unreadable words as `[unleserlich]`, and no commentary.

The images contain unpseudonymized clinical content. They go only to the local Ollama URL — the same trust boundary as the pseudonymizer, which also receives unpseudonymized notes. The exception is written into the spec (`session-handwriting`, "Handwriting stays on the local system") and into `openspec/config.yaml`'s context so later changes don't reintroduce a cloud model here.

*Alternatives:* classic OCR (Tesseract) — poor on cursive handwriting; a cloud vision model — ruled out by the privacy rule.

### 7. Form: one-tap mood and risk, overview from existing data
Mood start/end become two rows of 1–10 buttons (MUI `ToggleButtonGroup`, `exclusive`; tapping the selected value yields `null`, which matches "tapping again clears"). Risk level becomes a 4-button group with the existing `RISK_LEVELS` labels. Buttons are at least 44 px for pen/finger.
The context panel's overview uses data the page can already fetch: `previousSession` (now shown with mood, interventions, given homework, plan and the first three lines of notes via CSS line clamp) and the count of final sessions from `filter({ patientId, status: "final", pageSize: 1 }).total`. **No new procedure** for the overview.

### Contract
The contract changes (new procedures `findPages`, `savePages`, `end`; new fields on `sessionSchema`; new schemas for strokes/pages). All additions are backwards compatible for existing clients → bump `packages/contract/package.json` from `0.3.0` to `0.4.0` in the mosaik PR; mosaik-ui updates `@peterlaudel/mosaik-contract` to `0.4.0` after it is published.

### Migrations
- `0021_add_session_handwriting.ts`: create `session_pages` (`id` PK, `sessionId` FK → `sessions.id`, `position` integer, `strokes` text not null, `image` text null, `createdAt` text) with a unique index on (`sessionId`, `position`); add `transcription` (text, null) and `transcriptionStatus` (text, null) to `sessions`, one `ALTER TABLE` per column for SQLite (as in 0018). `down` drops them.
- `OutboxEventType` gains `"session.ended"` (type only, no migration).

## Risks / Trade-offs

- [Vision model reads German cursive poorly] → therapist always reviews before finalizing; keep `transcription` raw for comparison; pick the model with a small set of real (consented or synthetic) pages before rollout; model is swappable via `OLLAMA_VISION_MODEL`.
- [Model permanently unavailable blocks finalizing] (status stays `failed`, notes locked) → the form says that transcription is being retried; the worker logs each failure. If this proves to be a problem, a follow-up can add "Abschrift überspringen".
- [Large request bodies on `end`] (≈100–300 KB per PNG page) → oRPC reads the raw body (Nest's parser is off), and the UI's `/api/[...path]` proxy forwards it; verify both accept ~5 MB and set an explicit limit for this route; send grayscale PNGs.
- [Slow transcription on CPU-only hosts] (tens of seconds per page) → runs in the background; the form polls every 2 s and the therapist can keep editing the plan, homework, mood and risk.
- [Stroke autosave and form autosave race] → they write different tables through different procedures, so they cannot overwrite each other.
- [Handwriting images are additional sensitive data] → stored in the same database with the same access rules as clinical notes; deleted with the session's data.
- [Safari palm rejection quirks] → test on a real iPad; the pen-seen heuristic falls back to accepting touch when no pen was ever used (finger writing).

## Migration Plan

1. Merge the mosaik PR (migration, API, worker, contract 0.4.0); `Publish contract` publishes 0.4.0. Existing sessions get `pageCount = 0` and empty transcription status, so nothing changes for them.
2. On the server: `ollama pull qwen2.5vl` (or the chosen model), set `OLLAMA_VISION_MODEL`, run migrations, restart API and worker.
3. Merge the mosaik-ui PR that uses contract 0.4.0.
4. Rollback: revert the UI first (API additions are unused by the old UI), then the API; the migration's `down` drops the table and columns (handwriting written meanwhile is lost — export first if needed).

## Open Questions

- Which vision model reads the therapist's handwriting best (`qwen2.5vl` vs. `llama3.2-vision` vs. `minicpm-v`)? Decided by testing; only changes the default of `OLLAMA_VISION_MODEL`.
- Exact page canvas size on iPad landscape vs. portrait (fixed A4 portrait page scaled to width is the starting point).
