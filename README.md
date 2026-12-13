# payload-plugin-labels

Labels for Payload: design labels with field tokens in the admin, then print one, a few or every label for a document, on thermal rolls or Avery-style sheets.

**Status:** early, version 0.1.0, the first version on npm. Built and tested (267 tests): the layout engine in `src/core` (field tokens, text fitting, barcode value checks, sheet grid positions, the 4 x 6 inch thermal preset), and the plugin that adds four collections by default, with write access closed by default and scope filtering on reads and writes, plus SVG and PDF output drawn from the layout marks, with barcodes, QR and Data Matrix as vectors (bwip-js), and the print endpoint `POST /api/labels/print`, which also prints sets (see Sets below; tested on in-memory MongoDB with made-up data, not with a real kits collection). The scope rules are tested against an in-memory MongoDB with two made-up sites. The PDF was checked for page count and page size in points, not opened in a printer or viewer; the SVG was checked as text, not in a browser; no barcode has been scanned. The endpoint is tested by calling its handler against an in-memory MongoDB, not over HTTP. Images (PNG and JPEG from allowed local upload collections) are drawn in SVG and PDF, and `pruneLabelPrints` enforces the log's retention when the site schedules it; both are tested on in-memory MongoDB, not with cloud storage or a scheduled job. The admin editor (layers list, inspector, live preview) is tested in jsdom only: it has not been seen in a real browser, with a screen reader, or inside the Payload admin. Sheet pages (Avery 5160 and 5163 presets, stored sheet media, a start slot) are built and checked for page count and page size, but the preset measurements come from published sizes and have not been checked on a printed sheet. A print button and dialog (template, media, start-slot grid, copies) are built and tested in jsdom with a mocked fetch; they have not been seen in a real Payload admin or used with a screen reader. **Not built yet:** the drag-and-drop canvas and remembering the last media per person. The design is in [docs/design.md](docs/design.md).

## Print log retention

The print log keeps entries for 180 days by default (`log.keepDays`; 0 keeps them forever). Nothing deletes old entries on its own. To apply retention, call `pruneLabelPrints(payload)`, for example as a Payload job or a cron call. If logging is enabled and nothing prunes the log, it grows without limit.

## What it will do (the plan)

- A label builder in the admin: pick the label size and the roll or sheet, then place text, barcodes, QR codes, images and lines. Field tokens such as `{{order.customer.name}}` fill them from the document when the value is available.
- A "Print labels" menu on each document: print one label, a few, or every label that belongs to it, such as an order's box label and one label per kit.
- Output as PDF for any printer: one label per page for thermal printers, or a sheet grid (Avery 5160 and others) with a start position for partly used sheets. ZPL for Zebra printers comes in 0.3.
- Labels show only fields the person printing may read.
- Works on any Payload site by itself. Other plugins can offer ready-made labels through a small adapter, with no dependency either way.

## On its own, and with others

The pairings are still the plan from [docs/design.md](docs/design.md). The registry shape is in [docs/contracts/label-providers.md](docs/contracts/label-providers.md).

**On its own:** Labels works on any Payload site with no other plugin. You design labels in the admin from your own collections' fields, and use `collections` to add print buttons to those collections.

**Needs:** Payload `^3.80.0`, `@payloadcms/ui` `^3.80.0` and React `^19.0.0` as peer dependencies. No other EXTANT APE plugin is required.

**Works with** (planned for 0.3, each through `config.custom.labels.providers`, with no import either way):
- **Kitting:** ready-made labels for built units, supply lots and shelves.
- **Restock:** a receiving label for each received order.
- **Sample Kits:** kit bag, kit box, shipping box and lab batch labels. Its `adapters.labels` is already typed for this.
- **OneTaxonomy:** offered through the same kind of adapter.

**Color Theory:** no direct link. The template editor and print dialog use Payload's `--theme-*` colors, so they follow Color Theory's admin colors when its `applyToAdmin` option is on. Printed labels keep the colors you design.

**Family:** Labels sits in the Fulfillment family, with Kitting, Restock, Sample Kits, Shipping, Scan, Wizards, Custody and Sequences, though the families are a working draft and Fulfillment is due to be split into different groups.

## The template editor

The `elements` field of a template uses an editor from `@extantape/payload-plugin-labels/client` (set up by the plugin; the site needs `react` and `@payloadcms/ui`, and the admin import map regenerated). It has three parts: a layers list (arrow keys move the selection; buttons move a layer up or down, hide it from the preview, or delete it; each result is announced), a preview drawn from the same layout as printing, and an inspector for the selected layer (position and size in mm, rotation, text and tokens, font size, fit rule, barcode type and value). A sample record, edited as JSON, fills the tokens, and a warnings list names the layer for each missing value, text that does not fit and bad barcode value. Hiding a layer affects the preview only and is not saved. The label's width and height come from the template's own fields. Placing layers by dragging comes later.

## Install or build

`npm install @extantape/payload-plugin-labels`

To build it here: `npm install`, `npm test`, `npm run build`.

## Use

```ts
import { buildConfig } from 'payload'
import { labelsPlugin } from '@extantape/payload-plugin-labels'
// For the scope lines below, import ALL_SCOPES from the same package.

export default buildConfig({
  // ...your database, secret and collections
  plugins: [
    labelsPlugin({
      access: {
        manage: ({ req }) => (req.user as { role?: string } | undefined)?.role === 'admin',
        print: ({ req }) => Boolean((req.user as { canPrint?: boolean } | undefined)?.canPrint),
      },
      // For a site with a tenants collection:
      // scopeField: 'tenant',
      // scopeCollection: 'tenants',
      // scopeOf: ({ req }) => {
      //   const user = req.user as { role?: string; tenant?: string | number } | undefined
      //   return user?.role === 'platform' ? ALL_SCOPES : user?.tenant
      // },
    }),
  ],
})
```

You must set `access.manage` (who may change templates and media), `access.print` (who may print), or both. With neither, the plugin throws when the config loads and names the missing option. Nobody is allowed by default. Only an answer of exactly `true` passes. Templates and media can be read by people the `manage` or `print` check allows, and the print log only by `manage`. With `scopeField`, you also give `scopeCollection` and `scopeOf`. The `scopeOf` function says which site the person belongs to (an id, `ALL_SCOPES` for a platform admin, or nothing). If the access checks allow it, a person can read templates, media and sets for their own site or with no site. They can change only their own site's records. Only a platform admin with manage access can change shared records or move records between sites. People with manage access can read their own site's print log, and nobody can edit it through the API. With scoping on, a missing scope or an error in `scopeOf` means no access.



The layout engine works on its own, with no Payload and no React: `import { layout, THERMAL_4X6 } from '@extantape/payload-plugin-labels/core'`. `layout(template, record, media)` returns the marks of one label in millimeters, plus warnings for missing values, text that does not fit and marks outside the label. Text width is estimated from character counts, so fitting is approximate.

Printing: `POST /api/labels/print` with `{ "template": "<key or id>", "ids": ["<document id>"], "copies": 1 }` returns a PDF. Thermal media uses one label per page. Sheet media uses a grid. It needs a signed-in person with the `print` check (or, with no `print` check, the `manage` check), a scope when `scopeField` is set, a template in their scope, and read access to every document through Payload's own rules for that collection. If any document is missing or unreadable, nothing prints. A request over 2,000 labels (documents times copies) is refused with its count. When logging is enabled, each print writes one log entry with the template, collection, document ids, label count and who printed, and never the label text, plus the media key (or the stored media's id if it has no key) and, for sheets, the start slot (1 when none was given). If the log write fails, nothing is returned. The request's `media` takes priority, then the template's media. The 4 x 6 in thermal media is the fallback.

Output: `renderSvg(layoutResult)` (in `/core`) gives an SVG in millimeters for previews. `renderPdf([layoutResult])` from `@extantape/payload-plugin-labels/pdf` gives a PDF with one label per page, each page the label's size. Both draw the same marks. Both draw a placeholder box for each image that has no loaded picture.

## Sets

A set prints several kinds of label from one starting record, such as the shipping box label for an order and the bag and box labels for each of its kits. Sets live in the `label-sets` collection, with the same site scope and access rules as templates: people who may manage change them, and people who may print can read them.

A set has a `key`, the `collection` its starting record comes from, and a list of steps. Each step names a template and says how its records are reached:

- **The record itself** (`self`): the starting record, or the records of an earlier step.
- **Forward** (`forward`): follow a relationship field from those records. `field` is a path of up to 4 relationship fields joined with dots, such as `kit.bag`.
- **Backward** (`backward`): find records in another `collection` whose relationship `field` points at those records, such as the items whose `order` field names this order. The field must be a single relationship to the source collection.

A step starts from the starting record unless `from` names an earlier step (1 is the first). Each step's template must print from the collection that step reaches.

A media `key` is optional. A real key must be unique across the whole collection, whatever the site, and cannot be a built-in media name. Saving a second media with the same key is refused with a plain message. An empty or blank key counts as no key, and any number of media can have none. The plugin checks for a duplicate before each save. If two saves overlap, both can pass that check and store the same key. If you installed an earlier build, drop the old unique index on `key` in `label-media` (Mongo: `db['label-media'].dropIndex('key_1')`).

Select all across pages: on a list view, select every row on the page. If more rows match the filter, the print dialog offers "Select all N matching". The request then carries `{ "template": "<key or id>", "match": { "collection": "orders", "where": { "id": { "exists": true } }, "sort": "-createdAt" } }` instead of `ids`. The server runs that filter as the person, so their read access decides what is found, and prints every match in the list's order. The 2,000-label cap applies to matches times copies and is checked before the document read and again against its results, with the same message as ids. `match` and `ids` cannot be sent together, `match` does not work with sets, and a filter that matches nothing is refused.

Print a set with `POST /api/labels/print` and `{ "set": "<key or id>", "id": "<starting record id>", "copies": 1 }`. `media` and `start` work as they do for a template. Labels come out in step order. Every record is read as the person, and if any record the set reaches is missing or hidden from them, nothing prints. That includes a backward step where some matching records exist but the person may not read them. The 2,000-label cap counts every label in the set, copies included. When logging is enabled, the print log records the set with the starting record.

Only put a step in a set for things that really get one of your labels. Sample tubes, for example, carry the manufacturer's label, so a kit's set prints the shipping box, bag and box labels and never one for a tube.

Limits of the set and image checks: a relationship field that the person cannot read at field level reads as empty, so the step skips it instead of refusing. An image must be a regular file inside the real upload folder; a hard link inside that folder to a file outside it cannot be told apart from a normal file, so keep write access to the upload folder to people you trust.

## License

MIT. See [LICENSE](LICENSE).
