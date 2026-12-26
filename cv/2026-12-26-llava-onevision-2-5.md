# LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence

**小模型看视频每秒看满30帧**

- 论文 Paper: [arXiv 2612.38897](https://arxiv.org/abs/2612.38897)
- 单位 Affiliation: Glint Lab · MVP Lab
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-26
- 视频 Videos: [YouTube 中文](https://youtu.be/QntQiG5V0e4) · [YouTube English](https://youtu.be/DL70qXLrj_Q) · [B站](https://www.bilibili.com/video/BV1AeSEziErA)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 Glint Lab 和 MVP Lab 的论文，叫 LLaVA-OneVision-2.5，简称 OV2.5。它想让只有 4B 和 9B 参数的多模态模型，看视频能看满每秒 30 帧，而且一边看一边说话。

论文给的数字很直接。9B 版本在 23 个离线视频 benchmark 里，有 22 个超过同尺寸的 Qwen3.5-9B。在其中 10 个 benchmark 上，它追平或超过 Qwen3.5 的最好成绩，用的视觉 token 少了 2.3 到 24.1 倍。

### 问题

先说问题。现在大多数开源的视觉语言模型看视频，用的是均匀抽帧，比如每秒取一帧，每一帧切成一堆视觉 token，再送进模型。

这样做，token 数量跟抽帧频率成正比，抽得越密，token 越多。所以离线看长视频的时候，只能在时间精度和视频长度之间做取舍。

实时场景更难。现在的流式视频助手，一般每秒只看 1 到 4 帧，快速的动作、一闪而过的事件，很容易漏掉。而且很多事情，在它发生之前，你并不知道它重要。

### 以前的方法

一条思路是借用视频编码本身。视频在压缩的时候，编码器已经算过哪里在动、哪里变化大，这些信息就存在码流里，也就是运动向量和残差。

同系列的上一代 LLaVA-OneVision-2，简称 OV2.0，就用码流信息挑图块，拼成 I 画布和 P 画布。I 画布是一整帧，P 画布是从后面很多帧里挑出运动的图块，拼成一帧大小。

但 OV2.0 有两个毛病。第一，它按整段视频的码率阈值来挑，token 数量不可预测，也没法做实时流式。第二，它挑图块时不管空间位置，过度集中在运动剧烈的区域，别的地方就成了盲区。

另一个问题在执行上。有的系统离线和流式用两套权重，有的在生成回答时就停止看画面，有的把一个回答拆到好几个时间步里，这会打乱整段回答的监督，很难和大量离线视频问答数据放在一起训练。

### 核心想法

OV2.5 的核心想法有两个。第一个叫 Adaptive Peak-Canvas，简称 APC，自适应峰值画布。它在固定的 token 预算下，保证画面上每个位置都被覆盖，同时把更多预算分给动得厉害的时间段。

第二个叫 fork-and-commit，分叉再提交。一个主流程一直在看画面，需要回答时，分出一个子流程去写回答，主流程继续看，回答写完再存回主流程，当作记忆。

### 方法

先看 APC。这张图是论文的例子，一段马术跳跃的视频。模型直接从解码器里读出每个小块花了多少比特，比特花得多，说明这里运动或者变化大，额外开销可以忽略。

然后把视频均匀分成几段，每段第一帧保留成完整的 I 画布，保证时间上覆盖均匀。剩下的 P 画布按每段的运动量来分，图里起跳那段动得最多，分到 3 个，落地那段分到 1 个，助跑那段一个也没有。

在每个时间窗口里，APC 对画面上的每一个位置，只取这个位置变化最大的那一帧的图块。这样每个位置只出现一次，图里 12 个位置全部覆盖，而 OV2.0 的挑法只覆盖了 7 个。

挑出来的图块拼成一张 P 画布，但每个小块都保留原来的帧号和行列坐标，位置编码按原始坐标来算，所以模型知道每一块来自哪一帧、哪个位置。

实时的时候规则一样，每秒出一张 I 画布、一张 P 画布。不管一秒进来 24 帧还是 30 帧，每一帧都被检查过，token 预算固定是两张画布。相比之下，按每秒几帧均匀抽，token 随帧数增加，其余的帧直接丢掉。

再看 fork-and-commit。这张图里，用户说，马跳过栏杆的时候告诉我。主流程每秒读入画布，然后输出一个控制 token，要么沉默，要么回答。

输出回答时，主流程把当前上下文冻结成快照，分出一个子解码器，共享同一套参数和 KV 缓存，去生成完整的回答。主流程不停，继续看后面的画面。回答完成后，原样插回主流程，作为记忆。

训练时不需要真的分叉。离线和流式的样本，都写成普通的自回归序列，放进同一个 batch 训练。因为大部分时间步都应该沉默，作者设计了一个 Segment-Balanced Focal Loss，让沉默和回答这两类控制 token 贡献相当。

模型的视觉编码器用 OneVision-Encoder，语言模型用 Qwen3.5，分五个阶段训练。论文还公开了一个流式问答数据集，39.15 万个问答对，来自 9.5 万个完整视频，总长 1.26 万小时。

### 实验和效果

先看离线视频，表 1。主要对手是同尺寸的 Qwen3.5，它和 OV2.5 用同一个语言底座，所以差别主要来自视觉通路和训练方法。9B 版本 23 项里赢了 22 项，4B 版本赢了 21 项。

差距最大的是时间定位，就是找出某件事发生在视频的哪一段。9B 在 QVHighlights 上高 12.7 个点，Charades 高 10.7，ActivityNet 高 10.2。在 JumpScore 上，OV2.5 是 86.1，Qwen3.5 只有 27.1。

高帧率、细微动作类的 benchmark 也普遍领先，比如 TOMATO 高 6.2 个点。9B 唯一输掉的是 Moment-Video，25.7 比 26.0。

效率看图 1。论文报告，在十个 benchmark 上，OV2.5 要追平或超过 Qwen3.5 的最好成绩，需要的视觉 token 少了 2.3 到 24.1 倍。比如 QVHighlights，OV2.5 只用 1055 个 token 就拿到 60.1，Qwen3.5 的最好成绩是 58.6，用了 25404 个 token。

流式视频看表 2。OV2.5-9B 在 OVO-Bench 上总分 72.0，超过 11B 的 MOSS-VL 的 70.2。4B 版本是 70.2，和 MOSS-VL 持平。

延迟看图 8。在单张 A800 上，每秒输入 1 帧，回答长度 2048 个 token 时，如果串行处理，9B 模型画面延迟最长到 25.2 秒，用 fork-and-commit 只有 187 毫秒，解码开销不到百分之三。

回答 128 个 token 时，fork-and-commit 在每秒 15 帧以内，一帧都没有迟到。到了每秒 20 帧，9B 版本还是有 17 帧迟到。

图片和空间能力看图 5。在面向机器人的空间指代 benchmark RefSpatial 上，9B 是 61.4，Qwen3.5 是 40.0。

### 和以前方法的对比

和 OV2.0 的 Readiness 策略正面比，作者用同一个 4B 架构、同样的 token 预算和训练设置。不管训练时用哪种输入，换成 APC 输入后，143 个检查点的验证困惑度全部更低。不过幅度很小，到最后一个检查点，只换输入降了 0.0054，再加上用 APC 训练，总共降了 0.012。

一个具体例子在图 7。视频里有人用手指东西，在 66 个图块的预算下，旧方法只覆盖了 26 个位置，另外 40 块都是重复的位置，漏掉了那只手，预测的时间段是 100 到 102 秒，完全错开。APC 覆盖了全部 66 个位置，找到了 60 到 66 秒这一段，IoU 是 0.86。

我的判断是，这篇最值得看的不是哪个分数，而是思路。视频压缩时已经算好的运动信息，几乎是免费的信号，拿它决定看哪里，比单纯提高抽帧率划算得多。

### 局限

论文没有单独的局限章节，但数据里能看出几点。第一，文字密集的任务变差了，OCRBench 是 83.1 比 88.3，DocVQA 是 93.9 比 95.9。作者认为，可能是 3 乘 3 合并图块造成的，一个 token 代表 48 乘 48 像素的区域，细小的文字就分不清了。

第二，流式并不是全面领先。在回溯类任务和 ProactiveVideoQA 上，MOSS-VL 更好，后者是 47.2 比 37.2。

第三，评测方式要留意。每个模型都取多种帧数、画布数和分辨率配置里的最好成绩，规则判分和大模型判分取较高的那个，结果都是单次运行，Qwen3.5 关闭了思考模式。离线对比的对象也只有同尺寸的 Qwen3.5 和 4B 的 VideoChat3。

### 未来方向

作者在结论里说，持续感知是下一代多模态 Agent 的基础，Agent 和变化中的数字世界、物理世界打交道时，要能一边看、一边推理和回应。代码、数据和模型权重都已经公开。

我的判断是，这套方法对电脑操作 Agent 和机器人最有用，它们正好需要连续看画面，又不能停下来等回答写完。接下来要看的是，到每秒 20 帧以上，或者换更大的模型，它还能不能撑住实时。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Glint Lab and MVP Lab, and it's called LLaVA-OneVision-2.5, or OV2.5 for short. The goal is a small multimodal model, four or nine billion parameters, that can watch video at the full thirty frames per second and keep watching while it talks.

The headline numbers are simple. The nine billion parameter version beats Qwen3.5-9B, a model of the same size, on twenty-two of twenty-three offline video benchmarks. On ten of them, it matches or beats Qwen3.5's best score while using between two point three and twenty-four point one times fewer visual tokens.

### Problem

Start with the problem. Most open vision-language models handle video by uniform frame sampling. Take, say, one frame per second, cut each frame into visual tokens, and feed them all to the model.

The catch is that token count grows in lockstep with the sampling rate. Sample more densely and you pay for every extra frame. So for long offline videos, you end up trading temporal detail against how much video fits in context.

Live video is harder still. Today's streaming assistants usually look at one to four frames per second, so fast motion and brief events slip through. And often you can't know an event matters until after it has happened.

### Prior work

One line of work borrows from video compression. When a video is encoded, the codec has already worked out what is moving and what changed, and that information sits in the bitstream as motion vectors and residuals.

The previous model in this series, LLaVA-OneVision-2, or OV2.0, used those signals to pick image blocks and pack them into I-canvases and P-canvases. An I-canvas is a full frame. A P-canvas gathers moving blocks from many later frames into the space of one frame.

But OV2.0 had two problems. First, it chose blocks using bit-cost thresholds over the whole clip, so the token count was unpredictable and causal streaming wasn't possible. Second, it picked blocks with no spatial constraint, so it piled onto high-motion regions and left blind spots everywhere else.

The other problem is execution. Some systems use separate weights for offline and streaming. Some stop looking at the video while they generate a reply. Others split one reply across several time steps, which makes it hard to train alongside the huge pool of offline video question-answering data.

### Key idea

OV2.5 has two key ideas. The first is Adaptive Peak-Canvas, or APC. Under a fixed token budget, it guarantees every spatial location in the frame gets covered, while giving more of the budget to the stretches of video with the most motion.

The second is fork-and-commit. A parent stream keeps watching. When it's time to answer, it forks a child that writes the reply, the parent keeps watching, and the finished reply is committed back into the parent's context as memory.

### Method

First, APC. This figure is the paper's example, a show-jumping clip. The model reads how many bits the decoder spent on each small block, straight from the bitstream. More bits means more motion or change, and the overhead is negligible.

The clip is split evenly into segments, and the first frame of each segment is kept as a full I-canvas, so coverage over time stays uniform. The remaining P-canvases are handed out by motion. In the figure, the jump gets three, the landing gets one, and the approach gets none.

Within each time window, APC looks at every spatial location and takes the block from whichever frame changed most at that spot. Each location appears exactly once. In the figure, all twelve locations are covered, while OV2.0's selection covers only seven.

The chosen blocks are packed into one P-canvas, but each block keeps its original frame index and row and column. Positional encoding uses those original coordinates, so the model knows where and when every block came from.

Live streaming follows the same rule, with one I-canvas and one P-canvas every second. Whether twenty-four or thirty frames arrive in that second, every frame gets inspected, and the budget stays fixed at two canvases. Uniform sampling, by contrast, pays tokens for each sampled frame and throws the rest away.

Now fork-and-commit. In this figure, the user says, tell me when the horse clears the fence. Every second, the parent reads in the canvases and emits one control token, either stay silent or respond.

When it emits respond, the parent freezes a snapshot of its context and forks a child decoder that shares the same weights and the same KV cache to write the full reply. The parent never stops, it keeps processing new frames. When the reply is done, it is inserted verbatim into the parent's context as memory.

Training doesn't need any actual forking. Offline and streaming examples are both written as ordinary autoregressive sequences and packed into the same batches. Since most time steps should be silent, the authors add a Segment-Balanced Focal Loss so that silent and respond tokens carry equal weight.

The vision encoder is OneVision-Encoder, the language model is Qwen3.5, and training runs in five stages. The team also releases a streaming question-answering dataset of three hundred ninety-one thousand five hundred question-answer pairs from ninety-five thousand full-length videos, about twelve thousand six hundred hours in total.

### Results

Offline video first, in Table one. The main baseline is Qwen3.5 at the same size, which shares OV2.5's language backbone, so the difference mostly comes from the visual pathway and the training recipe. The nine billion model wins twenty-two of twenty-three benchmarks, and the four billion model wins twenty-one.

The biggest gaps are in temporal grounding, finding when in a video something happens. At nine billion, OV2.5 is twelve point seven points ahead on QVHighlights, ten point seven on Charades, and ten point two on ActivityNet. On JumpScore it scores eighty-six point one against Qwen3.5's twenty-seven point one.

High frame rate and fine motion benchmarks mostly go its way too, for example six point two points better on TOMATO. The one loss at nine billion is Moment-Video, twenty-five point seven against twenty-six.

For efficiency, look at Figure one. The paper reports that on ten benchmarks, OV2.5 needs between two point three and twenty-four point one times fewer visual tokens to match or beat Qwen3.5's best score. On QVHighlights, for instance, OV2.5 reaches sixty point one with just one thousand fifty-five tokens, while Qwen3.5 peaks at fifty-eight point six using twenty-five thousand four hundred and four.

Streaming is in Table two. OV2.5-9B scores seventy-two on OVO-Bench overall, ahead of the eleven billion parameter MOSS-VL at seventy point two. The four billion version scores seventy point two, tying MOSS-VL.

Latency is in Figure eight. On a single A800 GPU, with one frame per second coming in and a reply of two thousand forty-eight tokens, serial processing lets the nine billion model's peak frame delay climb to twenty-five point two seconds. With fork-and-commit it's one hundred eighty-seven milliseconds, at under three percent decoding overhead.

With one hundred twenty-eight token replies, fork-and-commit has zero late frames up to fifteen frames per second. At twenty frames per second, the nine billion model still has seventeen late frames.

Images and spatial skills are in Figure five. On RefSpatial, a spatial referring benchmark aimed at robotics, the nine billion model scores sixty-one point four against Qwen3.5's forty.

### Comparison

Against OV2.0's Readiness policy head to head, the authors use the same four billion architecture, matched token budgets and identical training settings. Whichever input a checkpoint was trained on, switching its input to APC lowers validation perplexity at all one hundred forty-three checkpoints. The effect is small, though. At the final checkpoint, switching the input alone cuts it by zero point zero zero five four, and training with APC as well brings the total drop to zero point zero one two.

Figure seven gives a concrete case. Someone in the video points at something, and with a budget of sixty-six blocks, the old policy covers only twenty-six locations, with the other forty blocks spent on repeats, and it misses the pointing hand, predicting one hundred to one hundred two seconds, nowhere near the event. APC covers all sixty-six locations and finds the sixty to sixty-six second span, with an IoU of zero point eight six.

My read is that the lasting contribution here isn't any single score, it's the idea. The motion information a codec already computed is close to a free signal, and using it to decide where to look beats simply raising the frame rate.

### Limitations

The paper has no separate limitations section, but the numbers show a few. First, text-heavy tasks get worse, eighty-three point one against eighty-eight point three on OCRBench, and ninety-three point nine against ninety-five point nine on DocVQA. The authors suggest the cause may be merging three by three patches into one token, so each token covers a forty-eight by forty-eight pixel area and small text blurs together.

Second, streaming isn't a clean sweep. MOSS-VL does better on backward tracing and on ProactiveVideoQA, forty-seven point two against thirty-seven point two on the latter.

Third, mind the evaluation protocol. Each model is reported at its best score across settings for frames, canvases and resolution, the higher of rule-based and judge-based scoring is taken, every result is a single run, and Qwen3.5 runs with thinking turned off. The offline comparison also only includes Qwen3.5 at the same size and the four billion VideoChat3.

### Future work

In their conclusion, the authors argue that continuous perception is foundational for the next generation of multimodal agents, which must perceive a changing digital and physical world while they reason and respond. The code, data and model weights are released.

My read is that this matters most for computer-use agents and robots, which need to keep watching and can't pause while a reply is being written. The thing to watch is whether it holds up in real time above twenty frames per second, or with bigger models.

That's today's Daily Frontier Papers. The paper is linked in the description.

