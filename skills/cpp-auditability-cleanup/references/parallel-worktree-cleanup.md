# Parallel Worktree Cleanup

## Purpose

Use this reference when auditability cleanup is large enough to split across multiple agents or worktrees. Parallel cleanup is useful only when write scopes are genuinely independent. If workers collide on shared headers, concept interfaces, identity types, CMake targets, generated schema, or invariant owners, the merge cost and review risk usually exceed the time saved.

This reference complements `subagent-review-prompts.md`. That file defines what a cleanup worker may do. This file defines how the coordinator decides whether workers can safely run in parallel.

## External Workflow Lessons

Several public agent-worktree projects share the same practical lesson:

```text
worktree isolation solves filesystem interference;
it does not solve semantic ownership.
```

Useful rules to preserve:

```text
each worker gets a branch/worktree or forked workspace;
each worker has explicit owned files;
each worker has an explicit owned scope, coordination scope, and scope-expansion protocol;
shared changelog, docs, schema, CMake, and public API files are conflict hotspots;
the coordinator does not trust worker summaries;
the coordinator reviews actual diffs and runs verification before integrating;
final QA belongs to the coordinator, not to the workers.
```

Do not install or depend on a third-party worktree tool merely because it exists. Prefer the repository's existing agent and git workflow unless the external tool materially reduces orchestration risk.

## Mandatory DAG Before Dispatch

Before spawning workers, draw a simple dependency DAG. The DAG does not need to be a perfect include graph. It must answer these questions:

```text
Which files define facts used by many modules?
Which modules can read shared facts but should treat edits as coordination scope?
Which public headers or concept interfaces would invalidate multiple workers if changed?
Which module owns each invariant, identity comparison, fallback policy, lock policy, or lifecycle boundary?
Which work can be report-only because it touches shared nodes?
```

The DAG should separate:

```text
foundation nodes:
  high fan-in shared headers, public concepts, identity types, input discovery, app config, CMake, schema.

parallel leaf nodes:
  product-specific implementation files, disjoint builders, disjoint writer/reader submodules, tests for separate features.

integration nodes:
  files where results meet, such as orchestration, resident stores, repair/writer boundaries, or release docs.
```

If the DAG is unclear, do not spawn write workers. Spawn read-only explorer agents first.

## Foundation Phase

Run a serial foundation phase before fan-out when cleanup would touch shared facts.

Examples:

```text
centralize a duplicated identity comparison near the owner type;
rename a public concept function;
delete an obsolete common field;
fix a shared ownership/lifetime comment;
split a shared helper into read-only and mutable halves;
move a common invariant into the owner header.
```

Commit the foundation before parallel work if possible. Workers should start from the same stable base.

## Worker Scope Contract

Every worker prompt must include:

```text
Owned files:
  exact files, directories, or functions the worker may edit.

May read:
  supporting files the worker may inspect.

Coordination scope:
  public concepts, shared headers, sibling worker scopes, build files, generated files, docs, or anything outside the worker's owned scope.

Scope-expansion protocol:
  if the smallest natural behavior-equivalent cleanup must touch an outside file,
  the worker may make that edit, but must mark it as scope expansion, explain why
  the local-only change would be worse, and list the exact hunks for coordinator review.

Task goal:
  behavior-preserving cleanup only.

Forbidden changes:
  business logic, bug fixes, algorithms, fallback policy, thread model, lock model, ownership model, public API, schema, CMake, release docs.

Performance gate:
  no O3 structural performance regression, especially no new virtual dispatch, type erasure, locks, atomics, heap allocation, shared_ptr, repeated parsing, or repeated allocation in hot paths.

Comment gate:
  do not reduce the project's existing comment density or delete explanatory comments just because a block was shortened, renamed, or flattened;
  stale comments must be rewritten near the new code shape;
  if redundant commented code is deleted, move any still-valid invariant, lifecycle, phase-boundary, fallback, or performance explanation to the surviving owner.

Coverage ledger:
  return a per-file ledger, not a module-level prose summary.
  Each owned file must be marked CHANGED, REVIEWED_NO_CHANGE, FINDING_ONLY, NOT_PRESENT, or OUT_OF_SCOPE.
  For REVIEWED_NO_CHANGE, explain what was checked and why no cleanup is safer or clearer.
  For FINDING_ONLY, explain why the issue was not changed in this worker scope.
  Cover include and src sides together when the module has both; template implementation headers and public runtime headers are first-class review targets.

Naming depth:
  review naming at function and small-helper granularity.
  Inspect local variables, loop variables, parameters, temporary state, deep access aliases, and tiny helper names.
  Do not stop after public symbol or type-level renames.
  If a noisy file produces only a tiny rename diff, explain why the function bodies were already clean.
```

Workers must be told they are not alone in the codebase. They must not revert or rewrite unrelated work.

## Report-Only Lanes

Some modules are too central for first-wave write workers. Assign them as report-only lanes:

```text
base types;
feed identity;
input discovery;
app config;
product runtime concepts;
resident store catalog shared by reader and writer;
schema and CMake;
release docs and README.
```

Report-only workers may identify cleanup candidates but do not have an owned write scope by default. If they believe a tiny coordination-scope edit is clearly necessary, they must return it as a finding or mark it as explicit scope expansion. The coordinator decides whether to run another serial foundation commit.

## Coordinator Integration

The coordinator must review every returned worker diff.

Checklist:

```text
1. Check changed files against the worker's owned scope.
2. Compare the worker's per-file coverage ledger with the owned files.
3. Treat missing include/template/runtime headers as incomplete coverage, not as harmless omission.
4. Classify every outside-scope hunk as accepted scope expansion, split-out serial work, or rejected overreach.
5. Read actual hunks, not only the worker summary.
6. Confirm no behavior, algorithm, fallback, thread, lock, or ownership change was smuggled in.
7. Confirm deletion was justified by current business invariants.
8. Confirm renaming improves the mental model.
9. Confirm hot paths did not gain structural performance cost.
10. Confirm the diff did not drop required comments, make comments stale, or reduce detailed-comment coverage.
11. Run the relevant build/tests after each accepted merge when practical.
```

If two workers edit the same file, do not auto-merge. Review whether the overlap means the DAG was wrong. Prefer one accepted patch plus one follow-up task rather than manually weaving two uncertain cleanup diffs.

## Minimal Worker Prompt

```text
You are a cleanup worker in an isolated worktree.

Read the repository rules and cleanup skill first.

Owned files:
<exact scope>

Coordination scope:
<paths outside the owned scope; edits here require explicit scope-expansion reporting>

Scope expansion:
If the smallest natural cleanup must touch an outside file, you may edit it,
but mark it explicitly in the final report and explain why staying local would
make the code worse.

Task:
Perform behavior-preserving auditability cleanup only.

Mandatory order:
1. Decide whether each code element should still exist.
2. Delete or inline redundant elements before polishing them.
3. Rename misleading surviving elements.
4. Then judge whether the module is below, at, or above its abstraction sweet spot.
5. Prefer subtraction: delete, inline, flatten, merge, rename.

Forbidden:
Do not change business logic, algorithms, fallback, threading, locking, ownership, public contracts, schema, build files, or unrelated docs.
If you find a bug, report it separately and do not fix it in this cleanup.
Do not delete explanatory comments or lower comment density. When cleanup moves or rewrites a block, update the nearby comments so the surviving code still explains the same invariant, lifecycle, fallback, phase boundary, or performance reason.

Before returning:
Self-review the diff and report a per-file coverage ledger, changed files, behavior-equivalence rationale, deletion/rename rationale, abstraction sweet spot judgment, comment preservation/synchronization, O3 performance risk, verification commands, and remaining concerns.
```
