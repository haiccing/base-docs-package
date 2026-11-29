# /haicc

The `haicc` plane, the management plane: its inbox and its outbox, through which an mrepo is managed.

Managing the mrepo (deploy, service, crud) is this plane's. A plane is
a set of an mrepo's layers under one prefix, its own inbox and outbox, over the one processing core: `request/pending/default`,
`request/execute`, `request/done` (`base-docs-vision`, "Request
realms"). The `haicc` plane is the one built; the scheduler in front of
the core, and the other platforms' planes, are not.

## Links

- [inbox](inbox/)
- [outbox](outbox/)

## Its layers

| layer | its folder | its records' topic |
|---|---|---|
| `haicc/inbox` | `<dir>/haicc/inbox/` | `/haicc/inbox` |
| `haicc/outbox` | `<dir>/haicc/outbox/` | `/haicc/outbox` |

- **Folders, their operations folder operations**: a record is dropped
  into the inbox folder and read from the outbox folder; that the
  runtime commits them into the layers is its own process.
- **A record's topic is its plane's position**, the same form for both:
  `/haicc/inbox`, `/haicc/outbox`. Nothing checks it as it is taken in:
  internal is trusted (`base-docs-avro`, "Internal is trusted").
- **A `reply` is an address**: the asker's plane outbox by its URI,
  `/<uri>/haicc/outbox` (an mrepo's own lines); a request waiting on its
  own branch, `/<uri>/execute/<key>`; the runtime's type request to the
  schema registry, `/<uri>/avro`. Beside them, `/haicc/terminal` and
  `/haicc/pair` are reply addresses of what is no mrepo (the terminal, a
  pair's outside): `haicc` is reserved there. Routing by `reply` is not
  built: every reply still goes to the answering mrepo's one outbox
  (`base-docs-vision`, "Request realms").
- **Streaming layers**: a record under its offset, in folders by its
  digits (`haicc/inbox/17953/179531/<offset>.json`), each declaring it
  in its `.layer.json`; nothing removed.
- Laid in by `haiccing/base-package-runtime` (`mrepo/haicc/inbox/`,
  `mrepo/haicc/outbox/`); non-atomic, on the filesystem whatever the
  storage.
