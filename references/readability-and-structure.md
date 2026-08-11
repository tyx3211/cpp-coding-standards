# 可读性与结构规则

本 reference 来自 `docs/AI_CXX_READABILITY_RULES_ZH.md` 与 `docs/AI_CXX_READABILITY_RULES.md`。中文版本作为主要语气与规则源，英文版本作为覆盖校验源。

## 核心原则

C++ 代码必须由人类工程师阅读、Review（审查）、审计、验收、调试和长期维护。AI 生成的代码不是终点，人类才是最终质量把关者。

必须按以下价值排序写代码：

- 可读性高于最小改动。
- 可读性高于节省 token。
- 可读性高于语言技巧。
- 可读性高于炫耀 C++20 特性。
- 改动更大但结构更清晰的补丁，优于改动更小但结构更丑的补丁。

如果代码虽然功能正确，但让 reviewer 难以看懂主流程、难以做 diff 审查、难以二次审计、难以解释给 mentor / leader、难以继续维护，那么这份改动仍然不合格。

## 绝对优先级

代码修改优先级：

1. 正确性。
2. 可读性。
3. 可审查性。
4. 可维护性。
5. diff 清晰度。
6. 性能。
7. 改动尽量小。

性能优化是允许的，但除非是明确热点且有清晰解释，否则不能以明显降低可读性为代价。

## 编码立场

默认假设每一份补丁都要接受严格的人类审查，包括 reviewer、mentor、tech lead / leader 和后续维护者。

如果改动会让人问出这些问题，补丁方向就是错的：

- 为什么嵌套这么深？
- 为什么业务逻辑塞进 lambda？
- 为什么要跳来跳去才能看懂主流程？
- 为什么不拆成具名 helper？
- 为什么旧抽象明显不合适还硬保留？
- 为什么 diff 虽小但结构明显变差？
- 为什么虽然能跑但 review 成本很高？

## 高层行为规则

- 不追求“改得最少”，追求“最终代码最清晰”。
- 如果现有结构已经不适配新需求，先重构，再整理结构，再实现需求。
- 绝不能为了小 diff 保留已经变差的结构。
- 任何改动都不能恶化读者回答这些问题的能力：主流程是什么、阶段分几步、状态在哪里变化、校验在哪里做、I/O 在哪里做、失败路径在哪里处理、所有权/生命周期模型是什么。
- 优先写成自上而下、顺序展开、阶段明确的代码，例如 `parse -> validate -> transform -> apply -> emit`。
- 一旦出现“再塞一个 if、再加一个布尔开关、再多捕获一个变量、再多一个局部 lambda、再往拥挤分支里补逻辑”的趋势，停止局部 patch，先重整结构。

## 结构规则

- 主动避免深层嵌套：
  - 0-2 层有意义缩进：正常；
  - 3 层：警戒，考虑提取逻辑；
  - 4 层及以上：必须重构。
- 如果改动会让函数超过 3 层有意义缩进，先重构再继续。
- 优先使用 early return（提前返回）、guard clause（保护式早退）、短小具名 helper、分阶段处理、职责清晰的状态对象。
- 不要为了减少一点重复而接受更深嵌套。
- 除非函数极短且极明显，否则不要把解析、校验、决策、状态修改、路由、日志、指标、序列化、I/O、错误格式化混在一起。
- 一个函数同时包含 3 类及以上职责时，必须拆分。
- 函数可以协调流程，但必须只有一个清晰的主职责。
- 有真实语义的逻辑必须具名，例如 `ShouldRepairGap(...)`、`BuildBucketMetadata(...)`、`ValidateSequenceWindow(...)`。
- helper 必须提升理解，不是把代码搬家。只有当它命名真实概念、显著缩短调用方、隔离阶段、隔离稳定策略边界或隔离易错逻辑时，才值得提炼。
- 不要拆出会迫使读者频繁跳转、却不能提升理解的小碎 helper。

## Lambda 规则

lambda 只允许用于非常局部、非常简单的动作，例如简短 comparator（比较器）、predicate（谓词）或明显的 STL 局部回调。

出现以下任一情况，lambda 必须改成具名 helper 或具名函数对象：

- 超过 8 行；
- 有分支；
- 有循环；
- capture 超过 2 个变量；
- 修改外部状态；
- 脱离当前作用域；
- 表达业务语义，而不是小型 plumbing（局部胶水逻辑）。

除非 lambda 极短、作用域极小、capture 一眼可见，否则避免 `[&]` 和 `[=]`。优先显式捕获。

禁止 lambda 套娃。不要把 lambda 叠成嵌套结构，也不要用 lambda 伪造局部框架。如果一个函数内部看起来搭了个小框架，就应停下来重写。

## 抽象规则

- 禁止投机性抽象。不要因为两段代码“有点像”就急着抽象。
- 只有在边界稳定、概念清晰时，才允许新增抽象。
- 任何新类、新 helper、新 policy、新 strategy、新 adapter，都必须能用一句自然语言准确解释职责。
- 如果抽象只是在减少几行重复、藏住分支、延后决定或维持小补丁，它大概率是坏抽象。
- 需求变化会导致抽象腐化。不要为了复用已有结构而把新需求塞进已经不符合领域语义的抽象里。
- 如果抽象已经不适配，应该重塑它，甚至删除它。
- 为了保持清晰，允许少量重复代码。
- 不要把两段直白清楚的逻辑硬合并成一个参数化、间接化、泛型化的复杂框架。

## Wrapper / Adapter 抽象规则

Wrapper（包装层）、adapter（适配层）、facade（门面层）、helper（辅助函数）和中间 struct（结构体）不是按数量判断好坏，而是按职责判断。每一层必须至少承担下面一种责任：

- 所有权责任：创建、持有、释放或转移资源。
- 生命周期责任：保证 view / span / pointer / reference 不越过被借用对象生命周期。
- 语义责任：做真实解析、校验、状态推进、错误边界、业务投影或不变量保护。
- 性能责任：缓存结果、减少重复计算、减少虚调用、复用 scratch buffer（临时缓冲区）、改善数据局部性。
- I/O 或并发边界责任：隔离文件、网络、队列、锁、线程、批处理或 backpressure（反压）。
- 架构边界责任：阻止产品私有实现泄漏进通用层，或阻止外部动态接口污染静态高性能核心。

如果一层只能解释为“转发一下”“换个名字”“枚举值互转”“为了统一风格包一下”“以后可能用到”，通常就是坏抽象。除非它位于明确的外部协议边界、ABI 边界、序列化边界或静态/动态分发边界，否则应当删除、内联，或合并到真正承载语义的邻近层。

### 反向例子：只转发、只改名、只枚举转换

下面这种包装没有建立新语义，也没有承担生命周期或性能责任。它只是把已有枚举换名，再把已有 view 原样复制一遍，调用方还要在两个几乎相同的类型之间来回转换：

```cpp
enum class ProductFrameKind {
    kMalformed,
    kHeartbeat,
    kBusiness,
};

ProductFrameKind ConvertFrameKind(GenericFrameKind kind) {
    switch (kind) {
        case GenericFrameKind::kMalformed:
            return ProductFrameKind::kMalformed;
        case GenericFrameKind::kHeartbeat:
            return ProductFrameKind::kHeartbeat;
        case GenericFrameKind::kBusiness:
            return ProductFrameKind::kBusiness;
    }
}

struct ProductFrameView {
    GenericSessionId session_id;
    u64 first_sequence = 0;
    ProductFrameKind kind = ProductFrameKind::kMalformed;
    std::span<const byte> payload;
    usize cursor = 0;
};

ProductFrameView ParseProductFrame(std::span<const byte> payload) {
    GenericFrameView frame = ParseGenericFrame(payload);
    return ProductFrameView{
        .session_id = frame.session_id,
        .first_sequence = frame.first_sequence,
        .kind = ConvertFrameKind(frame.kind),
        .payload = frame.payload,
        .cursor = frame.cursor,
    };
}
```

更好的做法是直接复用 `GenericFrameView`，只在真正进入产品消息解析时建立产品自己的 message slice（消息切片）：

```cpp
struct ProductMessageSlice {
    u64 sequence = 0;
    char message_type = '\0';
    std::span<const byte> raw_message_bytes;
};

bool NextProductMessage(GenericFrameView* frame, ProductMessageSlice* out) {
    GenericMessageSlice generic_message;

    if (!NextGenericMessage(frame, &generic_message)) {
        return false;
    }

    if (generic_message.payload.size() < kProductHeaderSize) {
        frame->kind = GenericFrameKind::kMalformed;
        return false;
    }

    *out = ProductMessageSlice{
        .sequence = generic_message.sequence,
        .message_type = static_cast<char>(generic_message.payload[0]),
        .raw_message_bytes = generic_message.payload,
    };
    return true;
}
```

### 正向例子：包装层承担生命周期或性能责任

下面这种 wrapper 是合理的，因为它取得底层 iterator（迭代器）所有权，并缓存 `Valid()` / `key()` 结果，避免热路径重复虚调用，同时让调用方看到稳定接口：

```cpp
class IteratorWrapper {
 public:
    explicit IteratorWrapper(Iterator* iter) { Set(iter); }
    ~IteratorWrapper() { delete iter_; }

    void Set(Iterator* iter) {
        delete iter_;
        iter_ = iter;
        Update();
    }

    bool Valid() const { return valid_; }
    Slice key() const { return key_; }

    void Next() {
        iter_->Next();
        Update();
    }

 private:
    void Update() {
        valid_ = iter_ != nullptr && iter_->Valid();
        if (valid_) {
            key_ = iter_->key();
        }
    }

    Iterator* iter_ = nullptr;
    bool valid_ = false;
    Slice key_;
};
```

这类包装可以用一句话解释：它持有底层对象生命周期，并缓存热路径状态，减少重复工作。它比“只转发、只改名、只枚举转换”的包装更接近高质量 C++ 项目里的常见做法。

### Wrapper 审查清单

审查每个函数、struct 或 class 时，先问：

- 如果删除这一层，调用方是否只少了一次跳转，而语义没有损失？
- 这一层是否只是把 A 类型逐字段复制成 B 类型，且 B 没有新增不变量？
- 这一层是否只是把 enum A 的每个值一一映射到 enum B，且没有协议边界或错误语义变化？
- 这一层是否只为了“统一接口形状”存在，但调用点数量很少、语义也不稳定？
- 这一层是否让读者必须在多个文件之间跳转，才能看懂一个本来直白的流程？

如果答案偏“是”，优先收缩这层。保留 wrapper 时，必须能写出一句明确理由，例如：

- “这个对象持有 scratch buffer，返回 span 借用它。”
- “这个对象把外部动态接口隔离在边界外，内部继续走静态模板核心。”
- “这个 helper 在启动期预计算 writer 路由表，避免逐消息查找。”
- “这个 adapter 是唯一允许产品私有实现跨到通用 concept 的边界。”

## 类型与语法规则

- C++20 特性可以用，但不是必须用。每个特性都必须服务于可读性、正确性或明确的安全性，否则不要用。
- 只有右值类型一眼可知，或显式类型反而制造噪音时，才用 `auto`。
- 重要类型、业务关键类型、所有权敏感类型不要隐藏。
- 不要把复杂逻辑压成致密表达式链、多重三元表达式，或看似优雅但隐藏控制流的 pipeline（流水线式链式写法）。
- 优先写成显式语句和显式阶段。
- 避免 bool soup（布尔变量汤）：不要不断新增布尔变量，再让它们穿过多个作用域。如果逻辑依赖太多布尔值，应提升为概念、阶段或状态对象。
- 避免局部可变状态失控。不要在长函数里堆积大量跨分支更新的局部变量。如果局部状态难以追踪，重构为具名状态对象、更清晰的阶段边界或更明确的 helper 返回值。

## Diff 与迭代规则

好的改动在 review 中应该呈现为：

- 新增一个 helper；
- 新增一个阶段；
- 新增一个清晰分支；
- 先重构再加行为。

坏的改动通常表现为：

- 在旧补丁上继续打补丁；
- 再多一层条件嵌套；
- 再多一个局部 callback；
- 在既有缠绕逻辑中继续塞 flag；
- 多处零散修改，必须靠脑内重建才能看懂。

如果改动难以用几句简单话解释，通常说明结构错了。不要用“因为原结构不好动”“为了少改一点”“先临时这样 patch”作为理由。

每次非平凡需求变更前都要问：

- 现有结构还适合吗？
- 这是在扩展一个仍然有效的抽象，还是说明抽象已经失效？
- 如果继续沿用当前形状，下一个需求会不会更丑？

如果答案偏负面，先重构。

## Fallback 与 Fail-Fast

除非需求明确要求，或有清晰、可解释的业务语义支撑，否则不要擅自新增 fallback（兜底路径）。

不要静默降级、吞错继续、猜默认值继续运行，或为了兼容不明确场景顺手加一层保底逻辑。AI 常见问题是一看到异常路径或不确定状态就本能“兜一下”，这会污染主流程、模糊语义、增加 review 成本，也让后续难以区分业务要求和 AI 自作主张。

当语义不清、前置条件不满足、不变量被破坏，或继续执行只会隐藏真实问题时，默认允许并优先选择 fail-fast（快速失败）。

原则：

- 没有明确要求 fallback 时，不要主动 fallback。
- 无法确认正确语义时，优先 fail-fast。
- 宁可在边界处清晰失败，也不要把真实错误藏进看似稳妥的兜底逻辑里。

每一个 fallback 和 fail-fast 位置都必须用统一醒目的注释标记：

```cpp
// [AI_DECISION][FAIL_FAST]: ...
// [AI_DECISION][FALLBACK]: ...
```

要求：

- `FAIL_FAST`：说明为什么立即失败更清晰、更安全。
- `FALLBACK`：说明触发条件、为什么需要 fallback、为什么不直接 fail-fast。
- 不要把 fallback 当成逃避重构、逃避语义澄清或逃避结构整理的手段。

## 强制重构触发条件

出现以下任一情况，必须停止原地 patch，先重构：

- 函数达到 4 层及以上缩进；
- lambda 已经不再平凡；
- 一个函数混合多种职责；
- 为了接新需求又要多一个控制 flag；
- 为了接新需求又要多 capture 几个变量；
- 新逻辑只能插进本就很挤的分支树；
- 主流程已经无法从上到下直观看清；
- 理解函数需要在多个局部 helper 间来回跳转；
- 补丁大小保住了，但可读性变差；
- 正在修改的抽象已经不再符合真实领域模型。

## 格式与空行

- 使用 `clang-format` 做机械格式化。
- 保持仓库格式一致。
- 逻辑阶段切换处允许并建议保留 2 个空行，例如早退判断 -> 主分支 -> 资源释放/统计。
- 同一控制流链（`if / else if / else`）内部不随意插入空行。
- 大括号风格保持 `if (...) {` 同行，但 `else`、`catch`、`while` 另起一行，采用既有 Stroustrup-like（折中 Stroustrup 风格）。
- 为了阅读方便，`if`、`while`、`for`、`switch`、`do-while` 前后可用一行空行分隔，但不要打断连续控制流链。

## 输出要求

对于任何有意义的代码改动，必须简短说明：

1. 改了什么；
2. 为什么现在的结构更容易 review；
3. 是否先做了重构；
4. 哪些职责被拆开；
5. 如果涉及可读性/性能权衡，为什么合理。

如果没有必要重构，也必须说明为什么当前结构依旧可读。

## 禁止行为

绝对不能：

- 为了最小改动而保留坏结构；
- 为了不提 helper 而继续堆 lambda；
- 把业务逻辑藏进 STL callback；
- 再加一个布尔开关来逃避重构；
- 在没有稳定边界时硬加一层抽象；
- 用“现代 C++”代替清晰表达；
- 生成 `helper`、`util`、`common`、`process_impl`、`handle2` 这种无语义名字；
- 输出虽然能跑但 review 很痛苦的代码；
- 在非热点路径为了微优化牺牲清晰度；
- 因为代码短、代码巧、代码炫，就自认为是好代码。

## 优先采用的写法

优先：

- early return；
- guard clauses；
- 短小具名 helper；
- 自上而下的 orchestration（流程编排）；
- 显式状态变迁；
- 显式错误处理；
- 关键位置使用显式类型；
- 把解析、校验、修改、I/O 隔离成阶段；
- 用有语义的名字表达逻辑单元。

避免：

- 深层 `if/else` 嵌套；
- 一个长 `switch` 混杂多种职责；
- lambda 密集 orchestration；
- 在算法回调中塞业务逻辑；
- 过度泛化的 helper；
- 隐式状态耦合；
- 带很多可变局部变量的长函数；
- 用长参数列表假装不需要整理 object model（对象模型）。

一句话工作模式：为了让人类更容易 review、解释、diff、维护代码，可以接受更大范围的重构和更多 token；绝不能为了小补丁而把代码改丑。
