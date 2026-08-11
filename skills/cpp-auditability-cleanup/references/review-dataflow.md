# Dataflow Review For Large AI-Generated C++ Projects

## Purpose

Use this reference when a large C++ codebase needs to be understood or reviewed with AI assistance. The unit of review is not a file, class, or function by default. The unit is a dataflow responsibility packet: a stage, its entry function, its important types, its state changes, and the invariants it establishes or consumes.

## Review Depth Levels

Define "read complete" before starting.

```text
L0: knows startup path, stages, and broad dataflow.
L1: can follow main to the core dataflow and explain each stage responsibility.
L2: reviews core stage input/output, state mutation, error path, and tests.
L3: understands all reachable functions manually.
L4: audits boundary cases, lifetime, errors, concurrency, UB, and performance completely.
```

For a tens-of-thousands-line AI-generated C++ program, two focused days can usually reach L1/L2 with strong AI support, not L3/L4.

## Review Packet

Ask AI to build a table before explaining implementation:

```text
Stage | Entry Function | Files | Core Types | Called Functions | Mutated State | Error Policy | Risk Level | Review Status
```

Each review packet should answer:

```text
What does this stage consume?
What does it emit?
What state does it mutate?
What can fail?
Who calls it?
What does it call?
Which data crosses the stage boundary?
Which invariants are established here?
Which invariants are assumed here?
```

Prefer packets of roughly 200 to 800 effective lines. If a packet grows beyond that, split by sub-stage or responsibility.

## Reading Order

Do not use pure DFS or pure BFS.

Use:

```text
Global: top-down main dataflow map.
Local: bounded DFS inside one stage.
Risk: bottom-up deep dive only for dangerous callees.
```

First pass: draw the map. Do not enter every helper.

Second pass: review each stage packet.

Third pass: deep dive risky functions.

## When To Open A Callee

Do not open every helper on first sight. Classify callees.

Temporarily rely on signature/name/comment when the function is:

```text
pure, stateless, no resource ownership, no I/O, no shared state, no complex error path, and obviously named.
```

Open immediately when it touches:

```text
allocation or release;
reference, pointer, string_view, span, or borrowed lifetime;
shared state, locks, atomics, or cross-thread publication;
ownership transfer across stages;
variant visitor or concept dispatch;
error conversion or fallback policy;
I/O, parsing, serialization, compression, or encoding;
cache, index, state machine, ordering, or recovery;
hot path performance.
```

Tag unknown helpers in a ledger instead of forcing immediate full recursion.

## What Humans Should Review First

For AI-generated C++, prioritize:

```text
stage boundary drift;
where each invariant is established;
error paths with partial state mutation;
concept semantic contracts beyond syntax;
variant coverage and semantic exhaustiveness;
ownership/lifetime of span, string_view, pointers, and moved objects;
hot path repeated parse/allocation/synchronization.
```

AI often produces code where local implementation looks plausible but global contract subtly drifts.

## Review Ledger

Do not mark source files by making incidental edits. Keep a ledger:

```text
[ ] StageName
    [x] input/output reviewed
    [x] main path reviewed
    [ ] error path reviewed
    [ ] tests reviewed
    risk: medium
    notes: fallback policy unclear
```

Use cleanup commits for real fixes:

```text
cleanup(stage): clarify ownership and remove duplicate guards
review(stage): fix invariant handoff
```

## Prompt For AI Route Map

```text
从 main() 开始，按运行时 dataflow 生成 review 路线图。

不要逐文件解释。
不要总结所有代码。
请输出：
1. stage 列表
2. 每个 stage 的入口函数
3. 每个 stage 触及的核心文件
4. 每个 stage 的核心数据结构
5. 每个 stage 的输入、输出、状态变化
6. 每个 stage 的错误路径
7. 每个 stage 的高风险函数
8. 推荐人工 review 顺序
9. 哪些 helper 暂时只需看 contract
10. 哪些函数必须深挖实现
```

## Prompt For One Function

```text
请不要泛泛解释这个函数。
按以下格式 review：

1. 这个函数的 contract 是什么？
2. 输入前置条件是什么？
3. 输出保证是什么？
4. 修改了哪些状态？
5. 调用了哪些重要 callee？
6. 哪些 callee 可以不深入？
7. 哪些 callee 必须深入？
8. 失败路径是什么？
9. 可能的 lifetime / ownership / UB / performance 风险是什么？
10. 建议我下一步读哪个函数？
```
