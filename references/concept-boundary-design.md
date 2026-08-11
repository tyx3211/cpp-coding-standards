# Concept Boundary Design

## Table Of Contents

- Scope
- Admission gate
- Capability surface rules
- Root type and associated types
- Ownership and lifetime
- Product and generic boundaries
- Performance and dispatch
- Anti-patterns
- Review checklist

## Scope

Use this reference when a C++ `concept` defines a reusable algorithm boundary, a product/profile interface, or a boundary between
generic orchestration and concrete implementations. Read `static-polymorphism.md` first for the general choice among concepts,
variants, callable injection, and dynamic dispatch.

The goal is not to maximize compile-time abstraction. The goal is to expose the smallest stable capability set that a real
generic consumer needs while keeping ownership, lifetime, product-private state, and hot-path cost auditable.

## Admission Gate

Add a concept only when all of these are true:

1. At least two real types share one non-trivial algorithm, or the shared owner already has independently tested multi-type use.
2. The algorithm depends on a stable capability boundary that can be expressed with a small set of associated types and direct
   expressions.
3. Static dispatch removes a meaningful runtime boundary, prevents duplicated algorithms from drifting, or gives a cross-module
   API a clearer compile-time contract.
4. The concept is easier to understand than ordinary overloads, a direct helper, or a startup-time `switch`.

Compilation success is not sufficient evidence. Reject a concept that makes readers learn a local trait system, template lambda,
visitor framework, or return-type protocol merely to understand a simple branch.

## Capability Surface Rules

- Name a concept after the capability consumed by the algorithm, such as `MessageProjection`, `ChannelTopologyProvider`, or
  `OutputIdentityResolver`. Avoid names that describe a pipeline role without stating the required capability.
- Constrain the template at the entry where the capability is consumed. Do not leave an unconstrained template and rely on an
  error deep in the function body.
- Make each requirement match the real call expression. If the algorithm calls `consumer(message)`, constrain that expression;
  do not broaden it to `std::invoke` unless member pointers and the wider call family are genuinely supported.
- Build broad lifecycle concepts only by composing narrow capability concepts. Do not duplicate every sub-requirement in the
  broad concept.
- A concept should reject missing capabilities, not maintain a nominal allowlist of current concrete types with repeated
  `std::same_as` expressions.
- Do not add diagnostics, telemetry, startup configuration, protocol-private fields, or scheduler hooks merely because every
  implementation happens to possess them.

The owner of a generic algorithm determines whether its abstraction is real. A specific caller using only one instantiation does
not invalidate a shared algorithm that has stable multi-type use and independent tests.

## Root Type And Associated Types

For project-owned business templates, default to one root type parameter. Put types uniquely determined by that root into an
associated type tree:

```cpp
template <typename Product>
concept ProductReaderRuntime = requires {
    typename Product::Observation;
    typename Product::RecoveryWindow;
    typename Product::ReleasedMessage;
};
```

Do not expose associated types as independent parameters when callers cannot combine them freely:

```cpp
// Bad: this advertises combinations that the product model does not support.
template <typename Product, typename Observation, typename RecoveryWindow>
void RunReader(...);
```

The root parameter and the required capability width are separate decisions. A function may accept one `ProductSpec` root while
requiring only the narrow concept for its current stage. Require the broad product concept only at the entry that actually
orchestrates the complete lifecycle.

Keep multiple type parameters only when they are genuine orthogonal axes, such as an element type and comparator or a product
projection and independently selectable storage backend. Document that independent combinability.

## Ownership And Lifetime

Every concept that exchanges views, spans, pointers, scratch buffers, or worker results must make the lifetime model reviewable:

- State which object owns storage and which values borrow it.
- State how long a returned view remains valid and which next operation invalidates it.
- Use associated owning result types when generic code must retain product-private assets across stages.
- Require move/default construction only when the generic container or stage actually performs those operations.
- Do not require a generic caller to clear product scratch unless the concept explicitly owns that lifecycle contract. Prefer a
  product operation that returns a valid logical extent from reusable storage.
- Do not let a concept hide shared mutable state. Identify whether state is immutable after construction, worker-local, or updated
  under one explicit synchronization boundary.

Optional output sinks or cached facts are allowed only when they reuse work already performed by the implementation and have an
explicit fallback. They must not turn the concept into a bag of optional performance flags.

## Product And Generic Boundaries

Generic orchestration should own reusable mechanics such as scheduling, thread lifecycle, coverage tracking, recovery, batching,
resident storage, and writer finalization. A concrete product should own protocol parsing, protocol observations, reference assets,
encoding, product keys, and protocol-specific fallback decisions.

Apply these rules:

- Generic code consumes product facts only through concepts and associated types.
- Generic headers do not include concrete product implementations.
- Product-private slices, directory maps, reference data, cache keys, and message codes do not cross into generic orchestration.
- A product object is not a stage bus. Reject hooks that ask the product to run reader loops, schedule backup work, orchestrate
  repair, or finalize writers.
- When generic code needs a protocol-independent observation, define the minimum fact structure and let each product map its
  message into that structure.
- If adding a product requires protocol branches throughout the generic hot path, first review whether a missing narrow capability
  should be added. Do not immediately add `if (product == ...)` branches.
- Conversely, do not widen a concept for one product-private feature that generic code never consumes.

Keep closed-set runtime selection at the outer application boundary. After selecting a concrete product/profile, call a statically
constrained core.

## Performance And Dispatch

- Keep per-message concept operations visible to the instantiating translation unit so the compiler can inline them. Small hot
  projections should normally be defined in headers and marked with the repository's force-inline convention only when evidence
  justifies it.
- Do not put `std::function`, type erasure, `virtual`, locks, allocation, repeated parsing, or broad runtime validation into a hot
  concept boundary.
- Use constrained overloads for materially different compile-time paths. Use `if constexpr` only for a small local difference in
  an otherwise shared body.
- A local callable template is justified when it removes a real hot-path function pointer or shares a stable non-trivial shell.
  It is not justified merely to remove a few repeated field assignments.
- Preserve direct product implementations when similar control flow is an engineering choice rather than a stable shared semantic
  contract. Some duplication is safer than a speculative cross-product framework.

After changing a hot concept boundary, inspect optimized call paths or benchmark when inlining and dispatch behavior are material.
Passing unit tests alone does not prove the structural performance contract.

## Anti-Patterns

Reject these shapes by default:

- A visitor concept that lists every current concrete product and merely wraps a startup `switch`.
- A concept introduced for one helper and one actual type without a stable shared owner.
- A policy/profile template with several associated types exposed as falsely independent template parameters.
- Explicit or partial specialization used to encode a fixed product table that a normal overload or `switch` expresses better.
- A broad product concept that includes configuration, telemetry, scheduling, I/O orchestration, and protocol capabilities together.
- A mirror observation type that copies every concrete message field instead of exposing the few facts generic code consumes.
- A template callable that creates perfect-forwarding and return-type machinery around a short cold-path action.
- A traits hierarchy used as the primary capability language instead of direct C++20 concept expressions.

## Review Checklist

Before adding or widening a concept, answer:

1. Which generic algorithm consumes each required expression?
2. Which two or more real implementations share that algorithm?
3. Is the capability surface narrow enough for a reviewer to summarize in one minute?
4. Are associated types truly determined by one root type?
5. Are any advertised type combinations impossible in the real domain?
6. Who owns every object and how long do borrowed views remain valid?
7. Is shared mutable state visible and synchronized at one explicit boundary?
8. Did any product-private field, key, message code, telemetry, or fallback leak into generic code?
9. Would a direct overload or startup `switch` be easier to review?
10. Does static dispatch remove a meaningful cost or prevent a real algorithm from being duplicated?
11. Could the concept operation add allocation, locking, indirect calls, or repeated parsing to a hot loop?
12. Do compile-time negative tests reject broad scheduler-like or incomplete implementations?

If these answers are unclear, keep the code direct and postpone the abstraction.
