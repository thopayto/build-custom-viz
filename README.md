# build-custom-viz

A practical guide to scaffolding, building, packaging, and installing custom Splunk Dashboard Studio visualizations with the `@splunk/dashboard-studio-extension` framework.

Custom vizzes run in a sandboxed iframe and receive data from Splunk searches. You can build them with plain JavaScript (`VisualizationAPI` event listeners) or React (hooks). No local Splunk instance is required to develop — build and package locally, then install the `.spl` into any Splunk instance.

## What it covers

- Choosing JavaScript vs. React, and structuring a project
- Scaffolding with `@splunk/create` and verifying `app.conf`
- Writing `config.json` (`optionsSchema`, `editorConfig`), the entry file, and CSS
- Build (`yarn dev` / `yarn build:prod`), package (`yarn package`), and install
- Fast iteration by hot-copying the built JS
- Theme support, canvas sizing, canvas interactivity, drilldown, and tokens
- Migrating legacy `SplunkVisualizationBase` (RequireJS) vizzes
- Troubleshooting common build and runtime errors

## Layout

```
build-custom-viz/
├── SKILL.md                         # the main guide
└── references/
    ├── api-reference.md             # full JavaScript + React API listing
    ├── config-json.md               # config.json fields, optionsSchema, editor types
    └── drilldown-and-tokens.md      # drilldown patterns and token read/write
```

Start with [`SKILL.md`](SKILL.md) for the end-to-end workflow; the files under
[`references/`](references/) are detailed lookups referenced throughout.

## Requirements

- Node.js >= 22
- Yarn >= 1.22
