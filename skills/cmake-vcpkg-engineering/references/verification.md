# Build Configuration Verification

## Baseline

Before changing compiler, flags, LTO, triplets, toolchains, dependency linkage, or target graph, save:

- `CMakePresets.json` and relevant triplet/toolchain files;
- consuming-project `CMakeCache.txt`;
- `compile_commands.json`;
- generated build/link commands, such as `ninja -t commands`;
- configured target and CTest counts;
- hashes of important executables and libraries;
- benchmark results only when performance semantics may change.

Store temporary evidence outside the source tree in the workspace's approved experiment directory.

## Configure And Cache Audit

Re-run the supported configure preset. Check at least:

```text
CMAKE_C_COMPILER
CMAKE_CXX_COMPILER
CMAKE_AR
CMAKE_RANLIB
CMAKE_C_FLAGS*
CMAKE_CXX_FLAGS*
CMAKE_EXE_LINKER_FLAGS*
CMAKE_SHARED_LINKER_FLAGS*
CMAKE_TOOLCHAIN_FILE
VCPKG_TARGET_TRIPLET
VCPKG_CHAINLOAD_TOOLCHAIN_FILE
```

Then inspect one C dependency and one C++ dependency under vcpkg `buildtrees/*/CMakeCache.txt` or equivalent logs. Header-only
packages do not prove compiler/linker propagation.

## Generated Command Audit

Compare before and after commands at token level:

- source file and compiler identity;
- definitions and include paths;
- language standard and warning flags;
- architecture, optimization, sanitizer, and LTO counts;
- static archive tools;
- executable/shared link flags;
- library order and RPATH/RUNPATH.

If the intended change is duplicate removal, prove that every changed command differs only by removing duplicate target tokens.
Do not accept a broad textual diff summary.

Inspect both a main target and representative dependency commands. A correct main command does not prove dependency equivalence.

## Build And Test Gates

Use the project's named entries. A typical gate is:

```bash
python3 scripts/check_project_config.py --source-dir .
cmake --preset release
cmake --build --preset build-release -j 16
ctest --preset test-release -j 16
git diff --check
```

Adapt script names and parallelism to the repository. Also run documentation/configuration checks and generated-file consistency
targets when present.

For a triplet or toolchain edit, expect dependency rebuilds. A long rebuild caused solely by ABI cache invalidation is not itself a
performance regression, but it should be documented.

## Binary And Performance Comparison

Matching binary hashes are strong evidence when command cleanup is intended to preserve behavior. Different hashes are not
automatically a defect, but require explanation and appropriate functional/performance validation.

Run benchmarks when:

- effective optimization or architecture flags changed;
- compiler, linker, LTO mode, allocator, or dependency implementation changed;
- target boundaries changed in a way that may affect inlining or whole-program optimization.

Do not benchmark a pure schema-version correction or command alias change unless generated commands or binaries changed.

## Final Report

Include:

- exact changed files and ownership rationale;
- main and dependency cache findings;
- command-token differences;
- target/test counts;
- build/test/static-check results;
- binary hashes and benchmark results where relevant;
- intentional remaining duplicate flags and why removing them would weaken another build system;
- evidence paths and any unverified environment boundary.
