---
name: build-custom-viz
description: Scaffold, build, package, and install a custom visualization into Splunk using the dashboard-studio-extension framework. Use when the user wants to create a new custom viz, add a visualization to an existing project, or install/update a viz in Splunk.
---

# Build Custom Viz

Scaffold, build, package, and install a custom Splunk dashboard visualization using the `@splunk/dashboard-studio-extension` framework. Vizzes run in a sandboxed iframe and receive data from Splunk searches. You can build them with plain JavaScript or React — pick based on what the viz needs.

No local Splunk instance is required for development. Build and package locally, then install the `.spl` into any Splunk instance.

## Pre-conditions

- Node.js >= 22
- Yarn >= 1.22

---

## Choose a framework

| | JavaScript (`@splunk/dashboard-studio-extension`) | React (`@splunk/dashboard-studio-extension/react`) |
|---|---|---|
| Use when | Canvas rendering, D3, plain DOM, minimal deps | Component-heavy UI, hooks-based state, most new projects |
| API style | Event listeners + getters | Hooks (`useDataSources`, `useDimensions`, `useOptions`, …) |
| Entry file | `visualization.js` | `visualization.jsx` |
| Extra deps | None | `react`, `react-dom` (peer deps, added by scaffold) |

---

## Project Structure

A project is a Splunk app that can contain one or more visualizations under `visualizations/`. Each viz has its own directory with `config.json`, `src/`, and `SPL.md`.

```
my-viz-project/
├── package.json
├── build.mjs                    # esbuild orchestrator
├── build-plugins/
│   └── css-and-size.mjs         # CSS injection + asset inlining plugin
├── package.mjs                  # .spl packager
├── package/
│   └── app/
│       └── app.conf             # Splunk app identity (source of truth for id/version)
├── visualizations/
│   ├── <viz-one>/
│   │   ├── SPL.md               # SPL reference for this viz (you create this)
│   │   ├── config.json
│   │   └── src/
│   │       ├── visualization.js(x)
│   │       └── visualization.css
│   └── <viz-two>/
│       ├── SPL.md
│       ├── config.json
│       └── src/
│           ├── visualization.js(x)
│           └── visualization.css
└── dist/                        # build output (generated)
```

The build system automatically discovers all directories under `visualizations/` and builds them all. Name the project folder after the collection, not a single viz (e.g. `splunk-custom-vizzes`, not `gauge`).

---

## Workflow

### 1. Gather requirements

Before generating any code, ask the user (or extract from context):

1. **Project name** — used as the Splunk app ID. Only letters, numbers, dots, and underscores. Cannot start or end with a dot or underscore. E.g. `my_custom_viz`.
2. **Viz display label** — human-readable name shown in the Splunk UI, e.g. "Network Graph".
3. **Description** — one-line description of what the viz does.
4. **Author** — for `app.conf`.
5. **Expected SPL columns** — which fields the search must produce. Distinguish required from optional.
6. **Configurable settings** — what the user should be able to tweak (colors, thresholds, toggles). For each: name, type, default.
7. **Rendering approach** — what to draw/render (canvas shapes, chart, table, map, etc.) to inform framework choice.

If the user's request is vague, ask before scaffolding.

### 2. Determine project location

Ask the user where to create the project if not specified. This can be any empty directory — no existing dashboard-enterprise repo required.

**Adding a viz to an existing project**: If a project already exists with build infrastructure, skip step 3 entirely. Just create `visualizations/<viz-name>/` with `config.json`, `src/visualization.js(x)`, `src/visualization.css`, and `SPL.md`. The build discovers all viz directories automatically — no registration needed. Then go to step 5.

### 3. Scaffold the project

The `@splunk/create` CLI is fully interactive (keyboard-driven prompts) and cannot be run non-interactively. Ask the user to run it themselves:

> "Please run this in your terminal and follow the prompts, then let me know when done:"
> ```
> mkdir <project-name> && cd <project-name>
> npx @splunk/create@latest --mode=dashboard-studio-extension
> ```
> Use these values when prompted:
> - **Project name**: `<app_id>`
> - **Display label**: `<Human Readable Label>`
> - **Description**: `<description>`
> - **Author**: `<author>`
> - **Template**: JavaScript or React (per your framework choice above)
>
> Then run `yarn` to install dependencies.

Wait for the user to confirm the scaffold is complete before proceeding.

After scaffolding, verify `package/app/app.conf` has the correct app identity. The
scaffold generates this shape (values filled from your prompt answers):

```ini
[package]
id = <app_id>

[id]
version = 0.1.0
name = <app_id>

[ui]
is_visible = 1
label = <Human Readable Label>
show_in_nav = 0

[launcher]
author = <author>
description = <description>
version = 0.1.0

[install]
is_configured = 0
build = <@- buildNumber @>
check_for_updates = 0

[manifest]
category = Custom
```

App `id`: only letters, numbers, dots, underscores. Cannot start or end with a dot or underscore.

> **Leave `build = <@- buildNumber @>` exactly as-is.** That template tag is intentional —
> the packager (`yarn package`) substitutes a real build number when it stages the app.
> Do not replace it with a literal.

Then create `SPL.md` inside the viz directory (`visualizations/<viz-name>/SPL.md`):

```markdown
# <Display Label> — SPL Reference

## Expected Columns

| Column | Type | Required? | Description |
|--------|------|-----------|-------------|
| <col>  | <type> | Yes/Optional | <what it is> |

## Notes

- Key data assumptions, units, fallback behavior, etc.

## Full SPL

\`\`\`spl
<full working SPL query>
\`\`\`

## Time range

`rt-1m` to `rt` (or `-60m` to `now` for historical)
```

### 4. Create the visualization

**`visualizations/<viz-name>/config.json`** — see `references/config-json.md` for full field reference including `optionsSchema` and `editorConfig`:

```json
{
  "showTitleAndDescription": true,
  "includeInToolbar": true,
  "includeInVizSwitcher": true,
  "showDrilldown": false,
  "canSetTokens": [],
  "hasEventHandlers": false,
  "config": {
    "name": "<Human Readable Name>",
    "description": "<description>",
    "category": "Custom",
    "icon": null,
    "dataContract": {
      "requiredDataSources": ["primary"],
      "optionalDataSources": []
    },
    "size": { "initialWidth": 600, "initialHeight": 500 },
    "optionsSchema": {},
    "editorConfig": []
  }
}
```

---

**JavaScript — `visualization.js`**:

Data always arrives in columnar format: `{ fields: [{name}, ...], columns: [[col0val0, col0val1, ...], ...] }`. All values are strings — parse numerics explicitly. Listener methods return a cleanup function.

```js
import { VisualizationAPI } from '@splunk/dashboard-studio-extension';
import './visualization.css';

const container = document.createElement('div');
container.className = 'viz-container';
document.body.appendChild(container);

const state = { data: null, loading: false, options: {}, width: 0, height: 0, theme: 'light' };

function render() {
    if (state.loading) { container.innerHTML = '<div class="loading">Loading...</div>'; return; }
    if (!state.data)   { container.innerHTML = '<div class="empty">No data</div>'; return; }

    const { fields, columns } = state.data;
    if (!columns?.length || !columns[0].length) {
        container.innerHTML = '<div class="empty">No data</div>';
        return;
    }

    // Always provide fallbacks — options may be unset even if optionsSchema declares defaults
    const myOption = state.options.myOption ?? 'default';
    const isDark = state.theme === 'dark';

    // implement visualization here
}

VisualizationAPI.addDataSourcesListener(
    ({ dataSources, loading }) => {
        state.loading = loading;
        state.data = dataSources?.primary?.data ?? null;
        render();
    },
    { invokeImmediately: true }
);

VisualizationAPI.addOptionsListener(({ options }) => {
    state.options = options;
    render();
});

VisualizationAPI.addDimensionsListener(({ width, height }) => {
    state.width = width;
    state.height = height;
    render();
}, { invokeImmediately: true });

VisualizationAPI.addThemeListener(({ theme }) => {
    state.theme = theme;
    render();
}, { invokeImmediately: true });
```

---

**React — `visualization.jsx`**:

Call the hooks directly and guard each with `?? {}` — they return `undefined` on the first paint before the iframe context is ready. Do **not** wrap in `VisualizationExtensionProvider`; it destructures these hooks without a guard and crashes inside a real Studio iframe (see Troubleshooting).

```jsx
import {
    useDataSources,
    useDimensions,
    useOptions,
    useTheme,
} from '@splunk/dashboard-studio-extension/react';
import { createRoot } from 'react-dom/client';
import './visualization.css';

function Viz() {
    // Guard each hook — they return undefined on first paint
    const { dataSources, loading } = useDataSources() ?? {};
    const { width, height } = useDimensions() ?? {};
    const { options } = useOptions() ?? {};
    const { theme } = useTheme() ?? {};

    // Always provide fallbacks — options may be unset even if optionsSchema declares defaults
    const myOption = options?.myOption ?? 'default';
    const isDark = theme === 'dark';

    if (loading) return <div className="loading">Loading...</div>;

    const data = dataSources?.primary?.data;
    if (!data?.columns?.length || !data.columns[0].length)
        return <div className="empty">No data</div>;

    const { fields, columns } = data;

    // implement visualization here
    return <div style={{ width, height }} />;
}

createRoot(document.getElementById('root')).render(<Viz />);
```

---

### 5. Develop

```bash
# Watch mode — rebuilds on file changes
yarn dev
```

Verify `dist/<viz-name>/visualization.js` is created. Hard-refresh the browser to see changes.

### 6. Build for production

```bash
yarn build:prod
```

### 7. Package

```bash
yarn package
```

Output: `dist/<app-id>-<version>-<hash>.spl`

The packager auto-generates `default/visualizations.conf` (with `framework_type = studio_visualization`) and `metadata/default.meta` from the vizzes it finds in `dist/`.

### 8. Install into Splunk

**Via Splunk Web (recommended)**: Apps > Manage Apps > Install app from file → select the `.spl`.

**No restart needed** — the app loads immediately after install.

### 9. Tell the user

- The Splunk app ID
- The viz type string for dashboard JSON: `<app-id>.<viz-name>`
- A sample SPL query to wire up data

---

## Updating the viz (fast iteration)

For changes to visualization code only, copy the built JS directly — no reinstall needed:

```bash
yarn dev  # or yarn build:prod

cp dist/<viz-name>/visualization.js \
   $SPLUNK_HOME/etc/apps/<app-id>/appserver/static/visualizations/<viz-name>/visualization.js
```

Hard-refresh the browser. No Splunk restart needed.

For changes to `app.conf`, `config.json`, or adding a new viz, do a full reinstall (step 7–8).

> **Restart required for `showDrilldown`**: After enabling `showDrilldown: true` in an already-installed app, Splunk must be restarted — the REST layer caches `config.json` at startup, and reinstalling alone won't update the Interactions panel.

---

## Theme support

Vizzes should respond to Splunk's light/dark theme. The iframe is sandboxed — CSS custom properties from the host page are not inherited. Use hardcoded enterprise theme values.

**JavaScript:**

```js
const THEME_COLORS = {
    light: { background: '#ffffff', text: '#1a1a1a', accent: '#4e9cf5' },
    dark:  { background: '#1a1c21', text: '#c3cbd4', accent: '#4e9cf5' },
};

VisualizationAPI.addThemeListener(({ theme }) => {
    state.theme = theme;
    render();
}, { invokeImmediately: true });

function render() {
    const colors = THEME_COLORS[state.theme] ?? THEME_COLORS.light;
    container.style.background = colors.background;
    // use colors.text, colors.accent in drawing logic
}
```

**React:**

```jsx
const THEME_COLORS = {
    light: { background: '#ffffff', text: '#1a1a1a', accent: '#4e9cf5' },
    dark:  { background: '#1a1c21', text: '#c3cbd4', accent: '#4e9cf5' },
};

function Viz() {
    const { theme } = useTheme();
    const colors = THEME_COLORS[theme] ?? THEME_COLORS.light;
    return <div style={{ background: colors.background, color: colors.text }}>...</div>;
}
```

---

## Canvas sizing

For canvas-based vizzes, always use `addDimensionsListener` as the source of truth for canvas dimensions — do not use `getBoundingClientRect()` to set `canvas.width`/`canvas.height`. CSS stretches the canvas bitmap during panel resize before `getBoundingClientRect()` catches up.

```js
VisualizationAPI.addDimensionsListener(({ width, height }) => {
    state.width = width;
    state.height = height;
    render();
}, { invokeImmediately: true });

function render() {
    const { width: w, height: h } = state;
    if (w <= 0 || h <= 0) return;
    const dpr = window.devicePixelRatio || 1;
    canvas.width  = w * dpr;
    canvas.height = h * dpr;
    const ctx = canvas.getContext('2d');
    ctx.scale(dpr, dpr);
    // draw at w × h logical pixels
}
```

---

## Canvas interactivity (click, hover, tooltip)

Store hit rects during render and hit-test on mouse events:

```js
let hitRects = []; // populated during render: { x, y, w, h, data }
let mouseX = -1, mouseY = -1;

function hitTest(cx, cy) {
    return hitRects.find(r => cx >= r.x && cx <= r.x + r.w && cy >= r.y && cy <= r.y + r.h) ?? null;
}

canvas.addEventListener('click', event => {
    const { left, top } = canvas.getBoundingClientRect();
    const hit = hitTest(event.clientX - left, event.clientY - top);
    if (hit) render(); // e.g. toggle state
});

canvas.addEventListener('mousemove', event => {
    const { left, top } = canvas.getBoundingClientRect();
    mouseX = event.clientX - left;
    mouseY = event.clientY - top;
    canvas.style.cursor = hitTest(mouseX, mouseY) ? 'pointer' : 'default';
    drawFrame(); // redraw with tooltip
});

canvas.addEventListener('mouseleave', () => {
    mouseX = -1; mouseY = -1;
    drawFrame();
});
```

If you use `requestAnimationFrame` for entrance animation, only redraw on mousemove once animation is complete.

---

## Drilldown (canvas)

To wire canvas clicks to Dashboard Studio's Interactions panel, set both `showDrilldown: true` and `hasEventHandlers: true` in `config.json`.

`payloadCallback` fires synchronously before any `click` event listener — you cannot use a click handler to set state that the callback reads. Track mouse position via `mousemove` instead:

```js
let lastMouseX = -1, lastMouseY = -1;
let renderedNodes = []; // updated at end of render()

function hitTestNode(cx, cy) { /* ... */ }

canvas.addEventListener('mousemove', event => {
    const rect = canvas.getBoundingClientRect();
    lastMouseX = event.clientX - rect.left;
    lastMouseY = event.clientY - rect.top;
    canvas.style.cursor = hitTestNode(lastMouseX, lastMouseY) ? 'pointer' : 'default';
});

canvas.addEventListener('mouseleave', () => { canvas.style.cursor = 'default'; });

VisualizationAPI.addDrilldownListener({
    node: canvas,
    action: 'value',
    payloadCallback: () => {
        const hit = hitTestNode(lastMouseX, lastMouseY);
        return hit ? { name: 'node', value: hit.name } : { name: 'node', value: '' };
    },
});
```

`payloadCallback` takes no arguments and returns a flat `{ name, value }` (no `payload` wrapper). In the Interactions UI, a "Set token" / "Use predefined token" drilldown on field `value` receives the returned `value` directly. See `references/drilldown-and-tokens.md` for full details.

---

## How the scaffolded build picks entry files

The scaffolded `build.mjs` does **not** auto-detect each viz's extension. Every
`package.json` script passes a single global `--entry=<filename>`, and the build applies
that one filename to **every** directory under `visualizations/`:

```js
const entryArg = process.argv.find((a) => a.startsWith('--entry='));
const entryFileName = entryArg ? entryArg.split('=')[1] : 'visualization.js';
// for each viz: build visualizations/<viz>/src/<entryFileName>
// if that file is missing: "Warning: <viz>/src/<entryFileName> not found, skipping"
```

`jsx: 'automatic'` is enabled only when `entryFileName` ends in `.jsx`.

Consequences you must design around:
- **All vizzes in one scaffolded project share one extension.** A JavaScript-scaffolded
  project (`--entry=visualization.js`) builds only `visualization.js` files; a
  React-scaffolded project (`--entry=visualization.jsx`) builds only `visualization.jsx`.
- **Mismatched files are silently skipped** — the build warns and exits 0, so a viz can
  vanish from `dist/` without an obvious error. If a viz doesn't appear in `dist/`, check
  that its entry file matches the project's `--entry` extension.

### Adding a React viz

- **React-scaffolded project:** just add `visualizations/<viz>/src/visualization.jsx` —
  it builds automatically.
- **JavaScript-scaffolded project, no JS vizzes worth keeping:** the simplest path is to
  flip the whole project to `.jsx`. Add React (`yarn add react react-dom`), rename the
  existing entry to `visualization.jsx`, and change every `--entry=visualization.js` to
  `--entry=visualization.jsx` in `package.json`. `jsx: 'automatic'` turns on by itself.
- **You truly need both `.js` and `.jsx` vizzes in one project:** the scaffolded
  single-`--entry` build can't do this. Replace the entry lookup in `build.mjs` with
  per-viz resolution (prefer `.jsx`, fall back to `.js`) and always set
  `jsx: 'automatic'`:

   ```js
   const buildOptions = { jsx: 'automatic', /* ... */ };

   function resolveEntry(vizName) {
       for (const name of ['visualization.jsx', 'visualization.js']) {
           const p = join(visualizationsDir, vizName, 'src', name);
           if (existsSync(p)) return p;
       }
       return null;
   }
   ```

   Then drop the `--entry` flag from the `package.json` scripts. (This is a local
   modification, not what `@splunk/create` produces.)

> **Avoid `@splunk/react-ui` in the entry file.** The scaffolded React template's default
> viz imports `@splunk/react-ui` components (`Table`, `Paragraph`, `WaitSpinner`), but
> those are pre-bundled CommonJS and their default exports do **not** survive the
> scaffold's esbuild ESM pipeline — the built viz throws `Minified React error #130`
> (got an object instead of a component) on load. Build your UI with plain elements (or
> your own components). If you must use `@splunk/react-ui`, expect to add esbuild interop
> configuration to `build.mjs` first.

---

## Migrating a legacy custom viz

Legacy Splunk custom vizzes use RequireJS and a class-based `SplunkVisualizationBase` API with lifecycle methods: `getInitialDataParams`, `formatData`, and `updateView`. The new framework replaces all of that with a single data listener (JS) or hooks (React).

### Identify what the legacy viz does

Before rewriting, read the existing viz and note:
- What `getInitialDataParams` returns — this controls data shape (`output_mode`: row, column, or raw)
- What `formatData` does — usually transforms the raw search result into something `updateView` can render
- What `updateView` renders — this is the core visualization logic to preserve
- Any token bindings, drilldown handlers, or options it reads from `getCurrentConfig()`

### What maps to what

| Legacy | New framework |
|---|---|
| `getInitialDataParams` | Not needed — data arrives as `{ fields, columns }` via listener/hooks |
| `formatData(data, config)` | Your own conversion helper — columns to rows if needed |
| `updateView(data, config)` | `render()` function (JS) or component body (React) |
| `getCurrentConfig()` / options | `VisualizationAPI.addOptionsListener` (JS) or `useOptions()` (React) |
| `this.trigger('drilldown', ...)` | `VisualizationAPI.triggerDrilldown(...)` — see `references/drilldown-and-tokens.md` |
| Token bindings | `VisualizationAPI.addTokensListener` / `useTokens()` — see `references/drilldown-and-tokens.md` |
| RequireJS `define([...], fn)` wrapper | Remove entirely — use ES module `import` instead |
| `splunkjs`, `mvc`, Backbone deps | Remove entirely — not available in the new iframe context |

### Migration steps

1. **Scaffold the new project** using the CLI (step 3 above). JavaScript is usually the right choice for existing Canvas/D3 vizzes.
2. **Copy rendering logic** from `updateView` into the new `render()` function.
3. **Replace data access** — the new framework delivers `{ fields, columns }`. If the legacy viz expected row-major data, convert with:
   ```js
   const { fields, columns } = state.data;
   const fieldNames = fields.map(f => f.name);
   const rows = columns[0].map((_, i) => Object.fromEntries(fieldNames.map((n, j) => [n, columns[j][i]])));
   ```
4. **Replace config access** — use `addOptionsListener`. Always provide fallback values.
5. **Replace RequireJS imports** — remove the `define([...], function(...) { })` wrapper. Use ES module `import`.
6. **Remove Backbone/splunkjs dependencies** — not available in the iframe context.
7. **Preserve CSS** — copy the existing stylesheet into `src/visualization.css`. The build plugin injects it automatically.
8. **Wire up drilldown/tokens if needed** — see `references/drilldown-and-tokens.md`.

### Data shape note

Legacy vizzes received data pre-transformed by `formatData` per `output_mode`. The new framework always delivers columnar `{ fields, columns }`. All values are strings — parse numerics with `parseFloat` / `parseInt`.

---

## Troubleshooting

**Interactions panel doesn't appear in Dashboard Studio**
→ `config.json` must have both `"showDrilldown": true` and `"hasEventHandlers": true`. After setting these on an already-installed app, **restart Splunk** — the REST layer caches `config.json` at startup and reinstall alone won't apply the change.

**Dropdown editor is empty / "No valid values provided"**
→ Use `editorProps.values` — not `items`. See `references/config-json.md`.

**`React is not defined` at runtime, or a `.jsx` viz is missing from `dist/`**
→ The scaffolded `build.mjs` enables `jsx: 'automatic'` only when the project's `--entry` ends in `.jsx`, and it only builds files matching that exact entry name. A `.jsx` viz in a `--entry=visualization.js` project is silently skipped (warning, exit 0). Make the entry extension match the project, or switch the project to `.jsx`. See "How the scaffolded build picks entry files".

**`var`/`const` scoping error from esbuild**
→ esbuild errors if `var x` and `const x` (or `let x`) appear in the same function scope, even in separate branches. Use distinct variable names per branch, or convert all declarations in the function to `const`/`let`.

**Canvas looks blurry or stretched during resize**
→ Use `addDimensionsListener` to set `canvas.width`/`canvas.height`, not `getBoundingClientRect()`. See the Canvas sizing section.

**Options appear `undefined` even though `optionsSchema` declares defaults**
→ `optionsSchema` defaults are not guaranteed at runtime. Always use fallbacks: `const color = options.barColor ?? '#4e9cf5'`.

**`payloadCallback` always returns empty / drilldown payload is stale**
→ `payloadCallback` fires synchronously before the `click` event. Do not rely on state set in a click handler. For canvas vizzes, track mouse position via `mousemove` and hit-test inside `payloadCallback` directly.

**`Cannot destructure property 'dataSources' of '...' as it is undefined`**
→ Do NOT use `VisualizationExtensionProvider`. Confirmed inside a real Studio iframe: every listener hook (`useDataSources`, etc.) returns `undefined` on the first paint before the iframe context is ready, and the provider destructures them with no guard, so it throws immediately and the viz never renders. Call hooks directly in your component and guard each call: `const { dataSources, loading } = useDataSources() ?? {};`. (`@splunk/dashboard-studio-extension` ^1.0.0.)

**Viz appears blank after install**
→ Check browser console for errors. Common causes: missing `invokeImmediately: true` on `addDataSourcesListener`, or the SPL query produces no results for the configured time range.

---

## Key Constraints

- `app.conf` uses literal values **except** `build = <@- buildNumber @>` — that template tag is intentional and the packager fills it in. Don't replace it with a literal.
- App `id`: only letters, numbers, dots, underscores. Cannot start or end with a dot or underscore.
- CSS is injected into the iframe via the build plugin — no separate `<link>` tag needed
- Images, SVGs, and fonts are inlined as data URLs by the build — import them directly
- The CSS build plugin only resolves **local** `@import` paths — external URLs (e.g. Google Fonts) will fail at build time. Inject them as a `<link>` tag from JS instead: `const l = document.createElement('link'); l.rel = 'stylesheet'; l.href = '...'; document.head.appendChild(l);`
- `setOptions` is silently ignored in view mode — only works during edit mode
- Always provide option fallback values — `optionsSchema` defaults are not guaranteed at runtime
- The viz runs in a sandboxed iframe — `window.parent` is not accessible and CSS custom properties from the host page are not inherited

---

## References

- `references/api-reference.md` — full API listing for JavaScript and React
- `references/config-json.md` — `config.json` field reference, `optionsSchema`, `editorConfig` editor types
- `references/drilldown-and-tokens.md` — drilldown patterns and token read/write
