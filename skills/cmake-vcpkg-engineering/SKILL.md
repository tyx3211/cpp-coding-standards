---
name: cmake-vcpkg-engineering
description: Use when designing, modifying, reviewing, debugging, or validating CMake and vcpkg projects, including manifests, presets, custom triplets, chainload toolchains, compiler/linker flags, LTO, dependency ABI policy, target ownership, build reproducibility, binary caching, CTest entry points, and build-command equivalence.
---

# CMake And vcpkg Engineering

## Overview

Maintain CMake and vcpkg as an explicit build contract. Separate project target ownership, user-facing presets, dependency triplets,
and toolchain selection; then verify generated caches and commands instead of trusting configuration text alone.

## Required Context

Read repository `AGENTS.md` files and existing build documentation before editing. Preserve unrelated worktree changes.

For C++ target design, performance policy, comments, or source organization, also load `$cpp-coding-standards`. This skill owns the
detailed CMake/vcpkg workflow; the C++ skill owns broader source engineering rules.

Load references as needed:

- [references/architecture-and-dependencies.md](references/architecture-and-dependencies.md): target ownership, dependency sources,
  manifests, presets, tests, system dependencies, and directory choices.
- [references/preset-triplet-toolchain-flags.md](references/preset-triplet-toolchain-flags.md): flag ownership, custom triplets,
  chainload toolchains, LTO tools, propagation pitfalls, and binary-cache consequences.
- [references/verification.md](references/verification.md): baseline capture, configure/build/test gates, cache and command audits,
  binary hash comparison, and reporting.

## Workflow

1. **Establish the contract.** Identify supported compilers, minimum CMake version, deployment environment, linkage policy,
   optimization modes, runtime system libraries, and whether dependency binaries must share project flags.
2. **Inventory the current graph.** Read `CMakeLists.txt`, included CMake modules, `CMakePresets.json`, `vcpkg.json`, custom
   triplets/toolchains, hooks, and existing build documentation. Inspect the real worktree before proposing a generic layout.
3. **Capture a baseline before semantic build changes.** Save configure cache, compile database, generated link commands, target and
   test counts, and hashes of important binaries. Store large or temporary evidence outside the source tree.
4. **Assign one owner per concern.** Keep target-local requirements on targets, shared user entry points in presets, dependency ABI
   policy in triplets, and true compiler/sysroot/binutils choices in toolchains. Do not assume these layers are disjoint until the
   generated commands prove it.
5. **Implement the narrowest maintainable change.** Prefer existing repository modules and targets. Do not introduce workflow
   presets, install/export machinery, overlay trees, or extra toolchains without a concrete project requirement.
6. **Reconfigure with the intended entry point.** A build that succeeds from an old cache is not evidence. Re-run the supported
   configure preset and account for dependency rebuilds caused by ABI identity changes.
7. **Inspect generated behavior.** Check the consuming project cache and commands plus at least one C and one C++ dependency cache.
   Verify compiler, archiver, ranlib, compile flags, link flags, linkage form, and target graph.
8. **Build and test.** Run the supported Release build, CTest preset, configuration/documentation gates, and `git diff --check`.
9. **Compare against the baseline.** Explain every changed command token, target, test, library order, or binary hash. Do not widen an
   ignore rule to conceal unexplained differences.
10. **Record discovered behavior.** When vcpkg or CMake propagation differs from the apparent configuration, add the verified fact
    and its evidence boundary to the project build spec and, if reusable, to this skill.

## Decision Rules

- Use vcpkg manifest mode for stable third-party dependencies with usable ports.
- Use target-scoped CMake APIs for source requirements and dependency propagation.
- Use a custom triplet when vcpkg-built dependencies need a named architecture, linkage, ABI, sanitizer, profiling, or optimization
  policy.
- Use a chainload toolchain only for compiler, sysroot, target triple, standard library, binutils, or equivalent toolchain-level
  properties that triplet variables cannot express cleanly.
- Keep project-machine paths in `CMakeUserPresets.json` or environment variables, not committed shared presets.
- Keep a root `triplets/` directory when it is a small first-class build input. Create a nested `cmake/vcpkg/` subsystem only when
  multiple triplets, overlay ports, patches, and dependency toolchains justify it.
- Treat system libraries as an explicit deployment decision. Do not move them into vcpkg merely for visual uniformity.
- Keep the presets schema version compatible with the declared minimum CMake version.

## Non-Negotiable Evidence

For compiler, linker, LTO, triplet, or toolchain changes, do not report completion without:

- the consuming project `CMakeCache.txt`;
- `compile_commands.json` and generated link commands;
- at least one C dependency and one C++ dependency cache/command sample;
- `CMAKE_AR` and `CMAKE_RANLIB` verification when LTO static archives are involved;
- a full supported build and test run;
- an explained before/after command and binary comparison.

If a clean configure or dependency rebuild cannot be run, state that limitation explicitly and do not claim the propagation model
is confirmed.

## Output

Report:

1. the build contract and discovered ownership model;
2. adopted and rejected changes with project-specific reasons;
3. generated-command evidence, including intentional duplicates;
4. configure, build, test, and static-check results;
5. binary/hash or performance impact;
6. remaining environment or portability boundaries.
