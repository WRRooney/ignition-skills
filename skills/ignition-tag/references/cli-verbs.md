# `ign tag` verbs

| Intent | Command |
|---|---|
| Preview or validate tag JSON, no gateway | `ign tag build [--file F]` |
| Push atomic tags | `ign tag push --provider P --path X [--file F] [--backend auto\|api\|disk] [--collision-policy ...] [--dry-run] [--no-scan]` |
| POST an arbitrary `tags/import` body (multi-tag, instances, value writes) | `ign tag import --file F --provider P [--path X] [--collision-policy ...] [--type json] [--dry-run] [--confirm] [--no-scan]` |
| Author UDT type definitions (merge by name; `--backend api` for parent/child chain changes) | `ign tag udt-type --file F --provider P --path X [--backend disk\|api] [--dry-run] [--no-scan]` |
| Author UDT instances on disk (replaces the folder's `udts.json`) | `ign tag udt-instance --file F --provider P --path X [--dry-run] [--no-scan]` |
| Patch one property on members of an existing type file | `ign tag set-udt-member-prop --prop K --value V --provider P --path X [--where K=V] [--dry-run] [--no-scan]` |
| Patch one property on the type node itself | `ign tag set-udt-type-prop --type NAME --prop K --value V --provider P --path X [--dry-run] [--no-scan]` |
| Delete a tag, folder or instance directory | `ign tag delete --provider P --path X [--kind instance\|type] [--name PATTERN]... [--dry-run] [--no-scan]` |
| Delete live on the running gateway | `ign tag delete --backend api --provider P --path X [--kind instance\|type] [--name PATTERN]... [--dry-run] [--project P]` |
| Remove a leftover empty `unary-resource.json` | `ign tag cleanup-marker --provider P --path X [--kind type\|instance] [--dry-run] [--no-scan]` |

With `--kind type`, `delete` and `cleanup-marker` take `--path` relative to `_types_`, with or without a leading `_types_/` (the form `tag import --path` uses): `--path Equipment` and `--path _types_/Equipment` hit the same type folder.

Export (read-only, no `ign tag` verb): `ign api GET '/data/api/v1/tags/export?provider=P&path=X&recursive=true'`; `ign api` defaults `type=json` there.

Every option above exists in `--help`; do not invent others. `--provider` defaults to `default` (or `IGNITION_TAG_PROVIDER`). Append `--dry-run` first on anything that writes. Surface `ign`'s stdout and any `Error:` / `Hint:` stderr lines verbatim.

Without `--file`, `build` and `push` operate on a built-in demo OPC tag named `SmokeTestLevel`; that is a smoke test, not an authoring path.
