# Human-Review Readiness Cleanup Gates

## Purpose

Run this gate after functionality and tests are complete, before human final review, merge, or release. The goal is to remove AI-generated entropy: abstractions, fields, guards, fallbacks, and wrappers that look professional but do not improve correctness, performance, or auditability.

The first question is not "how can this be made prettier". The first question is "does this need to exist".

If the answer is no, delete it. Do not rename, document, wrap, or polish redundant code.

## Scope From Git Diff

Use:

```bash
git diff <last-cleanup>..HEAD
```

Do not inspect only changed lines. Expand to:

```text
changed lines
  -> changed functions
  -> changed types
  -> affected conversion boundaries
  -> affected invariants
  -> affected tests and docs
```

Feature implementation and cleanup should be separate commits when practical.

## Existence-First Redundancy Audit

Before applying detailed rules, ask whether the code element has any practical role under the current business invariants.

This audit happens before wrapper, struct, field, guard, fallback, and abstraction-sweet-spot analysis. If the element has no practical role, delete or inline it and stop analyzing that element. Do not make redundant code prettier.

Audit:

```text
module;
file;
type;
field;
helper;
adapter;
guard;
fallback;
cache;
state enum;
diagnostic path;
configuration option;
concept function.
```

Keep it only if it does at least one real job:

```text
implements required behavior;
protects an external boundary;
encodes ownership or lifetime;
encodes a real invariant;
supports a measured or obvious hot-path performance need;
captures a necessary snapshot/provenance fact;
separates product truth from generic orchestration;
prevents a realistic misuse;
keeps a domain rule in one place;
provides useful diagnostics for a real failure mode.
```

Delete or inline it when:

```text
the current business invariant makes it unreachable;
it only exists for an old stage design;
it only forwards to another function;
it only stores a cheap derived fact;
it only repeats a field already owned elsewhere;
it only wraps one field with no invariant;
it only performs fallback for an impossible internal state;
it only satisfies an old concept that no longer needs the ability.
```

Be bold about deletion. Git history protects the old version, and cleanup PRs are reviewed after self-review and main-agent review. Do not preserve redundant code merely because it looks structured.

If deletion exposes a real bug, do not hide the bug inside cleanup. Report it separately unless explicitly assigned to fix bugs.

Decision order for each element:

```text
1. Will this element remain?
   no  -> delete/inline, then stop.
   yes -> continue.

2. Is its name wrong?
   yes -> rename before deeper cleanup.
   no  -> continue.

3. Is its shape too abstract, too flat, or about right?
   decide using abstraction sweet spot.

4. What is the smallest behavior-preserving movement?
   delete / inline / flatten / merge / rename / comment / leave direct / add tiny structure.
```

## Wrapper Audit

List new or modified helper/wrapper functions.

Keep a wrapper only if it:

```text
names a real domain concept;
encapsulates a real rule;
isolates ownership or lifetime;
isolates API, concept, adapter, serialization, or unsafe/low-level boundary;
serves as a useful test seam;
separates hot path from cold path;
centralizes a complex or fragile rule;
makes the caller read like a clear stage flow.
```

Suspicious wrappers:

```text
only call another function;
only rename another function;
only extract one field;
exist because the patch wanted one more layer;
hide a branch that the caller should see;
force readers to jump without gaining a concept.
```

Action:

```text
keep, inline, rename, merge with caller, split because it hides too much.
```

## Thread Lifetime Audit

Manual thread orchestration must be exception-safe.

Audit any function that:

```text
creates several std::thread objects;
stores them in a vector;
performs setup between spawn and join;
joins at the end manually.
```

Question:

```text
If thread creation or later setup throws, will already-created threads be joined before destruction?
```

Preferred cleanup:

```text
small local join guard;
narrow helper that owns spawn/join;
no broad scheduler/thread-pool redesign unless already needed.
```

This is normally not a hot-path performance issue. It is a failure-path lifetime issue.

## Struct Nesting Audit

Nested structs or wrapper structs must have a boundary:

```text
independent invariant;
independent lifetime;
independent ownership;
independent API or serialization boundary;
independent concurrency rule;
independent visibility or privacy rule;
stable domain concept;
independent construction or test value.
```

Suspicious nesting:

```text
single-field wrappers without contract;
Payload inside Result inside Output where each layer has no separate invariant;
InternalState/Data/Wrapper layers that only rename the same group;
stage wrappers around an already meaningful message type.
```

Action:

```text
keep nested, flatten, rename, make private/internal, extract a real domain value object.
```

## Redundant Field Audit

One fact should have one authoritative source.

Suspicious fields:

```text
record_count == records.size();
has_records == !records.empty();
message_type copied from raw[0] everywhere;
is_valid duplicates a validated type invariant;
range_id stored when always cheap and unambiguous from sequence and catalog.
```

Keep redundant or precomputed fields only when:

```text
computation is expensive;
hot path access is frequent and measured or obvious;
the value is a snapshot of a past moment;
it records provenance or original input fact;
it powers sorting, indexing, duplicate detection, or recovery;
it is a denormalized cache with a clear invalidation rule;
it materially simplifies safe encoding or avoids repeated parse in a hot path.
```

Action:

```text
remove field and add method/accessor;
keep with invariant comment;
keep as cached value with invalidation rule;
rename as snapshot/precomputed/cached when that is the real contract.
```

## Authority Source Audit

When the same domain fact appears from multiple sources, classify it before cleanup:

```text
authoritative source;
derived source;
snapshot source;
diagnostic copy;
cache.
```

Examples:

```text
input bucket identity;
active-file index;
channel sequence;
range id;
reference asset pointer;
message support status.
```

If two sources must agree, decide whether to:

```text
rename locals to expose source;
remove one source;
centralize comparison near the owner;
add debug/fail-fast check at a cold boundary;
document why both sources can differ.
```

Do not hide source conflicts by adding another wrapper layer.

## Guard Audit

Boundary validation is good. Repeated doubt inside a validated pipeline is noise.

Keep guards at:

```text
external input;
file/network parsing;
user configuration;
deserialization;
cross-thread message boundary;
public API boundary;
test construction entry.
```

Inside core pipeline stages, consume established invariants. Do not repeatedly check and recover from impossible states.

Classify guards:

```text
boundary validation: keep;
internal impossible state: assert/CHECK/fail-fast or internal error;
duplicate guard: remove;
unclear invariant: identify owner stage and document.
```

## Bool Soup And State Transition Audit

State-machine helpers with several positional booleans or sentinel arguments are review hazards:

```cpp
Pop(..., true, false, 0, std::nullopt, true);
```

Do not automatically split the state machine into many helpers. First ask whether the current module is above or below its abstraction sweet spot.

Preferred cleanup degrees:

```text
rename local booleans at call site;
use a tiny local transition descriptor;
split only if each branch names a real transition;
leave direct if the helper is hot and comments already make the transition clear.
```

## Fallback Audit

Fallback is allowed only as explicit policy:

```text
business compatibility;
legacy data compatibility;
external system recovery;
documented quality degradation.
```

Required for fallback:

```text
comment explaining why fallback is legal;
diagnostic/log/metric where useful;
test coverage;
no masking of upstream invariant bugs.
```

Silent fallback for internal impossible state should become fail-fast.

Avoid:

```cpp
if (timestamp == 0) {
    timestamp = Now();
}
```

unless it is explicitly documented product behavior.

## Half-Initialized Object Audit

Public default constructors and factories should not create objects that look operational but lack required runtime context.

Acceptable cases:

```text
inert test object;
concept placeholder;
explicit empty state with guarded methods.
```

Required cleanup:

```text
constructor/factory name or comment explains limited state;
methods fail-fast or no-op only where policy is explicit;
formal runtime path uses the fully initialized constructor/factory.
```

## Invariant Owner Rule

Every important invariant needs an owner stage.

For each invariant, record:

```text
owner stage;
established at;
consumed by;
checked at boundary;
assumed internally;
debug assertion or fail-fast point if violated.
```

Example:

```text
Invariant:
  released sequence is monotonic after recovery window.

Owner:
  recovery window.

Consumed by:
  encoder and output emitter.

Internal policy:
  downstream does not re-sort or fallback.
  debug CHECK is acceptable; silent fallback is not.
```

## Human-Review Readiness Prompt

```text
请基于 git diff <last-cleanup>..HEAD，对本次变更做 Human-Review Readiness Cleanup 审查。

注意：功能测试已经通过。目标不是改变业务逻辑，而是降低人类代码评审成本。

强制顺序：
0. 每个发现先判断代码元素是否还有实用意义。
   没有实用意义就建议删除、inline、合并或展平，不要先抽 Header/Key/Identity、conversion helper、manifest、状态机类或诊断框架。
1. 只有确认代码应该保留后，才讨论命名、helper、类型边界、注释和抽象甜蜜点。

重点审查：

1. 无意义函数 wrapper
   - 是否只是转发？
   - 是否只是换名字？
   - inline 后是否更清楚？
   - 是否真的承载领域概念、生命周期边界、API 边界或测试 seam？

2. 无意义结构体嵌套
   - 是否有真实 ownership / lifetime / invariant / API boundary？
   - 是否只是单字段包裹或镜像包装？
   - 是否应该展平？

3. 无意义多余字段
   - 字段是否可以由其他字段 cheap 推导？
   - 是否是 hot path precomputed value？
   - 是否是 snapshot/provenance/cache？
   - 是否有 invalidation rule？
   - 是否应该改成 method/helper？

4. 重复 guard
   - 上游 stage 是否已经建立 invariant？
   - 当前 guard 是边界校验、debug assert，还是冗余防御？
   - 下游是否应该直接消费 invariant？

5. 无意义 fallback
   - fallback 是否是明确业务策略？
   - 是否有注释、日志、diagnostic、测试？
   - 是否只是掩盖内部 bug？
   - 是否应该改成 fail-fast？

6. 镜像结构和字段搬运
   - 这些类型/字段是否还需要存在？
   - 是否可以直接删除、合并或展平？
   - 类型边界是否对应真实生命周期/ownership/invariant？
   - 只有确认不能删除/合并后，才讨论是否需要抽 Header/Key/Identity 或集中转换。

输出：
- Findings
- Risk level
- Safe cleanup suggestions
- Changes requiring human approval
- Suggested commits

默认不要大改业务逻辑。
默认不要做大规模重构。
优先提出局部、等价、可回滚的清洁方案。
```
