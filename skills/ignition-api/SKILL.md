---
name: ignition-api
description: Use when the agent needs to call a raw Ignition Gateway HTTP endpoint under /data/api/v1/* that no dedicated ign verb wraps (GET, POST, PUT, DELETE, PATCH), fetch or render the gateway's OpenAPI spec and endpoint docs, read the gateway log with ign logs, or inspect and text-patch an alarm pipeline. Triggers include "ign api", "raw API", "GET endpoint", "POST /data/api/v1/...", "scan endpoint", "gateway-info", "openapi fetch", "api reference", "gateway log", "ign logs", "alarm pipeline", "ign probe", "run a script on the gateway". Do not use for tags, views, providers, database connections, or components that have their own ign verb, and never for unrelated REST APIs (GitHub, cloud providers).
---

# Ignition raw API via `ign api`

`ign api METHOD PATH` is the only sanctioned way to call the gateway's
`/data/api/v1/*` endpoints. It reads `IGNITION_URL` and `IGNITION_API_TOKEN`
from the process environment or a `.env` file in the current directory, keeps
the token inside a long-lived httpx client, and never puts it on the command
line. Do not use curl, wget, httpx, requests, or ad-hoc Python for gateway
calls: they put the token in argv, shell history, and tool output
(see `references/http-client-ban.md`).

## Command surface

```
ign api METHOD PATH [--json '...' | --file PATH] [--out PATH] [--strict] [--confirm] [--dry-run] [--no-color]
```

| Option | Effect |
|---|---|
| `METHOD` | GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS (case-insensitive) |
| `PATH` | Must start with `/`, e.g. `/data/api/v1/gateway-info`. Query params go inline, quoted |
| `--json '{...}'` | Literal JSON body |
| `--file PATH` | JSON body from a file, or `-` for stdin. Mutually exclusive with `--json` |
| `--out PATH` | Save the raw response body to a file (binary-safe, e.g. a project export zip) |
| `--strict` | Deep body, query, and path validation with openapi-core (needs the `strict` extra) |
| `--confirm` | Skip the tty confirmation prompt for non-GET/HEAD/OPTIONS |
| `--dry-run` | Print `{method, path, body}` and exit 0 without sending |
| `--no-color` | Plain output (NO_COLOR env also works) |

There is no `--query` flag. Put query parameters in the path and quote it:

```
ign api GET '/data/api/v1/tags/export?provider=default&recursive=true'
```

`tags/export` answers 400 without a `type` parameter, so `ign api` adds
`type=json` to it when absent (an explicit `type=` is kept; `--dry-run` shows
the final path).

## Common calls

| Intent | Command |
|---|---|
| Health check | `ign api GET /data/api/v1/gateway-info` |
| Create/modify a config resource | `ign api POST /data/api/v1/resources/<module>/<type> --file body.json` (body is a JSON array, see `references/resources-array-body.md`). `<module>` is `ignition` for core types, or the module id, e.g. `com.inductiveautomation.opcua/device` |
| Describe a resource type's settings schema | `ign api GET /data/api/v1/resources/type/<module>/<type>` |
| Rescan projects after a non-`ign` disk change (git checkout, `--no-scan`) | `ign api POST /data/api/v1/scan/projects --confirm` |
| Rescan config after a non-`ign` disk change | `ign api POST /data/api/v1/scan/config --confirm` |
| List loaded alarm pipelines | `ign api GET /data/alarm-notification/api/v1/pipelines` |

## When no verb covers the task

1. Check for a dedicated verb first: `ign --help`, then `ign <group> --help`.
2. If none exists, look the endpoint up in `.ign/api_reference/INDEX.md` and use
   `ign api` with a JSON body. Read the type schema (`resources/type/...`) before
   writing the body.
3. `ign api` sends JSON bodies only. If the endpoint needs a file upload
   (`resources/datafile/...`, multipart), or the call fails and the error does not
   say how to fix the body, stop and tell the user what is missing. Do not read or
   modify `ignition-gen-sdk` to work around it unless the user asks for SDK work.

## Order of checks

Everything below runs before any network call:

1. Body parsing (`--json`/`--file`).
2. JWE refusal: any nested object carrying all of `ciphertext`, `encrypted_key`,
   `iv`, `protected`, `tag` is rejected as a `Payload error`. Encrypted
   credentials are set in the Gateway web UI, never constructed by tooling.
3. Settings load. A missing or malformed `IGNITION_API_TOKEN` is an `Auth error`.
   The token is the full header value `<name>:<secret>` as shown once
   when the API key is created (Platform > Security > API Keys).
4. Path resolver: method and path are checked against the spec at
   `.ign/openapi.json`. If the file is missing it is fetched from the gateway
   on the spot (a few seconds); no prior `ign openapi fetch` is needed.
5. `--strict` validation, if requested.
6. Confirmation prompt for mutating methods when stdin is a tty and `--confirm`
   is absent. In a non-tty shell no prompt fires; still pass `--confirm` only
   after the user authorized the mutation.
7. `--dry-run` short-circuit.

## Error semantics

Errors print `<Label>: <message>` and a `Hint:` line on stderr. Surface both
verbatim; do not paraphrase. Every error path exits 1; success and dry-run
exit 0.

| Label | Cause | Hint |
|---|---|---|
| `Auth error` | 401, or no token loaded | Check `IGNITION_API_TOKEN` (env or `.env`) |
| `Permission error` | 403, token lacks scope | Review token permissions in the Gateway UI |
| `Payload error` | 400, 422, any other 4xx, strict-validation failure, JWE body | Server response body is included |
| `Gateway error` | 5xx | Retry after confirming the gateway is up |
| `Network error` | DNS, refused, timeout | Check `IGNITION_URL` is reachable from this host |
| `Path error` | Path not in `openapi.json` | Check `.ign/api_reference/INDEX.md` |
| `Method error` | Path exists, method not listed | See the path's operations in `INDEX.md` |

Path and Method errors come from the cached spec, not the gateway, so a stale
spec after a gateway upgrade produces false `Path error`s: `ign openapi fetch`
refreshes it.

## Spec and docs: `ign openapi`

| Command | Effect |
|---|---|
| `ign openapi fetch [--gen]` | Refresh the spec at `.ign/openapi.json` (`--gen` also regenerates the client) |
| `ign openapi gen [--force]` | Regenerate the typed client into `.ign/client/`; skips when `.ign/openapi.hash` matches |
| `ign openapi docs` | Render `.ign/api_reference/*.md` from the spec |

None of these is a prerequisite. The first thing that needs the spec (a typed
verb such as `ign provider names`, `ign api` path validation, `ign openapi
docs`) fetches it to `.ign/openapi.json` and, for typed verbs, generates the
client; expect a few seconds and a one-time "Generating API client" line on
stderr. Nothing extra needs installing. Run `fetch` only after a gateway upgrade.

`ign openapi docs` writes one markdown file per API tag plus `INDEX.md` (tag
table with endpoint counts) and `AUTH.md` (header auth template). Read
`INDEX.md` first when looking for an endpoint. The state dir defaults to
`./.ign` and is overridden by `IGNITION_STATE_DIR`; gitignore it.

## Gateway log: `ign logs`

`ign logs` wraps `GET /data/api/v1/logs` and is the first-class way to read
gateway-side script errors.

```
ign logs [--search TEXT] [--min-level TRACE|DEBUG|INFO|WARN|ERROR] [--logger NAME]
         [--limit N] [--since-min N] [--stack] [--json]
```

Defaults: `--limit 25`, no stack traces, formatted lines. `--stack` adds trace
lines for ERROR entries; `--json` emits the raw entries. Query it right after
any scan that touched a script; the messages worth recognizing are in
`references/gateway-logs.md`. A gateway restart is also one call
(`references/gateway-restart.md`), but a scan already loads every Perspective
resource, so restart only for state cached independently of disk.

## Gateway-scope script: `ign probe run`

No REST endpoint runs a script. `ign probe run` borrows a headless Perspective
session: it writes a throwaway view whose script transform runs the file in
gateway scope, mounts it on a throwaway page, renders it, prints the result,
then always deletes the view, restores the page-config byte-for-byte, and scans.

```
ign probe run --script /tmp/q.py [--project P] [--out shot.png] [--view-custom FILE|JSON]
```

The file is a function body: `return` a value (plain Python data; Java objects
come back as `unicode()`) and call `log(...)` for extra lines.

```python
results = system.tag.browse('[default]').getResults()
log('count', len(results))
return sorted([str(r['fullPath']) for r in results])
```

`--view-custom` seeds the throwaway view's `view.custom`, so library code that
reads catalogs off the view can run: pass a JSON object, a file holding one, or a
view.json (its `custom` block is used). The snippet reads `self.view.custom.<name>`;
values arrive as Perspective wrappers (ObjectWrapper/ArrayWrapper), as in a real view.

```
ign probe run --script /tmp/q.py --view-custom projects/P/com.inductiveautomation.perspective/views/Pages/Editor/view.json
ign probe run --script /tmp/q.py --view-custom '{"catalog": {"a": 1}}'
```

**It can write.** The snippet is arbitrary gateway-scope code: tag writes,
database updates, and file I/O all run for real. Use it to ask questions, and
treat a writing snippet like any other change. `--project` defaults to
`IGNITION_PROJECT`; an inheritable project renders through a runnable child.
A child that inherits its page-config (no own `page-config/config.json`, e.g. a
child of a template project) works too: the throwaway view and page go into the
nearest ancestor that owns the page-config (restored byte-identical after), and
the page renders through the child's client, so the snippet runs in the child's
project scope (`system.util.getProjectName()` returns the child) without the
child ever getting a page-config that would shadow its inherited routes. The session is anonymous, so
`system.tag.query` and other permission-filtered calls see what a guest sees.

## Alarm pipelines: `ign alarm-pipeline`

Alarm pipelines are the one project resource with no write API; the Designer
owns the block graph. `ign alarm-pipeline` decodes the binary `data.bin` and can
replace whole text entries but never authors a pipeline.

| Command | Effect |
|---|---|
| `ign alarm-pipeline list --project P` | List pipelines on disk (read-only) |
| `ign alarm-pipeline show --project P --name N [--scripts\|--all]` | Print pooled strings; default shows only Jython bodies |
| `ign alarm-pipeline replace-text --project P --name N (--old S --new S \| --old-file F --new-file F) [--dry-run] [--scan/--no-scan]` | Replace a whole pool entry; scans projects afterwards by default |
| `ign alarm-pipeline copy --from-project A --to-project B [--name N ...] [--overwrite] [--scan/--no-scan]` | Copy `data.bin` + `resource.json`, parsing each before writing |

Prove an edit loaded with `ign api GET /data/alarm-notification/api/v1/pipelines`:
a pipeline that fails to deserialize is absent from that list. Format details in
`references/alarm-pipeline-format.md`; what `system.alarm` scripting can and
cannot do with rosters and pipelines in `references/alarm-scripting-surface.md`.

## Gateway security: `ign security`

Who may access, read or write the gateway (and open the Designer or create projects) is a
singleton resource with five permission sets. Read it with `ign security get --paths`; change
one set with `ign security set-permissions --key writePermissions --any-of APIKey/Write ...`.
Narrowing `writePermissions` below what the current token holds locks that token out. Details
and cautions: `references/security-properties.md`.

## Do not

- Do not echo `IGNITION_API_TOKEN` or `.env` contents, and do not build raw
  HTTP calls in any other tool.
- Do not `PUT /data/api/v1/projects/<name>` with a partial body; it is a full
  replace (`references/put-projects-full-replace.md`).
- Do not send a bare object to `POST`/`PUT /resources/ignition/<type>`; wrap it
  in an array.
- Do not construct JWE credential blobs; `ign api` refuses them.
- Do not invent flags. The surface above is complete.
- Do not treat `ign probe run` as read-only; the snippet runs with gateway rights.

## References

| File | Summary |
|---|---|
| `references/security-properties.md` | `ign security get/set-permissions/update`: the five gateway permission sets, how API-token levels map to them, lockout cautions |
| `references/http-client-ban.md` | Why curl/wget/httpx/requests are banned for gateway calls |
| `references/resources-array-body.md` | Resources API wants a JSON array body; element shape; signatures; which read paths answer; live registration |
| `references/put-projects-full-replace.md` | `PUT /projects/{name}` resets omitted fields; create via `POST /projects`; recovery |
| `references/audit-log-filters.md` | `system.util.queryAuditLog` filter behavior on a database audit profile |
| `references/alarm-pipeline-format.md` | `data.bin` location, whole-entry replacement rule, script block format, verification |
| `references/alarm-scripting-surface.md` | `system.alarm` rosters and pipelines: what exists, what does not, how to verify |
| `references/gateway-logs.md` | `ign logs` as the first diagnostic: messages to recognize, persistence, proving a script ran |
| `references/gateway-restart.md` | Restart over REST, why `pending: []` says nothing, when a restart is actually needed |
