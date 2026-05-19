# Commenting Standard

## Table Of Contents

- Comment mode switches
- General comment synchronization
- Detailed comment mode
- StockMsg detailed-comment specification
- Exception comment and exception-document requirements
- Fallback comment requirements
- Batch execution rules for comment-only work
- Delivery and acceptance criteria
- Sample density reference

## Comment Mode Switches

Default mode is detailed comment mode.

Switch phrases:

- `#详注`: force detailed comment mode for the current request.
- `#简注`: use concise comment mode for the current request.
- `#详注-持续`: keep detailed comment mode across turns until reversed.
- `#简注-持续`: keep concise comment mode across turns until reversed.
- If multiple switch phrases appear in one message, the last one wins.
- If no switch appears, use the default mode: detailed comments.

When the user explicitly asks for detailed code comments, code and comments must be generated and updated together. Never update code while leaving now-stale comments behind.

## General Comment Synchronization

- Treat comments and code as one unit.
- Every diff that changes behavior, state meaning, invariants, fallback behavior, or phase boundaries must update corresponding comments.
- Do not delete comments merely to reduce density. If a comment is stale or misaligned, rewrite it.
- For variables, functions, lambdas, class members, methods, enum values, and struct fields, explain what the thing is for, not just what its type or spelling is.
- For local variables in complex functions, prefer explaining their definition purpose, state role, or performance role.
- For lambdas, always explain purpose, call relationship, and captured external state when the lambda is non-trivial.

## Detailed Comment Mode

Detailed mode aims for code that lets a first-time reviewer reconstruct algorithm flow, state transitions, and failure behavior from the source itself.

Hard requirements:

- Comments should be as close to line-by-line as is natural.
- If line-by-line comments are inappropriate, every 4-5 consecutive effective logic lines should contain at least one explanatory comment.
- Explain why, how state advances, and what failure means. Do not merely translate code literally.
- Avoid empty comments such as "assign value to variable".
- Prefer Chinese comments. Keep English technical terms where source vocabulary requires them, and explain first important occurrences where useful.

## StockMsg Detailed-Comment Specification

The original detailed-comment spec targeted `src/stockmsg_merge.cpp` and is preserved here as a general high-density comment standard for complex C++ data pipelines.

### Target And Boundary

- Goal: raise comments to the level where a reviewer can restate the algorithm and state machine by reading the code.
- Boundary: for comment-only work, only enhance and rearrange comments. Do not change CLI semantics, protocol semantics, or performance policy.
- If code logic must change to make comments truthful, stop and confirm before changing behavior.

### Coverage Objects

Detailed comments should cover:

- global variables;
- struct/class fields, especially state fields, counters, indices, and flags;
- functions and methods;
- lambdas;
- key loops;
- key branches.

### Variable Comments

Every non-trivial variable should explain at least one of:

- which phase or module it serves;
- what state it records and how that state advances;
- why it exists, such as performance, protocol boundary handling, or debug statistics.

### Function Comments

Every function should have a header comment explaining:

- purpose: what it does and does not do;
- input: key semantic inputs, not just parameter names;
- output: return value or produced object semantics;
- state side effects: what state or external objects it modifies;
- failure conditions: which cases exit, throw, or report errors.

If the function may throw a project-defined exception, the header comment must also explain:

- the thrown type;
- the trigger condition;
- whether it is an error signal or a control-flow/orchestration signal;
- the expected catch boundary when that is part of the design.

### Lambda Comments

Every non-trivial lambda should have a comment before definition explaining:

- its responsibility in the current function;
- where it is called in the main flow;
- which captured external state it depends on.

This comment rule coexists with the readability rule that non-trivial lambdas should usually be converted into named helpers. If a lambda must remain because it is a local callback, comment it thoroughly.

### Statement-Level Comments

- Use one leading block comment for several consecutive lines that do one coherent thing.
- Use a dedicated line-before comment when one statement performs key state advancement or invariant checking.
- Do not write low-information literal translations.

## Exception Comment And Exception-Document Requirements

When a module uses exceptions as an established project style, new work may continue that style. The requirement is to make exception behavior explicit rather than implicit.

Required documentation depth:

- Every custom exception type must have a type comment explaining represented condition, payload semantics, and intended catcher layer.
- Every non-trivial throw site should have a nearby leading comment when the reason is not already obvious from the immediately surrounding code.
- Exception-driven restart, rerun, fallback, or orchestration-reset flow must explain cleanup expectation and post-catch state transition.

If a module contains substantial structured exceptions or exception-driven orchestration, maintain a stable exception document alongside code or module docs. That document should list:

- exception types;
- thrower functions;
- catcher functions or layers;
- payload fields;
- side effects, cleanup, retry, or restart semantics.

## Fallback Comment Requirements

Any fallback path must explicitly state:

- that this is fallback;
- the normal main path;
- the trigger condition;
- the cost or risk.

If a key area is now single-path with no fallback, say so where useful to prevent reviewers from assuming a hidden fallback branch exists.

For new or modified fallback/fail-fast points, also follow the exact tags from the readability rules:

```cpp
// [AI_DECISION][FAIL_FAST]: ...
// [AI_DECISION][FALLBACK]: ...
```

## High-Density Modules

For modules analogous to these StockMsg areas, use 2-3x normal comment density:

- input reading, decompression, k-way merge, sparse index;
- global splitter/range initialization and runtime-boundary negotiation;
- writer state machines such as `start/chunk/done/end`;
- emit hot paths that merge, compress, and send protocol commands by partition/bucket.

In such modules, comments must additionally explain:

- protocol invariants;
- when state starts and ends;
- why this advancement strategy is chosen over alternatives.

## Batch Execution For Comment-Only Enhancement

When a task is specifically to enhance detailed comments in a large existing file:

- Process one function/method or one semantic object at a time where practical.
- Use semantic chunks around 300 lines; exceeding 330 lines is discouraged.
- Each chunk must end at a clear semantic boundary such as a function end.
- After each round, run the build check appropriate for the project. In the current StockMsg project spec, that check is `cmake --build --preset build-release`.
- Do not jump around between distant regions without a reason.

## Per-Round Delivery For Comment-Only Work

After each comment-enhancement round, report:

- processed file and line range, using post-edit line numbers;
- 3-8 highlights of added or corrected comments;
- whether fallback descriptions were added or corrected;
- build result and reason if it failed.

## Acceptance Criteria

Final detailed-comment work should satisfy:

- all functions have function-header comments;
- key variables have definition-purpose comments;
- important flows can be restated from in-code comments without relying on external docs;
- fallback paths, if present, are marked with triggers and semantics;
- terminology remains consistent with repository docs, such as `bucket`, `partition`, `run`, `slice`, and `start/chunk/done/end` in StockMsg-like code.

## Forbidden Comment Behaviors

- Do not write repetitive low-information comments just to look detailed.
- Do not introduce descriptions inconsistent with current code behavior.
- Do not mix behavior refactoring or performance changes into a comment-only task.

## Sample Density Reference

The AGENTS.md path `stockmsg-merge-tool/src/stockmsg_merge.cpp` is stale in the current workspace. The available high-density reference source is:

```text
/home/tyx/hdfs-learning/stockmsg-merge-tool-baseline/src/stockmsg_merge.cpp
```

Its approximate measured density is 2847 code lines and 1078 comment-like lines. Use it as a style-density reference, not as a source file that must be copied. Its comments commonly use patterns such as:

- top-level execution directory and strong assumptions;
- enum and option field semantic explanations;
- function comments with purpose/input/output/failure strategy;
- local state comments for filtering, buffer sizing, retry, fallback statistics, and protocol state;
- direct failure comments before `exit` paths;
- explicit mention of fallback counters or single-path behavior.
