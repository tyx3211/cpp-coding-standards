# Mirror Types, Lifecycle Boundaries, And Repeated Fields

## Core Principle

Do not create a new struct merely because a pipeline stage, lifecycle phase, or thread phase changed. Add a type only when it provides real constraint power: ownership, lifetime, mutability, invariant, thread-safety, API boundary, storage boundary, serialization boundary, or performance layout.

Short form:

```text
Do not create types for stages. Create types for constraints.
```

## Why C++ Has More Of This Than GC Languages

C++ code often separates:

```text
borrowed view;
owning object;
internal reusable slot;
frozen snapshot;
thread-local scratch;
resident storage;
transient emitted view.
```

This is normal when handling `std::span`, `std::string_view`, raw packet bytes, buffer reuse, zero-copy parsing, arena/scratch ownership, or cross-thread publication.

GC languages still have DTO/entity/view/cache/projection splits, but they usually do not expose buffer lifetime and ownership as explicitly.

## Same Fields Do Not Automatically Mean Same Type

Fields can be identical while invariants differ:

```text
RawRecord: untrusted input.
ParsedRecord: syntactically parsed.
ValidatedRecord: semantic checks passed.
```

That split is useful if it prevents invalid data from reaching downstream code.

Fields can also be identical while ownership differs:

```text
MessageView: borrowed bytes, cannot escape.
OwnedMessage: owns bytes, can cross stages.
```

That split is useful because type shape communicates ownership.

## When Same-Shape Types Are Suspicious

These are AI-generated over-structuring symptoms:

```text
ParserStageMessage, RecoveryStageMessage, EncoderStageMessage have identical fields and identical contracts.
InputView and ReleasedView are both read-only spans valid only for synchronous consumption.
WorkerThreadMessage and MainThreadMessage are immutable values with no thread-specific state.
Each stage has XxxInput/XxxOutput wrappers containing one message field and no invariant.
Conversions are repeated field-by-field but no ownership, lifetime, or invariant changes.
```

If unifying two types would not allow a real bug, the type split likely has little value.

## Decision Tree

For each same-shape type group, ask:

```text
1. Is ownership different?
2. Is lifetime contract different?
3. Is mutability different?
4. Is invariant different?
5. Is thread-safety or sendability different?
6. Is this an API, storage, serialization, or execution boundary?
7. Is performance layout different?
8. Does this type encode a stable domain concept?
```

If all answers are no, prefer reuse, merge, or deletion.

If only some fields are truly shared domain facts, extract a narrow value object instead of merging everything.

## Borrowed, Owning, And Released Shapes

A typical valid C++ split:

```text
Borrowed slice:
  points into current input buffer; synchronous only.

Owning slot:
  copies raw bytes; can wait, sort, recover, and reuse capacity.

Released view:
  points into owning slot or owning message for immediate downstream consumption.
```

This split is valid only if each type prevents or documents a misuse. If the released view has the same contract as the original borrowed view, it may be better to use one `MessageView` and let construction functions express source.

## Common Header / Key / Identity Extraction

Repeated fields may form a stable domain concept:

```cpp
struct MessageHeaderFields {
    u64 sequence = 0;
    u16 locate = 0;
    u64 exchange_timestamp_nanos = 0;
    char message_type = '\0';
};
```

This is useful when the group is genuinely a message identity/header. It is not useful if it merely reduces a few assignments.

Keep storage and lifecycle fields out of shared headers:

```text
resident offsets;
slot index;
buffer pointer;
window state;
owned vector;
range lock state;
thread-local cache state.
```

Pattern:

```text
common header/key unified;
bytes ownership separated;
view/slot/snapshot types kept only when they enforce real constraints.
```

## Derived Fields Versus Accessors

Many fields are cheap derived facts:

```text
message_type from raw[0];
stock locate from fixed offset;
empty flag from vector.empty();
count from vector.size();
```

Default: derive through an accessor/helper if cheap and not used as a long-lived authoritative fact.

Store the derived field only when:

```text
it is expensive to recompute;
it is used heavily in a hot path;
it is a snapshot of an earlier moment;
it is provenance or trace data;
it drives sorting, indexing, duplicate detection, or recovery;
it is a denormalized cache with a clear invalidation rule;
it makes encoding or correctness materially simpler.
```

Otherwise it is redundant state and can drift.

## Field Movement Audit

Repeated field assignments are not primarily a performance problem when they copy a few scalars. They are an audit problem because they can hide:

```text
fake boundaries;
missed fields;
field drift after schema changes;
unclear ownership conversion;
unnecessary derived state.
```

Classify each field movement:

```text
borrowed view -> owning storage;
owning storage -> borrowed view;
raw -> parsed;
parsed -> validated;
internal -> public;
thread-local -> frozen snapshot;
redundant forwarding.
```

## Action Choices

Use one of these actions:

```text
keep_explicit:
  keep visible field movement because it is a safety-sensitive boundary.

extract_common_value:
  extract Header, Key, Identity, Metadata when it is a stable domain concept.

centralize_conversion:
  use a clearly named helper such as StoreBorrowedMessageIntoSlot or MakeViewFromSlot.

merge_types:
  unify types when fields, contracts, ownership, lifetime, and invariants are the same.

remove_wrapper:
  remove stage/thread/lifecycle wrapper that adds no real contract.

replace_field_with_accessor:
  remove cheap derived field and compute from the authoritative source.
```

## Prompt For Mirror Type Audit

```text
请审查本次实现中是否存在镜像结构和重复字段搬运。

重点不是简单减少代码行数，而是判断这些类型边界是否真实必要。

请输出：
1. 字段高度相似的类型列表。
2. 每组相似类型的差异：
   - ownership 是否不同
   - lifetime 是否不同
   - mutability 是否不同
   - invariant 是否不同
   - 是否跨 API / storage / serialization / execution 边界
   - 是否服务于性能策略，如 buffer reuse、zero-copy、arena、slot
3. 每处逐字段赋值的语义分类：
   - borrowed view -> owning storage
   - owning storage -> borrowed view
   - raw -> parsed
   - parsed -> normalized
   - normalized -> validated
   - internal -> public
   - redundant forwarding
4. 判断是否应该：
   - 保留显式赋值
   - 抽公共 Header / Key / Identity
   - 集中到 conversion helper
   - 合并类型
   - 删除 wrapper
   - 用 accessor/helper 替代冗余字段
5. 对每个建议说明：
   - 是否改变逻辑
   - 是否影响 lifetime safety
   - 是否影响性能
   - 是否影响可审计性
6. 默认不要自动改代码。先输出报告和 safe refactor 方案。
```
