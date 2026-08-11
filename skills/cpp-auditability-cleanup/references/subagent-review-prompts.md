# Subagent And Output Protocol

## Role Split

Use separate agents when cleanup can be parallelized without shared-state conflicts.

```text
Implementation agent:
  writes feature code and gets tests passing.

Auditability cleanup agent:
  reviews naming, wrappers, mirror types, redundant fields, guards, fallback, and invariant owners.

Fast local cleanup subagents:
  handle local variables, deep chain aliases, small helper names, and obvious local cleanup in disjoint files.

Reviewer agent:
  checks that cleanup did not change behavior and did not introduce new abstraction noise.
```

Do not let fast subagents perform algorithm changes, broad data structure redesign, or fallback-policy changes without approval.

## Parallel Cleanup Boundaries

Good parallel scopes:

```text
different directories;
different product modules;
tests versus source;
local variable cleanup in disjoint files;
report-only mirror type audit.
```

Bad parallel scopes:

```text
same public type rename;
same core header;
same concept boundary;
same CMake target;
same generated schema;
same invariant owner policy.
```

## Fast Subagent Rules

Fast subagents may:

```text
shorten local variable names according to context;
introduce local const auto& aliases for deep chains;
rename local helpers when behavior is unchanged;
inline one-line wrappers that only forward;
delete or inline clearly redundant local code;
report mirror types and redundant fields without editing;
add or improve comments that document existing invariants.
```

Naming cleanup must reach function and small-helper granularity. Do not stop after renaming public types, file-level helpers, or module-level concepts. For every owned file, inspect function bodies for:

```text
context-repeating parameters;
sentence-like local variables;
loop variables that repeat the container or function name;
temporary state whose name includes too much stage context;
small helper names that only restate their caller;
deep access chains that need a local alias;
aliases whose names are longer than the expression they replace.
```

If real naming debt exists, the diff should usually contain many small local improvements. A tiny diff is acceptable only when the worker explicitly states that function-level names, helper names, and parameters were checked and were already clear.

Fast subagents must not:

```text
change algorithms;
change public API names unless assigned;
change ownership/lifetime models;
delete guards they do not understand;
turn fallback into fail-fast without approval;
merge types across module boundaries without approval;
mix cleanup with feature work.
```

Before proposing a PR or handing off a worktree, fast subagents must self-review:

```text
1. Re-read their own diff.
2. Confirm the diff is cleanup-only and does not intentionally change behavior.
3. Confirm any deletion is justified because the deleted code had no practical role under current business invariants.
4. Confirm any rename improves the mental model and does not change semantics.
5. Confirm explanatory comments were not deleted merely to reduce code size.
6. Confirm comments stayed synchronized with renamed, flattened, moved, or deleted code.
7. If a commented code block was deleted, confirm any still-valid invariant, lifecycle, phase-boundary, fallback, or performance explanation now lives near the surviving owner.
8. Check that no algorithm, fallback policy, invariant owner, threading model, or public contract changed.
9. Check that hot paths do not gain virtual dispatch, type erasure, locks, atomics, heap allocation, shared_ptr, repeated parsing, or non-inlined call chains.
10. If they discover a real bug, do not silently fix it inside the cleanup PR. Report it separately unless explicitly reassigned to fix bugs.
11. State remaining verification needed.
12. Return a per-file coverage ledger. A module-level sentence such as "reviewed reader runtime" is not enough.
```

The self-review result must be included in the final report.

## File Coverage Ledger

Every worker must prove what it actually reviewed. Use this ledger for every owned file or owned glob expansion:

```text
CHANGED:
  <file> - changed naming/redundancy/helper shape; behavior-equivalence reason.

REVIEWED_NO_CHANGE:
  <file> - reviewed fully; no change because the current shape is clear, or because the obvious refactor would hide an invariant, lifetime boundary, offset fact, or hot-path performance fact.

FINDING_ONLY:
  <file> - issue found but not changed because it needs coordination scope, bug-fix scope, behavior approval, benchmark evidence, or a later serial foundation pass.

NOT_PRESENT:
  <expected file/glob> - no such file matched.

OUT_OF_SCOPE:
  <file> - read only; any edit belongs to another worker or coordinator.
```

For C++ cleanup, `include/` files are not optional. Public headers, concept headers, template implementation headers, and runtime implementation headers can contain more real logic than `.cpp` files. If a module has both `include/` and `src/`, the worker must cover both or explicitly explain why one side is not in the owned scope.

## Mandatory Order For Subagents

Subagents must use this exact order when reviewing or editing:

```text
1. Decide whether the code element will remain.
   If it is redundant under current business invariants, delete or inline it.
   Do not rename, document, or wrap code that should be deleted.

2. For code that remains, decide whether the name is wrong or misleading.
   Rename early if the name is spreading the wrong mental model.

3. Only then judge whether the remaining code is too abstract, too flat, or already at the local abstraction sweet spot.

4. Prefer subtractive cleanup:
   delete, inline, flatten, merge, rename.

5. Add structure only when subtraction would lose a real invariant, ownership/lifetime boundary, performance fact, or necessary diagnostic.

6. Preserve or rewrite comments when cleanup changes the code shape. Do not lower the repository's detailed-comment coverage.

7. Self-review the diff for behavior equivalence, comment synchronization, and O3 structural performance risk.
```

If a subagent proposes a new helper/type/comment before asking whether the old element should exist, its report is incomplete.

## Report Format

Use this format for report-only review:

```text
Findings
- [P1/P2/P3] file:line - issue
  Plain-language explanation:
  Concrete example:
  Why it matters:
  Evidence:
  Suggested action:
  Behavior risk:
  Cleanup degree:
  Over-cleaning risk:
  Abstraction sweet spot:
  O3 performance risk:

Safe cleanup suggestions
- ...

Changes requiring human approval
- ...

Suggested commit split
- ...

Verification needed
- ...
```

Prioritize concrete file/line evidence over broad style comments.

Do not report only compressed terms such as "authority split", "mode-dependent pointer bag", or "phase-bound lifecycle". If such terms are useful, first explain them in ordinary language and include a code-shaped example. See `plain-language-examples.md`.

## Naming Cleanup Prompt

```text
请只做命名和局部可读性清洗，不改变逻辑。

范围：<files or diff>

规则：
1. 删除重复 file/namespace/class/function/object 上下文的名字。
2. 保留 raw/parsed/validated/owned/borrowed/recovered 等审计关键状态词。
3. 局部变量默认 1-3 个语义词；超过 3 个词要有理由。
4. 深链访问超过 2-3 层时，引入局部 const auto& / auto& alias。
5. 不要重命名 public symbol，除非明确列在任务里。
6. 不要改算法、数据结构、fallback、guard 或所有权语义。
7. 必须下钻到函数级、小 helper 级和局部变量级；不能只改类型名、文件级 helper 或 public symbol。
8. 如果一个文件最后只有极少命名改动，要说明该文件函数体内命名为什么已经足够清晰。

输出：
- 改了哪些命名；
- 为什么行为等价；
- 是否有不敢改但建议后续处理的 public naming debt。
- 每个 owned file 的覆盖台账：CHANGED / REVIEWED_NO_CHANGE / FINDING_ONLY / NOT_PRESENT / OUT_OF_SCOPE。
```

## Degree-Sensitive Source Audit Prompt

```text
请站在人类代码审查者视角审计源码，但必须注意“清洗程度”。

不要把可读性清洗理解成一律抽 helper、抽类型、加封装。对于高性能底层 C++、协议偏移解析、buffer/span 游标、压缩流、checkpoint/replay、hot path，直接 offset 访问、集中解析块、短注释和命名常量可能比额外 helper 更可审计。

每个发现都必须说明：
1. 这是普遍可读性问题，还是当前工程情境下才成立；
2. 建议清洗到什么程度；
3. 是否可能清洗过度后更难读；
4. 如果不建议改代码，是否只需要注释、命名常量或文档补充；
5. 如果建议抽 helper/类型，为什么这个抽象不会隐藏关键 offset、生命周期、状态转移或性能事实。
```

## Source-Evidence Expansion Prompt

```text
请站在人类代码审查者视角，寻找当前清洁规则还没有覆盖的 C++ 可读性/可审计性问题。

要求：
1. 不要只重复命名债、镜像 struct、冗余 guard/fallback；
2. 找具体源码证据；
3. 每个发现说明抽象甜蜜点：当前代码是抽象不足、刚好、还是过度；
4. 每个建议说明是减法、命名清洗、展平、注释级补充，还是需要人类批准的结构性新增；
5. 默认优先减法和局部等价清洁；
6. 不建议默认新增 manifest、状态机类、诊断框架、adapter 框架；
7. 所有建议必须说明 O3 优化下是否可能引入结构化性能回退。
```

## Fast Cleanup Implementation Prompt

```text
请在你的独立 worktree 中对指定模块做局部清洗。目标是让代码更接近人类评审友好的抽象甜蜜点，不是加功能。

强制顺序：
1. 先判断这个代码元素是否还需要存在。
   如果在当前业务不变量下没有实用意义，删除或 inline，别再美化它。
2. 对确认保留的代码，再判断名字是否错误或误导。
   名字污染心智模型时要尽早重命名。
3. 然后才判断它是抽象不足、刚好、还是抽象过度。
4. 默认优先做减法：删除、inline、展平、合并、重命名。
5. 只有减法会丢失真实不变量、生命周期边界、性能事实或必要诊断时，才加一点结构。

允许：
- 命名清洗；
- 删除当前业务不变量下没有实用意义的冗余代码；
- 删除/inline 无意义 wrapper；
- 展平无意义结构；
- 合并同 contract 的局部类型；
- 引入局部 alias；
- 补短注释说明已有不变量；
- 小范围移动代码以让主流程更清楚。

禁止：
- 改业务逻辑；
- 修新发现的 bug；
- 改算法；
- 改 fallback 策略；
- 改线程/锁/所有权模型；
- 为了减少行数而删除解释性注释；
- 移动、重命名或展平代码后留下陈旧注释；
- 在 hot path 引入结构化性能回退；
- 为了“看起来更抽象”新增复杂 helper/type。

提交 PR 前自审：
1. 自己重读 diff；
2. 说明为什么行为等价；
3. 说明删除项为什么在当前业务不变量下没有实用意义；
4. 说明重命名项为什么更符合真实心智模型；
5. 说明当前模块原本高于/低于/处于抽象甜蜜点；
6. 说明清洗后如何更接近甜蜜点；
7. 说明注释如何被保留、同步或迁移，尤其是被删除代码块中的不变量、生命周期、阶段边界、fallback 或性能解释是否仍在合适位置；
8. 说明 O3 下不会引入结构化性能回退；
9. 如果发现 bug，单独报告，不在本清洗中修。
10. 给出逐文件覆盖台账。没有逐文件台账的“已清洗某模块”结论不算完成。
```

## Mechanical Public Rename Prompt

```text
请做防御性公共符号重命名。

旧名：<old>
新名：<new>
范围：<repo or subdir>

要求：
1. 替换前确认 worktree checkpoint。
2. 优先使用 clangd/clang-rename/语言服务 rename。
3. 如果使用正则，必须证明旧名长且唯一，并使用词边界或精确 include path。
4. 替换后审查 git diff，确认没有注释、字符串、无关符号误伤。
5. 跑 build/test 或说明未跑原因。
6. 不混入逻辑改动。
```

## Mirror Type Audit Prompt

Use the prompt in `mirror-types-lifecycle.md` when repeated fields, lifecycle wrappers, or same-shape structs are the main concern.

## Full Cleanup Gate Prompt

Use the prompt in `entropy-cleanup-gates.md` before release or final human review.
