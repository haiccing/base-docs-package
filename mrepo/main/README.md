# /main

The mrepo's data: what it is for. Atomic: written by the runtime, one
commit at a time, only through a request's execution.

A section of `main` can have protocols of its own (`/protocols`). From
outside, `main` is all of an mrepo that a request can name.

## Nodes

Structure in `main` is made of nodes. A node is a position, a folder;
what it is, its kind, is structure in the `avro` layer; its data, today,
a document under a hidden name (a name starting with a dot is no URI's,
so nothing from outside can name it).

```
/main/swarms/.keep                               (empty)
/main/swarms/swarm-1/.keep                       (empty)
/avro/variants/main/swarms/swarm-1.json          { "type": "haiccing/base-package-swarm/swarm" }
/main/swarms/swarm-1/.node.json                  { "size": 3 }   (its data, until crud)
```

- **`.node.json`**: the node's document, its data, until a node's data
  is records (below).
- **Made, read and removed by `crud`**: `crud/create swarms/swarm-1`
  makes the node and every node above it (crud, parked, writes a kind
  in the document still: `base-docs-hdlc`, `known-issues`).
- **A node's children** are the folders in it.
- **Built** (2026-12-02; the human, 2026-12-02: "yes, structure in avro; But not all nodes may need structure information"): a node's existence and kind are
  structure, in the `avro` layer: a node that needs it has a variant at
  its position naming its type (a swarm's,
  `haiccing/base-package-swarm/swarm`; a `howtos` node's,
  `haiccing/base-package-howto/howtos`: the human, 2026-12-02: "the URIs are ok, go ahead with them"); one that
  needs none has none, a plain position.
- **A position is a folder** (the human, 2026-12-02: "find a way to have a folder, even if it means empty hidden file"; "We need a simple design"; built 2026-12-02): a position
  the structure makes (a link's, a deploy's) still has its folder in
  its layer, kept in git by an empty hidden file, `.keep`, so the walk
  finds positions as it does, by their folders. A node with a kind, the
  same: its variant and its folder (a variant with no folder is not seen
  by the walk).
- **A node's data, records in its own folder** (the human, 2026-12-02: "(a), decide now, build with crud"; "node.json may contain data beyond structure. A node is not only a structural feature when linked, it has also data properties beyond structure and pure mrepo. So in principal it is a split between data and structure (and even possibly a duplication between the two)";
  decided, built with crud): what `.node.json` holds splits between
  structure (the `avro` layer) and data, possibly overlapping. A node's
  data is a flat topic in its folder, its records named by their
  offset (13 digits), the latest its document, a tombstone none; its
  child nodes are the folders beside them, a node's name always
  starting with a letter. A linked node has data of its own beside its
  structure. Until crud is brought over, the walk reads `.node.json`
  as before.

```
/avro/variants/main/swarms/swarm-1.json        { "type": "<a swarm's type>" }
/main/swarms/swarm-1/1796000000000.json        { ..., "value": { "size": 3 } }
/main/swarms/swarm-1/nodes/                    its child nodes
```


## Shortcuts

A shortcut is a node whose data originates elsewhere: another mrepo,
linked at that position. It is structure data (the human, 2026-12-01:
"just removing the .shortcut.json is probably wrong. It is structure
data and needs transferring to the avro layer"), registered in the
`avro` layer at its position, `avro/shortcuts/main/<position>.json`,
`{ "mrepo": <its unique URI> }`, beside the variant there naming `link`
([avro](../avro/)), both written in one commit by the runtime's
internal handler; in `main`, its folder:

```
/main/host/.keep                         (empty)
/avro/variants/main/host.json            { "type": "haiccing/base-package-runtime/link" }
/avro/shortcuts/main/host.json           { "mrepo": "local/host" }
```

- **One link a mount** (the human: "Currently one link per mount, that
  will be extended to more when we implement data layers"): a child
  deployed there. The link's key is gone (the human: "keep or drop if
  not used yet, don't guess the future").
- **What is needed to show the link**, nothing that is local to a
  machine. What the deploying mrepo knows about the child, where it
  is, the package it came from and its runtime's process, is in its
  [links](../links/) layer, at its mount point (`main/<position>`).
- **Managed by the boot protocol**: `boot/deploy` makes the position (its
  folder, `.keep`) and its link, `boot/teardown` removes both. Deleting the node with `crud`
  removes the link, not the mrepo it leads to.

## Resolving

A URI is resolved inside the mrepo it is in (`mrepo-base-xpath`): a
position is a link when its variant names `link`, a mandatory chunk
end (`base-docs-xpath`, "Shortcuts").

- **A URI is a query.** It names one node, or selects several: a `*`
  for every child, a filter for the nodes whose document it holds for:
  `swarms/*[state='started']`. A leaf in a filter is a key of the
  node's document; a URI can go on inside a document, to a value there.
  A key is written in its URI form, in a filter too: `publicKey` is
  `public-key`; a capital there is no valid URI. A list in a document
  is a child that repeats: `tags` is every item, `tags[2]` the second;
  a position counts from 1, in the tree as well (`swarms/*[1]`).
  What of XPath is read: `mycelium-xpath`'s README. Quoted at a command
  line, its stars and brackets being the shell's too.

- **Where a shortcut leads on this machine** is read from the
  [links](../links/) layer: the link's record there, at its mount
  point, says the mrepo's folder, with its inbox and outbox
  folders inside (`haicc/inbox`, `haicc/outbox`). The shortcut at `host` leads to
  `<work>/mrepos/local/host/`. `main` itself holds what is needed to show
  a link, nothing that is local to a machine.
- **A shortcut stops it.** What is below a shortcut, and its document,
  is in the mrepo it leads to. A command's own URI does not run through
  one: `crud/read host/swarms` is refused, with the way across. The way
  across is `haicc`: `haicc host crud/read swarms`, or
  `haicc host/swarms crud/read .`: what is left of the URI goes on with
  the command, from one local root to the next.
- **One shortcut at a time.** A `haicc` URI that reaches a shortcut
  among other positions, or several shortcuts, is refused, `not yet`, until the query has its
  union (not built).
- **Own shortcuts only.** An mrepo resolves its own; those of a linked
  mrepo are not visible from here.

## The registry

The install's registry is the work folder's `mrepos/`: a folder each
mrepo, by its unique URI, for the install's system administration. No
mrepo keeps a copy in its `main`: what an mrepo deployed it sees through
its own links, its shortcuts and its links layer, forward only.

```
haicc . crud/read "*"                          what the boot mrepo linked
haicc . crud/read "*" --flags layer=links      its links' records
```

## Later

What XPath does across linked mrepos: a selection that crosses several
links or mixes them with local nodes (the union), several sources and
local data combined at one node; descendants, positions, the other
functions.
