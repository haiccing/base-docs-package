# variants

A package's setup laying variants into an mrepo's avro layer: what is at a position, by its type's URI.

Pattern: variants

A variant names what is at its position, for code that does not know it
(`base-docs-avro`, "Data shapes"): `avro/variants/<position>`, the
position as it is addressed, its data the type of what is there by its
URI: a topic's records (`{ "type":
"haiccing/base-package-runtime/request/record" }`), a folder's files. Today the runtime package
alone lays variants; the structure check refuses them from any other
package until the first that needs them.

## Steps

**In development**: these steps act on the packages where they are built, not inside an install: an `sh` procedure, no `steps.haicc`; their check is the pre-release.

```sh
# the variant at its position, as it is addressed: the type of what is there, by its URI
mkdir -p haiccing/<pkg>/mrepo/avro/variants/<layer>
cat > haiccing/<pkg>/mrepo/avro/variants/<layer>/<folders>.json <<'END'
{ "type": "<org>/<package>/<name>" }
END
# the avro layer's config, its description saying what it lays (no README inside a layer)
$EDITOR haiccing/<pkg>/mrepo/avro/.layer.json
# said where the package's structure is described
$EDITOR haiccing/<pkg>/mrepo/README.md
# the package that declares the type in its own list (mrepo/packages/.layer.json), so its install is whole
$EDITOR haiccing/<pkg>/mrepo/packages/.layer.json
# each checked against the variant type, by compatibility, in a test of the package's own
$EDITOR haiccing/<pkg>/test/types/types.test.js
# the check: its pre-release (the structure check among it)
tools/bare tools/package-test.js haiccing/<pkg>
```

## Notes

- **Structure a package's setup lays comes with its variants**; the
  package that declares their type is in its own list. Read by nothing
  at runtime: code that writes its own topics knows their types. No
  fingerprint: within the family a type's URI names one schema.

- **The example**: `haiccing/base-package-runtime`, its
  `mrepo/avro/variants/` (`haicc/inbox`, `haicc/outbox`, `request/done`,
  each `request/record`; `runtime/identity`, `runtime/service-state`,
  `runtime/hooks`; none for `request/pending/default` nor
  `request/execute`, folders), its type `variant`
  (`types/variant.avsc`), its `test/types`.
- **A variant names a type, never a schema**: an amended schema is
  declared as a type first (`base-docs-avro`, "Every schema a type,
  every use a variant"); a variant with its base's schema names the
  base; a record carrying a value names the composition
  (`<value's URI>/record`), one level.
- **A position with no variant is a folder**, no declared constraints
  (`request/pending/default`, `request/execute`).
- **No types laid in**: a package lays no `mrepo/avro/types/`
  (nothing preloaded, `base-docs-avro`, "Build time and runtime
  apart").
- **Laid in as any structure is**, in every mrepo the package is in
  (`base-docs-package`, `mrepo/`, "Deploying an mrepo").
