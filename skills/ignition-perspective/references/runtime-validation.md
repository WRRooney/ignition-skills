# Runtime validation with `ign view validate`

Model-valid is not rendered. Views that pass every structural check still fail at
runtime: an invalid icon path, a nonexistent function in an `onStartup`, a
dead binding. The only proof is a render.

## Running it

```bash
ign page list --project Demo --json
ign view validate --project Demo                          # root page "/"
ign view validate --project Demo --page overview          # "/overview"
ign view validate --client-path /data/perspective/client/Demo/overview
ign view validate --url http://gateway:8088/data/perspective/client/Demo/overview --out /tmp/overview.png
```

Perspective renders mounted pages, not raw views, so mount a scratch page first
(`ign page mount --project Demo --url /probe --view-path Components/PumpFaceplate`),
validate, then `ign page unmount` (and `ign view delete` any scratch probe view). Mount in the project whose client renders it.
The base URL defaults to `IGNITION_URL` (env or `.env`); `--base` overrides it.
The screenshot defaults to `.ign/validate.png`; `--out` overrides it. No token is needed:
the Perspective client answers anonymously even when the gateway forces IdP login
for the Designer. A "Personal Use Only" EULA modal (Maker edition) is dismissed
automatically.

## Interactions and sign-in

`--step` (repeatable) runs in order after the page loads; a failed step fails the
verdict (exit 1) while the remaining steps still run.

```bash
ign view validate --project Demo --page overview \
  --step 'click:[data-component="ia.display.label"]' \
  --step 'click:.row:ctrl' \
  --step 'click:.row@4,26:shift' \
  --step 'type:[data-component="ia.input.numeric-entry-field"]:42' \
  --step 'wait:[data-component="ia.display.label"]:Value 42' \
  --step 'hover:.info-icon' \
  --step 'expect-text:Saved' \
  --step 'shot:after-save'                                # .ign/after-save.png, beside --out
```

| Step | Effect |
|---|---|
| `click:<css>[@<x>,<y>][:ctrl\|shift]` | Click the first match, optionally with a modifier. `@<x>,<y>` clicks that point inside it instead of its center: px from its top-left (`@4,14`) or percent of its width/height (`@5%,50%`, mixable: `@98%,2`). Use it to hit a row's padding, indent or edges, where a click can miss when only a child has the handler. `:ctrl@4,14` also works |
| `type:<css>:<text>` | Do what a user does: click the first match, select all, key the text, then Tab out. Text fields and numeric entry fields commit on that real blur, so the prop lands (a numeric entry field is a readonly input until clicked; target its `[data-component="ia.input.numeric-entry-field"]` wrapper). An empty text clears the field. The css ends at the first `:` outside brackets and quotes that is not followed by a lowercase pseudo-class name (`li:first-child input:12:30` types `12:30`) |
| `hover:<css>` | Hover the first match (tooltips, hover styles); shoot it with a following `shot` |
| `press:<key>[:<css>]` | Press a Playwright key (`Enter`, `Tab`, `Escape`, `Control+a`) on the first match, or on whatever has focus when no css is given |
| `expect-text:<text>` | Wait up to 15 s for the text in the page; fail if absent |
| `shot:<name>` | Screenshot to `<name>.png` beside `--out` |
| `time:<label>:<css>[:.<class>\|:<text>]` | Measure ms from the end of the previous action (click/type/hover/press; else from load) until the first match is visible, optionally also carrying `<class>` or containing `<text>`. Prints `<label>: <ms> ms` and adds `step_timings` to the JSON. No match within 15 s fails the step. The qualifier starts at the LAST `:` outside brackets and quotes that is not followed by a lowercase pseudo-class name (`first-child`, `hover`, `not(`, `nth-child(`, `has-text(`, `visible`, ...), so `li:first-child` and `.x:has-text("A")` stay whole css, and `.x:has-text("A"):.on` / `:Saved` still qualify. A text qualifier that itself begins with a lowercase pseudo-class word (`visible`, `checked`) reads as css: put it in the css as `:has-text("checked")` |
| `wait:<css>[:.<class>\|:<text>]` | Wait until the first match is visible (same matching as `time`, no timing). No match within 15 s fails the step. Prefer it to a fixed pause after a click whose result shows up asynchronously |
| `wait:<ms>` | Fixed pause of `<ms>` milliseconds (all digits) |

Timing example (how long a selection takes to reach the client):

```bash
ign view validate --project Demo --page editor \
  --step 'click:.field-row' \
  --step 'time:select:.field-row:.selected' \
  --step 'click:.save' \
  --step 'time:saved:.status:Saved'
# select: 412 ms
# saved: 1630 ms
```

The action before a `time` step skips its usual 500 ms settle wait, so the number
is the real round-trip (playwright polling adds a few ms). Label: 1-64 of
`A-Z a-z 0-9 . _ -`.

`--login` signs in through the gateway IdP form before loading, as
`IGNITION_VALIDATE_USER` / `IGNITION_VALIDATE_PASSWORD` from the environment or
`.env`. They never go on the command line and are never printed; the verb
exits 1 naming the missing variable when either is unset. Use it for the
anonymous-session blind spots below (permission-filtered discovery, writes).

To run a script in gateway scope and read its result, use `ign probe run`
(`ignition-api`), not a hand-mounted scratch view.

## What the verdict means

| Signal | DOM | Meaning | Exit |
|--------|-----|---------|------|
| `component_crashes` + `crashed_components` | `.component-error-boundary` | A component threw (a real bug; the `data-component` type is listed) | 1 |
| `view_state_messages` | `.ia_viewStateDisplay__primaryMessage` | "View Not Found" or "No view configured": the route or view path did not resolve | 1 |
| `http_status >= 400` | | | 1 |
| `quality_error_overlays` | `.ia_qualityOverlay--error` | Bound data has bad quality (a data signal, not necessarily a view defect) | 0, warning |
| `console_errors` | | Browser console errors, e.g. `React.cloneElement(null)` from a bad icon or empty embed path | 0, warning |
| `symbol_svg_empty` | empty hidden `ia.symbol.*` svg | The cold-session symbol race (`symbols.md`) | 0, warning |
| `login_wall` | | Password field plus sign-in text; check the screenshot | 0, warning |
| `step_failures` | | A `--step` selector timed out, an `expect-text` was absent, or a `time` step never matched | 1 |

A negative count means the detector itself errored and is treated as a failure.
Always read the screenshot (`--out`); the visible-text sample is a hint, not proof.

## Health sweep

`ign page list --project Demo --json`, then one `validate` per URL (root omits
`--page`; `/x` becomes `--page x`) and collect the verdicts.

## Blind spots

- **`onStartup` never completes headlessly.** The session closes before
  gateway-scope `onStartup` runs, so `view.custom.*` data set
  by `onStartup` (a nav tree, KPI tiles) stays empty. Components that need no
  startup script render fine. Verify startup-driven views in a real browser or the
  Designer.
- **The session is anonymous** unless `--login` is given. On a provider whose write permission requires
  authentication, tag reads work, bidirectional bindings toast
  `Error writing to Value: Bad_ReadOnly` on their initial write-back, and
  `system.tag.getConfiguration` returns nothing, so discovery-driven forms render
  headers with zero fields. Validate leaf views by embedding them with an explicit
  `tagPath` param; confirm discovery in an authenticated session.
- **Silent failures pass clean:** a view nested inside another view's directory,
  a dangling `{view.custom.x}` reference, a `==` in an expression, a binding on a
  prop the component does not have, a dict cell rendered as "null" (that one does
  raise a quality overlay).
- **Timing.** Symbol blanks and drag interactions are not reproducible headlessly.

## Requirements

The `runtime` extra (`uv tool install 'ignition-gen-sdk[runtime]'`, or
`pip install -e '.[runtime]'` from a checkout) and `playwright install chrome`
(uses the system Chrome channel). Exit 2 when absent.
