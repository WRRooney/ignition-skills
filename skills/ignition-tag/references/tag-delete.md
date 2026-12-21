# Deleting tags, folders, instances, and types

```bash
ign tag delete --provider default --path Tanks/T01 --dry-run     # prints the directory
ign tag delete --provider default --path Tanks/T01               # tag-definition dir + scan
ign tag delete --provider default --path Equipment --kind type   # tag-type-definition dir + scan
ign tag delete --provider default --path _types_/Equipment --kind type   # same: a leading _types_/ is accepted
ign tag delete --provider default --path Tanks --name T01        # one tag in the folder, siblings kept
ign tag delete --provider default --path Tanks --name 'T0*' --name Spare --dry-run   # lists matches
```

Without `--name` it removes the whole directory (`tags.json` and/or `udts.json` plus `unary-resource.json`); the gateway drops the tags on the scan. With `--name` it removes only the matching top-level entries of that folder's data files (`*`, `?`, `[...]` wildcards, case-insensitive, repeatable) and leaves every sibling untouched; a file left empty is removed and the folder stays with `"files": []`, the gateway's own shape for a folder that only holds subfolders. Subfolders are directories, not entries: give their path without `--name`. No match exits 1 and writes nothing. Confirm the path with the user before running without `--dry-run`.

## Live delete: `--backend api`

Tags made on the running gateway (`tags/import`, `ign tag push --backend api`, a script) live in the provider, not only on disk; remove them live:

```bash
ign tag delete --backend api --provider SCADA --path Scratch --dry-run            # lists [SCADA]Scratch if it exists
ign tag delete --backend api --provider SCADA --path Scratch                      # system.tag.deleteTags
ign tag delete --backend api --provider SCADA --path UserDefined --kind type --name 'Tmp*'   # [SCADA]_types_/UserDefined/Tmp*
```

8.3 has no REST tag-delete endpoint (only `tags/export` and `tags/import`), so `--backend api` runs `system.tag.deleteTags` through `ign probe run` (same token, needs the `runtime` extra, `--project` picks the probe host). `--name` matches the folder's direct children (wildcards, case-insensitive). A provider root is refused. Each path prints `Deleted:`; a non-Good quality prints `FAILED: <path> (<quality>)` and exits 1; nothing matched exits 1. The gateway rewrites its own files, so no scan is needed. `--backend disk` stays the default.

## Leftover markers: `ign tag cleanup-marker`

A delete that empties a folder can leave `unary-resource.json` with `"files": []` behind. Remove it with:

```bash
ign tag cleanup-marker --provider SCADA --path UserDefined --dry-run     # --kind type (default) or instance
ign tag cleanup-marker --provider SCADA --path UserDefined              # removes the marker, then scan/config
```

It refuses (exit 1) unless the file is exactly the bare marker and the folder holds no `tags.json` / `udts.json`; a folder left empty is removed too. Many tracked folders carry the same bare marker legitimately (folders that only hold subfolders), so remove one only when it is a delete's leftover (for example untracked in git).
