# The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions

**不看老师内部只靠图片提画质**

- 论文 Paper: [arXiv 2612.05783](https://arxiv.org/abs/2612.05783)
- 单位 Affiliation: 香港城市大学 · 腾讯视频 · Magic Light
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-07
- 视频 Videos: [YouTube 中文](https://youtu.be/dCG-qS5C3R0) · [YouTube English](https://youtu.be/bgirj8R3xK0) · [B站](https://www.bilibili.com/video/BV1eakSzXEWA)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇香港城市大学、腾讯视频和 Magic Light 的论文，标题是 The True Teacher Is Data，真正的老师是数据。

它要解决的是，图像生成模型压缩到 8 步出图之后，怎么只靠一批目标图片继续提升画质，不需要看到老师模型的内部。

### 问题

先说背景。扩散模型生成一张图，要从纯噪声开始一步步去噪，原版常常要 40 到 50 步。为了快，大家会做后训练，把步数压到 8 步左右。

这类后训练通常要读取老师模型在中间每一步的分数或预测。可现在很多最强的模型，比如 GPT-Image-2.5、Nano-Banana，只能当黑盒用，只给最终图片，不给中间状态。

第二个问题是，老师本身也只是对真实数据的近似，学生学老师，上限基本就被老师卡住了。

### 以前的方法

论文这张图对比了几种做法。一种是基于老师的分布匹配，比如 DMD2，用老师分数和一个假分数的差来推动学生。另一种是在线蒸馏，学生自己跑，老师在每一步给方向。两种都要老师内部的信号。

如果只有图片，最直接的是 SFT，监督微调，把目标图片加噪让模型学。但它监督的是人为加噪的状态，不是模型采样时真正走到的状态，这个落差叫曝光偏差，exposure bias。

还有用判别器的方法。作者指出，两个分布差得远时，判别器容易只抓几个简单线索，起不到真正对齐的作用。

### 核心想法

核心想法就在标题里，把目标数据本身当老师。它可以是真实照片，也可以是黑盒模型生成的图。

关键是比较分布，而不是单张图。学生采样的每一步都有一个带噪声的中间状态，把目标图片加噪到同样的水平，就是这一步该有的样子。让两边每一步的分布对上，作者把这一串目标叫分布走廊，Distribution Corridor。

### 方法

具体做法。每个提示词，学生用不同的随机噪声跑 4 次，每次 8 步，同时配 4 张目标图片，每一步都加噪到对应水平。

比较时，两边都先用冻结的 VAE 解码成图片，再送进一个冻结的图像编码器，作者叫它 Observer，观察者，实验里用的是 DINOv2 第 6 层。

每张图切成很多小块，每块得到一个特征向量，叫 token。同一个提示词下所有图片的 token 倒进一个袋子，不管位置，也不管哪张对哪张，这叫 token bag。

为什么不按位置比？因为两边的图不成对，构图也不同。附录里作者演示过，拿不配对的老师图逐点回归，会惩罚构图差异，监督被带偏，图也变糊。

两个袋子的距离用能量距离，energy distance。它有三项，第一项把学生 token 往老师那边拉，第二项让学生 token 互相推开，铺满老师的分布，第三项是常数。

推开这一项很关键。论文的示意图里，只有吸引的话，学生会塌缩到一小块。

还有一个工程设计。每一步的损失只更新产生这一步的那次计算，前面用 stop-gradient 截断，不用沿整条轨迹反向传播。作者说这和模仿学习的做法是一个思路。

为什么约束分布就够？作者观察到，少步采样时构图在前几步就基本定了。Qwen-Image-2.1 从 40 步直接减到 8 步，构图大体还在，问题是细节丢失、变糊和重影。

### 实验和效果

数据方面，作者构建了 DaRo-MD，GPT-Image-2.0 的图有 20 万张，Midjourney、GPT-Image-2.5 和 Nano Banana Pro 各 2 万张，还有 Qwen-Image-2.1 生成的 10 万张。

训练了三个模型家族，HunyuanImage-3.0、Qwen-Image 和 Z-Image，全参数微调一个 epoch，都是 8 步。Qwen-Image-2.1 系列学的是它自己原版生成的图，其他都以 GPT-Image-2.0 为目标。对比方法有官方少步版、SFT、DMD2、FD-loss 和 OPSD。

评测用 COCO 和 DPG-Bench。FID 和 CMMD 看离真实图片分布多近，越低越好，HPSv3 看画质，DPG 看是否听懂提示词，DINO 和 SigLIP 相似度看离目标图片多近。

结果在表 1。每个家族里，DaRo 和目标图片的 DINO、SigLIP 相似度都最高。比如 Qwen-Image，DINO 从 68.66 提到 79.79，SigLIP 从 85.37 提到 90.72。

画质上，HunyuanImage-3.0 少步版的 FID 从 28.25 降到 24.41，HPSv3 从 10.43 提到 12.06，DPG 从 85.41 提到 87.23。

Qwen-Image-2.1 更有意思。8 步的 DaRo，FID 是 17.04，比 40 步原版的 17.59 还低一点，也明显好于官方 8 步 Turbo 的 26.63。

反过来，同样的数据直接做 SFT，HunyuanImage 的 FID 从 28.25 涨到 42.58，DPG 从 85.41 掉到 77.31。

人类评测，21 名志愿者做了 1278 次盲评，排名前三的分别来自 Qwen-Image-2.1、Z-Image 和 HunyuanImage，全是 DaRo 版本。

再看这张图。同一个基础模型，分别用 Midjourney 和 GPT-Image-2.5 的图训练。DaRo 的两个学生各自落进了自己老师的分布。DMD2 的两条轨迹几乎重合，换数据也没变化。直接 SFT 哪个老师都没靠近。

多样性也是卖点。少步模型常见的毛病是换了随机种子，图还是差不多。表 2 里，每个提示词出 4 张图，官方 Turbo 的多样性比 40 步原版低了大约 20% 到 25%，再用 GRPO 强化学习，有效样本只剩大约 1.5 张。

DaRo 的四项多样性指标都在原版的 5% 以内，对原版分布的覆盖率在 8 步模型里最高。

消融实验在表 3 和这张图。去掉分布走廊，只在最终图片上算损失，中间状态几乎不动，向目标的偏移从 62.73% 掉到 32.80%，差不多减半。

把参考图换成基础模型自己生成的图，分布几乎不动，画质也停在原版水平。作者的结论是，提升依赖参考数据，光靠训练流程本身很难得到。

附录里还有一个更干净的实验，在 ImageNet 上直接用真实照片当目标。SiT-XL/2 从 250 步减到 4 步，FID 恶化到 95.03，SFT 救不回来。DaRo 训练后，4 步的 FID 是 6.47，比 250 步原版的 9.90 还好。

### 和以前方法的对比

和以前的方法比，最大的区别是监督从哪来。在线蒸馏要读老师内部，老师只能是能打开的基础模型。附录里的 Dance-OPD 在 Qwen-Image-2.1 上 FID 是 18.01，接近原版的 17.59，但在 Qwen-Image 的对比图里，它基本复现的是基础模型的构图和观感。

DaRo 只要图片，所以能向闭源模型学，走出基础模型的分布。在 Qwen-Image 上，和 GPT-Image-2.0 目标的 DINO 相似度，DaRo 是 79.79，Dance-OPD 是 70.14。

但它不是每项都赢。Z-Image 的 50 步原版 FID 是 15.81，仍好于 DaRo 的 16.23。Qwen-Image-2.1 上，FD-loss 的 CMMD 是 5.59，低于 DaRo 的 5.93。人类偏好分，Qwen-Image-2.1 的 DaRo 版是 58.6，略低于原版的 60.3。

训练效率以 Qwen-Image-2.1 全参数 SFT 为 1，DaRo 在 0.04 到 0.25 之间，比 DMD2 高，比 SFT、FD-loss 和 OPSD 低。

我的判断是，这篇的价值在于给黑盒蒸馏找了一条可行的路。只要能拿到闭源模型的图，就有可能把它的质感迁到开源少步模型上。

### 局限

作者列了几条局限。第一，和读得到老师内部的方法比，DaRo 对精细几何结构约束更弱，比如文字渲染和复杂的建筑线条，因为 token 是去掉位置放进袋子的。

第二，监督质量取决于 Observer。附录里比较了一圈编码器，直接在潜空间算距离的话，已经崩坏的模型反而被判得更接近目标，不能用。

第三，每一步都要解码成像素再过编码器，比纯潜空间的方法多出计算开销。

### 未来方向

作者提了三个方向。一是老师监督和数据监督结合，基础模型管结构，DaRo 管细节。二是组合多个编码器，或者在潜空间里做能感知噪声的 Observer。三是扩展到视频，因为最强的闭源视频模型同样只给最终视频。

我的判断是，往视频走最自然，但目前证据有边界。人类评测只有 21 名志愿者，和目标的相似度、消融实验用的是作者自己构建的数据，数据集会逐步公开，独立复现之前，具体数字要谨慎看。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from City University of Hong Kong, Tencent Video and Magic Light, and the title states its argument: the true teacher is data.

The question: once an image generator has been squeezed down to eight steps, how do you keep improving it using only a set of target images, with no access to a teacher model's internals?

### Problem

Some background. Diffusion models build an image by removing noise step by step, and the full models often take forty to fifty steps. To make them fast, people post-train them down to around eight.

That post-training usually reads a teacher's scores or predictions at every intermediate step. But many of the strongest models, like GPT-Image-2.5 or Nano-Banana, are black boxes. You get the final image, never the intermediate states.

The second problem: the teacher is itself only an approximation of real data, so a student that copies the teacher is capped by it.

### Prior work

This figure lines up the options. Teacher-based distribution matching, like DMD2, pushes the student with the difference between a teacher score and a fake score. On-policy distillation lets the student run, while the teacher supplies a direction at every step. Both need the teacher's internals.

With images only, the obvious move is SFT, supervised fine-tuning on noised target images. But that supervises artificially noised states, not the states the model actually reaches when it samples. That gap is called exposure bias.

Another option is a discriminator. The authors point out that when the two distributions are far apart, a discriminator tends to latch onto a few easy cues, which don't really align them.

### Key idea

The key idea is in the title: treat the target data itself as the teacher. That can be real photos or images from a black-box model.

The trick is to compare distributions, not single images. Every sampling step gives the student a noisy intermediate state. Noise the target images to that same level, and you get what the step should look like. Match the two at every step. The authors call this chain of targets a distribution corridor.

### Method

Here's how it runs. For each prompt, the student samples four times, eight steps each, and the prompt has four target images, noised to the matching level at every step.

Both sides are decoded into images by the frozen VAE, then passed through a frozen image encoder the authors call the Observer. In the experiments, that's block six of DINOv2.

Each image is split into patches, and each patch becomes a feature vector, a token. All the tokens for one prompt go into a single bag, positions and pairings thrown away. That's a token bag.

Why not compare position by position? Because the images aren't pairs, and their compositions differ. The appendix shows that regressing onto an unpaired teacher image point by point penalizes composition differences, misleads the supervision, and blurs the output.

The distance between the bags is the energy distance. It has three terms. The first pulls student tokens toward teacher tokens, the second pushes student tokens apart so they spread over the teacher's distribution, and the third is a constant.

That push-apart term matters. In the paper's diagram, attraction alone makes the student collapse into a small region.

One engineering choice: each step's loss only updates the computation that produced that step. Earlier steps are cut off with a stop-gradient, so there's no backpropagation through the whole trajectory. The authors compare this to imitation learning.

Why is matching distributions enough? The authors observe that in few-step sampling, composition is mostly settled early. Cut Qwen-Image-2.1 from forty steps to eight, and the composition largely survives; what breaks is detail, with blur and ghosting.

### Results

For data, the authors built DaRo-MD: two hundred thousand images from GPT-Image-2.0, twenty thousand each from Midjourney, GPT-Image-2.5 and Nano Banana Pro, and one hundred thousand from Qwen-Image-2.1.

They train three families, HunyuanImage-3.0, Qwen-Image and Z-Image, with full-parameter fine-tuning for one epoch, all at eight steps. The Qwen-Image-2.1 series learns from images made by its own base model; the rest target GPT-Image-2.0. Baselines are the official few-step versions, SFT, DMD2, FD-loss and OPSD.

Evaluation uses COCO and DPG-Bench. FID and CMMD measure closeness to real images, lower is better. HPSv3 measures visual quality, DPG checks prompt following, and DINO and SigLIP similarity measure closeness to the target images.

The results are in Table 1. In every family, DaRo has the highest DINO and SigLIP similarity to the targets. For Qwen-Image, DINO goes from sixty-eight point six six to seventy-nine point seven nine, and SigLIP from eighty-five point three seven to ninety point seven two.

On quality, the few-step HunyuanImage-3.0 drops FID from twenty-eight point two five to twenty-four point four one, raises HPSv3 from ten point four three to twelve point zero six, and DPG from eighty-five point four one to eighty-seven point two three.

Qwen-Image-2.1 is more interesting. At eight steps, DaRo's FID is seventeen point zero four, slightly better than the forty-step original at seventeen point five nine, and well ahead of the official eight-step Turbo at twenty-six point six three.

Plain SFT on the same data goes the other way: HunyuanImage's FID rises from twenty-eight point two five to forty-two point five eight, and DPG falls from eighty-five point four one to seventy-seven point three one.

In a human study, twenty-one volunteers made one thousand two hundred seventy-eight blind judgments. The top three came from the Qwen-Image-2.1, Z-Image and HunyuanImage families, all DaRo versions.

Now this figure. One base model is trained on Midjourney images and, separately, on GPT-Image-2.5 images. The two DaRo students each land inside their own teacher's distribution. DMD2's two trajectories nearly overlap, whatever the data. Plain SFT gets close to neither teacher.

Diversity is another selling point. Few-step models often give nearly the same picture whatever the seed. In Table 2, with four images per prompt, the official Turbo's diversity is roughly twenty to twenty-five percent below the forty-step original, and after GRPO reinforcement learning, the effective number of distinct samples is about one and a half.

DaRo keeps all four diversity scores within five percent of the original, with the highest coverage of the original's distribution among the eight-step models.

The ablations are in Table 3 and this figure. Drop the corridor and supervise only the final image, and the intermediate states barely move. The recovered shift toward the target falls from sixty-two point seven three percent to thirty-two point eight, roughly half.

Replace the references with the base model's own outputs, and the distribution barely moves, with quality stuck at the base level. The authors conclude the gains depend on the reference data and are hard to get from the training procedure alone.

The appendix has a cleaner test on ImageNet, with real photos as the target. Cut SiT-XL/2 from two hundred fifty steps to four, and FID degrades to ninety-five point zero three; SFT doesn't rescue it. After DaRo, the four-step FID is six point four seven, better than the two-hundred-fifty-step original at nine point nine zero.

### Comparison

The real difference from earlier methods is where supervision comes from. On-policy distillation reads the teacher's internals, so the teacher must be an open base model. Dance-OPD in the appendix reaches an FID of eighteen point zero one on Qwen-Image-2.1, close to the original's seventeen point five nine. But in the comparison figure on Qwen-Image, it mostly reproduces the base model's compositions and look.

DaRo only needs images, so it can learn from a closed model and move beyond the base model's distribution. On Qwen-Image, DINO similarity to the GPT-Image-2.0 target is seventy-nine point seven nine for DaRo, seventy point one four for Dance-OPD.

It doesn't win everything. The fifty-step Z-Image still has a better FID, fifteen point eight one, than DaRo's sixteen point two three. On Qwen-Image-2.1, FD-loss has a lower CMMD, five point five nine against five point nine three. And in human preference, Qwen-Image-2.1's DaRo version scores fifty-eight point six, just below the original's sixty point three.

On training efficiency, with full SFT on Qwen-Image-2.1 set to one, DaRo sits between zero point zero four and zero point two five: above DMD2, below SFT, FD-loss and OPSD.

My read is that the real contribution is a workable path for black-box distillation. If you can get images out of a closed model, you may be able to transfer its look to an open few-step model.

### Limitations

The authors list several limitations. First, compared with methods that read a teacher's internals, DaRo constrains fine geometry more weakly, like text rendering and intricate architectural lines, because tokens enter the bag without their positions.

Second, supervision depends on the Observer. Comparing encoders in the appendix, computing the distance on raw latents ranks already-collapsed models closer to the target, which makes it unusable.

Third, every step has to be decoded into pixels and run through the encoder, which costs more than staying in latent space.

### Future work

The authors suggest three directions. Combine teacher and data supervision, with the base model handling structure and DaRo handling detail. Combine several encoders, or build noise-aware Observers in latent space. And extend to video, where the strongest closed models also only hand you the final video.

My read is that video is the natural next step, but the evidence has limits. The human study had twenty-one volunteers, the target-similarity scores and ablations use data the authors built themselves, and the dataset is being released gradually. Until independent reproduction, treat the specific numbers with caution.

That's today's Daily Frontier Papers. The paper is linked in the description.

