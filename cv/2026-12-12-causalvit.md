# CausalViT: A Native Causal Vision Encoder at Million-Token Scale

**边看边记的视觉编码器**

- 论文 Paper: [arXiv 2612.11463](https://arxiv.org/abs/2612.11463)
- 单位 Affiliation: KlingAI Research
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-12
- 视频 Videos: —

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 KlingAI Research 的技术报告，名字叫 CausalViT，副标题是，百万 token 规模的原生因果视觉编码器。

视觉编码器，就是多模态大模型里负责看的那一部分，它把图片和视频切成小块，变成一串视觉 token，再交给语言模型。这篇想做的，是一个能一直往下看长视频，而历史记忆不会越变越大的视觉编码器。

### 问题

现在的多模态模型，越来越多要处理一小时长的视频、直播视频流，还有多轮的多模态 Agent 任务，要持续处理几百万个视觉 token。论文认为，视觉感知正在变成核心瓶颈。

论文这张图对比了两种常见做法。一种是一帧一帧单独编码，帧和帧之间的关系，全部推给后面的语言模型去处理。另一种是全局时空注意力，所有帧互相看，但计算量随视频长度平方增长，而且能看到未来的帧，不是因果的。

### 以前的方法

作者点名了几类主流编码器，比如 SigLIP 和 SigLIP 2、Meta 的 Perception Encoder、MoonViT，还有 Qwen2.5-VL 的视觉编码器。它们的空间语义很强，但只处理单帧，或者很短的片段。

另一类是在视觉骨干里加时空注意力，比如 ViViT 这类结构，恢复了帧间交互，但要么不是因果的，要么计算和显存随视频长度超线性增长。

所以作者给自己定的目标是，既要细粒度的空间语义，又要因果的时间建模，而且成本要有上限。

### 核心想法

核心想法是一句话，帧内双向，帧间因果。同一帧里的所有小块可以互相看，但跨帧只能看过去，不能看未来。

历史记忆分成两种。远处的历史，压缩进一个固定大小的循环状态里，近处的历史，保留几帧原始细节，可以直接查。这两种记忆的大小，都不随视频变长而增长。

### 方法

结构是 24 层，分成 6 组，每组三层线性注意力，加一层帧注意力，也就是 3 比 1 的混合结构。骨干直接用 Qwen3.5-0.8B 语言模型的权重初始化。

线性注意力这部分用的是 Kimi Delta Attention，简称 KDA，它把历史写进一个固定大小的状态里，每来一帧就更新一次。和第一阶段用的 Gated DeltaNet 比，区别在遗忘门，原来每个头只有一个遗忘系数，KDA 给每个通道单独一个。作者的理由是，视频里整体场景会持续很多帧，局部动作却变得很快，所以让每个通道自己学该记多久。

转换的时候有个细节。新加的参数初始化为零，所以一开始 KDA 的输出和原来完全一样，第一阶段学到的图像能力不会被打乱。

帧注意力这部分叫 Mixture-of-Time Attention，简称 MoTA。一个小块可以看当前帧的全部小块，再加上过去 8 帧里，同一位置周围 3 乘 3 的邻域，这两部分放进同一个 softmax 里一起算。

这样每个位置最多只多看 72 个历史位置，分辨率固定时，计算量随帧数线性增长，历史缓存大小固定。没有历史的时候，比如静态图片，MoTA 就退化成普通的帧内注意力，所以图片和视频走的是同一条通路。

还有一个连续时间编码。每一帧除了编号，还编码了从开头过了多少秒，以及和上一帧隔了多久，这样帧率不固定的视频，也能区分快速运动和长时间停顿。

训练分两个阶段。第一阶段只用图片，200 亿对图文数据，SigLIP 负责图文对齐，SuperClass 让模型预测描述里出现了哪些词，两个目标一起训练，优化器用的是 Muon。

第二阶段加入视频，用 50 亿张图片和 100 万小时视频，配上描述和问答，接一个大规模语言模型做多模态训练。训完之后把语言模型拆掉，CausalViT 作为独立的冻结编码器给下游用。论文没有说明这个大规模语言模型具体是哪一个。

编码器之外，还有一个配套模块，叫 PatchSelector。作者的观察是，因为编码器已经融合了帧间信息，相邻帧的特征高度重复，最终模型里有 57.6% 的 token，在上一帧的 3 乘 3 邻域里，能找到余弦相似度超过 0.95 的特征。

PatchSelector 只看视觉特征，不看用户的问题，给每个 token 打分，按 10%、25%、40% 三档预算保留一部分，再送进语言模型。因为和问题无关，压缩结果可以缓存下来，同一段视频问多个问题都能复用。

它怎么训练呢。用一个冻结的语言模型，看保留下来的 token 还能不能很好地预测原来的视频描述，以此作为奖励，再用 GRPO 这种组内相对比较的强化学习去更新，编码器和语言模型都不动。

最后一步叫 D2S-OPD，也就是从稠密到稀疏的在线蒸馏。老师是看完整视觉输入的语言模型，学生从同一个模型出发，但只看筛选后的 token，训练时让学生在自己生成的回答上，向老师的输出分布靠拢。

### 实验和效果

先看图片。第一阶段的模型直接做零样本图文检索，在 Flickr30K、COCO 和中英文 XM3600 上，两个方向都超过 SigLIP 2，其中 XM3600 上，文搜图的 top-1 召回率高了 14.01 个点。

图片理解方面，作者把 KeyeViT-2.0、SigLIP 2、MoonViT-V2 和第一阶段的 CausalViT 分别冻结，接同一个 Qwen3-0.6B，用同样的数据训练。CausalViT 六项平均 43.55，比最强的 MoonViT-V2 高 3.40 分，TextVQA 比 SigLIP 2 高 10.62 分。

视频方面，同样冻结编码器，接 Qwen3.5-0.8B 语言模型，在 Video-MME、MMVU 和 LVBench 三项上测试。第二阶段的 CausalViT 平均 43.50，比 MoonViT-V2 高 3.97，比 SigLIP 2 高 4.59，比只做了图片训练的第一阶段版本高 1.13。

它也比官方的 Qwen3.5-0.8B 原生多模态版本高 2.39 分，提升来自 Video-MME 和长视频基准 LVBench，这两项都高了 3.6 分左右。不过在 MMVU 这一项上，原生版本是 36.00，CausalViT 是 35.91，基本持平。

再看压缩。在 0.8B 模型上，只保留 25% 的视觉 token，平均分从 43.50 降到 43.13，只掉了 0.38 分。

把这个在 0.8B 上训好的选择器，直接拿到 4B 模型上用，差距就大一些，保留 40% 时掉了 2.01 分。做完 D2S-OPD 之后，保留 40% 只比全量输入低 0.22 分。

最后，把同一个选择器不经任何训练，直接用在第二阶段那个大规模语言模型上，保留 40% 的 token，五个视频基准平均 77.92，全量输入是 77.53，其中 LVBench 低了 1.03 分。在 256K 上下文下，语言模型的 prefill 速度快了 2.23 倍。

效率上，作者比较了单层 KDA 和 DeepSeek Sparse Attention 的前向耗时。在 400 万 token 时，KDA 用 1.67 秒，DSA 用 94.6 秒，峰值显存是 16.6 对 76.1 GiB。论文也说明，这个倍数只针对测试的这两种单层实现。

### 和以前方法的对比

最关键的一组对照在表 9。从同一个第一阶段检查点出发，一个逐帧独立编码，一个打开因果视频建模，其他条件完全一样。

因果版本视频三项平均高 1.11 分，主要来自 Video-MMMU 和 LVBench，图片三项平均也高了 0.75 分。但在 Video-MME 这一项，因果版本反而低了 0.50 分。

消融还有两点。用语言模型权重初始化，比随机初始化收敛更快。Muon 比 AdamW 收敛快得多，训练 15000 步时，Flickr30K 文搜图的 top-1 召回率高了 22.14 个点。

MoTA 的窗口大小也有依据。作者另训了两个诊断模型。看 32 帧历史的那个，最近 8 帧拿到了历史注意力的 32.5%。看 7 乘 7 邻域的那个，中间的 3 乘 3 只占窗口的 18.4%，却拿到了 32.1% 的历史注意力。

我的判断是，这篇最有意思的地方，是把时间建模从语言模型挪回视觉编码器里，而且是因果的、记忆有上限的。这种结构天然适合直播流和长时间运行的 Agent，因为它可以边看边编码，不用等视频结束。

我的判断是，也要看到，提升幅度不算大。视频理解相对第一阶段只高 1.13 分，相对官方原生模型高 2.39 分，而且论文点了名的下游语言模型，最大只到 4B。

### 局限

论文没有单独写局限这一节，下面几点，是从它的实验设置里能直接看出来的。

第一，视频对比用的基线，SigLIP 2 和 MoonViT-V2 都是图像编码器，表 3 里没有和其他时空视频编码器直接比较。

第二，第二阶段用的大规模语言模型，论文没有说是哪个模型，表 6 里 77 分左右的成绩，外部很难复现。

第三，百万 token 级别的效率证据，主要是单层的速度和显存测试，论文没有报告整个编码器在一小时视频上的端到端延迟。

第四，PatchSelector 不减少编码器本身的计算，编码器还是要完整跑一遍，它省下的是语言模型那一侧的开销。

### 未来方向

作者在结论里说，编码器负责时间建模，选择器只把有信息量的 token 交给语言模型，这套分工可以作为一小时长视频理解、直播视频流和多轮多模态 Agent 的基础。论文给了项目主页，但没有说明是否开放模型权重。

我的判断是，接下来值得看两件事。一是这个编码器放进直播、机器人这类实时场景，端到端延迟到底是多少，二是它和同样做时序建模的视频编码器放在一起，公平比较的结果如何。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is a technical report from KlingAI Research called CausalViT, a native causal vision encoder built to work at the scale of millions of tokens.

A vision encoder is the part of a multimodal model that does the looking. It cuts images and video frames into small patches, turns them into visual tokens, and hands them to the language model. The goal here is an encoder that can keep watching a long video without its memory of the past growing as it goes.

### Problem

Multimodal models are increasingly asked to handle hour-long videos, live streams, and multi-turn agent tasks, which means processing millions of visual tokens. The authors argue that visual perception is becoming the central bottleneck.

This figure shows the two usual options. You can encode each frame on its own and leave everything about how frames relate to the language model. Or you can use global spatiotemporal attention, where every frame attends to every other, but the cost grows with the square of the video length, and frames can see the future, so it isn't causal.

### Prior work

The paper names the mainstream encoders: SigLIP and SigLIP 2, Meta's Perception Encoder, MoonViT, and the vision encoder in Qwen2.5-VL. They have strong spatial semantics, but they only see single frames or short clips.

The other family, architectures like ViViT, adds spatiotemporal attention inside the vision backbone. That brings back cross-frame interaction, but these models are either non-causal or their compute and memory grow faster than linearly with video length.

So the target is all three at once: fine-grained spatial detail, causal modeling over time, and a hard ceiling on cost.

### Key idea

The core idea fits in a phrase: bidirectional within a frame, causal across frames. Patches in the same frame can all see each other, but across frames a patch can only look back, never forward.

Memory comes in two kinds. The distant past is compressed into a fixed-size recurrent state. The recent past keeps a few frames of raw detail that can be looked up directly. Neither grows as the video gets longer.

### Method

The encoder has twenty-four blocks in six groups, each with three linear-attention blocks followed by one frame-attention block, a three-to-one hybrid. The backbone is initialized from the weights of the Qwen3.5 point-eight-billion language model.

The linear-attention part is Kimi Delta Attention, or KDA, which writes history into a fixed-size state updated frame by frame. Compared with the Gated DeltaNet used in stage one, the difference is the forget gate. Gated DeltaNet has one forget value per head, while KDA gives each channel its own. The authors' reasoning is that in video the overall scene persists for many frames while local motion changes fast, so each channel should learn how long to remember.

There's a neat detail in the conversion. The new parameters start at zero, so at the first step KDA produces exactly the same output as before, and the image skills from stage one aren't disturbed.

The frame-attention part is called Mixture-of-Time Attention, or MoTA. A patch attends to every patch in the current frame, plus a three-by-three neighborhood around the same position in each of the previous eight frames, all inside a single softmax.

That adds at most seventy-two historical positions per query. At a fixed resolution, compute grows linearly with the number of frames and the history cache stays the same size. With no history, as with a still image, MoTA reduces to ordinary within-frame attention, so images and videos go through the same path.

There's also a continuous-time encoding. Besides its index, each frame encodes how many seconds have passed since the start and how long since the previous frame, so a video with an irregular frame rate can still tell fast motion from a long pause.

Training has two stages. Stage one is images only, twenty billion image-text pairs, with two objectives together: SigLIP for image-text alignment, and SuperClass, which has the model predict which words appear in the caption. The optimizer is Muon.

Stage two adds video: five billion images and one million hours of video, paired with captions and question answering, trained through a large-scale language model. Afterward the language model is removed and CausalViT is exported as a frozen, standalone encoder. The paper doesn't say which large-scale language model this is.

Alongside the encoder there's a companion module called PatchSelector. The motivation is that because the encoder already mixes in information across frames, neighboring frames are highly redundant. In the final model, fifty-seven point six percent of tokens have a match in the previous frame's three-by-three neighborhood with cosine similarity above zero point nine five.

PatchSelector looks only at the visual features, never at the user's question. It scores each token and keeps a budget of ten, twenty-five or forty percent before anything reaches the language model. Because it ignores the question, the compressed result can be cached and reused for follow-up questions about the same video.

How is it trained? A frozen language model checks whether the kept tokens still let it predict the original caption well, and that becomes the reward. The selector is updated with GRPO, a reinforcement learning method that compares samples within a group, while the encoder and the language model stay fixed.

The last piece is D2S-OPD, dense-to-sparse on-policy distillation. The teacher is a language model that sees the full visual input. The student starts from the same model but only sees the selected tokens, and on its own generated answers it's trained to match the teacher's output distribution.

### Results

Images first. The stage-one model, used directly for zero-shot image-text retrieval, beats SigLIP 2 in both directions on Flickr30K, COCO and the English and Chinese XM3600. On XM3600, text-to-image top-one recall is up fourteen point zero one points.

For image understanding, the authors freeze KeyeViT-2.0, SigLIP 2, MoonViT-V2 and the stage-one CausalViT in turn, and attach each to the same Qwen3 point-six-billion model trained on the same data. CausalViT averages forty-three point five five across six benchmarks, three point four points above the strongest baseline, MoonViT-V2, and ten point six two points above SigLIP 2 on TextVQA.

For video, the encoder is again frozen and attached to the Qwen3.5 point-eight-billion language model, tested on Video-MME, MMVU and LVBench. Stage-two CausalViT averages forty-three point five, which is three point nine seven above MoonViT-V2, four point five nine above SigLIP 2, and one point one three above the image-only stage-one version.

It also beats the official native multimodal Qwen3.5 point-eight-billion by two point three nine points, with the gain coming from Video-MME and the long-video benchmark LVBench, each up about three point six points. On MMVU, though, the native model scores thirty-six and CausalViT thirty-five point nine one, essentially a tie.

Now compression. On the point-eight-billion model, keeping just twenty-five percent of visual tokens moves the average from forty-three point five to forty-three point one three, a drop of only zero point three eight.

Moving that same selector, trained on the small model, straight to a four-billion model opens a bigger gap: at forty percent of tokens it loses two point zero one points. After D2S-OPD, keeping forty percent comes within zero point two two points of full input.

Finally, the same selector goes untouched onto the stage-two large-scale language model. Keeping forty percent of tokens, the five-benchmark video average is seventy-seven point nine two against seventy-seven point five three with full input, though LVBench drops by one point zero three. At a two-hundred-fifty-six-thousand-token context, language-model prefill gets two point two three times faster.

On efficiency, the authors time a single KDA layer against DeepSeek Sparse Attention. At four million tokens, KDA takes one point six seven seconds and DSA ninety-four point six, with peak memory of sixteen point six versus seventy-six point one gibibytes. The paper notes the ratio only describes the two single-layer implementations tested.

### Comparison

The most important control is in Table 9. Two encoders start from the same stage-one checkpoint: one encodes each frame independently, the other turns on causal video modeling, and everything else is held equal.

The causal version raises the three-benchmark video average by one point one one, mostly from Video-MMMU and LVBench, and the image average by zero point seven five. But on Video-MME, the causal version is actually zero point five points lower.

Two more ablations. Initializing from language-model weights converges faster than random initialization. And Muon converges much faster than AdamW: at fifteen thousand steps, Flickr30K text-to-image top-one recall is higher by twenty-two point one four points.

The MoTA window size is also grounded. The authors trained two diagnostic models. In the one that sees thirty-two frames of history, the latest eight frames get thirty-two point five percent of the historical attention. In the one with a seven-by-seven neighborhood, the central three-by-three, just eighteen point four percent of the window, gets thirty-two point one percent of it.

My read is that the interesting move here is putting temporal modeling back inside the vision encoder, causally and with bounded memory. That shape fits live streams and long-running agents, because it can encode as it watches rather than waiting for the video to end.

My read is also that the gains are modest. Video understanding is only one point one three above stage one and two point three nine above the official native model, and the largest downstream language model the paper actually names has four billion parameters.

### Limitations

The paper has no separate limitations section. These points come straight from how its experiments are set up.

First, the video baselines, SigLIP 2 and MoonViT-V2, are image encoders. Table 3 has no head-to-head against another spatiotemporal video encoder.

Second, the paper doesn't name the large-scale language model used in stage two, so the scores around seventy-seven in Table 6 are hard for anyone outside to reproduce.

Third, the efficiency evidence for million-token scale is mainly single-layer timing and memory. The paper doesn't report end-to-end latency for the whole encoder on an hour of video.

Fourth, PatchSelector doesn't cut the encoder's own compute. The encoder still runs in full, and the savings are on the language-model side.

### Future work

In their conclusion the authors describe the division of labor, the encoder handling time and the selector passing only informative tokens to the language model, as a foundation for hour-long video understanding, live video streams and multi-turn multimodal agents. The paper links a project page but doesn't say whether the model weights will be released.

My read is that two things are worth watching: what the end-to-end latency looks like when this encoder runs in real-time settings like live streaming or robotics, and how it fares in a fair comparison against video encoders that also model time.

That's today's Daily Frontier Papers. The paper is linked in the description.

