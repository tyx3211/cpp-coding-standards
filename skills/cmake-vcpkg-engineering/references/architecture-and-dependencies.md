# Architecture And Dependency Boundaries

## Target-Oriented CMake

- Express source ownership with real targets.
- Use `target_link_libraries`, `target_include_directories`, `target_compile_definitions`, `target_compile_options`, and
  `target_link_options` with accurate `PRIVATE`, `PUBLIC`, and `INTERFACE` propagation.
- Avoid new directory-wide `include_directories`, `link_directories`, `add_definitions`, and global flag mutation.
- Keep the root `CMakeLists.txt` as a short project and module assembly entry. Put component sources, tests, and private options in
  the owning directory.
- Create a library target only for a stable ownership, dependency, reuse, or link boundary. Do not create one target per directory
  mechanically.
- Write generated files into the build tree, never back into source/schema/config directories.

## Dependency Source Selection

Prefer vcpkg manifest mode for stable dependencies with usable ports:

```text
vcpkg.json                 direct dependency and baseline
CMakePresets.json          shared configure/build/test entry points
find_package(...)          package discovery
target_link_libraries(...) target consumption
```

A source file that directly includes or calls a third-party library should depend on a manifest direct dependency. Do not rely on
another package accidentally installing a transitive dependency.

Use `FetchContent`, vendoring, `add_subdirectory`, or an overlay port only when there is a concrete reason:

- no usable vcpkg port;
- an exact unmerged patch or revision is required;
- the dependency must be modified deeply;
- a key dependency must share the main source graph and exact target-level flags;
- upstream package metadata cannot express the required build semantics.

Do not choose source integration merely because it makes one flag easier to inject.

## System Dependencies

System libraries are valid when the deployment environment supplies and operates them, especially platform services, drivers,
HDFS/JVM integrations, GPU runtimes, or system-compressed I/O libraries. Document:

- expected runtime paths and versions;
- dynamic-library and RPATH/RUNPATH requirements;
- which deployment bundles or cluster nodes provide them;
- why a vcpkg package would be less appropriate.

Changing a dependency between system and vcpkg ownership is a deployment change, not cosmetic cleanup.

## Presets

Commit named configure/build/test presets that represent supported shared workflows. Put personal absolute paths and machine-local
overrides in ignored `CMakeUserPresets.json` or environment variables.

- Match the presets schema version to the declared minimum CMake version.
- Add test presets when they make the supported CTest command explicit and ensure failure output is visible.
- Do not fix test parallelism in a shared preset unless the project has a real resource contract.
- Do not add workflow presets if configure/build/test presets already express the workflow and workflow support would raise the
  minimum CMake version.
- Use independent build directories for ABI-, sanitizer-, profiling-, PGO-, or architecture-specific modes.

## Triplet Directory Placement

vcpkg requires an overlay path, not a specific repository directory. Choose by repository scale:

- A root `triplets/` is clear when one or a few triplets are first-class peers of `vcpkg.json` and `CMakePresets.json`.
- A `cmake/vcpkg/` subtree is useful when several triplets, overlay ports, patches, and dependency toolchains form a real subsystem.

Do not move a triplet for cosmetic uniformity. Triplet content participates in dependency package identity, so a harmless-looking
move or comment change can invalidate binary-cache entries and rebuild many dependencies.

## Features, Tests, Install, And Export

- Use vcpkg features when they materially separate dependency sets or product capabilities. Do not split test dependencies into a
  feature if every supported developer and release build intentionally includes tests and the split adds another restoration mode.
- Gate tests with `BUILD_TESTING` and register them with CTest.
- Keep tests near their owning component; use a root test directory only for cross-component behavior.
- Add `install()` / `export()` when the project ships an SDK, a reusable CMake package, or performs a real staged installation.
  Do not add it solely because generic CMake templates include it.
