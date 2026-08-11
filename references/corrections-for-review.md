# Corrections For Review

This file records deliberate corrections and polish decisions made while converting the AGENTS.md and linked document tree into `cpp-coding-standards`. It is for human review; it should not be treated as an extra rule source unless the user approves the corrections.

## Source Tree Read

Read or inspected inputs:

- `/home/tyx/.codex/AGENTS.md`
- `/home/tyx/hdfs-learning/AGENTS.md`
- `/home/tyx/hdfs-learning/stockmsg-merge-tool/docs/详细注释增强 Spec.md`
- `/home/tyx/hdfs-learning/g++11.4.0缺失特性.md`
- `/home/tyx/hdfs-learning/docs/cpp_static_polymorphism.md`
- `/home/tyx/hdfs-learning/docs/cpp_basic_types_and_namespace.md`
- `/home/tyx/hdfs-learning/docs/AI_CXX_READABILITY_RULES.md`
- `/home/tyx/hdfs-learning/docs/AI_CXX_READABILITY_RULES_ZH.md`
- `/home/tyx/hdfs-learning/docs/低延迟高吞吐系统设计思路参考.md`
- `/home/tyx/hdfs-learning/stockmsg-merge-tool-baseline/src/stockmsg_merge.cpp`
- TypeScript skill examples:
  - `/home/tyx/.codex/skills/typescript-coding-preferences/SKILL.md`
  - `/home/tyx/.codex/skills/choosing-typescript-stack/SKILL.md`

## Corrections And Polish Points

## Coverage Audit Result

Audit date: 2026-04-28.

Root AGENTS coverage:

| Source section or document pointer | Skill coverage | Accuracy status |
| --- | --- | --- |
| New project / rewrite build strategy | `build-toolchain-hooks.md` | Covered. Preserves CMake + vcpkg manifest defaults, `find_package()`, `CMakePresets.json`, `VCPKG_INSTALLED_DIR`, overlay/patch policy, and cache directories not committed. |
| Compile-flag-synchronized vcpkg builds | `build-toolchain-hooks.md` | Covered. Preserves custom triplet, `VCPKG_CHAINLOAD_TOOLCHAIN_FILE`, separate presets/build dirs, and dependency build audit requirement. |
| Git hook / pre-commit policy | `build-toolchain-hooks.md` | Covered. Preserves pre-commit/pre-push split, clang-format default, generated/vendor exclusions, fast checks, and CI-only exclusions. |
| Compiler selection switches | `build-toolchain-hooks.md` | Covered. Preserves system-compiler default, conda `cpp_dev` activation requirement, switch phrases, and binary distribution preference. |
| `g++11.4.0缺失特性.md` | `build-toolchain-hooks.md` | Covered by distilled capability boundary. Preserves `<format>` absence, modules caveat, chrono timezone gap, constexpr string/vector gap, and key library gaps. |
| Google naming table | `naming-and-types.md` | Covered. Preserves table categories and project-style exception for existing snake_case function style. |
| Signed/unsigned size arithmetic reminder | `naming-and-types.md` | Covered. Preserves `size_t` / signed arithmetic warning and `ptrdiff_t` / `isize` conversion guidance. |
| `docs/cpp_basic_types_and_namespace.md` | `naming-and-types.md` | Covered. Accuracy audit strengthened the rule back to uniform `types.hpp` inclusion for projects adopting aliases. |
| Detailed comment mode and `详细注释增强 Spec.md` | `commenting.md` | Covered. Preserves switch phrases, dense comment requirements, variable/function/lambda/fallback rules, batch processing, delivery format, and acceptance criteria. |
| `docs/AI_CXX_READABILITY_RULES.md` | `readability-and-structure.md` | Covered. Used as English coverage cross-check. |
| `docs/AI_CXX_READABILITY_RULES_ZH.md` | `readability-and-structure.md` | Covered. Used as primary tone/source for the Chinese reference. |
| `docs/cpp_static_polymorphism.md` | `static-polymorphism.md` | Covered. Accuracy audit restored source idioms `xxx_impl` / `parse_impl` and `overloaded{...}`. |
| High-performance repeated computation/allocation reminder | `performance.md` | Covered and expanded with a hot-path checklist. |
| `docs/低延迟高吞吐系统设计思路参考.md` | `latency-throughput-design.md` and `performance.md` | Covered. Preserves closed-loop workflow, USE method, p95/p99 emphasis, strategy taxonomy, technique table, common corrections, verification rules, report template, and reference list. |

Out-of-scope note:

- `/home/tyx/hdfs-learning/report/AGENTS.md` exists under the workspace, but it is a report-writing instruction set rather than a C++ coding standard. It is intentionally not folded into this C++ skill.

### 1. Stale StockMsg Source Path

Original pointer:

```text
/home/tyx/hdfs-learning/stockmsg-merge-tool/src/stockmsg_merge.cpp
```

Current workspace finding:

- That exact file does not exist.
- The available monolithic style reference is:

```text
/home/tyx/hdfs-learning/stockmsg-merge-tool-baseline/src/stockmsg_merge.cpp
```

- Current `stockmsg-merge-tool` appears split into modular files under `include/stockmsg_merge/...` and `src/app/...`.

Skill handling:

- `commenting.md` records the stale path and uses the baseline file only as a density/style reference.
- The skill does not require future agents to edit the stale path.

### 2. Detailed Comment Spec Build Command Difference

Two copies of the detailed comment spec differ in the per-round build command:

- current `stockmsg-merge-tool/docs/详细注释增强 Spec.md`: `cmake --build --preset build-release`;
- baseline copy: `make release`.

Skill handling:

- The skill keeps the current project document's command, `cmake --build --preset build-release`, because `/home/tyx/hdfs-learning/AGENTS.md` points to the current `stockmsg-merge-tool/docs/...` file.

### 3. Static Polymorphism Naming

Original static-polymorphism document uses examples such as `parse_impl`, while the project-level AGENTS.md also says new C++ should use Google-style `PascalCase` functions unless an existing project style requires fewer changes.

Skill handling:

- The static-polymorphism reference preserves the semantic requirement that the static core implementation be explicit.
- After the coverage/accuracy audit, the skill reference was corrected back to the source document's `xxx_impl` and `overloaded{...}` idiom because that document treats these spellings as part of the recommended static-polymorphism pattern.
- The rule still says an existing project with a stronger local convention may decide locally, but the reference itself preserves the source document's pattern instead of silently rewriting it.

Review question:

- If future project code should force Google-style `PascalCase` even for this static-polymorphism idiom, adjust `static-polymorphism.md` intentionally rather than relying on implicit normalization.

### 4. Conversation Residue In Static Polymorphism Document

The original `docs/cpp_static_polymorphism.md` ends with:

```text
如果你要，我下一条可以把这篇再继续收成一个更像正式仓库规范、语言更硬、更短、更可执行的版本。
```

Skill handling:

- This sentence is not a normative project rule.
- It was intentionally omitted from the skill rule files.

### 5. English Original In Readability Document

`AI_CXX_READABILITY_RULES.md` is mostly English, while `AI_CXX_READABILITY_RULES_ZH.md` carries the same rule structure in a tone closer to the user's preferred Chinese expression.

Skill handling:

- The readability skill reference was distilled from both files.
- The Chinese file is treated as the primary tone/source.
- The English file is treated as a coverage cross-check.
- Source-level identifiers such as `FAIL_FAST`, `FALLBACK`, `auto`, `if constexpr`, and `clang-format` were retained as technical tokens.

### 6. Low-Latency/High-Throughput Document

Original document:

```text
/home/tyx/hdfs-learning/docs/低延迟高吞吐系统设计思路参考.md
```

Skill handling:

- The document is not C++ syntax-specific, but it is highly relevant to high-performance C++ design, benchmarking, queueing, batching, caching, async, and hot-path decisions.
- It was converted into `references/latency-throughput-design.md` and linked from both `SKILL.md` and `performance.md`.
- The skill preserves the core workflow, USE method, p95/p99 emphasis, strategy taxonomy, technique table, common corrections, verification rules, report template, and reference list.

### 7. Skill Structure

The original AGENTS.md mixes global environment rules, communication rules, C++ rules, and linked C++ specs.

Skill handling:

- The skill keeps `SKILL.md` small and uses references for progressive disclosure.
- Non-C++ but workspace-critical rules, such as no-sudo, `/tmp/tyx`, `/dev/shm/tyx`, HDFS path, proxy/unset notes, and Chinese response rules, are preserved in `workspace-command-and-communication.md` because they materially affect C++ build/test/debug work in this workspace.

### 8. Other AGENTS.md Under hdfs-learning

The workspace also contains:

```text
/home/tyx/hdfs-learning/report/AGENTS.md
```

Skill handling:

- This file is a report-writing instruction file, not a C++ coding/build/performance standard.
- It was inspected during the coverage audit and intentionally not folded into `cpp-coding-standards`.
- If report-writing behavior should become reusable, it should be a separate report-writing skill rather than part of this C++ skill.

### 9. Post-Audit User-Directed Extension: Inheritance And Exceptions

This point is not a correction back to a missing source-tree sentence. It is an explicit follow-up policy requested after the main coverage/accuracy audit.

Added handling:

- New reference `inheritance-and-exceptions.md`.
- Explicitly states composition over inheritance for workspace-owned internal orchestration and business logic.
- Explicitly allows thin inheritance only for external-interface adapters and custom exception types.
- Explicitly keeps a neutral policy between an exception-based route and an exception-light route based on `std::optional` / `std::expected`-style result objects.
- Recommends `std::expected` on C++23 and `tl::expected` as the practical fallback when a standard-shaped `expected` is wanted on older toolchains.
- Explicitly allows continued exception-based style in projects that already use many exceptions, but requires strong comments and, for substantial exception-driven orchestration, an exception document.
- Treats large restart-style control-flow exceptions such as reload/restart plans as acceptable only when their throw/catch boundary and payload semantics are documented.

### 10. Post-Audit User-Directed Extension: Smart Pointers And Shared Locks

This point is an explicit follow-up policy requested during high-performance C++ review.

Added handling:

- `performance.md` now states that owning pointers should default to `std::unique_ptr` or value semantics.
- `std::shared_ptr` is allowed only when an external interface requires it, the object genuinely has multiple independent owners, or ownership cannot naturally be reduced to one owner plus borrowed references/views.
- The rule explicitly warns against putting `std::shared_ptr` into per-message resident data, hot-path task/event objects, or high-frequency temporary objects unless measured and justified.
- `std::shared_mutex` / `std::shared_lock` now require the same review mindset: acceptable for low-frequency read-mostly metadata, registration, and directory state; not acceptable as hidden synchronization in per-message hot paths.
