---
name: cpp-auditability-cleanup
description: Use when reviewing or cleaning AI-generated C++ for human auditability issues such as naming debt, deep access chains, mirror structs, duplicated fields, redundant wrappers, redundant guards, silent fallbacks, unclear invariants, or release-prep cleanup after tests already pass.
---

# C++ Auditability Cleanup

## Overview

Use this skill after C++ functionality is implemented and tested, or during focused review of AI-generated C++ that feels hard to audit. The goal is not cosmetic cleanup; the goal is to remove AI-generated structure noise so a human reviewer can see real ownership, lifetime, invariants, stage boundaries, and performance decisions.

This skill complements `cpp-coding-standards`. Load that skill first for baseline C++ rules, then use this skill for periodic cleanup and review-readiness gates.

The central judgment is the module's abstraction sweet spot. Some cleanup is universal and pattern-based, such as removing context-repeating names or one-line forwarding wrappers. Other cleanup is domain-sensitive: a protocol parser, compression checkpoint mechanism, or hot-path buffer cursor may be most readable when it is direct and flat, while a product orchestration layer may be most readable with a small named boundary. The reviewer must decide whether the code is below, at, or above that local abstraction sweet spot.

Before detailed cleanup, run the two highest-priority gates together:

```text
Naming debt:
  Is the current name wrong, misleading, over-specific, context-repeating, or likely to spread into the codebase mental model?

Redundancy:
  Does this type, field, helper, guard, fallback, module, or state have any practical role under the current business invariants?
```

If naming is wrong, rename early. If something is redundant, delete it boldly. Only after the code element has a valid reason to exist should the reviewer tune its shape, comments, helper boundaries, or abstraction level.

## Mandatory Decision Order

The order matters. Do not jump directly to abstraction tuning, comments, helper extraction, or documentation.

```text
0. Preconditions
   The feature already works and the relevant functional tests pass.

1. Existence triage and naming triage
   First decide whether this code element is obviously redundant under current business invariants.
   If it has no practical role, delete or inline it and stop. Do not rename, document, wrap, or polish it.

   For code that will remain, immediately check whether the name is wrong, misleading, over-specific, context-repeating, or spreading the wrong mental model.
   Rename surviving code before helper extraction, comment tuning, abstraction changes, or documentation.

3. Necessity proof
   For code that remains, state what real job it performs:
   behavior, boundary protection, ownership/lifetime, invariant, performance, snapshot/provenance, product/generic separation, misuse prevention, or diagnostics.

4. Cleanup mode
   If the issue is mechanical, apply the pattern rule.
   If the issue is domain-sensitive, judge the local abstraction sweet spot first.

5. Movement direction
   Prefer subtraction: delete, inline, flatten, merge, rename.
   Add structure only when deletion or flattening would lose a real invariant or make review harder.

6. Performance and behavior check
   Cleanup must preserve behavior and must not introduce structural performance regression under O3.
   In hot paths, do not add virtual dispatch, type erasure, locks, atomics, heap allocation, shared_ptr, repeated parsing, repeated allocation, or non-inlined call chains.
   If the O3 impact is uncertain, report the idea and do not implement it without benchmark evidence or owner approval.

7. Comment preservation and synchronization
   Cleanup must not lower the repository's required comment density.
   Do not delete explanatory comments merely because code was shortened, renamed, flattened, or moved.
   If a comment becomes stale after cleanup, rewrite it near the new code shape.
   If a commented block is deleted because the code element is truly redundant, make sure any still-relevant invariant, fallback, performance reason, lifecycle rule, or phase-boundary explanation is preserved at the surviving owner.
   In detailed-comment repositories, code and comments are a single review unit; a cleanup diff that makes comments sparser or less accurate is incomplete.
```

Reports and subagent PRs must preserve this order. A report that starts by proposing a new helper/type before asking whether the old code should exist is not following this skill.

## Plain Language First

Every report must first explain the issue in ordinary engineering language, then use any short technical label. Do not lead with compressed terms such as `authority split`, `mode-dependent pointer bag`, `phase-bound lifecycle`, `bool soup`, or `abstraction sweet spot` unless they are immediately explained.

Required shape for each finding:

```text
Plain-language explanation:
  What would confuse a human reviewer?

Code-shaped example:
  Show a tiny before/after or pseudocode shape.

Technical label:
  Optional short name for the pattern.

Cleanup direction:
  delete / inline / flatten / rename / add tiny comment / leave direct / report only.

Do-not-over-clean note:
  Explain what refactor would make this code worse.
```

Example:

```text
Plain-language explanation:
  This function receives a sequence number as an argument, then creates another sequence number from the encoded output identity. A reviewer cannot tell which one is authoritative or whether they must be equal.

Code-shaped example:
  Emit(input_sequence, observation) {
      identity = BuildIdentity(observation);
      output_sequence = identity.sequence;
  }

Technical label:
  Same fact from multiple sources.

Cleanup direction:
  Rename local variables to input_sequence/output_sequence and add a short equality comment or cold-path check only if the invariant requires it.

Do-not-over-clean note:
  Do not add a new identity framework for this.
```

## When To Use

Use this skill when any of these symptoms appear:

- names repeat file, namespace, class, struct, function, or object context;
- local variables are sentence-like, or deep chains such as `a.b.c.d.Method()` dominate a function;
- many structs have nearly identical fields and are converted by repeated field assignment;
- a new type exists only because a pipeline stage, lifecycle phase, or thread phase changed;
- helpers or wrappers only forward, rename, or wrap one field without a real boundary;
- struct nesting hides rather than clarifies ownership, invariant, or API boundaries;
- fields duplicate cheap derived facts such as size, emptiness, parsed header values, or status flags;
- downstream code repeatedly guards invariants already established upstream;
- fallback branches silently repair internal impossible states;
- a feature is complete and tests pass, but the diff is not yet ready for human review.

Do not use this skill to change algorithms before correctness tests pass. First make the feature work, then run this cleanup as a separate review gate.

## Cleanup Rhythm

There are two cleanup rhythms.

**Naming hygiene is high-frequency.** Public names, file names, namespace names, field names, and function names spread quickly through code and docs. Clean them early and often, especially after adding a stage, core type, concept, public helper, or cross-file symbol.

**Redundancy cleanup is equally high priority.** If a structure exists only because AI generated it, not because the current business invariant needs it, delete it before polishing names, comments, or helper boundaries.

**Structural cleanup is milestone-based.** Mirror structs, redundant fields, redundant guards, fallback policy, and helper boundaries should be reviewed after the feature is tested and before release or human final review. Use `git diff <last-cleanup>..HEAD` to scope the cleanup.

Keep cleanup commits separate from behavior commits whenever practical:

```text
feat: implement ...
test: cover ...
cleanup: improve auditability of ...
review: address findings ...
```

## Required Workflow

1. Confirm the worktree state and identify the comparison base. Prefer a clean checkpoint before mechanical rename or broad cleanup.
2. Follow the mandatory decision order above. In particular:
   - rename early only for code that will remain;
   - delete or inline code with no practical role before applying detailed cleanup rules;
   - never polish redundant code.
3. For the remaining code, classify the task:
   - dataflow comprehension and review roadmap;
   - naming hygiene;
   - mirror type and lifecycle boundary audit;
   - general entropy cleanup before human review.
4. Decide whether the area is pattern-cleanup-friendly or domain-sensitive. Domain-sensitive areas require an abstraction sweet spot judgment before recommending edits.
5. Load the relevant reference files below.
6. Produce a report before large edits. Default to findings and safe refactor suggestions; only edit immediately when the requested scope is narrow and obviously behavior-preserving.
7. Keep behavior-equivalent cleanup separate from semantic changes. If a finding requires algorithm or invariant changes, report it separately.
8. Rebuild and rerun the relevant tests when code changed. For pure documentation or report-only work, state that no build was needed.

## Worker Coverage Is Evidence, Not A Summary

When cleanup is delegated to workers, a module-level summary is not enough. A worker that says "cleaned reader runtime" or "reviewed product layer" has not provided review evidence unless it also names the exact files it inspected and the state of each file.

Naming cleanup must be reviewed at function and small-helper granularity. It is not enough to rename a few public symbols, type names, or file-level concepts and then call the module clean. The worker must inspect local variables, loop variables, temporary state, small helper names, parameter names, repeated context words, and deep access chains inside each owned file. If a file contains real naming debt, the resulting diff should usually touch many small local names, not only one or two high-level declarations.

Do not create churn only to make a diff look large. The point is that real AI-generated naming noise often lives in function bodies. A worker that returns a tiny rename diff for a noisy file must explicitly explain why the local names, helper boundaries, and parameter names were already at the local abstraction sweet spot.

Every delegated cleanup worker must return a file coverage ledger:

```text
CHANGED:
  file path, what changed, why behavior is equivalent.

REVIEWED_NO_CHANGE:
  file path, what was checked, why the existing code is already at the local abstraction sweet spot or why changing it would be over-cleaning.

FINDING_ONLY:
  file path, issue found, why it was not changed in this worker scope.

NOT_PRESENT / OUT_OF_SCOPE:
  expected path or pattern, why no file was present or why it belonged to coordination scope.
```

This ledger must cover both `include/` and `src/` when the module has both sides. Header-only implementation files, template implementation headers, concept headers, and runtime wiring headers are not lower priority than `.cpp` files. In C++ projects, these headers often contain the real orchestration logic, long parameter lists, and local variable noise.

The coordinator must not accept a worker result only from the final prose summary. The coordinator must inspect the actual diff and compare it with the coverage ledger. If a worker only changed familiar `.cpp` files while leaving matching `include/` files unreviewed, the result is incomplete and must be rerun or narrowed honestly.

For high-risk cleanup rounds, especially after a medium-quality pass proved incomplete, prefer high-reasoning review workers or a read-only high audit before accepting more write workers.

## Reference Map

Read only the references needed for the current task.

- `references/review-dataflow.md`: use when reading a large C++ project or asking AI/subagents to explain reachable code. Covers stage packets, top-down plus bounded DFS, review ledger, risk-driven deep dives, and AI prompts.
- `references/naming-hygiene.md`: use for naming debt, long names, local variables, deep access chains, public symbol renames, regular-expression rename safety, and fast subagent naming cleanup.
- `references/mirror-types-lifecycle.md`: use for repeated fields, same-shape structs, borrowed/owning/view boundaries, lifecycle or thread-model type splits, common header/key extraction, and helper-accessor replacement.
- `references/entropy-cleanup-gates.md`: use for release-prep cleanup of wrappers, struct nesting, redundant fields, guards, fallbacks, invariant owners, and diff-based cleanup gates.
- `references/abstraction-sweet-spot.md`: use when deciding whether a module should be flattened, left direct, or given more structure; mandatory for domain-sensitive cleanup recommendations.
- `references/plain-language-examples.md`: use when explaining cleanup findings to humans; every non-obvious audit term must be paired with a concrete code-shaped example.
- `references/source-evidence-expansion.md`: use when the current checklist may be incomplete and the codebase itself should be mined for additional human-review pain patterns.
- `references/subagent-review-prompts.md`: use when delegating this cleanup to builtin subagents or Claude-style subagents and when standardizing report output.
- `references/parallel-worktree-cleanup.md`: use when splitting cleanup across multiple agents or worktrees; covers dependency DAGs, default owned scopes, scope-expansion protocol, worker self-review, and coordinator integration rules.

## Non-Negotiable Review Questions

Every cleanup pass should answer these questions for the touched area:

- Is the name wrong enough to rename now before it spreads further?
- Does this code element have any practical role under current business invariants, or should it be deleted before further polishing?
- What cleanup degree is appropriate for this engineering context, and would additional abstraction make the code harder to audit?
- Is this module below, at, or above its abstraction sweet spot, and what evidence supports that judgment?
- Does each extra word in a name add distinction, audit value, or risk information in the current scope?
- Does each helper or wrapper name a real concept or boundary, rather than only forwarding?
- Does each struct boundary encode real ownership, lifetime, mutability, invariant, thread-safety, API, storage, serialization, or performance-layout differences?
- Is each duplicated field a true authoritative fact, a justified cache/snapshot, or a removable derived value?
- Is each guard at a real boundary, or is it re-checking an invariant already owned upstream?
- Is each fallback an explicit business or compatibility policy with comment and test coverage, or should it become fail-fast?

## Default Output

For report-only cleanup, output:

```text
Findings
Risk level
Plain-language explanation with a concrete example
Safe cleanup suggestions
Changes requiring human approval
Suggested commit split
Verification needed
Cleanup degree and over-cleaning risk
Abstraction sweet spot and O3 performance risk
```

For edited cleanup, output:

```text
Changed scope
Behavior-equivalence rationale
Verification commands and results
Comment preservation and synchronization
Remaining cleanup ledger
```
