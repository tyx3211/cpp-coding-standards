# Abstraction Sweet Spot

## Purpose

Use this reference when cleanup is not mechanically obvious. Every module has a local abstraction sweet spot: the amount of naming, helper extraction, type separation, flattening, comments, and explicit state that makes human review easiest for that module's actual engineering constraints.

The right cleanup is not always "more abstraction" and not always "less abstraction". The right cleanup moves code toward the local sweet spot.

## Three Positions

Classify the current code before recommending changes.

```text
Below the sweet spot:
  Too much raw detail is repeated or scattered.
  The reader cannot see the domain rule, ownership boundary, invariant, or policy.
  A small helper, value object, local comment, or named transition may reduce mental load.

At the sweet spot:
  The code exposes the right amount of raw detail.
  Domain facts, offsets, lifetimes, hot-path operations, and invariants are visible where needed.
  Additional abstraction would mostly add jumps or hide facts.

Above the sweet spot:
  There are too many wrappers, mirror types, forwarding helpers, single-field structs, strategy objects, adapters, or renamed copies.
  The reader must jump around to reconstruct a simple rule.
  Cleanup should be deletion, flattening, inlining, merging, or renaming.
```

## Pattern-Friendly Versus Domain-Sensitive Cleanup

Some findings are usually pattern-friendly:

```text
field repeats owner type name;
method repeats class name;
one-line wrapper only forwards;
local variable repeats full source path;
same cheap fact stored twice with no cache rule;
silent fallback hides impossible internal state.
```

These can often be cleaned by rule.

Other findings are domain-sensitive:

```text
fixed protocol offset parsing;
hot path byte slicing;
zlib/zstd state handling;
checkpoint and replay logic;
range-level locking;
active-file lazy synchronization;
concept boundary between generic and product code;
wire schema builder code;
low-level C handle lifetime;
fallback policy for legacy data.
```

These require a sweet spot judgment. A refactor that improves one module may harm another.

## Direct Low-Level Code Can Be The Sweet Spot

In high-performance bottom-layer code, the most readable form may be direct:

```text
one local block with visible offset constants;
inline endian loads near bounds checks;
direct span/cursor movement;
explicit switch over protocol message type;
small local RAII holder for a C handle;
short invariant comment instead of another type.
```

For these modules, over-cleaning risk is high. A helper per field can make protocol review worse because the reviewer must jump away from the layout.

## Under-Abstracted Symptoms

The code may be below the sweet spot when:

```text
the same multi-step rule is duplicated in several locations;
an invariant is only implicit and repeatedly rediscovered;
a state transition is encoded as several positional booleans;
several branches hand-accumulate the same result fields;
manual thread arrays lack an exception-safe join boundary;
several files independently implement the same identity comparison;
an error/fallback policy is spread across distant files;
ownership handoff requires reading several assignments and comments;
two modules independently maintain the same policy table;
the caller must know low-level details that should belong to the callee.
```

Appropriate movement may be:

```text
introduce a narrow named helper;
replace positional booleans with a local transition object;
extract a small domain value object;
add a local layout/invariant comment;
centralize a duplicated policy;
centralize an identity comparison near the owner type;
add a local RAII holder for multi-exit C/thread lifetime;
rename a function to expose its real contract.
```

## Over-Abstracted Symptoms

The code may be above the sweet spot when:

```text
wrappers only rename or forward;
stage/thread/lifecycle types have the same fields and same contract;
helper chains hide a simple offset read or branch;
single-field structs add no invariant;
concepts force product boilerplate that only calls common code;
adapter layers obscure ownership rather than clarifying it;
diagnostic/state/result types exist for a rare path but dominate common path reading.
product or mode abstractions make a direct cold-path branch harder to audit.
```

Appropriate movement may be:

```text
inline a helper;
merge same-contract types;
flatten a wrapper struct;
delete derived fields;
remove redundant adapter layer;
replace a type with a local alias or comment;
keep direct offset parsing and only name constants.
```

## Required Finding Format

For domain-sensitive findings, report:

```text
Current position:
  below / at / above sweet spot

Evidence:
  file:line and concrete reading burden

Recommended movement:
  add structure / remove structure / rename only / comment only / leave unchanged

Degree:
  exact smallest change that moves toward the sweet spot

O3 performance risk:
  none expected / hot path unknown / possible structural regression

Over-cleaning risk:
  what would make the code worse
```

## Performance Constraint

Behavior-preserving cleanup must not introduce structural performance regressions under optimized builds. For high-performance C++ this means:

```text
do not add virtual dispatch or type erasure in hot paths;
do not add shared_ptr/reference counting in hot paths;
do not add locks/atomics to local fast paths;
do not add repeated parsing/allocation/synchronization;
do not turn direct byte access into non-inlined call chains without a reason;
do not pessimize cache locality or buffer reuse;
do not split hot loops into shapes that the compiler cannot inline or optimize.
```

If performance impact is uncertain, report the cleanup idea but do not implement it without benchmark or owner approval.

## Prompt

```text
请按“抽象甜蜜点”审计这段 C++。

不要默认更多 helper/type 就更可读，也不要默认全部展平就更可读。请判断当前模块处在：
- 抽象不足；
- 抽象刚好；
- 抽象过度。

每个发现必须说明：
1. 证据路径和行号；
2. 人类读码卡点；
3. 为什么这是低于/处于/高于该模块的抽象甜蜜点；
4. 建议移动方向：加一点结构、删结构、展平、inline、命名清洗、注释即可、或保持不动；
5. 最小改动范围；
6. O3 优化下是否可能有结构化性能回退；
7. 如果过度清洗，会怎样让代码更难审计。
```
