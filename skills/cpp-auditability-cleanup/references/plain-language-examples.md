# 人话解释与例子

## 用途

审计报告不能只写内部术语。凡是读者可能不熟悉的概念，都要用一句人话解释，再给一个接近代码形态的例子。目标是让读者知道：

```text
这里到底哪里难读；
为什么它会影响审计；
应该怎么清洗；
什么情况下不该清洗过度。
```

## 手动 std::thread 数组必须审异常路径 join

人话解释：函数里如果手动创建一堆线程，最后再统一 `join()`，那要考虑“线程创建到一半时如果抛异常怎么办”。如果已经创建的线程没有被 join，`std::thread` 析构会直接终止程序。

可疑形态：

```cpp
std::vector<std::thread> workers;

for (const Task& task : tasks) {
    workers.emplace_back([&] { RunTask(task); });
}

DoMoreSetupThatMayThrow();

for (std::thread& worker : workers) {
    worker.join();
}
```

清洗方向：不是引入线程池，而是最小化加一个局部 RAII（资源自动释放）join guard，或者把“创建并确保 join”收成很窄的工具。

不要清洗过度：不要因为这个问题新建复杂 scheduler（调度器）框架。

## 同一资源身份比较应收敛到 owner 附近

人话解释：如果两个地方都在判断“这是不是同一个输入桶/文件/通道/slot”，而判断字段一模一样，那么将来新增字段时很容易只改一处，导致身份规则分裂。

可疑形态：

```cpp
bool SameBucketA(const Bucket& a, const Bucket& b) {
    return a.channel == b.channel && a.date == b.date && a.path == b.path;
}

bool SameBucketB(const Bucket& a, const Bucket& b) {
    return a.channel == b.channel && a.date == b.date && a.path == b.path;
}
```

清洗方向：把比较放到 `Bucket` 身份 owner 附近，例如：

```cpp
bool SameDiscoveredInputBucketIdentity(const Bucket& a, const Bucket& b);
```

不要清洗过度：不要为了这一个比较新建身份注册中心或 manifest（清单）系统。

## mode-dependent nullable pointer bag

人话解释：有些结构体里放了几个指针，但不同输出模式只会用其中一个。比如 ordered 模式用 `ordered_emitter`，sharded 模式用 `sharded_emitter`。这种写法在热路径里可能是为了性能和简单，但读者需要知道“哪个模式下哪个指针有效”。

可疑形态：

```cpp
struct EmitterRuntime {
    OrderedEmitter* ordered = nullptr;
    ShardedEmitter* sharded = nullptr;
};
```

清洗方向：在构造处或类型注释里写清楚：

```text
ordered layout: ordered != nullptr, sharded == nullptr
sharded layout: ordered == nullptr, sharded != nullptr
```

可以在冷路径构造时检查“恰好一个非空”。

不要清洗过度：不要在逐消息热路径里改成虚函数、`std::variant`、动态分发，除非能证明更清楚且不回退性能。

## 同一事实来自多来源

人话解释：同一个东西，比如 `channel_sequence`，在一个函数里既从入参来，又从 encode 后的 identity 来。读者会困惑：哪个才是真的？它们必须相等吗？如果不相等怎么办？

可疑形态：

```cpp
void Emit(u64 channel_sequence, const Observation& observation) {
    OutputIdentity identity = BuildIdentity(observation);
    u64 channel_sequence = identity.channel_sequence;  // 遮蔽了入参
    ...
}
```

清洗方向：用名字说明来源：

```cpp
const u64 input_sequence = channel_sequence;
const u64 output_sequence = identity.channel_sequence;
```

如果业务要求二者相等，就在合适的冷路径或调试边界检查；如果允许不同，就写短注释说明。

不要清洗过度：不要为了两个变量新建一套 identity 框架。

## phase-bound 对象生命周期

人话解释：有些对象先构造出来，后来再绑定 reference、配置或 runtime 资源，然后才允许多线程只读使用。类型名没变，但状态已经变了。读者必须知道“从哪一行开始它才是可用态”。

可疑形态：

```cpp
ProductSpec spec(config);
PreRead(...);
spec.BindRuntimeReferenceAssets(reference);
RunWorkers(spec);  // 这里之后假设 spec 已绑定且只读共享
```

清洗方向：让绑定点更显眼。可以用局部命名、作用域、短注释表达：

```cpp
spec.BindRuntimeReferenceAssets(reference);

// After this point, workers only borrow spec as a read-only bound ProductSpec.
const ProductSpec& bound_spec = spec;
RunWorkers(bound_spec);
```

不要清洗过度：不必默认新增 `BoundProductSpec` 类型。只有误用风险真实存在时再考虑类型化。

## 布尔参数汤

人话解释：一个函数调用里出现好几个 `true/false/0/nullopt`，读者不知道每个开关是什么意思。尤其状态机代码里，这很容易让人漏看副作用。

可疑形态：

```cpp
PopFrontMessage(reason, expected_seq, true, false, 0, std::nullopt, true);
```

清洗方向：轻量方式是先用具名局部变量：

```cpp
const bool advance_committed_sequence = true;
const bool clear_backward_tail = false;

PopFrontMessage(reason, expected_seq, advance_committed_sequence, clear_backward_tail, ...);
```

如果仍然难读，再考虑一个很小的 transition（状态转换）结构。

不要清洗过度：不要把紧凑状态机拆成十几个跨文件 helper，导致读者更难看到整体推进逻辑。

## 协议 offset 热路径可以保持直接写法

人话解释：协议解析里经常按固定偏移读字段，比如第 0 字节是类型，第 1-2 字节是 locate。这种代码虽然“底层”，但直接写在一起有时最容易对照协议文档审计。

可接受形态：

```cpp
constexpr usize kMessageTypeOffset = 0;
constexpr usize kStockLocateOffset = 1;

const char message_type = ReadChar(raw, kMessageTypeOffset);
const u16 stock_locate = ReadU16(raw, kStockLocateOffset);
```

清洗方向：优先补局部常量、短注释、布局小地图。

不要清洗过度：不要给每个字段都抽一个远处 helper：

```cpp
ReadStockLocateFromItchAddOrderMessage(...)
ReadTrackingNumberFromItchAddOrderMessage(...)
```

这种写法可能让 reviewer 反复跳转，反而更难对协议表。

## 低频算法核心不按行数机械拆

人话解释：有些算法函数比较长，但它是一个连续扫描逻辑，比如区间交集、位图扫描、checkpoint replay plan。拆太碎会让读者看不到“双指针怎么推进”“哪个集合还剩多少”。

可接受形态：一个函数里按块写清楚：

```text
1. 准备 hole spans
2. 扫 backup candidate spans
3. 校验 bitmap 覆盖
4. 分组成 replay batches
5. 剩余的记 confirmed gap
```

清洗方向：先加阶段注释、改善局部变量名、说明循环不变量。只有 helper 能命名真实不变量或错误边界时才抽。

不要清洗过度：不要只因为函数长就拆成很多看似优雅的小函数。

## fast subagent 清洗前必须自审

人话解释：负责局部清洗的子代理不能顺手修 bug、改算法、改 fallback 或改性能模型。它的任务是让代码更好读，且行为等价。

自审清单：

```text
我是否只改了命名、局部 alias、无意义 wrapper、注释或小范围展平？
我是否改了业务逻辑？
我是否发现了 bug？如果发现，是否单独汇报而不是混在清洗里修？
hot path 是否新增了虚函数、锁、原子、分配、shared_ptr、重复解析？
O3 下是否有结构化性能回退风险？
```

如果答案不确定，就不要提交清洗 PR，先报告。
