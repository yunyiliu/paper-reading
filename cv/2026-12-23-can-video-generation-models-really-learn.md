# Can Video Generation Models Really Learn to Reason?

**视频模型真的会推理吗**

- 论文 Paper: [arXiv 2612.19990](https://arxiv.org/abs/2612.19990)
- 单位 Affiliation: 复旦大学 · 上海创智学院 · OpenMOSS 等
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-23
- 视频 Videos: [YouTube 中文](https://youtu.be/QZdRsl_ruhM) · [YouTube English](https://youtu.be/ZeMYX0G9Hl0) · [B站](https://www.bilibili.com/video/BV1ZdUDz2Eur)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇复旦大学和 OpenMOSS 团队等机构的论文，标题是一个问题，视频生成模型，真的能学会推理吗。

他们的答案很直接，只靠后训练，目前不能。论文的结论是，经过后训练的视频模型，只是在重放熟悉的解题套路，本质上还是视觉渲染器，而不是视觉推理者。

### 问题

先说背景。最近有一批研究认为，视频模型在大规模预训练里学到了视觉、物理和时空方面的先验，可以当作天然的视觉推理器。比如给它一张迷宫图，让它生成一段走出迷宫的视频，这就算在做推理。

还有工作用监督微调 SFT，和可验证奖励的强化学习 RLVR，在几百个任务、上百万条视频上做后训练，在训练过的任务和域外任务上都报告了很大的提升。于是有一种看法，后训练能像在大语言模型里那样，解锁通用的视觉推理。

作者认为，这里混淆了渲染和推理。视频预训练用的是视频片段配详细描述，从头到尾发生什么，描述里都写好了，模型学的是把描述好的场景画出来。而推理任务只给初始画面、规则和目标，答案是未知的，模型得自己想出中间每一步，再画出来。

### 以前的方法

那以前的评测为什么看起来不错。作者指出，在训练过的任务上做对新题，分不清模型是按规则一步步推出来的，还是认出了熟悉的布局，重放了学过的套路。

所谓的域外测试，大多只是把训练过的规则换个规模，或者换个符号，很少测新规则。评分也很宽松，背景没动、最终画面看起来对，就能拿分，哪怕中间步骤是错的。

反过来，在完全无关的题型上失败，也可能只是缺背景知识。所以作者定的判据是，在熟悉的题型里面，看模型能不能把分别学会的规则组合起来，能不能迁移到同类题型的新规则上。

### 核心想法

为此，他们搭了一个框架叫 VideoGym。每个任务有一个程序化的出题器，能批量出题，并生成标准答案视频，还有一个确定性的验证器，把模型生成的视频逐帧解析，检查每一步是否合法。

一共 246 个任务，分成 11 个题族，比如几何、图论、棋盘游戏、物理、空间导航、三维空间。作者又按画面怎么执行分成两组。单步组是在不变的画面上标出一个答案，比如 N 皇后、一笔画。多步组要一步步改变状态，比如推箱子，和挪车解锁游戏 Rush Hour。

评测分七个层级，见表 1。前四级在熟悉的套路之内，分别是同一任务的新题、改写文字提示、重画视觉符号，以及更大的规模或边界情况。后三级超出熟悉的套路，分别是组合两到三条分开学过的规则、同类题型里的新规则，以及换到另一个基准 VBVR-Pro Bench。

### 方法

训练数据叫 VideoGym-Train，一共 245884 条视频，每个任务大约 1000 条。论文强调，任何层级的测试题，都不在训练集里。

模型是在开源视频模型 LTX-2.3 上，对整个 DiT 主干做 SFT，DiT 就是扩散 Transformer，文本编码器和视频 VAE 冻结。用 32 张 H200 训练 10 个 epoch，大约 48 小时，得到 VideoGym-LTX-2.3。

为什么不直接做强化学习。因为基础模型的单次通过率是 0，奖励完全稀疏，学不到东西。所以 RLVR 这部分，作者借用了外部的 VBVR-Pro 模型，它在同一个 5B 底座上，既有 SFT 版本，也有 SFT 加 RLVR 版本，正好可以对照。

评分很严格。每个视频要同时满足三条，格式合法并保留初始画面，中间每一步合法、没有物体凭空复制或者乱改，最后的状态达成目标。作者称，这套验证器在 8880 条构造的正负样本视频上准确率 100%，和盲测人工审核的一致率在 97% 以上。

另外，视频扩散模型要事先定好帧数。主要结果用的是参考长度，也就是帧数和标准答案视频一样，免得失败只是因为帧数不对。

### 实验和效果

先看起点。三个开源基础模型，LTX-2.3、Wan2.2 的 A14B 和 5B，在 VideoGym 的测试题上全是 0%。更强的 MiniMax-H3，在域内新题上也只有 0.89%。

后训练之后，在训练过的任务的新题上，VideoGym-LTX-2.3 达到 56.34%，但两组差别很大，单步组 70.45%，多步组只有 40%。

还有一个现象，作者叫它记住了节奏。所有任务本来都能在 81 帧内合法完成，可一旦把帧数固定成 81 帧，准确率就从 56.34% 掉到 32.20%。模型记住的是训练视频的速度，而不是按题目调整步伐、做完就停。

再看熟悉套路内的扰动。改写文字提示几乎没影响，还有 52.60%。但在 33 个配对任务上，把视觉符号重画，准确率从 60.61% 降到 28.48%，多步组从 44.29% 直接掉到 0。

这张图就是例子。同一个迷宫，文字改写后照样走通，把格子重画成站点和轨道之后，模型直接从没连通的缺口穿了过去。

外推测试也类似。把题目变大，或者换成同一规则的边界情况，单步组还有 52%，多步组只剩 1.48%。题目一变大，状态更新的链条变长，模型就会在中途弄丢物体，或者跳步。

接下来是关键测试，规则组合。34 个组合任务，每个都由两到三个已经单独训练过的任务拼成，画法完全一样。模型在这些组成任务上平均有 70.10% 的准确率，如果各条规则能独立执行，乘起来预计有 60.8%。

实际结果是 0.59%，170 道题只对了 1 道。就算每个组成任务都是 100% 正确，组合之后也只有 1.67%。作者把题量扩大到每个任务 20 道，整体也只有 1.32%。

作者逐帧检查了扩大测试里 9 个通过的视频，结论是没有一个真的组合了规则，要么第二条规则恰好没被触发，要么是布局碰巧，要么是孤立的偶然命中。

失败的样子很典型，看这张图。传送带加搭桥的任务里，模型直接无视了向下的传送带。子树加叶子的任务里，要求只圈出紫色子树里的叶子，模型把两个模板叠在一起，圈出了两者的并集。

那如果专门拿组合视频来训练呢。作者在 11 个组合任务上继续 SFT，见过的组合升到 45.45%，但同题族里没见过的组合只有 18.18%，其他题族的组合和跨任务都是 0。作者的结论是，这只是多拟合了几个组合模板。

跨任务测试更直接。33 个新规则任务，图形、图结构、棋盘都是训练里见过的，只是规则换了，通过率 0.61%，165 道只对 1 道，而且这一道经过检查，也是视觉捷径。

在模型最强的几何题族里，训练了 76 个任务，域内准确率 78.9%，可一换规则，50 道只对了 1 道。

### 和以前方法的对比

会不会只是 LTX 这个底座，或者只用 SFT 的问题。作者拿 VBVR-Pro 的三个外部模型来验证，它们的训练数据有 125 万条视频，每个任务是 VideoGym 的 5 倍，其中一个还做了 RLVR。

结果在表 5。三个模型在各自训练过的任务上都有提升，分别是 48.80%、19.20% 和 30.80%，但组合和跨任务全是 0。换到对方的基准上，四个后训练模型的迁移只有 0.68% 到 4.60%。

再看 RLVR，同一个 5B 底座，加了 RLVR 之后，域内从 19.20% 升到 30.80%，同规则外推从 6.67% 升到 14.36%，但组合和跨任务还是 0，跨基准只从 0.68% 到 0.99%。

那以前的论文为什么报告了高分，比如 VBVR-Pro A14B 在它自己的域外测试上有 53.2 分。作者给了两个原因。第一，VBVR-Pro Bench 的 50 个域外任务里，有 39 个其实是同规则外推，真正的组合和新规则任务加起来只有 6 个。

第二，官方评分太宽松。这张图里，任务是只把三个圆的重叠区涂红，模型涂到了外面，官方评分给了 98.3 分，作者的严格验证器判 0 分。在官方打满分的视频里，有 29.57% 其实没做对。

我的判断是，这篇论文最有价值的地方，是把评测设计成能区分重放套路和真推理，配对的符号重画、规则组合、新规则，再加逐帧的严格验证。以后再看视频模型推理的论文，可以先问两个问题，它的域外测试是不是只是外推，它的评分会不会奖励没解出来的视频。

### 局限

作者自己列的局限，首先是测试范围。基础模型都是开源的，参数在 5B 到 33B，闭源商业系统没有在受控的后训练条件下测试，作者也没有自己做大规模的视觉推理预训练。

其次，RLVR 的结论依赖外部的 5B 模型，而那个模型优化的是宽松的官方评分，不是忠实于正确性的验证器。

论文还提到，测试的都是把所有帧一起去噪的模型，逐帧或逐段生成的自回归视频模型，这里没有测。多采样几次也几乎没用，在组合任务上，五次采样里只要有一次对就算通过，也只有 1.18%。

### 未来方向

作者的结论是，要造出视觉推理者，大概率需要在视觉推理任务上做大规模预训练，让模型从初始画面、规则和目标出发，推出未知的中间状态，而不是只学把描述画出来。

他们提到，MAGI-2 这个 4800 亿参数的视频模型，在报告里称预训练阶段已经出现早期的视觉推理，比如迷宫和 9 乘 9 数独。其他方向还有，把语言推理、视觉理解和视频生成放进同一个主干联合预训练，以及用忠实的验证器做 RLVR。

我的判断是，这篇论文给视频推理的热度降了温，但结论的边界也要看清。它说明的是只靠后训练不够，不是视频模型永远学不会推理。接下来真正值得看的，是下一代视频模型的预训练里，有没有大量从问题到解答的视频。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Fudan University, the OpenMOSS team and collaborators, and its title is a question: can video generation models really learn to reason?

Their answer is blunt: not through post-training alone. After post-training, the paper argues, video models replay familiar solution patterns. They remain visual renderers, not visual reasoners.

### Problem

Some context first. A recent line of work argues that large-scale video pretraining gives these models visual, physical and spatiotemporal priors, so they can act as native visual reasoners. Hand one a maze, ask it to generate a video of the solution, and that counts as reasoning.

Other groups have scaled post-training, supervised fine-tuning and reinforcement learning with verifiable rewards, or RLVR, to hundreds of tasks and over a million videos, and reported big gains on trained and out-of-domain tasks. The hope is that post-training unlocks general visual reasoning, the way it did for language models.

The authors say this confuses rendering with reasoning. Video pretraining pairs clips with dense captions that spell out what happens from start to finish, so the model learns to draw a scene it has already been told about. A reasoning task gives a starting image, rules and a goal, and leaves the answer unknown. The model has to work out every intermediate step, then draw it.

### Prior work

So why did earlier evaluations look good? First, when a model solves a new instance of a trained task, you can't tell whether it applied the rules or recognized a familiar layout and replayed a learned pattern.

Second, most out-of-domain splits just change the scale or the symbols of a trained rule, and rarely test new rules. And the metrics are loose. A static background or a plausible-looking final frame earns credit even when the steps in between are broken.

And failing on a completely unrelated kind of puzzle might only mean missing background knowledge. So the authors pick a sharper test: inside familiar problem categories, can the model combine rules it has learned separately, and can it transfer to new rules of the same kind?

### Key idea

To run that test they built VideoGym. Every task has a procedural generator that produces puzzles and reference solution videos, and a deterministic verifier that parses the generated video frame by frame and checks every step.

There are two hundred forty-six tasks in eleven families, including geometry, graph theory, board games, physics, spatial navigation and 3D spatial tasks. The tasks also split into two groups. The single-step group marks one answer on a scene that never changes, like N-Queens or an Eulerian trail. The multi-step group changes the state move by move, like pushing boxes or sliding cars in Rush Hour.

Evaluation has seven levels, shown in Table 1. Four stay within familiar patterns: new instances, reworded prompts, redrawn symbols, and larger scale or boundary cases. Three go beyond them: combining two or three rules learned only separately, new rules in the same categories, and a different benchmark entirely, VBVR-Pro Bench.

### Method

The training set, VideoGym-Train, has two hundred forty-five thousand eight hundred eighty-four videos, about a thousand per task. The paper stresses that no test question from any level appears in training.

The model starts from the open LTX-2.3 video model. They fine-tune the whole diffusion transformer, or DiT, with the text encoder and video VAE frozen, for ten epochs on thirty-two H200 GPUs, about forty-eight hours. The result is VideoGym-LTX-2.3.

Why not reinforcement learning straight away? Because the base models pass zero percent of tasks on a single try, so the reward is completely sparse. For the RLVR question, the authors use external VBVR-Pro checkpoints, which come as a matched pair on the same 5B backbone: one with SFT only, one with SFT plus RLVR.

Scoring is strict. A video passes only if it has a valid format and preserves the first frame, every step in between is legal with no duplicated or corrupted objects, and the final state meets the goal. The authors report one hundred percent accuracy on eight thousand eight hundred eighty constructed positive and negative test videos, and over ninety-seven percent agreement with blinded human audits.

One more detail. Video diffusion models fix the frame count before generating. The main results use reference length, matching each reference video's frame count, so a failure can't just be the wrong number of frames.

### Results

Start with the baseline. Three open base models, LTX-2.3 and the Wan2.2 A14B and 5B, score zero percent on the VideoGym test questions. The stronger MiniMax-H3 reaches just zero point eight nine percent in-domain.

After post-training, VideoGym-LTX-2.3 hits fifty-six point three four percent on new instances of trained tasks. But the groups split sharply: seventy point four five percent single-step, only forty percent multi-step.

Then there's what the authors call pace memorization. Every task can be solved legally within eighty-one frames, yet fixing the length at eighty-one frames drops accuracy from fifty-six point three four to thirty-two point two percent. The model learned the speed of its training videos, not how to pace itself and stop when done.

Now the perturbations within familiar patterns. Rewording the prompt barely matters: fifty-two point six percent. But on thirty-three paired tasks, redrawing the visual symbols cuts accuracy from sixty point six one to twenty-eight point four eight percent, and the multi-step group falls from forty-four point two nine percent to zero.

This figure shows it. The same maze is solved after a text rewrite, but once the grid is redrawn as stations and rails, the model cuts straight through a gap that isn't connected.

Extrapolation tells a similar story. On bigger puzzles, or boundary cases of the same rule, the single-step group keeps fifty-two percent, while the multi-step group drops to one point four eight percent. On bigger puzzles, longer chains of state updates make the model lose objects or skip steps midway.

Next, the decisive test: composition. Thirty-four tasks each combine two or three component tasks that were trained separately, drawn in exactly the same visual style. The model averages seventy point one percent on those components, and if the rules worked independently you'd predict about sixty point eight percent.

The actual result is zero point five nine percent, one of one hundred seventy questions. Even when every component task is solved one hundred percent of the time, composition reaches one point six seven percent. Expanding to twenty questions per task leaves it at one point three two percent.

The authors inspected all nine passing videos from that expanded audit frame by frame. None shows real composition. Each one is a second rule that never got triggered, a lucky layout, or an isolated hit.

The failures look like this. In conveyor belt plus bridge drop, the model ignores a downward conveyor. In subtree plus leaves, asked to circle only the leaves inside the purple subtree, it overlays both templates and circles their union.

What if you train on composed videos directly? Continued SFT on eleven composition tasks lifts those seen compositions to forty-five point four five percent. But unseen compositions in the same families reach only eighteen point one eight percent, and other families and cross-task stay at zero. The authors read this as fitting a few more composite templates.

Cross-task is even more direct. Thirty-three tasks keep the shapes, graphs and boards from training but change the rule. The pass rate is zero point six one percent, one of one hundred sixty-five, and that one turned out to be a visual shortcut too.

Even in geometry, the model's strongest family, with seventy-six trained tasks and seventy-eight point nine percent in-domain, changing the rule leaves one success out of fifty.

### Comparison

Is this just the LTX backbone, or SFT alone? The authors test three external VBVR-Pro models trained on one point two five million videos, five times more per task than VideoGym, one of them with RLVR.

The results are in Table 5. All three improve on their own trained tasks, at forty-eight point eight, nineteen point two and thirty point eight percent. All three score zero on composition and cross-task. And switching to the other benchmark, transfer for the four post-trained models sits between zero point six eight and four point six percent.

On RLVR specifically, the same 5B backbone goes from nineteen point two to thirty point eight percent in-domain, and from six point six seven to fourteen point three six on same-rule extrapolation. Composition and cross-task stay at zero, and cross-benchmark barely moves, from zero point six eight to zero point nine nine percent.

So why did earlier papers report high scores, like fifty-three point two out of a hundred for VBVR-Pro A14B on its own out-of-domain split? Two reasons, the authors say. First, thirty-nine of the fifty out-of-domain tasks in VBVR-Pro Bench are same-rule extrapolation. Only six test composition or new rules.

Second, the official scorer is loose. In this figure the task is to paint only the triple overlap of three circles. The model spills outside it and still gets ninety-eight point three out of a hundred, while the strict verifier gives zero. Among videos the official scorer rates a perfect hundred, twenty-nine point five seven percent are actually unsolved.

My read is that the most useful part of this paper is the evaluation design, which separates pattern replay from reasoning: paired symbol redraws, composition, new rules, and strict frame-by-frame checks. Next time you read a video-reasoning paper, ask two things. Is its out-of-domain split mostly extrapolation, and does its metric reward videos that didn't solve the task?

### Limitations

The authors name their limits. All base models tested are open-weights, from 5B to 33B, closed commercial systems weren't tested under controlled post-training, and the authors didn't run large-scale visual reasoning pretraining themselves.

The RLVR conclusion rests on an external 5B checkpoint, and that checkpoint was optimized against the loose official scorer, not a verifier faithful to correctness.

The paper also notes that every model tested denoises all frames jointly. Autoregressive video models that generate frame by frame or chunk by chunk weren't tested. And more samples barely help: on composition, counting a task solved if any of five samples passes still gives only one point one eight percent.

### Future work

The authors conclude that building visual reasoners will likely need large-scale pretraining on visual reasoning tasks, where the model works out unknown intermediate states from a starting scene, rules and a goal, rather than only rendering what it's told.

They point to MAGI-2, a four-hundred-eighty-billion-parameter video model whose report describes early visual reasoning emerging during pretraining, such as mazes and nine-by-nine Sudoku. Other directions they list are jointly pretraining language reasoning, visual understanding and video generation in one backbone, and running RLVR with faithful verifiers.

My read is that this paper cools the video-reasoning hype, but its boundary matters. It shows post-training alone isn't enough. It doesn't show video models can never reason. What to watch is whether the next generation of video models is pretrained on large amounts of problem-to-solution video.

That's today's Daily Frontier Papers. The paper is linked in the description.

