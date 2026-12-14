# Tasks

# mosaik (API)

## 1. Data model and migration

- [x] 1.1 Add `migrations/0021_add_session_handwriting.ts` (table `session_pages` with unique (`sessionId`, `position`); columns `transcription`, `transcriptionStatus` on `sessions`, one `ALTER TABLE` per column) and update the Kysely DB types; verify `npm run db:migrate` and the migration's `down` run on both SQLite and Postgres
- [x] 1.2 Add `"session.ended"` to `OutboxEventType` in `src/shared/outbox/repository.ts` and verify `npm run typecheck` (or `tsc --noEmit`) passes

## 2. Contract

- [x] 2.1 In `src/features/sessions/contract.ts` add `transcriptionStatusSchema`, stroke and page schemas, the fields `pageCount`, `transcription`, `transcriptionStatus` on `sessionSchema` (omitted from `updateInput`), and the procedures `findPages`, `savePages`, `end`; verify the contract package builds
- [x] 2.2 Bump `packages/contract/package.json` from `0.3.0` to `0.4.0` and add a CHANGELOG entry; verify the version shows in the built package

## 3. Pages and ending a session

- [x] 3.1 Add pages to `SessionsRepository` (find pages by session, replace pages in one transaction, store images, `pageCount` on session reads) and verify with `repository.test.ts` cases for ordering, replace and empty sessions
- [x] 3.2 Implement `savePages` in the service/controller, rejecting final or already ended sessions; verify with controller tests for "Saving pages", "Editing a final session's pages" and "Editing after ending"
- [x] 3.3 Implement `end`: in one transaction store page images, set `transcriptionStatus = "pending"` and enqueue `session.ended` only when pages exist and the status is empty; reject final sessions; verify with tests for "Ending a session with handwriting", "Ending twice", "Ending a final session" and "Nothing written by hand"
- [x] 3.4 Add the update guards: reject changed `clinicalNotes` and `status: "final"` while transcription is `pending`/`failed`, accept unchanged notes and other fields; verify with tests for "Autosave during transcription", "Other fields during transcription" and "Finalizing during transcription"
- [x] 3.5 Make sure the `end` route accepts bodies of ~5 MB through the oRPC handler and set an explicit limit; verify with a controller test posting ten ~300 KB images

## 4. Transcription worker

- [x] 4.1 Extend `src/shared/ollama/client.ts` to `generateText({ system, user, images?, model? })` (images into the message's `images` array), keep existing callers working, and add `ollamaVisionModel()` (`OLLAMA_VISION_MODEL`, default `qwen2.5vl`) to `src/environment.ts`; verify with `client.test.ts` cases asserting the request body
- [x] 4.2 Add `src/features/sessions/transcription/` with the German verbatim-transcription prompt and `transcribeSession(sessionId)` (pages in order, joined by a blank line, merged into `clinicalNotes` as replace-if-empty else append, raw text in `transcription`, status `done`; on error `failed` and rethrow); verify with tests for "Successful transcription", "Notes were empty", "Notes were typed before" and the failure path, with Ollama mocked
- [x] 4.3 Register `sessionEndedHandler` in `src/worker.ts` and verify with `worker.test.ts` that a failed transcription stays queued and succeeds on a later poll ("Vision model temporarily unavailable")
- [x] 4.4 Document `OLLAMA_VISION_MODEL`, the `ollama pull` step and the handwriting privacy exception in `README.md` (and `docker-compose.yml` env); verify the documented commands run

## 5. mosaik checks

- [x] 5.1 Run the checks from `docs/guidelines.md` (lint, typecheck, tests) on SQLite and Postgres and verify they pass

# mosaik-ui

## 6. Dependencies

- [x] 6.1 Update `@peterlaudel/mosaik-contract` to `0.4.0` and add `perfect-freehand`; verify `npm install` and `npm run build` succeed

## 7. One-tap mood and risk

- [x] 7.1 Replace the mood `Slider`s in `sessionForm.tsx` with two 1–10 `ToggleButtonGroup`s (exclusive, tap again clears, ≥44 px) and the risk select with a 4-button group using `RISK_LEVELS`; verify with e2e tests for "Tapping a mood", "Clearing mood" and "Recording risk level"

## 8. Context overview

- [x] 8.1 In the session page load the count of final sessions (`filter({ patientId, status: "final", pageSize: 1 }).total`) and pass it to the form; extend `ContextPanel` with "Sitzung N · M bisherige Sitzungen" and the last session in brief (date, mood start → end, risk if not `none`, interventions, given homework, plan, first three lines of notes); verify with e2e tests for "Session count", "Last session in brief" and "First session"

## 9. Pen canvas

- [ ] 9.1 Build a `HandwritingCanvas` client component (Pointer Events with coalesced events, pressure, `touch-action: none`, palm rejection once a pen is seen, pen/eraser/undo/new page/page switcher, strokes normalized to an A4 page, outlines via `perfect-freehand`); verify with component-level e2e tests that pen strokes are recorded and touch is ignored after pen input, and by hand on an iPad with Apple Pencil
- [x] 9.2 Load pages with `findPages` when the session opens and save them with `savePages` on the 2.5 s debounce, sharing the form's save indicator; show pages read-only once the session is ended; verify with e2e tests for "Writing with the pen", "Reopening a draft" and "Editing after ending"
- [x] 9.3 Add the offscreen PNG renderer (white background, ~1240×1754 px) and verify a rendered page from fixture strokes matches the expected size and is non-empty

## 10. Ending, transcription status and finalizing

- [x] 10.1 Add "Sitzung beenden" for drafts with pages that were not ended: render all pages, call `end`, then poll `find` every 2 s while `pending`, showing "Handschrift wird übertragen…" and read-only notes; on `done` reset the form from the fresh session and show notes next to the pages; on `failed` show that it is being retried; verify with e2e tests for "Waiting for the text" and the failed state
- [x] 10.2 Disable "Abschließen" while transcription is `pending`/`failed` and offer "Sitzung beenden" instead for un-ended drafts with pages; verify with e2e tests for "Transcription still running" and "Handwriting not yet ended"
- [x] 10.3 Add the new procedures to the e2e mock API (`mock.sessions.findPages/savePages/end`) and verify the full e2e suite and lint pass

# mosaik-spec

## 11. Project context

- [ ] 11.1 Add to `openspec/config.yaml` context that handwriting images are the one exception to pseudonymize-first and go only to the local Ollama vision model; verify `openspec validate --all --store mosaik-spec` still passes

## 12. End-to-end check

- [ ] 12.1 With API, worker, UI and Ollama running natively with `qwen2.5vl` (7b), write two pages on an iPad, end the session, review and correct the transcribed notes, finalize, and verify the session is pseudonymized and its pages are read-only

# Follow-up from local testing

Line-by-line transcription and side-by-side review, after a local test with `qwen2.5vl:3b` on whole pages merged lines, dropped words and changed values.

# mosaik (API)

## 13. Line-by-line transcription

- [x] 13.1 Change `migrations/0021_add_session_handwriting.ts` in place (not released): `session_pages.image` becomes `lineImages` (JSON text, null until ended); update the DB types and `factories/sessionPages.ts`; verify the migration runs up, down and up again on SQLite and Postgres
- [x] 13.2 Change the `end` input to `{ id, pages: { lines: base64[] }[] }` in `src/features/sessions/contract.ts` (version stays `0.4.0`); verify the contract package builds, then republish the branch prerelease and verify it is on the registry
- [x] 13.3 Store the line images per page in `end` and reject a payload whose number of pages does not match the written pages or that has a page without lines; verify with repository and controller tests for "Two lines on a page" (stored in order), "Ending twice" and the mismatch cases
- [x] 13.4 Transcribe one line image per request with a single-line prompt, join lines with a line break and pages with a blank line; verify with transcriber tests for "Successful transcription" (two pages, three lines) and "Transcribing a line" (each request carries one image to the vision model), with Ollama mocked
- [x] 13.5 Recommend native Ollama (GPU) and `qwen2.5vl` (7b) in `README.md`; run the checks from `docs/guidelines.md` on SQLite and Postgres and verify they pass

# mosaik-ui

## 14. Lines and side-by-side review

- [x] 14.1 Add line detection from strokes (bands of overlapping tall strokes; small marks attached to the nearest band; top to bottom) and a renderer for one PNG per line; verify with e2e tests that two written lines produce two images in order and that umlaut dots do not create a line ("Two lines on a page", "Umlaut dots")
- [x] 14.2 Send `{ pages: { lines }[] }` with "Sitzung beenden" and update to the republished prerelease contract; verify the end-to-end e2e test checks the line images (count, size, ink)
- [x] 14.3 Lay out the read-only pages and the notes side by side from 768 px up once the transcription is `done`; verify with an e2e test at a tablet viewport ("Reviewing on a tablet")
- [x] 14.4 Run typecheck, lint, build and the full e2e suite and verify they pass

## Workflow follow-up

- Archive the change once both PRs are merged and the end-to-end check passed.
