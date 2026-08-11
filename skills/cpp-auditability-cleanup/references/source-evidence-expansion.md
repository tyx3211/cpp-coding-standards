# Source-Evidence Expansion

## Purpose

Use this reference when the current audit checklist may be incomplete. The cleanup skill should not only encode problems already noticed in discussion; it should also use real source code to discover new recurring readability and auditability pain.

The question is:

```text
If a human reviewer reads this code without chat history, what recurring pattern will slow them down, make them distrust an invariant, or force unnecessary cross-file jumps?
```

## Human-Reading Perspective

Review from the position of a human who must approve, maintain, and debug the code later. Look for places where the implementation may be functionally correct and performant, but the reader cannot quickly answer:

```text
Who owns this state?
Which object is the authority for this fact?
When does this view expire?
Which stage established this invariant?
Why is this fallback legal?
Why is this helper a separate concept?
Why is this adapter layer not just forwarding?
Can this type be copied, moved, shared, or stored?
What is hot path and what is cold path?
```

## Degree And Engineering Context

Audit findings must include the right cleanup degree. Readability cleanup is not an instruction to wrap every offset read, hide every pointer operation, or abstract every low-level step.

In performance-sensitive C++ code, the most readable form can be direct and explicit:

```text
named offsets plus local bounds check;
small endian-load helpers plus visible raw offsets;
one tight parsing block with a short invariant comment;
direct buffer/span manipulation near the zlib or pcap boundary;
plain switch/offset logic instead of a stack of tiny helpers.
```

This is especially true for:

```text
wire protocol parsing;
fixed-layout message slicing;
buffer and span cursor movement;
compression/inflation state management;
checkpoint/replay code;
hot loops where extra helpers obscure data movement.
```

The cleanup question is therefore:

```text
Would this refactor reduce the reader's mental load in this concrete engineering context, or would it hide the exact bytes, offsets, state transition, or ownership edge that the reader needs to verify?
```

Report over-cleaning risk explicitly. A finding should state whether the recommended action is:

```text
do not change; add a nearby invariant/comment only;
rename constants or locals;
extract a tiny helper;
inline a wrapper;
split a function;
merge types;
document a design boundary;
defer because the direct low-level form is currently clearer.
```

## Discovery Axes Beyond The Base Checklist

Do not limit review to naming, mirror structs, wrappers, fields, guards, and fallbacks. Also look for these classes of source-evidenced problems.

The subsection titles below are internal audit categories. Do not output them naked in user-facing reports or PR notes. Every category must be rewritten into plain-language explanation and paired with a small code-shaped example. If no example can be given, do not promote it into a formal finding.

### Hidden authority split

The same fact appears in several structures, caches, summaries, or logs, but the code does not make clear which one is authoritative and which ones are derived snapshots.

### Temporal coupling

A function is only correct when called after another stage, after a field is populated, after a directory is frozen, or before a buffer is reused, but the type or nearby comment does not expose this ordering.

### Cold-path policy mixed into hot-path flow

Compatibility fallback, diagnostics, rare error construction, or repair policy appears inline in the main hot loop and obscures the common path.

### State machine without local map

The code has phases such as running, finalized, frozen, published, replaying, or draining, but the legal transitions are only inferable by reading several functions.

### Adapter stack without ownership story

Several adapters, variants, readers, sources, or wrappers compose correctly, but the reader cannot tell which layer owns the resource and which layer only borrows.

### Concept boundary leakage

Generic orchestration code knows product facts that should be hidden, or product code knows scheduling details that should remain generic. The opposite can also happen: a concept forces products to implement boilerplate that does not express product truth.

### Over-localized helpers

Helpers are individually logical, but there are so many tiny one-use helpers that a reader cannot keep the stage flow in memory. This differs from meaningless wrappers: each helper may have some logic, yet the overall split may still harm review.

### Under-localized blocks

One function coordinates parsing, validation, state mutation, compression, logging, and error policy. The issue is not line count alone; the issue is that the reader cannot isolate responsibility.

### Misleading strength of names

A name claims stronger semantics than the code enforces, such as confirmed, finalized, immutable, owned, snapshot, strict, recovered, canonical, validated, or thread-safe.

### Type-driven confidence gap

The type shape implies safety, but the invariant is only documented elsewhere or relies on runtime discipline. Examples include a span that looks harmless but is only valid until the next read, or a snapshot that is only frozen after a separate finalization call.

### Performance intent not near the code

A non-obvious design exists for RSS, cache locality, lock avoidance, one-shot compression, checkpoint replay, or range-level locking, but the code near the mechanism does not explain why the complexity exists.

### Exception-unsafe manual thread lifetime

Manual `std::thread` arrays that are spawned first and joined later are audit risks if thread creation or intermediate setup can throw. The issue is not normal hot-path performance; the issue is whether already-created threads are joined during stack unwinding. Prefer the smallest local RAII join guard or a narrow spawn/join helper. Do not introduce a scheduler or thread pool just to solve this boundary.

### Resource identity duplicated across stages

Resource identity comparisons such as input bucket identity, source identity, route identity, active-file identity, or slot identity should have one owner. If the same equality rule appears in multiple stages, future fields can drift. Prefer a narrow inline identity helper near the owner type rather than a broad registry or manifest.

### Mode-dependent nullable pointer bags

Hot-path runtime structs sometimes use nullable pointers because exactly one mode is active. This can be acceptable for performance, but the owner must make the mode invariant obvious. Do not automatically replace this with virtual dispatch, type erasure, or `std::variant` if that would make the hot path heavier or harder to inline.

### Same fact from multiple authorities

A sequence number, timestamp, active-file index, range id, reference asset, or policy status may appear from several sources in one function. This is not only naming debt. The code must make clear which source is authoritative, which is derived, and whether equality is required. Pure renaming is enough only when the authority relation is already obvious.

### Phase-bound object lifecycle

Some objects are constructed in one phase, then bound to runtime assets, then shared read-only by workers. The type may stay the same across phases for performance and API simplicity. If so, the phase transition must be visible near the owner. Do not automatically create a new `BoundXxx` type unless misuse has happened or the current type cannot express the contract.

### Positional boolean state transitions

A state-machine helper with several positional booleans or sentinel values forces the reader to decode side effects at each call site. This often sits near a local abstraction sweet spot: a small transition descriptor or named local variable can help, but splitting into many cross-file helpers can make the state machine less readable.

### Half-initialized public objects

Default constructors or public factories can create objects that look usable but are only inert, testing-only, or concept-placeholder states. If such states are necessary, the type name, constructor name, comment, or guard should make the limited contract visible.

### C handle lifetime across throwing C++ code

C library handles that cross multiple C++ statements capable of throwing should have a local RAII holder or `unique_ptr` with deleter. A one-shot short C call may not need a wrapper; a multi-exit function should not rely on manual frees at each throw site.

### Result accumulator drift

When ordered/sharded modes or product variants aggregate the same result fields by hand in separate branches, future statistics can drift. Prefer a small accumulator or shared accumulation helper. Do not escalate this into a generic telemetry framework unless the project already has one.

### Low-frequency algorithm core over-splitting

A long algorithmic function is not automatically a cleanup target. For interval sweep, range matching, replay planning, or bitmap scanning, contiguous code with strong local names and stage comments may be easier to audit than a chain of tiny helpers. Extract only helpers that name real invariants or isolate true error boundaries.

## Evidence Requirements

Every new category should be backed by source evidence:

```text
file path;
function/type name;
line number when practical;
what the reader must infer;
why the inference is avoidable;
appropriate cleanup degree;
over-cleaning risk;
whether the issue is local cleanup, documentation, naming, type redesign, or architecture-boundary review.
```

Avoid generic style complaints. If the finding cannot be tied to a concrete source location or repeated source pattern, keep it out of the skill.

## Incorporation Rule

When source evidence reveals a new recurring problem:

```text
1. Add it to the narrowest existing reference if it fits.
2. Add a new subsection only when it is a distinct audit axis.
3. Include at least one positive rule and one suspicious symptom.
4. Keep the SKILL.md trigger map concise; put detailed patterns in references.
5. Do not add one-off project trivia unless it generalizes to future AI C++ cleanup.
```

## Prompt For Source-Evidence Expansion

```text
请站在人类代码审查者视角，审计指定 C++ 源码范围，寻找当前 cpp-auditability-cleanup skill 还没有覆盖的可读性/可审计性问题。

不要泛泛谈风格。每个发现必须给：
1. 问题类别；
2. 源码证据路径和行号；
3. 人类读码时具体卡在哪里；
4. 这个问题是否已被现有 skill 覆盖；
5. 如果没有覆盖，建议加入哪条规则；
6. 这是局部清洁、文档补充、命名清洁、类型边界调整，还是架构边界复审；
7. 当前工程情境下建议清洗到什么程度；
8. 是否存在“清洗过度后反而更难审计”的风险。

不要修改文件。
```
