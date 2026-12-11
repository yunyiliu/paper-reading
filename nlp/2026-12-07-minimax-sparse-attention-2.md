# MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale

**稀疏注意力为什么不够快**

- 论文 Paper: [arXiv 2612.07395](https://arxiv.org/abs/2612.07395)
- 单位 Affiliation: MiniMax
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-07
- 视频 Videos: [YouTube 中文](https://youtu.be/KZ8qsH5vn0k) · [YouTube English](https://youtu.be/-3SF19nKXVE) · [B站](https://www.bilibili.com/video/BV13qkSzJEU9)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 MiniMax 的论文，名字叫 MiniMax Sparse Attention 2，简称 MSA2，副标题是，面向前沿规模的、硬件高效的长上下文建模。

它要回答的问题是，稀疏注意力省下来的计算量，为什么到了 GPU 上，不一定能变成真正的速度。作者把这套设计用在了 MiniMax-M4 的每一层注意力里，论文说，这是一个 2.74 万亿参数的 MoE 模型。

### 问题

先说背景。现在的大模型越来越多地当 Agent 用，读代码仓库、浏览网页、调用工具，上下文动不动就是几十万到上百万 token，注意力成了训练和推理里最贵的部分。

稀疏注意力的思路是，每个 query 不看全部历史，只看一个轻量的索引器挑出来的一小部分 token。但作者指出，理论上的计算量少了，不等于端到端就快了。

论文点了三个硬件因素。第一是矩阵单元的算术强度，也就是每读一个字节，能做多少矩阵乘法。第二是 softmax 里的 exp，它跑在较慢的特殊函数单元上，矩阵乘法换成低精度后越来越快，exp 就成了瓶颈。第三是计算、通信和显存读取怎么排布。

一组数据很直观。在他们的大模型上、索引压缩之前，处理 16K token 的输入，历史 64K 时，索引器占预填充时间的 16.6%，到了大约一百万 token，占到 66%。负责挑 token 的索引器，自己成了最大的瓶颈。

### 以前的方法

这篇的前作是 MiniMax Sparse Attention 第一版，简称 MSA，用在 MiniMax-M3 上。它分两个分支，索引分支负责挑选 128 个 token 一块的 KV 块，主分支在挑出来的块上算精确的注意力。

它的底座是 GQA，分组查询注意力，也就是几个 query 头共用一组 key 和 value。论文说，MSA 每组只有 16 个 query 头，填不满 GPU 的矩阵运算单元，只能用很大的 128 token 块来凑算术强度。

另外，KV 缓存很大，索引器还要在整段历史上逐个 token 打分。打分和取 KV 块又都卡在每一层的关键路径上，KV 缓存一旦挪出显存，传输延迟就全暴露了。

### 核心想法

MSA2 的核心想法是，保留两个分支的结构，但每一个设计，都按硬件的约束来定。

简单说，主分支要让每次读进来的 KV，被尽量多的 query 头复用。索引分支要去掉 exp，只用低精度矩阵乘法和取最大值。再让索引提前两层开始算，把打分和搬数据都挪出关键路径。

### 方法

先看主分支。MSA2 从 4 个 KV 头的 GQA，换成了 MQA，也就是 128 个 query 头只共用一个 KV 头。头的维度从 128 翻倍到 256。

更进一步，每个 token 只缓存一个 256 维的向量，它既当 key 又当 value，主分支的缓存因此降到 MSA 的四分之一。论文说，这还让注意力内核回到以 query 为外层循环的写法，块大小可以缩到 16 个 token。

为什么头维度要加大。作者在小模型上做了对比，计算量和缓存大小都对齐。头维度 128 时，key 和 value 共用一个向量，效果变差，比如 GSM8K 从 35.2 掉到 31.6。头维度 256 时，共用反而略好，MMLU 从 48.8 到 50.3。作者的解释是，一个向量要同时当 key 和 value，需要足够的容量。

还有一个细节，叫无旋转的 value。位置编码 RoPE 只作用在 256 维里的 64 维上，key 用完整的向量，value 只取没旋转过的 192 维。论文说，这样在 BF16 和 FP8 这种低精度下，就不会出现旋转再逆旋转带来的数值误差。

再看索引分支。因为 128 个 query 头要共用一套选块结果，一个索引头不够用，MSA2 用了 16 个索引 query 头，共用一个索引 key 头。

打分的方法很简单，对每个块，在 16 个头和块里的 token 上，取原始分数的最大值，不做 softmax 归一化，所以推理时完全不需要算 exp。

这里有个隐患。每个头的分数尺度如果不一样，某个头整体偏高，就会主导取最大值的结果。作者在训练目标里加了一个约束，让各个头的归一化项保持一致，实现上，就是让所有头共用一个归一化项。

第三个设计，叫两层前瞻。第 n 层的索引器，读的是第 n 减 2 层注意力之后、MoE 之前的隐藏状态，但用的还是第 n 层自己的索引参数。

这样，索引打分可以和前面层的 MoE 计算、专家并行的通信重叠，选中的 KV 块也可以提前从主机内存搬过来。这张图里，a 没有前瞻，索引和搬数据卡在关键路径上，b 有前瞻，它们藏进了前面层的执行里。

块大小定为 16 个 token，还有一个考虑。用 FP8 存 256 维的共享向量，16 个 token 正好是 4 KB，等于一个 SSD 页。

最后是索引 key 压缩，叫 Softmax Pool。作者用一个可学习的探针向量，给每 4 个相邻的索引 key 算一组 softmax 权重，加权合成一个。索引 key 的缓存和打分计算，都降到四分之一。

为什么不直接取平均。论文的分析是，一个块重不重要，往往由少数几个关键 token 决定，平均会把它们和无关的邻居搅在一起，冲淡信号。

### 实验和效果

先看去掉 exp 的影响。在 128K 的提示上，作者对比了带归一化和直接取原始最大值两种选块方式。整体有 13.24% 的块被换掉了，但都集中在边界附近，排名前 32 的块只变了 0.43%，捕获的注意力质量是 90.68% 对 90.40%，几乎一样。

在小模型上端到端训练，直接取最大值的效果，和精确归一化持平或略好。

但论文报告，在大规模训练里，如果不加那个跨头的约束，索引器的归一化项会明显漂移，长上下文检索很快崩掉。加上约束后，训练是稳定的。

再看前瞻。不重新训练，直接把已有模型换成两层前瞻，RULER-32K 多 key 检索从 81.80% 掉到 70.20%，其他几项指标基本不变。

但在训练中途切换、继续训练之后，语言模型损失平均只高 0.002，没有尖峰。RULER-32K 多 key 第一次评测就追平了基线，更难的 RULER-128K 多 key，在 17.5K 步时到了 99.8%，超过了没有前瞻的基线。

索引 key 压缩也类似。不训练、直接压缩 4 倍，在 RULER-24K 上和不压缩的基线基本持平。训练中切换之后，RULER-256K、RULER-512K 和 LongBio-512K 短暂下降，在大约 4200 亿个训练 token 之内，恢复到切换前的水平或略高，MRCR-512K 则一直稳定。

系统层面，论文报告，MSA2 的稀疏注意力内核，在 BF16 训练里，前向是 MSA 的 3.98 倍，反向是 1.54 倍，在 FP8 推理里，预填充是 4.48 倍，解码是 8 倍。整体上，每个 token 每一层的 KV 缓存，降到了 MiniMax-M3 的四分之一。

训练用的上下文并行系统叫 MagiSparse。在 512K token 的训练批次上，只传真正会被注意到的 KV，通信量少了 68.7%，再在节点层面合并请求，剩下的跨节点流量又少了 77.2%。

### 和以前方法的对比

这张图把几家的稀疏注意力内核放在一起，有 Qwen 的 QSA、GLM 的 DSA、DeepSeek-V4-Pro 的 CSA，还有第一代 MSA。在四种负载上，MSA2 的吞吐都是最高的，比如 FP8 解码，DeepSeek-V4-Pro 的 CSA 是 MSA 的 6.30 倍，MSA2 是 8 倍。

要注意，论文说每种方法都是按它自己模型的头配置测的，所以这比的是整套设计在内核上的效率，不是同一个模型换不同的内核。

设计思路上，作者也试了别人的做法，比如直接复用前面一层的选块结果。相邻层的选块重合超过 60%，但直接复用，会让多 key 检索掉到接近零，所以 MSA2 用前面层的隐藏状态，配本层自己的索引器重新算。

我的判断是，这篇最有价值的地方，是把一件常被忽略的事讲透了，稀疏注意力的瓶颈，已经从计算量转到了 exp、显存带宽和调度上，而且每个设计选择，都配了对应的消融实验。

### 局限

局限也要说清楚。第一，压缩索引 key 对单个 token 的检索目标不友好。在一个 128K 的单 token 大海捞针测试里，全部压缩的准确率是 74.50%，不压缩是 94.50%。作者给的缓解办法是，推理时留 5 层不压缩，能恢复到 93.38%，但因为在这类合成测试以外没看到退化，默认配置仍然是全部压缩。

第二，主分支的很多架构对比，是在小规模的消融模型上做的，大模型上展示的，主要是训练曲线和长上下文检索。

### 未来方向

作者提到了三个方向。固定窗口的压缩对目标的位置敏感，需要对边界更稳、或按内容自适应的压缩。前瞻让显存占用和上下文长度脱钩，可以往 SSD 存 KV 这种更深的存储层级走。他们还认为，矩阵单元会继续跑得比特殊函数单元和显存带宽快，按硬件协同设计会越来越必要。

我的判断是，对做长上下文和 Agent 推理的团队，这篇给了一张很具体的清单，共享 KV、去掉 exp、提前选块、压缩索引，每一项都可以单独借鉴。

我的判断是，也要看到，8 倍只是注意力内核的数字，论文没有给出 MiniMax-M4 整体的端到端推理速度，也没拿 M4 和别的模型比综合能力，实际收益要看后续公开的数据。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from MiniMax: MiniMax Sparse Attention 2, or MSA2, subtitled hardware-efficient long-context modeling at frontier scale.

The question behind it: why don't the compute savings of sparse attention automatically turn into real speed on a GPU? The authors put their answer into every attention layer of MiniMax-M4, which the paper describes as a two point seven four trillion parameter mixture-of-experts model.

### Problem

Some context first. Models are now used as agents that read repositories, browse the web and call tools, so contexts routinely run from hundreds of thousands to millions of tokens, and attention becomes the dominant cost of training and serving.

Sparse attention handles this by letting each query look at only a small set of tokens picked by a lightweight indexer. But the authors point out that cutting theoretical FLOPs doesn't automatically make the whole thing faster.

They name three hardware factors. First, arithmetic intensity, meaning how much matrix math you get per byte you read. Second, exponentials: softmax needs them, they run on slower special-function units, and as matrix multiplies move to lower precision, those exponentials start to dominate. Third, how you schedule compute, communication and memory access.

One number makes the problem concrete. On their large model, for a sixteen-thousand-token input chunk before any index compression, the indexer takes sixteen point six percent of prefill time at a sixty-four-thousand-token history, and sixty-six percent at about a million tokens. The component that picks the tokens has become the bottleneck.

### Prior work

The predecessor is the first MiniMax Sparse Attention, MSA, which powers MiniMax-M3. It has two branches: an Index Branch that picks key-value blocks of one hundred twenty-eight tokens, and a Main Branch that computes exact attention over the chosen blocks.

It was built on grouped-query attention, where several query heads share one set of keys and values. The paper says that with only sixteen query heads per group, MSA couldn't fill the GPU's matrix units, so it needed those large one-hundred-twenty-eight-token blocks to keep arithmetic intensity up.

On top of that, separate keys and values for several groups made the KV cache large. The indexer still scored every token in the history. And both scoring and fetching the chosen blocks sat on every layer's critical path, so once the KV cache was moved off the GPU, the transfer latency was fully exposed.

### Key idea

The key idea of MSA2 is to keep the two-branch structure, but let hardware constraints decide every design choice.

In short: the Main Branch should reuse every key-value byte it loads across as many query heads as possible. The Index Branch should drop exponentials and use only low-precision matrix multiplies and max operations. And block selection should start two layers early, so scoring and data movement leave the critical path.

### Method

Start with the Main Branch. MSA2 replaces four-head grouped-query attention with multi-query attention: one hundred twenty-eight query heads sharing a single key-value head. The head dimension doubles, from one hundred twenty-eight to two hundred fifty-six.

Going further, each token caches just one two-hundred-fifty-six-dimensional vector that serves as both key and value, which cuts the Main Branch cache to a quarter of MSA's. According to the paper, this also lets the attention kernel go back to a query-outer loop, with blocks as small as sixteen tokens.

Why the wider head? In small ablation models with compute and cache size matched, sharing one vector for key and value at head dimension one twenty-eight hurts: GSM8K, for example, drops from thirty-five point two to thirty-one point six. At two fifty-six, sharing is slightly better, with MMLU going from forty-eight point eight to fifty point three. The authors' explanation is that one vector doing two jobs needs enough capacity.

Another detail is the rotary-free value. The RoPE position encoding touches only sixty-four of the two hundred fifty-six dimensions. The key uses the full vector, while the value keeps only the one hundred ninety-two unrotated dimensions. The paper says this avoids the rounding error of rotating and un-rotating in low precision like BF16 and FP8.

Now the Index Branch. Because all one hundred twenty-eight query heads share one block selection, a single index head isn't enough, so MSA2 uses sixteen index query heads sharing one index key head.

Scoring is simple. Each block gets the maximum raw score across the sixteen heads and the tokens inside it, with no softmax normalization, so inference needs no exponentials at all.

There's a catch. If one head's scores sit on a higher scale than the others, it dominates the maximum. So the training objective adds a constraint that keeps the heads' normalizers aligned, and in practice that means replacing each head's own normalizer with one shared across all heads.

The third piece is a two-layer lookahead. The indexer of layer n reads the hidden state of layer n minus two, after its attention and before its mixture-of-experts block, but still uses layer n's own indexer weights.

That lets index scoring overlap with the earlier layers' expert computation and expert-parallel communication, and lets the chosen blocks be prefetched from host memory. In this figure, panel a has no lookahead, so indexing and transfers sit on the critical path, while in panel b they are hidden behind the preceding layers.

The sixteen-token block size has another reason. In FP8, sixteen tokens of the shared two-hundred-fifty-six-dimensional vector take exactly four kilobytes, a single SSD page.

Finally, index-key compression, called Softmax Pool. A learnable probe vector computes softmax weights over every four neighboring index keys and merges them into one. That cuts both the index-key cache and the scoring compute by four times.

Why not just average them? The paper's analysis shows that a block's importance usually comes from a few salient tokens, and plain averaging mixes them with uninformative neighbors and dilutes the signal.

### Results

First, the effect of dropping exponentials. On one-hundred-twenty-eight-thousand-token prompts, the authors compare selection with normalization against raw-max selection. Thirteen point two four percent of blocks change overall, but mostly near the cutoff: only zero point four three percent of the top thirty-two blocks change, and the attention mass captured is ninety point six eight versus ninety point four zero percent.

Trained end to end in a small model, raw-max scoring matches or slightly beats exact normalization.

But the paper reports that in large-scale training without the cross-head constraint, the indexer's normalizers drift badly and long-context retrieval collapses. With the constraint, training stays stable.

Next, lookahead. Switching an existing model to two-layer lookahead with no retraining drops RULER thirty-two K multi-key retrieval from eighty-one point eight to seventy point two percent, while the other metrics barely move.

With continued training after a mid-training switch, though, language-model loss is only zero point zero zero two higher on average, with no spike. RULER thirty-two K multi-key matches the baseline at the first evaluation, and the harder RULER one-twenty-eight K multi-key reaches ninety-nine point eight percent at seventeen and a half thousand iterations, above the no-lookahead baseline.

Index compression behaves similarly. Compressing four times with no training roughly matches the uncompressed baseline on RULER at twenty-four K. After switching during training, RULER at two-fifty-six K and five-twelve K and LongBio at five-twelve K dip briefly, then recover to their pre-switch level or slightly above within about four hundred twenty billion training tokens, while MRCR at five-twelve K stays stable throughout.

On the systems side, the paper reports that MSA2's sparse attention kernels reach three point nine eight times MSA's throughput in the BF16 forward pass and one point five four times in the backward pass, and four point four eight times in FP8 prefill and eight times in FP8 decoding. Overall, the KV cache per token per layer is four times smaller than in MiniMax-M3.

Training uses a context-parallel system called MagiSparse. On five-hundred-twelve-K-token training batches, sending only the key-value entries that are actually attended cuts communication by sixty-eight point seven percent, and coalescing requests per node removes a further seventy-seven point two percent of the remaining inter-node traffic.

### Comparison

This figure lines up several sparse attention kernels: Qwen's QSA, GLM's DSA, DeepSeek-V4-Pro's CSA, and the original MSA. MSA2 has the highest throughput on all four workloads. In FP8 decoding, for example, DeepSeek-V4-Pro's CSA is at six point three times MSA, and MSA2 is at eight times.

One caveat: the paper says each method was measured with its own model's head configuration, so this compares whole designs at the kernel level, not one model with different kernels swapped in.

On design, the authors also tried other groups' ideas, such as directly reusing the previous layer's block selection. Neighboring layers share more than sixty percent of their picks, yet reusing them directly drives multi-key retrieval to nearly zero, which is why MSA2 recomputes the selection from an earlier hidden state with each layer's own indexer.

My read is that the paper's real value is spelling out something people tend to skip: the bottleneck in sparse attention has moved from FLOPs to exponentials, memory bandwidth and scheduling, and each design choice here comes with its own ablation.

### Limitations

Now the limitations. First, compressing index keys hurts when the retrieval target is a single token. In a single-token needle-in-a-haystack test at one hundred twenty-eight K, full compression scores seventy-four point five percent, against ninety-four point five without compression. The authors' fix is to leave five layers uncompressed at inference, which recovers ninety-three point three eight percent, but since they saw no regressions outside these synthetic tests, the default still compresses every layer.

Second, many of the Main Branch architecture comparisons were run on small ablation models, while the large-model evidence is mostly training curves and long-context retrieval.

### Future work

The authors point to three directions. Fixed-window compression is sensitive to exactly where the target sits, which calls for boundary-robust or content-adaptive compression. Lookahead decouples GPU memory use from context length, opening the door to deeper memory tiers like SSD-backed KV storage. And they expect matrix units to keep outpacing special-function units and memory bandwidth, making this kind of hardware co-design increasingly necessary.

My read is that for teams working on long-context or agent inference, this is a concrete checklist: shared key-value vectors, exponential-free indexing, early block selection and index compression, and each piece can be borrowed on its own.

My read is also that the eight-times figure is a kernel number. The paper gives no end-to-end inference speed for MiniMax-M4 as a whole and doesn't compare M4's overall ability with other models, so the real-world gain will depend on data that isn't public yet.

That's today's Daily Frontier Papers. The paper is linked in the description.

