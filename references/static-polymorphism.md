# Static Polymorphism

## Table Of Contents

- Core stance
- Three allowed polymorphism forms
- `concept + template`
- Capability branching
- `std::variant + std::visit(overloaded{...})`
- Callable injection
- Prohibited core-path designs
- Downstream extension rules
- Dynamic boundary rules
- Decision tree
- Minimal template

## Core Stance

For high-performance C++ core paths in this workspace, do not use `virtual`, abstract base classes, or base-class pointers/references as the default polymorphism design.

Prefer composition over inheritance. Inheritance is a narrow exception reserved for thin external-adapter boundaries or custom exception types, not the default internal modeling tool.

Default engineering reality is a closed set in one repository or one build, not an open plugin system.

Preferred forms:

1. `concept + template`;
2. `std::variant + std::visit(overloaded{...})`;
3. callable/lambda injection constrained by `concept`.

If compile-time capability branching is needed, `concept` must be the capability-expression entry point. Prefer constrained overloads; use `if constexpr` only for small local differences.

Do not use old-style SFINAE, `enable_if`, template-specialization tricks, or detection-idiom machinery as the main capability model.

## Design Philosophy

Most high-performance programs need one of these:

- runtime selection among known implementations;
- algorithms depending only on capabilities;
- implementation sets enumerable in the current build;
- hot paths that benefit from static information and inlining.

These are closed-world problems, not open object hierarchies. Do not model a closed set as an abstract base class hierarchy just to look extensible.

Static high-performance libraries and open dynamic object systems are different products. They may share semantics, concrete implementation, tests, and algorithm logic, but they should not be forced into the same abstraction boundary.

Whoever needs an open world should pay the dynamic-dispatch/type-erasure cost at the boundary where they need it.

## Scheme A: `concept + template`

Use this when an algorithm depends on a capability rather than a concrete type.

```cpp
#include <concepts>
#include <cstddef>
#include <span>

template <typename T>
concept Reader = requires(T& r, std::span<std::byte> buf) {
    { r.read(buf) } -> std::same_as<std::size_t>;
};

template <Reader R>
std::size_t parse_impl(R& reader) {
    std::byte header[64];
    return reader.read(std::span<std::byte>{header, sizeof(header)});
}
```

Rules:

- Core algorithms that only require a capability must prefer `concept` plus a template function/class over abstract base interfaces.
- A `concept` must name a capability directly, such as `Reader`, `Writer`, `MessageSink`, or `PacketParser`.
- Avoid vague or process-only names.
- Static polymorphism implementation entry names should be clearly marked as the core implementation. Preserve the source document's `xxx_impl` convention, such as `parse_impl`, when applying this static-polymorphism pattern unless an existing project has a stronger local convention.

## Capability Branching

When different compile-time capabilities require different paths, keep `concept` as the main expression mechanism.

Priority:

1. constrained overloads;
2. `if constexpr (Concept<T>)`;
3. traits only as small auxiliary metadata, not the main entry.

Prefer constrained overloads when the implementation bodies are substantially different:

```cpp
template <typename T>
concept ZeroCopyReader = requires(T& r) {
    { r.read_zero_copy() };
};

template <typename T>
concept BufferedReader = requires(T& r, std::span<std::byte> buf) {
    { r.read(buf) } -> std::same_as<std::size_t>;
};

template <ZeroCopyReader R>
void parse_impl(R& reader) {
    reader.read_zero_copy();
}

template <BufferedReader R>
void parse_impl(R& reader) {
    std::byte tmp[256];
    reader.read(std::span<std::byte>{tmp, sizeof(tmp)});
}
```

Use `if constexpr` only when the main body is the same and only small local operations differ.

## Scheme B: `std::variant + std::visit(overloaded{...})`

Use this when runtime selects one type from a finite set known in the current build.

Unified helper:

```cpp
template <class... Ts>
struct overloaded : Ts... {
    using Ts::operator()...;
};

template <class... Ts>
overloaded(Ts...) -> overloaded<Ts...>;
```

Standard shape:

```cpp
using ReaderVariant = std::variant<FileReader, BufferReader>;

std::size_t parse_runtime(ReaderVariant& reader) {
    return std::visit(
        overloaded{
            [](FileReader& r) -> std::size_t { return parse_impl(r); },
            [](BufferReader& r) -> std::size_t { return parse_impl(r); },
        },
        reader);
}
```

Rules:

- Write visits as `std::visit(overloaded{...}, variant)` as the project style.
- Do not use a single generic lambda as the default project style for closed-set dispatch.
- `visit` may only do thin dispatch, forwarding to the static core, or very small glue code.
- Do not put complex business logic directly inside `visit`.
- `variant` is only for closed sets. If the type set is not enumerable in the current build, do not pretend `variant` solves open extension.

## Scheme C: Callable Injection

Use callable/lambda injection when the variation point is local and one-off.

```cpp
template <typename F>
concept MessageHandler = requires(F&& f, int msg) {
    { f(msg) };
};

template <MessageHandler F>
void ForEachMessage(F&& on_message) {
    for (int i = 0; i < 10; ++i) {
        on_message(i);
    }
}
```

Rules:

- Prefer callable/lambda for one-time, small-scope local behavior injection.
- Do not introduce an abstract object type for a local behavior extension point.
- Still obey general lambda readability rules: non-trivial lambdas should become named helpers unless the callback shape is truly required.

## Prohibited Core-Path Defaults

In core paths, default-prohibit:

- `virtual`;
- abstract base class hierarchies;
- runtime base-class pointer/reference as the main abstraction;
- open object models for closed-set problems;
- old SFINAE-style capability dispatch;
- traits as the main capability entry;
- business logic piled into `std::visit`;
- refactoring a static/variant design into `virtual` merely for possible downstream extension.

Traits may exist as small auxiliary metadata. They must not become the main capability expression or branching entry.

## Downstream Extension Rules

If the library already uses `std::variant + std::visit(overloaded{...})` and the semantics are closed-set, do not degrade that layer into `virtual` because downstream wants more types.

The library's `variant` is a design declaration:

- modeling boundary;
- openness boundary;
- optimization boundary;
- performance boundary.

If downstream also has a closed set, downstream should:

- reuse the library's `concept + template` core;
- define a larger downstream-owned `variant`;
- `visit(overloaded{...})` in downstream code;
- forward library-owned types to library static implementations and downstream types to downstream implementations.

The library should expose the template core whenever possible:

```cpp
template <Reader R>
ParseResult parse_impl(R& reader);
```

Do not expose only the library's runtime wrapper:

```cpp
ParseResult parse_runtime(LibraryVariant& reader);
```

Rules:

- If downstream extension is still closed-set extension, downstream owns the larger variant.
- A library runtime variant is a convenience wrapper, not the sole extension entry.
- The template static core is the real reusable core.

## Dynamic Boundary Rules

If downstream truly needs runtime-unknown extension, plugin-like objects, or full dynamic dispatch, then static type information ends at that boundary.

Once code uses type erasure, `virtual`, or a `dyn`-style boundary:

- templates no longer see the original concrete type;
- constrained overloads and `if constexpr` based on the original type stop there;
- deep monomorphization and type-specific optimization stop there.

Open-world needs should remain in an outer adapter layer. Do not let them contaminate the static core.

If a dynamic version is necessary, treat it as a derivative artifact:

- hand-written wrapper;
- type-erasure layer;
- generated facade;
- AI-translated dynamic companion based on source and constraints.

Long-term direction: maintain one static high-performance source of truth, then derive dynamic companion layers when needed.

## Decision Tree

- Algorithm only requires a capability: use `concept + template`.
- Different compile-time capabilities need different paths: use constrained overloads first; use `if constexpr (Concept<T>)` only for small local differences.
- Runtime selects among finite known types: use `std::variant + std::visit(overloaded{...})`, with `visit` only forwarding to template/static core.
- Variation is local behavior injection: use callable/lambda with concept constraints.
- Downstream wants more known types: downstream defines a larger `variant` and forwards to the library static core.
- Downstream needs runtime-unknown types: downstream owns a dynamic wrapper or derivative dynamic interface; do not alter the static core.

## Minimal Template

```cpp
#include <concepts>
#include <cstddef>
#include <span>
#include <variant>

template <class... Ts>
struct overloaded : Ts... {
    using Ts::operator()...;
};

template <class... Ts>
overloaded(Ts...) -> overloaded<Ts...>;

template <typename T>
concept Reader = requires(T& r, std::span<std::byte> buf) {
    { r.read(buf) } -> std::same_as<std::size_t>;
};

template <typename T>
concept ZeroCopyReader = requires(T& r) {
    { r.read_zero_copy() };
};

template <ZeroCopyReader R>
std::size_t parse_impl(R& reader) {
    return reader.read_zero_copy();
}

template <Reader R>
std::size_t parse_impl(R& reader) {
    std::byte tmp[256];
    return reader.read(std::span<std::byte>{tmp, sizeof(tmp)});
}

struct FileReader {
    std::size_t read(std::span<std::byte>) { return 1; }
};

struct MmapReader {
    std::size_t read_zero_copy() { return 2; }
};

using ReaderVariant = std::variant<FileReader, MmapReader>;

std::size_t parse_runtime(ReaderVariant& reader) {
    return std::visit(
        overloaded{
            [](FileReader& r) -> std::size_t { return parse_impl(r); },
            [](MmapReader& r) -> std::size_t { return parse_impl(r); },
        },
        reader);
}
```

One-sentence rule: the core library maintains the static high-performance source of truth; use `concept + template` for capability abstraction, `variant` for closed-set runtime selection, callable for local behavior, and make open-world users pay dynamic cost outside the core.
