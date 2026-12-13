# Test audit

Newest first.

## 2026-12-12: periodic audit (14 days)

- Promises:
  - The README says the plugin works on its own, adds four collections with logging on, and puts print controls only on listed collections. The latest changelog entry corrects the install and config example, collection list, scope, media order and image rules. The provider interface is types only. The site runs retention when it chooses.
  - The README and decisions require strict access, scope checks on reads and writes, shared records managed only by platform admins, and a read-only API for the log. Printing requires sign-in, permission and scope. It uses only records and fields the caller may read. A missing or unreadable record stops an ID or set run. A failed log write withholds the PDF. Logs hold IDs, counts, media and sheet start slots.
  - Single prints use IDs or a list filter. The filter uses the caller's access, order and the same 2,000-label cap. Empty or unsafe queries are refused. Sets follow self, forward and backward steps in order. They refuse bad paths, invalid steps, hidden records and mismatched templates. The cap includes copies across all steps.
  - The engine maps field tokens to marks in mm without running code or reading inherited properties. It limits token paths, formats money and dates, fits text and warns about bad values and marks. Saves reject unsafe elements. SVG escapes text and sanitizes numbers. PDF and SVG use the same marks and draw vector codes or placeholders. Sheets use their grid, calibration and start slot. The request's media wins over template media, then comes the thermal preset. Media keys are unique across sites, reserved preset names are refused, and blank keys are allowed.
  - Images come from allowed local uploads under the caller's access. The loader refuses URLs, external storage, wrong types and oversized files. It limits PNG pixels and total file bytes. Retention keeps recent records and refuses unsafe day settings. The editor previews and edits labels with keyboard controls and warnings. The dialog manages focus and selection, sends the requested print and shows either the PDF links or a refusal. The kit and tube guidance applies to site presets. There is no payment flow or child-specific access rule.
- Covered:
  - Config and print roles by `test/plugin.test.ts: throws at config time when neither access.manage nor access.print is set, naming both`, `with only manage set, managers print and read, and a plain signed-in member is refused everywhere`, `with only print set, printers may print and read templates but not change them or read the log`, `a throwing check is a no` and `adds the scope field, and refuses a scope field without a collection` (the failing config omits scopeOf).
  - Collection slugs, optional log and provider preservation by `test/plugin.test.ts: adds the three collections` (asserts three slugs), `can switch the log off, and keeps providers other plugins added` and `test/sets.test.ts: lets a manager create in their own site only, and refuses everyone else` (uses the fourth collection). Opt-in list and edit controls by ``test/sheets.test.ts: adds the admin components only to collections named in `collections` ``.
  - Site, shared and platform access by `test/scope.test.ts: each site reads its own templates and the shared one`, `the platform admin reads everything`, `a user with no scope reads nothing, and a signed-out request is refused`, `cannot create in another scope, or in no scope`, `cannot update or delete another scope, nor the shared template, nor move a record out`, `the platform admin can manage the shared template`, `media follows the same rules` and `the print log is read in scope and never written through the API` (reads and creates). Set access by `test/sets.test.ts: lets a manager create in their own site only, and refuses everyone else` and `refuses a non-manager changing or deleting a set, and hides the other site`.
  - ID print and audit data by `test/print.test.ts: returns a PDF with one page per label and writes one log entry with ids and counts only`, `refuses more than 2000 labels with the number, and logs nothing`, `refuses a signed-out request and a person with no site`, `refuses another site's template, and a record the person cannot read, printing nothing`, `refuses bad requests plainly` and `looks a template up by key first, then by the id exactly as given`.
  - Select all by `test/select-all.test.ts: prints every matching document, past the first admin page, and only the ones the person can read`, `applies the same filter the list used, multiplies by copies, and keeps the list order` (log order), `never reaches another site's documents, even when the filter asks for them`, `refuses over the label cap with the same message as ids, and prints nothing`, `sorts on a readable field, and refuses a sort or filter on a field the person cannot read` and `refuses bad requests with plain messages and logs nothing`.
  - Set prints by `test/sets.test.ts: chains a self, a backward and a forward step into one PDF and writes one log entry`, `reaches a record forward through a relationship field`, `applies copies across the whole set and refuses over the cap with the number`, `says too many, not hidden, when a backward step reaches more readable records than the cap`, `refuses another site's set, a borrowed template, and another site's starting record`, `refuses the whole run when a record cannot be read, backward or forward, and logs nothing` and `refuses a step whose template prints from another collection, signed-out requests, and bad requests`.
  - Layout and tokens by `test/core.test.ts: 4x6 inch thermal is 101.6 x 152.4 mm at 203 dpi`, `resolves dotted paths and context`, `applies formatters`, `reports missing tokens and prints them empty`, `refuses anything that looks like code`, `does not read inherited properties`, `shrinks to fit, down to a floor`, `cuts with an ellipsis`, `wraps to a maximum number of lines`, `returns marks in mm with the calibration offset applied`, `warns about missing values and marks outside the label`, `warns about a barcode value the symbology cannot hold` and `treats non-string content stored before validation as empty` (text case).
  - Save safety by `test/scope.test.ts: refuses a malicious thickness or rotation, so it never reaches the SVG` and `accepts a well-formed template`, plus `test/core.test.ts: names the first problem and accepts good elements`. Render output by `test/render.test.ts: makes one page at 4 x 6 in (288 x 432 pt) per label`, `does not crash on an invalid barcode, and the layout warns`, `uses the label size in millimeters as its viewBox, and escapes text`, `draws barcodes, a QR and a Data Matrix as vectors, with the value under the linear one` (SVG paths), `rotates a rotated mark and colors missing text` and `writes only numbers into attributes, even for odd values that skipped validation`. The same-mark-list test checks repeatable layout and SVG output.
  - Sheet grid, sizes and bounds by `test/sheets.test.ts: presets are Letter grids that fit the page`, `places slots by row then column, from the start slot, and flows onto a second page`, `the calibration offset moves every slot once`, `makes Letter pages (612 x 792 pt) and counts pages from the start slot`, `thermal still makes one page per label at the label size`, `accepts a good sheet and refuses bad ones with a message` and `refuses a huge page, too many slots and a huge roll`. Endpoint media by `test/print.test.ts: prints on an Avery sheet from the start slot and flows onto a second page`, `uses the template's own media when none is named, and a site's own stored media by key`, `refuses bad media and start slots with a plain message`, `refuses another site's media and logs nothing for any refusal`, `logs the media and the start slot of each print` and `shows the media and start slot among the print log list columns`.
  - Media keys by `test/media-key.test.ts: refuses a duplicate key in the same scope on create`, `refuses the same key in a different site`, `refuses a site key that a shared record has, and the reverse`, `refuses a key that is a preset name, on create and on update`, `refuses a change to a key another record in the scope already has, and allows keeping your own`, `refuses moving a record into a site only when the key clashes, never on a plain move` (tests the allowed move), `allows many records with no key`, `saves two records with an empty or blank key`, `clears a key, twice over, and frees the key for another record`, `still refuses a duplicate real key after trimming` and `without a scope field the key is unique everywhere`.
  - Images and retention by `test/images.test.ts: draws the picture in SVG and PDF, and a placeholder without one`, `keeps the placeholder and warns when the loader refuses, throws or the source is empty`, `prints an allowed upload the person can read into the PDF`, `never fetches a web address, and refuses other collections, unreadable uploads and non-images with a placeholder` (also checks size and PNG pixels, but the private ID is missing), `embeds one copy per picture: the PDF barely grows with the label count`, `deletes entries older than keepDays, keeps recent ones, and keeps all when keepDays is 0` and `keeps everything for a setting that is not a whole number of days`. Request cap and caching by `test/images-cap.test.ts: refuses a request over the cap before reading the files past it, even when asked for all at once`, `loads one picture at a time` and `reads a picture used many times only once`.
  - Editor by `test/editor.test.tsx: draws the preview at the label size and updates it when the sample record changes`, `updates the preview when an inspector field changes, and writes it back to the elements`, `edits the barcode type and value of a selected barcode layer`, `moves the layer selection with the arrow keys`, `reorders a layer with the buttons, follows it, and announces the result`, `hides a layer from the preview without deleting it, and deletes on request`, `adds a layer from the type list`, `lists layout warnings against the right layer, even with a layer hidden`, `treats non-string content stored before validation as empty`, `says so when the sample is not valid JSON, and keeps working` and `labels every form control`.
  - Dialog by `test/dialog.test.tsx: opens as a modal dialog with focus inside, closes on Escape and returns focus`, `keeps Tab inside the dialog and closes with the Close button, returning focus`, `lists the collection templates, asks only for that collection and sends the right body`, `shows a slot grid for sheet media, operable by keyboard, and sends the start slot`, `defaults to the template's own media: a sheet shows its grid and sends no media key`, `shows the endpoint's message in plain words, and prints nothing`, `refuses bad copies in the dialog before calling the server`, `keeps focus inside the dialog when Print is pressed from the keyboard, and when the backdrop is clicked`, `renders the status regions empty first, then fills them`, `offers "Select all N matching" only when asked, and says so for screen readers when used`, `sends the filter and no ids once everything is selected, and reports the full count`, `says the server's label count, not the list's, when the two differ`, `shows no offer by default and still sends the ids` and `shows the server message when the selection is over the cap`.
- Gaps added: Strict explicit print answers by `test/plugin.test.ts: refuses printing when an explicit print check denies, throws or returns a truthy non-boolean`. Scope errors and required setup by `test/plugin.test.ts: refuses scoped reads, writes and printing when scopeOf throws` and `requires a scope collection even when scopeOf is set`. Log failure and early refusals by `test/print.test.ts: withholds the PDF when the print log cannot be written` and `refuses invalid JSON and unusable templates without reading orders or writing a log`. Log edits by `test/scope.test.ts: refuses updating or deleting an existing log entry even for its manager and the platform admin`. Count changes and field privacy by `test/select-all.test.ts: checks the count before reading orders and checks again after the read` and `keeps a field the caller cannot read out of the marks sent to the PDF`. Invalid sets by `test/sets.test.ts: refuses invalid steps and relationship paths before reaching other records`. Local image rules by `test/images-cap.test.ts: uses the caller's access before reading a private upload`, `refuses cloud storage, missing local folders and web addresses before looking up an upload` and `does not use directory components from an upload filename`. Retention by `test/images.test.ts: asks for entries strictly older than the configured cutoff and reports bulk delete errors` and `does not try to delete when the print log is disabled`.
- Gaps skipped (and why): Payload routing, database engine rules and React hook internals belong to their frameworks. Trivial getters and duplicate assertions on shared handlers add little. Future work in the decisions includes ZPL, dragging, remembered media and provider adapters. Package keywords, licensing, the install line and the kit examples are docs or metadata. The config example was checked against the source. It was not compiled. Cleanup review: database tests stop their own Mongo replicas and destroy their own connections. Image tests remove only their own temp folders. DOM tests unmount and undo the fetch stub. The dialog tests leave two URL method stubs and a body tabindex in their test environment. Serial cleanup can leave a replica or folder if an earlier cleanup operation throws. Mongo may cache its downloaded binary. No test resources were created or checked at runtime in this checkout.
- Bigger gaps for the lead: Forward set steps use the first target collection for all items in a polymorphic array. Media key checks can race, as the README says. Add integration coverage for hidden field content in PDF bytes, existing private uploads against MongoDB, PDF content and order, JPEG rendering, SQL IDs, changing media, and real admin and printer behavior. Source review also raised findings that went to the maintainer privately; they are not listed here.

## 2026-12-12: audit fixes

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

## 2026-12-13: print dialog theme

The dialog's colors moved from fixed blues and reds to Payload's `--theme-*` variables.

**Gap added:** a dialog test reads the rendered styles, checks each mapping and its fallback, and that no bare color is left outside a fallback.

**Skipped:** how the dialog looks in a real admin, light and dark. Nothing here measures contrast.
