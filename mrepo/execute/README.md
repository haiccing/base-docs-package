# /execute/<offset>/<target>

Execution branches: a request's own, by its offset, holding its work until it is squashed into its target.

A request is processed on branches of its own, never in a shared place.
Each is made from its target's head, squashed into that target only,
then removed. A failed request's branches are discarded, nothing
squashed. No history is kept here: `request/done` has it.

```
/execute/<key>/main              its writes to main
/execute/<key>/runtime           its writes to the runtime layer
/execute/<key>/request/execute   its own record: the principal
```

Derived, not a layer of its own.

## Squashed

At the request's end each branch that moved becomes one commit on its
target, the request's, its only parent the target's head. What the
request did on its branch, commit by commit, stays out of the target's
history.

## Principal

The request a branch is named after is its principal: the branch id is
the request's key. A request goes from `request/pending` straight onto
`execute/<key>/request/execute`, and that branch only ever adds: the
principal, what it waits for, a subrequest's output (a child's response,
or a job's), its completion. Then it
is merged into `request/execute`, a plain merge: the request's record
keeps its steps.

## Waiting

A request branch that is not being processed has a waiting principal: it
has submitted a subrequest and says which one it waits for
(`processing.waiting`: its offset). The parent's processing exits there,
its state kept on its branch; nothing goes to the outbox yet. The branch
is the address the subrequest's output is for, `/<mrepo>/execute/<key>`,
its `reply`; that output, completed, is queued in `request/pending/default`
under the parent's id, so addressed, under an offset of its own, and
added to the branch, a record of its own beside the principal; then
both go to `request/done`.

- **A command sent on** to another mrepo: its answer collected from that
  mrepo's outbox folder (`processing.waiting.folder`, the folder it
  waits on). The parent is returned with the answer, what was returned
  there its own; its action is not run again.
- **A job** (`exec.wait`): no folder; its output handed to the runtime
  as the job's promise ends and queued under the offset the job
  reserved. The parent is executed again with it (`exec.resumed`).
- **A job and a restart**: a job runs in the runtime's memory, and its
  output stays queued in memory until it is admitted into
  `request/pending/default`. A stop admits nothing queued: after a
  restart the parent stays waiting, with nothing to complete it. The
  waiting request timing out is the `execute` layer's housekeeping, not
  built (`base-docs-vision`, "Mycelium", its bullet "Synchronous request
  processing").
