# Naming Hygiene

## Core Principle

Naming debt is contagious. A wrong public name spreads into call sites, headers, build files, tests, docs, and the human mental model. Clean naming debt more frequently than structural debt.

The target is not short names. The target is non-redundant names:

```text
Keep words that add distinction, audit value, state, ownership, lifetime, or risk information in the current scope.
Remove words already provided by file, namespace, class, function, object, or local context.
```

Naming cleanup is a top-priority gate, at the same level as redundancy deletion. If a name is misleading or spreading the wrong mental model, fix it before polishing implementation details. A bad name can make later cleanup preserve the wrong abstraction.

## Long Names Are Not Automatically Bad

Large C++ projects naturally have long public type names, enum alternatives, dataflow result names, diagnostics, configuration, and protocol concepts. C++ also adds type noise through `std::vector`, `std::variant`, `std::optional`, and nested templates.

What should be controlled:

```text
AI sentence-like names;
field names repeating their owner type;
method names repeating their class or namespace;
local variables repeating the full source path;
deep access chains without local aliases;
helper names that describe implementation steps instead of concepts.
```

## Scope Controls Name Length

Use this formula:

```text
local name explicitness is proportional to scope length, number of similar objects, and state risk.
```

Very short names are acceptable only in tiny scopes:

```cpp
for (usize i = 0; i < records.size(); ++i) { ... }
auto it = index.find(key);
```

Single-word names are good for local primary objects:

```cpp
const auto& input = request.input;
const auto& config = context.config;
const auto& records = result.records;
const auto& diagnostics = result.diagnostics;
```

Two or three words are needed when state or source must be distinguished:

```cpp
const auto& raw_records = input.records;
const auto& normalized_records = normalizer.Normalize(raw_records);
const auto& validation_failures = validator.Check(normalized_records);
```

More than three semantic words in a local variable is a review trigger. It is not automatically wrong, but it must justify the added distinction.

## Words Usually Worth Keeping

These often carry audit-critical state or risk:

```text
raw, parsed, normalized, validated, filtered, sorted, deduplicated,
owned, borrowed, mutable, cached, pending, committed, failed, recovered,
primary, backup, frozen, resident, snapshot, external, internal.
```

Do not shorten away state transitions when multiple versions coexist.

## Words Often Worth Removing

Remove these when the current owner already supplies them:

```text
stage, execution, result, context, pipeline, validation, normalization, record, message
```

This is context-dependent. `validation_failures` can be useful when both parse failures and validation failures exist. `validation_stage_validation_failures` is usually noise inside `ValidationStage`.

## Public Types, Fields, Methods

Public type names may be long if they name real domain concepts:

```cpp
StageExecutionDiagnostics
ChannelSequenceRecoveryWindow
ValidatedReferenceSnapshot
```

Fields should not repeat the owner:

```cpp
struct StageExecutionDiagnostics {
    std::vector<ValidationFailure> failures;
    bool has_fatal_error = false;
};
```

Avoid:

```cpp
struct StageExecutionDiagnostics {
    std::vector<ValidationFailure> stage_execution_diagnostics_failures;
};
```

Methods should not repeat the class or namespace:

```cpp
class ChannelSequenceRecoveryWindow {
 public:
    void InsertMessage(...);
    ReleasedMessages ReleaseContiguousMessages();
};
```

Avoid:

```cpp
InsertMessageIntoChannelSequenceRecoveryWindow(...)
ReleaseContiguousMessagesFromChannelSequenceRecoveryWindow(...)
```

## Deep Access Chains

Deep chains are usually worse than long function names:

```cpp
context.normalization_stage_result.validation_diagnostics.has_fatal_error
```

Prefer local aliases:

```cpp
const auto& norm = context.normalization_stage_result;
const auto& diagnostics = norm.validation_diagnostics;

if (diagnostics.has_fatal_error) {
    ...
}
```

Use `const auto&` for stable lvalue references. Do not bind `const auto&` to function results blindly when ownership, view lifetime, or move semantics are unclear. For returned objects, `auto value = MakeValue();` is often safer and clearer.

## Complex Template Noise

Hide repeated complex STL types behind meaningful aliases:

```cpp
using RecordEvent = std::variant<ParsedRecord, InvalidRecord, SkippedRecord>;
using RecordEvents = std::vector<RecordEvent>;
```

Do not invent aliases for one-off obvious types.

## Rename Strategy

Prefer symbol-aware rename for public C++ symbols:

```text
clangd rename, clang-rename, IDE rename symbol
```

Defensive regular-expression replacement is acceptable when all conditions hold:

```text
the old name is long and unique;
the concept is global and unambiguous;
the worktree is checkpointed first;
the regex uses token boundaries or exact include paths;
git diff is manually reviewed;
build and tests pass afterward.
```

Do not regex-replace short or generic names such as `result`, `state`, `message`, `record`, `slot`, `context`, or `config`.

Use `git mv` for file renames and audit:

```text
include paths;
CMake or build files;
namespace names;
tests;
docs;
scripts.
```

## Suggested Commit Split

Keep naming cleanup separable:

```text
rename(module): clarify public recovery concepts
cleanup(module): remove redundant owner prefixes from fields
cleanup(module): simplify local aliases and deep chains
cleanup(module): align helper names with ownership boundaries
```

## Naming Hygiene Gate

Run this gate after adding a public type, stage, cross-file helper, or before human review:

```text
Does the name repeat file/namespace/class/function/object context?
Does the name describe a real concept or only implementation steps?
Does a shorter name lose state, ownership, lifetime, or risk information?
Does a longer name add real audit value?
Are the same concepts named consistently across files?
Are local variables named by current role rather than full source path?
Are public names stable enough to propagate?
```
