# Label providers

`config.custom.labels.providers` is a registry for other plugins and sites to offer ready-made label templates and sets. **Nothing reads it yet.** Labels 0.1.0 only passes it through, and the template library does not list provider presets. Reading it is planned for 0.3, so treat this page as the shape to write against, not behaviour you can rely on today.

The types are in `src/contracts/labels.ts`. The file has no imports, so a provider can copy it instead of depending on Labels.

## Who registers

A plugin or a site adds an entry to `config.custom.labels.providers` before Labels runs, or after it. The registry is a plain object. The key is the provider's name.

## What Labels does with it today

In `src/index.ts`, Labels copies `config.custom`, keeps whatever `labels.providers` already holds, and writes it back. If there is none, it sets `{}`. It does not check the entries, does not warn about duplicates and does not read any field of an entry.

## Entry shape

```ts
type LabelProvider = {
  name: string
  templates?: LabelTemplatePreset[]
  sets?: LabelSetPreset[]
  tokens?: (args: { collection: string; doc: object; payload: unknown; req: unknown }) => Promise<Record<string, unknown>>
}
```

- `name` is shown in the template library and is the namespace for the provider's tokens.
- `templates` are presets with a `key`, `name`, `collection`, `size` and `elements`. They can also carry `repeat` (an array field to print one label per row), `copies` and `media`. The design says a preset is copied into an editable template only when someone picks it.
- `sets` are named lists of steps on one collection. A step names a template and can say `related`, to print for documents in another collection that point at this one.
- `tokens` adds extra values under the provider's namespace.

## Planned behaviour, not built

These come from `docs/design.md` and are not in the code: the library lists every provider's presets with an Add button, a provider ships in its own repo behind a check that does nothing when Labels is absent, and Labels ships with no providers.

## Surprises

- Duplicate names are not checked. A later write to the same key replaces the earlier one.
- `tokens` receives `payload` and `req` typed as `unknown`, so a provider has to narrow them.
- The comment at the top of `src/contracts/labels.ts` says Labels reads the registry at request time. That is the plan. It is not true of 0.1.0.
