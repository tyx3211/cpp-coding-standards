# Preset, Triplet, Toolchain, And Flag Ownership

## Layer Model

Treat these as distinct but empirically interacting layers:

| Layer | Primary responsibility |
| --- | --- |
| Target declarations | Source-specific includes, definitions, warnings, features, and link dependencies. |
| `CMakePresets.json` | Shared user entry point, build directory, build type, selected vcpkg triplet/toolchain, project configuration. |
| Custom triplet | Dependency architecture, linkage, ABI-sensitive flags, build type, and dependency build policy. |
| Chainload toolchain | Compiler, sysroot, target triple, standard library, binutils, or another real toolchain property. |

Do not assume the layers affect disjoint command lines. vcpkg's CMake integration may initialize consuming-project cache values
from the selected triplet.

## Custom Triplets

Use a named custom triplet when dependencies must share architecture or ABI policy with the project. Set matching C and C++ flags
where vcpkg requires both forms. Examples include:

- `-march`, `-mtune`, and SIMD policy;
- static/dynamic linkage;
- Release-only dependency builds;
- LTO, sanitizers, profiling, exceptions/RTTI, or visibility policy;
- compiler-specific dependency ABI choices.

Do not expect main-project `target_compile_options` or preset flags to rebuild vcpkg dependencies with the same policy.

Triplets can drive CMake, Autotools, Meson, and other port build systems. A CMake port may add its own default `-O3 -DNDEBUG` in
Release mode while the triplet also supplies those flags. This can be an intentional cross-build-system policy duplicate. Do not
remove explicit triplet optimization merely to clean one CMake command if doing so would leave non-CMake ports underspecified.

## Chainload Toolchains

A chainload toolchain is optional. Do not add one to make a repository look complete.

Do not pin `CMAKE_C_COMPILER` or `CMAKE_CXX_COMPILER` merely because a chainload file exists. If the intended compiler is the normal
system compiler, an absolute path adds machine coupling without creating a new invariant.

A narrow chainload file may legitimately select only `gcc-ar` and `gcc-ranlib` when the requirement is reliable GCC LTO static
archive handling. Pin the compiler itself only when compiler identity, sysroot, target triple, cross compilation, standard library,
or an equivalent property is part of the named configuration.

When a triplet itself uses `VCPKG_CHAINLOAD_TOOLCHAIN_FILE`, preserve vcpkg platform-toolchain behavior that forwards `VCPKG_*`
flags. Extend/include the appropriate vcpkg platform toolchain unless a fully independent replacement is intentional and verified.

The main consuming project and vcpkg dependency sub-builds are separate build graphs. It can be correct for the main project to use
a chainload file while dependency CMake builds receive `CMAKE_AR` / `CMAKE_RANLIB` through triplet configure options.

## LTO And Link Flags

CMake's language-wide and configuration-specific language flags are passed to compiler invocations that drive both compilation
and linking. Therefore, a language Release flag such as `-flto` may already reach executable and shared-library link commands.

Before adding `VCPKG_LINKER_FLAGS_RELEASE`, `CMAKE_EXE_LINKER_FLAGS_RELEASE`, or
`CMAKE_SHARED_LINKER_FLAGS_RELEASE` for LTO:

1. inspect a generated compile command;
2. inspect the main executable link command;
3. inspect a dependency executable/shared-library link command;
4. inspect static archive commands and `CMAKE_AR` / `CMAKE_RANLIB`.

An extra linker flag may only duplicate an option already supplied by language flags. Conversely, removing a linker flag from one
file does not prove it disappeared: another layer may initialize the corresponding cache variable.

## Verified Propagation Pitfalls

Treat these as observed behavior that must be re-verified after vcpkg, CMake, toolchain, or triplet changes:

- Generic triplet C/C++ flags can initialize the consuming project's generic `CMAKE_C_FLAGS` / `CMAKE_CXX_FLAGS`.
- An explicit preset cache value can override a triplet-provided configuration initializer.
- Removing a preset cache key does not guarantee the final cache value is empty; the selected triplet may populate it again.
- Language flags can appear in both compile and compiler-driven link commands.
- Triplet file content participates in package ABI identity. Comment-only changes can invalidate binary cache and rebuild packages.
- A successful incremental build can hide stale cache behavior. Reconfigure through the supported preset after policy changes.

Do not encode these as eternal implementation promises. Record the tested CMake version, vcpkg revision/baseline, compiler, and
representative dependency evidence whenever a build policy depends on them.

## Primary Documentation Anchors

Re-check current upstream documentation when tool versions or semantics change:

- vcpkg CMake integration and multiple toolchains:
  `https://learn.microsoft.com/en-us/vcpkg/users/buildsystems/cmake-integration`
- vcpkg triplet variables:
  `https://learn.microsoft.com/en-us/vcpkg/users/triplets`
- CMake language flags and compiler-driven links:
  `https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_FLAGS.html`
- CMake presets schema versions:
  `https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html`

## Flag Ownership Audit

For each important flag, produce a table:

| Concern | Intended owner | Main compile | Main link | Dependency compile | Dependency link |
| --- | --- | --- | --- | --- | --- |
| Architecture | triplet or named project mode | expected | expected if compiler driver uses it | expected | expected as required |
| Optimization | project preset/target and dependency triplet | expected | expected | expected | expected |
| LTO | one language/config owner per graph | once | once | once | once |
| Archiver | toolchain/dependency configure | n/a | static archives | n/a | static archives |

Inspect generated evidence rather than filling the table from configuration intent.
