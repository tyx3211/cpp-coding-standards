# Inheritance And Exceptions

## Table Of Contents

- Composition over inheritance
- Allowed inheritance cases
- Disallowed inheritance defaults
- Exception policy
- Custom exception type rules
- Comment and documentation requirements
- Review checklist

## Composition Over Inheritance

Inside this workspace's own business logic, orchestration, pipeline, and performance-sensitive code, prefer composition over inheritance as the default design rule.

Default preference order:

1. plain values and free functions;
2. composition of small concrete objects;
3. `concept + template`;
4. `std::variant + std::visit(overloaded{...})`;
5. inheritance only when a boundary truly requires it.

Do not introduce a class hierarchy merely to make code look extensible. If the set of behaviors or implementations is closed in the current repository or build, keep the model closed.

## Allowed Inheritance Cases

These are acceptable when they are thin, explicit, and well-documented:

- adapting to an external framework or library interface that already requires virtual dispatch or a base class, such as stream, callback, or plugin hooks;
- custom exception types that carry structured diagnostic or restart-plan payloads and must still behave as standard exceptions;
- narrow outer compatibility layers whose job is to bridge a dynamic external system into an internal static/composed core.

Even in these cases, keep inheritance shallow. One thin derived class is normal; a local hierarchy tree is usually a design smell.

## Disallowed Inheritance Defaults

In workspace-owned code, default-disallow:

- abstract base class families for closed-set internal workflows;
- orchestration layers modeled as `BaseRunner -> XxxRunner -> YyyRunner` style hierarchies;
- base-class pointers or references as the main internal extension mechanism when composition, `variant`, or templates would express the same thing more directly;
- adding `virtual` to prepare for hypothetical future extension with no concrete boundary requirement.

If the work is internal orchestration, the burden of proof is on inheritance, not on composition.

## Exception Policy

This workspace does not enforce a single universal error-transport style. Two routes are both acceptable when used consistently and documented clearly:

1. exception-based route;
2. exception-light or no-exception route driven by result objects such as `std::optional` and `std::expected`.

The skill does not favor one route in the abstract. It favors clear semantics, consistency inside a module or project, and no exception abuse.

If a project chooses the exception-light route, prefer:

- `std::expected` on C++23 or newer;
- `std::optional` only when "value absent" is the complete semantic story and no error payload is needed;
- `tl::expected` as the practical de facto fallback when the toolchain is below C++23 and a standard-shaped `expected` is still desired.

Do not collapse rich failures into ambiguous booleans or vague integer status codes merely to avoid exceptions.

However, exceptions are still not the default mechanism for ordinary local branching.

Use exceptions mainly for:

- fail-fast boundary violations, invariant violations, impossible states, or unusable input;
- constructor/setup/I/O/configuration failures where the current operation cannot proceed meaningfully;
- cross-layer abort or restart signals whose scope is intentionally larger than one local function, such as a full rerun, restart, or orchestration reset;
- external-library integration points whose natural contract is already exception-based.

Prefer explicit return values, result objects, plans, or state transitions for:

- expected local business branching;
- hot-path per-message ordinary control flow;
- small recoverable conditions that the immediate caller is expected to handle routinely.

If a project already uses exceptions heavily, it may continue along that line. If a project deliberately stays exception-light, it may also continue along that line. The requirement is not "ban exceptions" or "ban result objects"; the requirement is "do not abuse exceptions, and do not fake error modeling with weak status plumbing."

## Custom Exception Type Rules

When introducing or extending a project-defined exception type:

- derive from `std::runtime_error` by default unless a stronger standard base is clearly justified;
- carry structured payload when callers need more than `what()`, such as a restart plan, recovery decision, or stable diagnostic fields;
- make `what()` or base-message text stable and useful for logs;
- keep the hierarchy flat; do not create deep local exception taxonomies without a concrete need;
- document where the exception is thrown, where it is caught, and what state transition or orchestration effect it causes.

For large control-flow exceptions such as restart or rerun requests, the structured payload is the real contract. The exception object is only the transport shell across layers.

## Comment And Documentation Requirements

If code uses exceptions, or a module already contains many exceptions and new work continues that style, the exception-related facilities must be documented with the same rigor as the code itself.

Required comment/documentation work:

- Every custom exception type must have a type comment explaining:
  - what condition it represents;
  - whether it is an error signal or an orchestration/control-flow signal;
  - what structured payload it carries;
  - which layer is expected to catch it.
- Every function that may throw a non-trivial project exception must say so in its function-header comment, including:
  - thrown type;
  - trigger condition;
  - why throwing is used instead of a local return path;
  - expected catcher or propagation boundary.
- Every non-obvious throw site should have a nearby leading comment explaining why immediate throw is the clearest mechanism there.
- Restart, rerun, fallback, or orchestration-reset exceptions must also explain the resulting state transition and cleanup expectation.

For modules with structured exceptions or exception-driven orchestration, maintain an exception document when the behavior is substantial. The document may live in the module's local docs or project docs, but it must clearly cover:

- exception type name;
- payload fields;
- thrower functions;
- intended catcher functions or layers;
- cleanup or rollback expectations;
- retry/restart semantics;
- why exception transport was chosen.

For flows like reload-R restart, reference-miss restart, or similarly large orchestration actions, this exception document is strongly preferred and should be treated as effectively mandatory.

## Review Checklist

Before accepting inheritance or exception-heavy code, check:

- Is this really an external boundary, or are we modeling internal logic with inheritance out of habit?
- Could composition, `variant`, or `concept + template` express the internal structure more directly?
- Is the exception representing a real cross-layer abort/restart boundary, or just ordinary branching that should stay local?
- If this module is exception-light, would `std::expected` or `tl::expected` express the failure contract more clearly than custom status plumbing?
- Does the function comment name the thrown project exception and its semantics?
- Does the throw site explain why exception transport is used here?
- If this is a restart/control-flow exception, is there a stable document that explains throwers, catchers, and side effects?
