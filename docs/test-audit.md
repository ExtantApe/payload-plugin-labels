# Test audit

Newest first.

## 2026-12-12

Gaps added

- `test/select-all.test.ts` covers a stale count at the print endpoint in “never prints a partial selection when the match count is stale”.
- `test/sets.test.ts` covers mixed collection targets, access and template compatibility in “reads each polymorphic array item from its own collection with the reader’s access”. It covers backward field validation in “allows a plain backward relationship and refuses unsupported backward fields”.
- `test/images.test.ts` covers the endpoint placeholder in “uses a placeholder for an upload symlink pointing outside the upload folder”. `test/images-cap.test.ts` covers loader behavior in “uses the basename of a nested upload filename and refuses a directory”.

The media-key save race remains documented in the README. Enforcing uniqueness across overlapping writes requires a write-side guarantee.

## 2026-11-22: media keys, select all across pages and the print log (0.1.0)

- Promises: a media key is unique within its scope (site or shared), preset names are refused, a blank key is no key and many records may have none, and moving a record refuses only a clash; select all prints every matching document past the first page, only ones the person can read, never another site's, under the same cap as ids and with the list's filter and order, refusing sorts or filters on unreadable fields; the print log records the media and start slot.
- Covered: `test/media-key.test.ts`, `test/select-all.test.ts`, `test/print.test.ts` and `test/dialog.test.tsx` (the offer, the screen-reader message, the server's count, the cap message).
- Gaps skipped (and why): the 0.1.0 preparation only changed package metadata.

## 2026-11-16: sets

- Promises: a set prints its steps' labels in one PDF with one log entry; steps reach records forward, backward and by chaining; every record is read as the person and one unreadable record refuses the run; the 2,000 cap counts the whole set; another site's set, template or record is refused; only managers change sets.
- Covered: `test/sets.test.ts` (8 tests): chained run (4 pages, one entry with ids and counts only), forward run, copies and the cap with its number, cross-site set, template and starting record, hidden kit (backward) and cross-site batch (forward) refusing with no log entry, wrong-collection template, signed-out and bad requests, and the set collection's create, update and delete refusals for a non-manager and the other site.
- Gaps skipped (and why): polymorphic relationships in backward steps (refused as unsupported by design); render time and very large steps (the cap refuses before reading more than the cap); the path-length and from-index refusals are plain input checks.
## 2026-11-16: retention and images

- Promises: entries older than `keepDays` are deleted, recent ones stay, 0 keeps all, the default is 180; images draw in SVG and PDF; a web address is never fetched; another collection, an unreadable upload and a file that is not a PNG or JPEG give a placeholder and a warning.
- Covered: `test/images.test.ts` (5 tests; real in-memory MongoDB and a temporary upload folder).
- Gaps skipped (and why): cloud storage adapters, a scheduled job (the site's), size-limit path (a 5 MB file test is slow for little gain; the check is one comparison), how the image looks printed (hands-on).
## 2026-11-16: print dialog

- Promises: the dialog is a modal with focus moved in, trapped, closed by Escape or Close and returned to the button; the slot grid works by keyboard and sends `start`; the request body is exactly what the endpoint expects; an endpoint refusal is shown in words and nothing is offered to download; bad copies are caught before any call.
- Covered: `test/dialog.test.tsx` (7 tests, jsdom, fetch mocked) and one wiring test in `test/sheets.test.ts`.
- Gaps skipped (and why): the Payload wrappers (need a running admin; hands-on check); screen-reader behavior and color contrast (hands-on); a page preview (not built).

## 2026-11-16: sheet media and start slot

- Promises: labels land in the media's grid from the start slot and flow onto new Letter pages; a bad media, a start slot out of range or on thermal, another site's media, a broken stored sheet and an oversized template are refused plainly and log nothing; the template's own media is the default.
- Covered: `test/sheets.test.ts` (slot placement, start slot, second page, 612 x 792 pt pages, thermal unchanged, `parseMedia` refusals) and four tests in `test/print.test.ts`.
- Gaps skipped (and why): measurements against a printed sheet (hands-on); sets (not built); reading label positions back out of the PDF (page count and size are checked; positions are checked in the pure slot math).

## 2026-11-16: template editor

- Promises: the preview follows the sample and edits; inspector edits write back to the elements; arrow keys move the selection; reordering follows the layer and announces the result; warnings name the right layer; every control has a label; a bad sample does not break the editor.
- Covered: `test/editor.test.tsx` (10 tests, jsdom).
- Gaps skipped (and why): the Payload field wrapper (`TemplateEditorField`, three lines over `useField`) needs the admin to run; focus outline and color contrast need a real browser; screen reader behavior needs a hands-on check.

## 2026-11-16: fail closed and template lookup

- Promises: with neither `access.manage` nor `access.print` the config throws and names them; manage-only means a plain signed-in member can neither print nor read templates; print-only lets printers print and read templates but not change them or read the log; a template is found by key, then by id as given.
- Covered: three tests in `test/plugin.test.ts` and one in `test/print.test.ts` (the lookup uses a stand-in for Payload, so it does not depend on Mongo ids).
- Gaps skipped (and why): numeric ids on a real Postgres or SQLite (needs another database; the lookup passes the id through unchanged).

## 2026-11-16: print endpoint

- Promises: signed-out, no-scope, other-scope template, unreadable record and over-limit requests are refused and print nothing; a good request returns a PDF with one page per label and writes one log entry holding ids and counts only; the log cannot be written through the API.
- Covered: `test/print.test.ts` (6 tests) on in-memory MongoDB with two sites and site-limited read access on the printed collection.
- Gaps skipped (and why): HTTP-level routing (Payload's own); the no-`print`-check default and a `print` check returning non-true are covered by the shared access code, not repeated here; render time at 2,000 labels (the test renders 2,000 pages but does not measure time).

## 2026-11-16: SVG and PDF output

- Promises: a 4 x 6 in label makes a one-page PDF 288 x 432 pt; the SVG viewBox is the label in mm; text is escaped; barcodes render as vectors; an invalid value warns and never crashes either output; both outputs draw one mark list.
- Covered: `test/render.test.ts` (6 tests).
- Gaps skipped (and why): reading the PDF back with a parser or scanning a barcode (needs extra tools; hands-on check with a printer instead); a byte-level preview-equals-PDF comparison, because the PDF carries a creation date and both outputs are fed the same marks by construction.

## 2026-11-16: scope filtering

- Promises: a person sees and changes only their own site's templates, media and print log; shared templates are readable by all and changed only by a platform admin; no scope or no sign-in means no access; the print log is never written through the API.
- Covered: `test/scope.test.ts` on an in-memory MongoDB, two sites plus a platform admin, a scope-less user and a signed-out request (8 tests): cross-scope read, create, update, delete and move are refused, shared template rules, media, log.
- Gaps skipped (and why): the print endpoint's own scope check (printing only reads the person's site) waits for the endpoint. A scopeOf that throws is covered by the shared strict-answer code path rather than its own test.

## 2026-11-16: core and plugin shell

- Promises: tokens never run code; a missing value is reported; text fits by its rule; sheet positions follow the start slot; the 4 x 6 in preset size; writes are closed by default and only `true` passes; the print log is never writable through the API.
- Covered: all of the above in `test/core.test.ts` and `test/plugin.test.ts` (28 tests), including code-like tokens, inherited property names, a throwing access check and a truthy non-`true` answer.
- Gaps skipped (and why): no database tests, because nothing reads or writes records yet. Site isolation, the 2,000-label limit, PDF page checks and preview-equals-PDF wait for the code they test.

## 2026-11-10: first audit (starter kit)

- Promises: none yet.
- Covered: none yet.
- Gaps added: none.
- Gaps skipped (and why): none.
