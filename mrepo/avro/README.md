# /avro

The mrepo's register of the types and variants it uses: a cache, this machine's.

The types a runtime uses are here, in its own mrepo. Non-atomic, on
disk, never replicated: what it holds comes from the runtime package and
from the schema registry, so it is rebuilt, not copied. Three base
folders (the human, 2026-11-27: "I propose three base folders: registry,
types, variants"):

| folder | |
|---|---|
| `types/` | the types the mrepo holds, a file a type at its URI: `types/<org>/<package>/<name>.avsc`; the runtime's preload laid in at deploy ("Its types"), any other requested of the schema registry where a value is written by it, committed as requested (for now) |
| `registry/` | the link to the schema registry, what a type not held is asked through: `link.json`, `{ "uri": "local/avro-registry" }`; a package's setup, from the package that defines the mrepo only; the registry has none |
| `variants/` | a variant where it is in use, `variants/<position>`, the position as it is addressed (`variants/haicc/inbox`): the type in use there by its URI, the structure registered on that topic for code that does not know it (`base-docs-avro`, "Data shapes"); not there yet |

## Its types

- **The runtime's preload**, what it lays in to bootstrap (the human,
  2026-11-29: "Runtime head to preload some types, don't try to avoid
  it. That is bootstrapping"): the runtime package's own three,
  `types/haiccing/base-package-runtime/record.avsc`, `request.avsc`,
  `attachment.avsc`, and the registry's
  `haiccing/base-component-avro-registry/schema`, what an mrepo reads
  the registry's answers by, the one type not its own (of it in the
  set, the human: "Of course I agree, it is consistent"). Files in the
  runtime package's `mrepo/avro/types/`, laid in by its setup as the
  mrepo is deployed: there before its runtime's first record. The one
  exception (the human: "The runtime three is an exception for
  bootstrapping a deployment into action"; 2026-11-29, as all type and
  variant resolution is to be done the same way: "Not: the runtime
  three, but: the runtime how many it takes is an exception"): no other
  package's types are laid in at deploy. Not built: today the three;
  the registry's type when variants are laid in. Today the three are
  also what the inbox checks a record by, a check that goes with the
  laying in of variants (`base-docs-avro`, "Internal is trusted").
- **Dynamic** (the human: "that layer has to be dynamic"): any other
  type is asked of the schema registry, the authoritative point for
  schemas, and kept here once given. Requested where a value is written
  (`mrepo-base-runtime`, `requestTypes`); reading a value of a type not
  held is not built yet.

## Design

- **Local**: `mycelium-git` keeps the layer on this machine's disk
  under every storage (`isLocal`).
- **No folder is empty**: `variants/` comes with what fills it.
- **The mrepo's internal use** (the human, 2026-11-28: "the avro layer
  is for mrepo internal use. The cached data gets checkpointed, other
  data (like variants) is committed"): types cached from the registry
  checkpointed, variants committed. The rules for checkpointing and
  committing are a later piece of work, once the functionality runs.
- **The design**: `base-docs-vision`, "Type system" and "Solutions".
