# handler-mapping

A package declaring its actions: a record each, `handlers/<protocol>/<action>.json`, requested as `<protocol>/<action>`.

Pattern: handler-mapping

The record joins the action to its handler, a function a carried module
exports by its own name; its flags say where it runs: `build` from the
bundle on its own, `runtime` in the runtime's mapping. The dispatcher is
written from the records; the bundle's own, `bundle/...`, come with it
(`../../README.md`, "Handler mapping"). First built in
`haiccing/base-package-builder`: `bundle/validate`, `bundle/diff`,
`bundle/compare`.

## Steps

**In development**: these steps act on the packages where they are built, not inside an install: an `sh` procedure, no `steps.haicc`; their check is the pre-release.

```sh
# the action's handler: a function exported by its own name, (exec, form), in a module the package carries
$EDITOR pear-full-square/<module>/external/<action>/index.js
# its record: protocol, action, handler <org>/<module>/<function>, input, output, description, build, runtime
$EDITOR haiccing/<package>/handlers/<protocol>/<action>.json
# a README beside the records, a line each; handlers/README.md links each protocol's, the package's menu links handlers/
$EDITOR haiccing/<package>/handlers/README.md haiccing/<package>/handlers/<protocol>/README.md haiccing/<package>/README.md
# the check: its pre-release (the howto README's "Written where"); a record refused names itself
# run standalone from its bundle; expect: the one answer, exit 0
HAICC_BUILD=1 bare <build>/haiccing/<package>.bundle <protocol>/<action> [args] [--x=y]
# what it offers; expect: every record and its flags
bare <build>/haiccing/<package>.bundle bundle/ --dry-run
```

## Notes

- **Both flags stated**, at least one true; `bundle/run`, `bundle/deploy`
  and `bundle/test/...` reserved.
- **A record runs standalone only with `build` true** (`HAICC_BUILD`
  set); the runtime's mapping, from the `runtime` records, not built
  yet.
- **`protocol.js` meanwhile**: a package keeps it until the runtime
  reads the mapping.
