# Build Toolchain Hooks

## Table Of Contents

- Default build/dependency strategy
- vcpkg and FetchContent division
- Compile-flag-synchronized builds
- Preset, triplet, and chainload boundaries
- Git hooks and local quality gates
- Compiler selection switches
- Binary distribution preference
- System `g++ 11.4.0` capability boundary

## Default Build And Dependency Strategy

- For new projects or large rewrites, default to `CMake + vcpkg manifest mode` rather than large amounts of `FetchContent`.
- Prefer project-local reproducible dependency restore:
  - put `vcpkg.json` in the project;
  - put `CMakePresets.json` in the project;
  - consume dependencies in `CMakeLists.txt` through `find_package()` and `target_link_libraries()`.
- For stable third-party dependencies with good ports, prefer vcpkg.
- Use `FetchContent`, `add_subdirectory()`, or vendored source only when a dependency has no usable port, must track a specific commit/patch, must be deeply modified, or must share the exact same source build graph and compiler flags.
- Do not put many common dependencies into `FetchContent` by default; this tends to create version, cache, and build-graph complexity.

## vcpkg Project Defaults

For new vcpkg projects:

- Put `vcpkg.json` in the project.
- Put `CMakePresets.json` in the project.
- Set `CMAKE_TOOLCHAIN_FILE` explicitly in `CMakePresets.json`.
- Fix `VCPKG_INSTALLED_DIR` to `${sourceDir}/vcpkg_installed`.
- Add `vcpkg-configuration.json` only when needed.
- If overlay ports or patches are required, keep them explicitly inside the project.
- Commit `vcpkg.json`, `CMakePresets.json`, and necessary patches/overlays.
- Do not commit `vcpkg_installed/`, `buildtrees/`, `packages/`, `downloads/`, or other dependency/build caches.

The desired shape is:

- dependency declarations in `vcpkg.json`;
- build entry points in `CMakePresets.json`;
- normal CMake `find_package()` and `target_link_libraries()`;
- no hand-merged third-party source in the main build graph unless there is a concrete reason.

Tiny one-file experiments may skip this structure. Long-lived, collaborative, or extensible C++ projects should default to it.

## Compile-Flag-Synchronized Builds

When the main program and dependencies must use strictly synchronized compile/link flags, normal vcpkg consumption plus main-project `target_compile_options()` is not enough. Treat dependency build policy as first-class configuration.

This applies especially to:

- benchmark, profiling, PGO, and LTO builds;
- `-march`, `-mtune`, and SIMD instruction sets;
- sanitizer, exception/RTTI, visibility, or link policy changes;
- ABI-sensitive or performance-sensitive release builds.

Rules:

- Do not assume main-project compile/link options automatically apply to dependencies built by vcpkg.
- Define a project-specific custom triplet.
- If compiler, sysroot, standard library, or toolchain source must also be unified, use `VCPKG_CHAINLOAD_TOOLCHAIN_FILE` or an equivalent pinned toolchain path.
- Provide separate `CMakePresets.json` presets and separate build directories for benchmark or ABI-sensitive builds. Do not mix them with normal `dev` or `release` builds.
- Before formal benchmark, performance comparison, or ABI validation, audit dependency build configuration through `buildtrees/*/CMakeCache.txt`, equivalent build logs, or other inspectable output. Do not rely only on main-project compile options.
- For rare key dependencies that must share the main source graph and exact flags, prefer `FetchContent`, `add_subdirectory()`, or vendored source over forcing vcpkg.

Short summary:

- many-dependency formal project: start with `vcpkg + CMake`;
- strict main/dependency flag synchronization: start with `vcpkg + custom triplet + independent preset`;
- key dependencies that still cannot satisfy the build semantics: use source dependency paths as an exception.

## Preset, Triplet, And Chainload Boundaries

For non-trivial CMake/vcpkg design, migration, flag, triplet, toolchain, dependency ABI, or generated-command work, use the
separately installed `$cmake-vcpkg-engineering` skill as the detailed authority.

The minimum boundary remains:

- presets are shared user entry points;
- custom triplets define dependency architecture, linkage, ABI-sensitive flags, and dependency build policy;
- chainload toolchains are optional and should express real compiler, sysroot, target, standard-library, or binutils requirements;
- target-local requirements stay on CMake targets;
- generated caches, compile commands, link commands, dependency sub-builds, and binary/test evidence decide whether propagation is
  correct.

Do not assume these layers affect disjoint command lines. Do not add a chainload toolchain, move triplets, or duplicate flags merely
for visual completeness. The dedicated skill records the verified vcpkg/CMake propagation pitfalls and validation workflow.

## Git Hook And pre-commit Policy

For long-lived, collaborative, or stable-quality projects, provide `.pre-commit-config.yaml` and treat local hooks as the first quality gate.

Minimum default:

- add a `pre-commit` hook that runs `clang-format` on self-owned C/C++ code;
- if `.clang-format` exists, the hook must use it;
- exclude `third_party/`, generated code, vendor directories, and other external/generated outputs.

Good candidates for local hooks:

- trailing whitespace, final newline, merge-conflict marker checks;
- generated file or golden file consistency checks;
- static checks for help text, schema, sample config, protocol descriptions;
- CMake/vcpkg/custom-triplet/toolchain path drift checks;
- small deterministic tests or scripts with clear failure messages.

Do not put these into local hooks by default:

- large benchmarks;
- long full integration tests;
- checks that require fragile network or special machine state;
- performance tests that can easily produce shared-machine false positives.

If hooks already exist, run the relevant local checks after edits before adding extra verification. If hooks do not exist and the task changes formal build rules, formatting, golden checks, CLI help text, schema checks, or similar stable constraints, consider adding local hook configuration rather than leaving the rule only in README or CI.

Default split:

- `pre-commit`: formatting, text hygiene, fast static checks;
- `pre-push`: heavier but still reasonable audit checks, such as golden validation, help-text regression checks, and light integration checks.

When adding or adjusting hooks, explain:

- which checks moved local;
- why they fit hooks rather than CI-only;
- which checks remain CI-only.

## Compiler Selection

Default mode: use the system compiler. Switch to conda `cpp_dev` compiler only when the task explicitly requires it or the system compiler lacks required capabilities.

System compiler:

- Current system `g++` is `g++ 11.4.0`.
- Treat it as the default and preferred path for system compatibility, system-toolchain debugging, and normal builds unless the user gives a compiler switch.

Conda compiler paths:

- `CC=/home/tyx/miniforge3/envs/cpp_dev/bin/gcc`
- `CXX=/home/tyx/miniforge3/envs/cpp_dev/bin/g++`
- `c++=/home/tyx/miniforge3/envs/cpp_dev/bin/c++`

When using conda compiler for manual compile, CMake configure/build, or tests that depend on the conda toolchain, activate the environment first:

```bash
source /home/tyx/miniforge3/etc/profile.d/conda.sh && conda activate cpp_dev && <build-or-test-command>
```

Do not default to directly calling compiler absolute paths without activation. Conda activation injects `CC/CXX`, flags, include/library search paths, and runtime-related variables. Direct compiler calls may work for tiny probes but can break complex projects through missing headers, link libraries, ABI mismatches, or runtime path differences.

If explicit CMake compiler paths are needed, pass them after activating `cpp_dev`:

```bash
-DCMAKE_C_COMPILER=/home/tyx/miniforge3/envs/cpp_dev/bin/gcc
-DCMAKE_CXX_COMPILER=/home/tyx/miniforge3/envs/cpp_dev/bin/g++
```

Only call those absolute compiler paths directly for minimal probes, activation debugging, or explicit direct-call behavior checks.

Compiler switch phrases:

- `#conda编译器`: force conda compiler for the current request.
- `#系统编译器`: force system compiler for the current request.
- `#conda编译器-持续`: keep using conda compiler across turns until reversed.
- `#系统编译器-持续`: keep using system compiler across turns until reversed.
- If multiple switch phrases appear in one message, the last one wins.
- If no switch phrase appears, continue with default system compiler mode.

## Binary Distribution Preference

- If the artifact is built with the system compiler, understand compatibility and distribution boundaries as system-toolchain boundaries.
- If the artifact is built with the conda compiler, especially for C++23 or newer `libstdc++`, default to distributing a packed runtime environment with `conda-pack` plus a launch script.
- Do not default to shipping only a bare binary from a conda-toolchain build. Such binaries may depend on conda `libstdc++.so`, `libgcc_s.so`, and runtime search paths.
- If a bare binary is required, separately audit dynamic library dependencies, `RPATH/RUNPATH`, required `glibc` version, and target-machine compatibility.

## System g++ 11.4.0 Capability Boundary

The machine uses `Ubuntu 11.4.0-1ubuntu1~22.04.2`. For C++20, language frontend support is mostly usable, but `libstdc++` still has important gaps. Local empirical behavior is more authoritative than only reading upstream status pages because the Ubuntu package appears to include some backports.

Header availability:

- Missing C++20 standard header: `<format>`.
- Available C++20 headers include `<barrier>`, `<bit>`, `<compare>`, `<concepts>`, `<coroutine>`, `<latch>`, `<numbers>`, `<ranges>`, `<semaphore>`, `<source_location>`, `<span>`, `<stop_token>`, `<syncstream>`, and `<version>`.

Important missing or incomplete features:

- `std::format` is unavailable because `<format>` is missing.
- C++20 modules are experimental only through `-fmodules-ts`; do not treat modules as mature or stable.
- GCC status notes missing module pieces including Private Module Fragment and Parser-level Global Module Entity Merging.
- `__VA_OPT__` in GCC 11 is not fully fixed for placemarker token handling; the complete fix is in GCC 12.
- Concepts are mostly usable, but official status still notes the `P2113R0` reversed-operator-handling corner.
- `std::chrono::year_month_day` and `hh_mm_ss` work, but timezone database APIs such as `std::chrono::current_zone()` do not.
- `constexpr std::string` fails local `static_assert` testing.
- `constexpr std::vector` fails local `static_assert` testing.
- `std::atomic<std::shared_ptr<T>>` is unavailable.
- `std::make_shared<T[]>` is unavailable.
- `std::is_layout_compatible_v` is unavailable.
- `std::is_pointer_interconvertible_with_class` is unavailable.
- `make_unique_for_overwrite` exists locally, but `make_shared_for_overwrite` and `allocate_shared_for_overwrite` do not.
- Equality for containers such as `unordered_set` works, but spaceship comparison `<=>` does not.

Most likely development pitfalls:

- do not use `<format>` or `std::format`;
- do not rely on chrono timezone database support;
- do not rely on constexpr `std::string` or `std::vector`;
- do not treat modules as production-ready.

Reference pages from the original document:

- GCC C++ status: `https://gcc.gnu.org/projects/cxx-status.html`
- GCC 11.4 `libstdc++` status: `https://gcc.gnu.org/onlinedocs/gcc-11.4.0/libstdc++/manual/manual/status.html`
