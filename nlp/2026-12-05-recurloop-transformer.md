# Recurloop Transformer: Superposition Across Depth and Tokens

**参数不变让模型横竖都循环**

- 论文 Paper: [arXiv 2612.03907](https://arxiv.org/abs/2612.03907)
- 单位 Affiliation: 中关村学院、中关村人工智能研究院、中国科学技术大学、北京大学、中国科学院大学、南京大学
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-05
- 视频 Videos: [YouTube 中文](https://youtu.be/Qv827oVZPaQ) · [YouTube English](https://youtu.be/K6SGEW9Mp78) · [B站](https://www.bilibili.com/video/BV11FkezbErM)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇中关村学院和北京大学等单位的论文，名字叫 Recurloop Transformer，副标题是，在深度和 token 两个方向上叠加计算。

它想回答的问题是，参数量固定不变，语言模型的能力还能往上推多少。

### 问题

过去大模型变强，基本靠参数、数据、算力一起加。作者关心两种情况，一种是高质量数据有限，反复训练收益越来越小，要从固定的数据里榨出更多能力。另一种是新数据管够，要让每一份训练算力换来更多性能。

参数不变还想更强，就得让同一套权重多算几遍，而不是每个 token 每一层只过一次。作者把这叫 superposition，也就是让共享的权重，承担多步计算。

### 以前的方法

自回归语言模型，有两个方向可以循环。第一个是纵向，也就是深度方向。Looped Transformer 让同一组层，在每个 token 上反复迭代，相当于用同样的参数，堆出更深的网络。

但它有个浪费，每个 token 算出来的最终状态，预测完下一个词就扔掉了。

第二个是横向，也就是 token 方向。有一类方法，把每个位置最后的连续状态，直接传给下一个 token，让前面算过的东西接着往后用。不过这些方法的网络深度是固定的，不在深度上循环。

两个方向看起来正好互补。作者先做了一个最直接的实验，把已有的两种横向反馈方法，Recycler 和 Full-bandwidth，直接接到一个 1.13 亿参数的 Looped Transformer 上，在相同训练算力下比较。

结果两种都比不加反馈的普通 Looped 差，验证集交叉熵分别是 2.102 和 2.118，普通 Looped 是 2.098。也就是说，简单拼起来，不但没有叠加收益，反而变差了。

### 核心想法

为什么会变差。作者的分析是，这两种做法，都把当前 token 的表示，和从上一个位置带过来的历史状态，挤进了同一条残差通道。

他们用线性探针来看，就是用一个简单的线性模型，检查能从中间表示里还原出多少信息。结果显示，挤在一起会冲掉当前 token 本身的信息。比如 Recycler，还原当前 token 的 R 方只有 58.8%，比他们最终的设计低了 24 个百分点。

所以核心想法就一句话，保留一条不受干扰的 token 通道。当前 token 走一条路，历史信息走另一条路，再让网络自己学怎么混合。

### 方法

具体有三个设计。第一个是带门控、按 RMS 重新缩放的反馈。上一个位置的状态，先经过一个由当前 token 决定的门，挑出有用的部分，再把幅度缩放到和 token 表示差不多，既不会太弱被淹没，也不会太强盖过 token。

第二个是不对称的双通道。第一条通道只放原始的 token 表示，第二条通道放 token 表示，加上 0.3 倍的反馈。两条通道之间，用一种叫 Dynamic Hyper-Connections 的机制，在每一层动态混合。

作者比较过对称的做法，就是两条通道放一样的混合输入，结果明显更差。他们还发现，不对称的输入，让第一层自发学出了正负相反的权重，像一个差分放大器，把送进注意力和第二条通道的历史信号比例，放大了 2.2 倍。

第三个是训练时的多遍调度。横向循环如果一个 token 一个 token 地串行训练，会太慢。作者的做法是，整段序列先跑一遍，把每个位置的输出状态右移一位，作为下一遍的输入，再跑一遍。这样每一遍，都能在整段序列上并行。

损失只算在第二遍及以后，第一遍只负责给后面提供状态。训练里每 8 步，有 7 步跑两遍，1 步跑三遍。作者比较了几种调度，这种周期性的安排效果最好。

每一遍内部，还是 Looped Transformer 那一套，中间的共享核心层迭代多次，评测时默认迭代 8 次。

推理时还有一个问题。以前这类模型生成时，每个新 token 只跑一遍，反馈一路往后滚，和训练时固定的遍数对不上。可如果每生成一个 token，都把整个前缀重跑两遍，又太慢。

作者的办法叫 Parallel KV caching。KV cache 就是模型为前文缓存的中间结果。他们让每一遍各自维护一份 KV cache，因为每一遍只依赖前一个位置、上一遍的状态，同一个新 token 的几遍互相独立，可以打成一个批次一起算。代价是 KV cache 要翻倍。

### 实验和效果

实验设置。作者训练了四个尺寸，1.13 亿、4 亿、7.66 亿和 13 亿参数，分别用 100 亿、400 亿、800 亿和 1300 亿 token。对照组是普通 Transformer 和 Looped Transformer，用同样的分词器、上下文长度和数据集。

比较分两种。一种是训练 token 一样多，一种是训练算力一样多。后一种情况下，基线每个 token 算得少，就要把数据集重复训练好几遍，看到的 token 至少是 Recurloop 的两倍。

结果在表 1。在相同 token 下，四个尺寸上，Recurloop 的验证损失和两项综合分数都比基线好。在相同算力下，它在两项综合分数上也都领先。

最值得看的是 13 亿参数这一档的算力对齐比较。Recurloop 和 Looped 的验证交叉熵都是 1.30，几乎一样，但 GSM8K 数学题从 59.67 提到 73.24，高了 13.57 个点。46 项任务的综合分 Extended46，高了 9.76 个点，46 项里赢了 43 项。

作者的解读是，推理类能力的提升，比单看语言建模损失要明显得多。

效率方面。在完全不重复数据的设置下，1.13 亿参数的 Recurloop，只用一半的训练算力，就达到了 Looped 最终的损失，也就是 2 倍的算力效率。在 4 亿参数、840 亿 token 的固定数据集上，只用 0.418 倍的算力就追平，作者换算成 2.39 倍。

4 亿这组实验里，作者还加了一个只有双通道、没有横向反馈的对照。相对普通 Looped 的损失下降里，双通道机制贡献大约三分之一，横向反馈贡献另外三分之二。

作者把算力上的节省，换算成 H100 上的实际训练时间，达到同样的损失，比 Looped 快 1.64 到 1.85 倍。

还有一个有意思的测试，叫实体追踪。七个盒子，经过若干次改变盒子内容的操作，再问每个盒子里有什么。13 亿这一档，普通 Transformer 和 Looped，在被改动过的盒子上，正确率都只有 4.9%，作者说它们基本是照抄初始状态。Recurloop 是 24.1%，大约 5 倍。

另一个测试，是不写推理过程，直接说出一段 Python 函数的运行结果。Transformer 是 24.3%，Looped 是 30.9%，Recurloop 是 34.8%。

解码方式的影响也很大。同样的权重，用和训练对齐的两遍解码，比只跑一遍的标准解码，13 亿模型在数学和代码四项生成任务上，平均高 7.6 个点。在四个尺寸上，解码速度保留了单遍的 87% 到 93%。

### 和以前方法的对比

再看和公开模型的对比，在表 2。Recurloop 13 亿模型只训练了 1300 亿 token，十项任务平均 55.65，超过 Qwen3.5-2B Base 的 53.60，四项数学和代码任务也都更高。它也超过了 Qwen3-1.7B Base，按作者的估算，用的预训练算力不到后者的五十分之一。

但这张表要小心看。作者自己说，各家的训练数据和配方不一样，这张表反映的是整套系统的效率，不是单纯架构的比较，架构本身要看表 1。而且 Ouro-1.4B 的平均分是 66.65，Qwen3-4B Base 是 64.96，仍然明显更高。

我的判断是，这篇最有说服力的是表 1 和表 3 的受控对比，同样的数据，同样的算力，损失几乎一样，推理和状态追踪却拉开了差距。横向传递状态带来的好处，更多体现在需要多步计算的任务上。

### 局限

论文没有单独写局限一节，但从正文能看出几点。第一，规模最大只到 13 亿参数，更大的模型上是否还成立，还没有验证。

第二，每个 token 的计算量大很多。按作者的统计，训练时 Recurloop 每个 token 的计算量，是普通 Transformer 的 4.2 到 5.1 倍。1.13 亿参数时，单卡每秒处理的 token 数，不到普通 Transformer 的四分之一。所以它的优势，是在算力对齐的前提下说的。

第三，和训练对齐的两遍解码，需要两倍的 KV cache，部署时显存开销更大。

第四，设计上的消融实验，大多是 1.13 亿参数、单个随机种子跑的，有些差距本身不大。

### 未来方向

作者提到的方向，一是扩展到更多残差通道，附录里四通道的版本，损失已经更低，二是扩展到更大的规模。四个模型、预训练数据和代码都已经公开。

我的判断是，这篇给了一条参数固定时继续提升的路线，本质是拿计算换参数。它值不值，取决于更大规模下的效果，以及推理时多出来的计算和显存，能不能被接受。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Zhongguancun Academy and Peking University, with several other Chinese institutions. It's called Recurloop Transformer, superposition across depth and tokens.

The question behind it: if you can't add parameters, how much more can you get out of a language model?

### Problem

Language models have mostly improved by scaling parameters, data and compute together. The authors care about two situations. In one, good data is limited, and training on the same data again and again pays off less each time, so you want more capability out of a fixed dataset. In the other, fresh data is plentiful, and you want more performance for every unit of training compute.

At a fixed size, the only way up is to make the same weights do more work, instead of running each layer once per token. The authors call this superposition: shared weights carrying several steps of computation.

### Prior work

An autoregressive model has two directions you can loop in. The first is vertical, through depth. A Looped Transformer runs the same block of layers over each token several times, which buys a deeper network with no new parameters.

The waste is that each token's final, refined state gets thrown away as soon as the next token is predicted.

The second direction is horizontal, across tokens. Some models pass each position's final continuous state straight to the next token, so earlier computation keeps getting used. But those models have a fixed depth. They don't loop vertically.

The two look like a natural pair. So the authors first tried the obvious thing: take two existing horizontal feedback methods, Recycler and Full-bandwidth, bolt them onto a hundred-and-thirteen-million-parameter Looped Transformer, and compare at the same training compute.

Both came out worse than the plain Looped model. Validation cross-entropy was two point one zero two and two point one one eight, against two point zero nine eight for plain Looped. Simply stacking the two loops didn't add up. It hurt.

### Key idea

Why? The authors' diagnosis is that both methods squeeze the current token's representation and the history carried over from the previous position into one shared residual stream.

They check this with linear probes, small linear models that test how much information can be read back out of a hidden representation. Squeezing the two together washes out the current token. With Recycler, the R-squared for recovering the current token is only fifty-eight point eight percent, twenty-four points below their final design.

So the key idea fits in one line: keep a clean, untouched pathway for the token. The current token travels one road, the carried history travels another, and the network learns how to mix them.

### Method

There are three design choices. First, the feedback is gated and RMS-rescaled. The previous position's state passes through a gate that depends on the current token, which picks out what's relevant, and it's then scaled to match the token embedding, so the history neither fades away nor drowns out the token.

Second, two asymmetric streams. Stream one carries only the raw token embedding. Stream two carries the token embedding plus zero point three times the feedback. A mechanism called Dynamic Hyper-Connections mixes the two streams at every layer.

The authors tested a symmetric version, with the same blended input in both streams, and it was clearly worse. They also found that the asymmetric input leads the first layer to learn weights of opposite sign, acting like a differential amplifier, which raises the share of history signal going into attention and stream two by two point two times.

Third, the training schedule. Running the horizontal loop one token at a time would be far too slow. Instead, the model runs over the whole sequence once, shifts every position's output state one step to the right, and feeds that into a second full pass. Each pass stays parallel across the sequence.

The loss is only applied from the second pass on; the first pass just supplies state. Out of every eight training steps, seven use two passes and one uses three. Among the schedules they compared, this periodic one worked best.

Inside each pass, it's still a Looped Transformer: a shared core block iterates several times, eight by default at evaluation.

Inference raises one more problem. Earlier models of this kind generate with one pass per new token and keep rolling the feedback forward, which doesn't match training, where the number of passes is fixed. Rerunning two full passes over the whole prefix for every new token would match, but it's far too slow.

Their fix is called Parallel KV caching. The KV cache is what a model stores about the text so far. Here each pass keeps its own cache. Since each pass only needs the previous position's state from the pass before it, the passes for a new token are independent, and they can run together as one batch. The cost is twice the KV cache.

### Results

The setup. Four model sizes: one hundred thirteen million, four hundred million, seven hundred sixty-six million, and one point three billion parameters, trained on ten, forty, eighty and one hundred thirty billion tokens. The baselines are a standard Transformer and a Looped Transformer, with the same tokenizer, context length and dataset.

There are two kinds of comparison: the same number of training tokens, and the same training compute. In the second, the baselines do less work per token, so they cycle through the dataset several times and see at least twice as many tokens as Recurloop.

The results are in Table 1. At matched tokens, Recurloop beats the baselines on validation loss and both aggregate scores at all four sizes. At matched compute, it still leads on both aggregate scores at every size.

The headline is the compute-matched comparison at one point three billion. Recurloop and the Looped model have the same validation cross-entropy, one point three zero. But on GSM8K math problems Recurloop scores seventy-three point two four against fifty-nine point six seven, a gap of thirteen point five seven points. On the forty-six-task Extended46 suite it's nine point seven six points ahead, winning forty-three of the forty-six tasks.

The authors read this as reasoning gains outpacing what the language-modeling loss alone would suggest.

On efficiency. With no data repeated at all, the hundred-and-thirteen-million model reaches the Looped model's final loss with half the training compute, a twofold efficiency gain. On a fixed eighty-four-billion-token dataset at four hundred million parameters, it matches it at zero point four one eight times the compute, which the authors express as two point three nine times.

In that four-hundred-million study they also added a control with the two streams but no horizontal feedback. Of the loss reduction over plain Looped, the two-stream mixing accounts for about a third, and the cross-token feedback for the other two thirds.

Translating compute savings into real training time on H100 GPUs, the authors report reaching the same loss one point six four to one point eight five times faster than the Looped model.

One more interesting test is entity tracking. There are seven boxes, a series of operations changes what's in them, and the model is asked what each box contains. At one point three billion, the Transformer and Looped models get only four point nine percent right on boxes that were changed. The authors say they mostly copy the initial state. Recurloop gets twenty-four point one percent, about five times as much.

Another test asks for the output of a short Python function directly, with no written-out reasoning. The Transformer scores twenty-four point three percent, Looped thirty point nine, and Recurloop thirty-four point eight.

Decoding mode matters a lot too. With the same weights, the training-aligned two-pass decoding beats standard one-pass decoding by seven point six points on average across four math and code generation tasks at one point three billion. Across the four sizes, it keeps eighty-seven to ninety-three percent of one-pass decoding speed.

### Comparison

Now the comparison with public models, in Table 2. The one-point-three-billion Recurloop, trained on only a hundred and thirty billion tokens, averages fifty-five point six five across ten tasks, above Qwen3.5-2B Base at fifty-three point six, and it's higher on all four math and coding tasks. It also beats Qwen3-1.7B Base with, by the authors' estimate, less than a fiftieth of its pretraining compute.

Read this table with care, though. The authors themselves say the models differ in training data and recipes, so it measures whole-system efficiency, not the architecture alone. That's what Table 1 is for. And Ouro-1.4B at sixty-six point six five and Qwen3-4B Base at sixty-four point nine six are still clearly ahead.

My read is that the most convincing evidence is the controlled comparisons in Tables 1 and 3. Same data, same compute, nearly identical loss, yet clear gaps in reasoning and state tracking. Passing state across tokens seems to pay off most on tasks that need several steps of computation.

### Limitations

The paper has no separate limitations section, but several points are visible in it. First, the largest model is one point three billion parameters. Whether the gains hold at larger scale is untested.

Second, each token costs much more compute. By the authors' own count, Recurloop does four point two to five point one times the training compute per token of a standard Transformer. At the smallest size, single-GPU training throughput is under a quarter of the standard Transformer's. So the advantages are claims at matched compute.

Third, training-aligned two-pass decoding needs twice the KV cache, which means more memory at deployment.

Fourth, most of the design ablations are single-seed runs at a hundred and thirteen million parameters, and some of the gaps are small.

### Future work

The authors point to two directions: more residual streams, where a four-stream version in the appendix already reaches lower loss, and larger scale. All four models, the pretraining data and the code are released.

My read is that this offers a real path to keep improving at a fixed parameter count, but it's essentially trading compute for parameters. Whether that trade is worth it depends on how it holds up at scale, and on whether the extra compute and memory at inference are acceptable.

That's today's Daily Frontier Papers. The paper is linked in the description.

