# UDT scan merge semantics

What `POST /scan/config` does with a changed `tag-type-definition/**/udts.json`, and how to work around the part it does not do.

## Additions merge, kind changes are refused silently

The config scan merges new members into an already-loaded UDT type. It silently refuses a member kind change, for example turning an `AtomicTag` member into a `UdtInstance` member (or the reverse). The on-disk file shows the new shape, the gateway keeps running the old one, and nothing is logged.

To change a member's kind:

```bash
ign tag delete --provider default --path Equipment --kind type      # removes the type dir, scans
ign tag udt-type --provider default --path Equipment --file pump.json   # rewrites, scans
# recreate instances that depended on the type
ign tag import --file instances.json --provider default --path Area1
```

Then round-trip: export the type with `ign api GET "/data/api/v1/tags/export?provider=default&path=_types_%2FEquipment&recursive=true&includeUdts=true&type=json"` and diff it against the file.

## Writes merge by name; removals need `tag delete --name`

`udt-type --file` merges into the folder's `udts.json` by type name: same-named types are replaced, new ones appended, the rest kept. It cannot remove a type; use `ign tag delete --kind type --path <folder> --name <Type>`, which also keeps the siblings.

- For one property on members: `ign tag set-udt-member-prop`.
- For one property on the type node: `ign tag set-udt-type-prop`.

## Members inherited from a parent type reach child types only on a fresh load

Adding members to a parent type while child types and their instances are loaded can leave the children without them live, although the files are right. Deleting and re-adding the child types then fails with `Unable to create tag ... Node id ... already exists and is not a folder`, and a child's override of an inherited member (for example `enabled`) is ignored. Rewriting files does not clear it; a gateway restart reloads from disk. Make such changes with `ign tag udt-type --backend api` instead (`udt-change-procedure.md`), and round-trip export the child types and an instance afterwards.

## Provider permission gate

`/tags/import` is checked against the provider's `editPermissions`. A provider requiring the `Authenticated` security level rejects token-authenticated imports (`Insufficient Tag Provider Edit Permissions`). Disk writes plus `/scan/config` are not permission-checked, so `udt-type`, `udt-instance` and `tag push --backend disk` remain available for that provider. Inspect with `ign provider get <name>` and look at `config.settings.editPermissions`.

## Scan lock

Disk-writing tag verbs take the config scan lock before writing and release it with the scan. A failed lock is a `WARNING:` on stderr; the write still happens.
