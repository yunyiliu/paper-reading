# Demystifying Thinking With Images

**看图思考涨分其实靠像素**

- 论文 Paper: [arXiv 2612.12272](https://arxiv.org/abs/2612.12272)
- 单位 Affiliation: 佐治亚理工学院 · 南加州大学 · 西北大学 · 加州大学圣迭戈分校等
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-22
- 视频 Videos: [YouTube 中文](https://youtu.be/QMCOIGIqyIo) · [YouTube English](https://youtu.be/ENbovzE6gIU) · [B站](https://www.bilibili.com/video/BV1MfUkzCEmU)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇佐治亚理工学院、南加州大学、西北大学和加州大学圣迭戈分校等单位的论文，题目叫 Demystifying Thinking With Images，意思是，揭开“用图像思考”的面纱。

它问的问题很简单，多模态模型学会了放大图片局部再推理，分数确实涨了，可涨分到底从哪来，作者说，一直没人讲清楚。

### 问题

先解释一下什么叫 Thinking With Images，简称 TWI。它让视觉语言模型在推理中途，自己框出图里和问题有关的一块区域，这叫 grounding。然后系统把这块区域裁下来、放大，这叫 focus。最后把裁出来的图还给模型，让它接着推理，这叫 referring。

论文第一页这张图就是一个例子。模型要读图片角落里的小字，先框一次，清楚多了，但要找的信息还在角落里，于是再框一次，最后读出答案。

作者说，这套做法已经是多模态智能的标准组件，用监督微调或者强化学习训练，在很多 benchmark 上都能提分。问题是，它到底靠什么起作用。是框得准，是裁出来的图更清楚，还是因为多推理了几轮，多花了测试时的算力。

### 以前的方法

作者挑了三个有代表性的框架。Thyme 让模型生成 Python 代码，在沙箱里裁图和处理图片。DeepEyes 不做监督微调，直接用强化学习学会 grounding。Chain-of-Focus，简称 CoF，先在多种分辨率的放大轨迹上做监督微调，再用强化学习学什么时候需要更多视觉信息。

这些方法论文，通常只消融自己的设计选择。作者也提到，同期已经有两项研究开始怀疑，涨分到底依不依赖裁出来的那张图。

### 核心想法

这篇的做法，是把 TWI 拆开，一个部件一个部件地拿掉，看分数在哪里掉。作者设计了七种条件，从完整的 TWI，一路简化到最普通的单次问答，也就是 direct VQA。

中间几种条件很有意思。把裁出来的图换成整张原图，或者把框外涂黑，或者干脆换成纯黑图。还有一种只让模型说出框，不还给它图。另一种不做 TWI，只让模型多想几轮。

判断标准也很清楚。如果 TWI 是一种通用的推理方法，拿掉它，所有 benchmark 都应该掉分。如果它只是帮模型补像素，那只有在输入图缺细节的时候才会掉分。

### 方法

三个框架用的都是 Qwen2.5-VL-7B 的版本。评测用了 13 个 benchmark，按图片平均面积排序，最大的 4 个，比如 HRBench 8K 和 V-Star Bench，算高分辨率组，其余 9 个算通用组。

消融分三个层面。测试时，直接对训练好的模型拿掉部件。训练时，从第一步就用改过的条件去训练。还有一组控制分辨率的实验，取 2105 道长边至少 7680 像素的图，缩放成 256 到 7680 像素五种尺寸，同一批图、同一批题，只改分辨率。

作者先用公开代码复现了每个框架。以 CoF 为例，复现结果和原论文公布的总分相差在 2.65 个百分点以内。

### 实验和效果

第一个发现。在 9 个通用 benchmark 上，三个框架平均下来，不做 TWI 直接回答，反而比完整 TWI 高 1.38 个百分点。

完整 TWI 只在 4 个高分辨率 benchmark 上更好，平均高 6.45 个百分点，Thyme 能高 12.62。而不看图、只多想几轮，DeepEyes 和 CoF 的提升都不到 1 个百分点，所以大图上的优势，不是来自多推理几轮。

第二个发现更反直觉。对训练好的模型，把裁出来的图换成整张图、涂黑背景的图，甚至纯黑图，三个框架平均下来，每一种替换在两组 benchmark 上的影响，都不超过 0.95 个百分点。

只有在最大的那几组图上，完全不还图会平均掉 2.44 个百分点。但只保留 grounding 这一步，Thyme 能留住 12.62 里的 7.71，DeepEyes 能全部留住。换句话说，模型说出该看哪里，这一步本身就带来了大部分收益。

第三个发现关于分辨率差。作者把裁图来源的长边，除以输入图的长边，叫做分辨率差。裁图来源固定在 7680 像素，输入从 3840 降到 512，分辨率差从 2 倍拉到 15 倍，CoF 的 TWI 收益从 1.99 涨到 13.25 个百分点，DeepEyes 从 1.99 涨到 11.70。

但输入再降到 256 像素，收益反而回落，CoF 是 7.28，DeepEyes 是 8.83。作者的解释是，图太小，模型很可能连目标在哪都找不准了。作者据此认为，TWI 有用要满足两个条件，输入图要清楚到能找到目标，裁出来的图要真的比输入多出细节。

第四个发现，模型框得太多了。看表 1，DeepEyes 做了 grounding 的题占 100%，而这些题里有 73.97%，同一个模型不用 TWI 本来就能答对。CoF 是 74.33%，Thyme 是 61.45%。

训练阶段的实验也对得上。在高分辨率组，三个框架平均，完整 TWI 比直接问答模型高 4.00 个百分点，训练时把裁图换掉的模型只高 3.16，只训练 grounding 的高 2.77。而且在这组 benchmark 上，换掉裁图，放在训练里的损失比放在测试时更大，说明裁图的作用，主要是在训练时建立起来的。

超分辨率实验也指向同一个结论。在 V-Star Bench 上，先把图缩小到 256 到 1024 像素，再把输入放大 4 倍，DeepEyes 涨了 12.04 个百分点，可不做 TWI 的基础模型涨了 15.01，涨得更多。简单的双三次插值，在 12 种条件里有 11 种不输专门的超分模型 Swin2SR。作者的结论是，涨分来自输入像素变多，跟 TWI 和超分恢复的细节都无关。

### 和以前方法的对比

作者还检查了 HART 这个方法。它在强化学习时给每道题都降低输入分辨率，并且强制 grounding，原论文报告，框住目标的比例涨了 25.2 个百分点。但框越大，这个比例自然越高。作者复现后，这个比例从 50.66% 涨到 68.91%，可框和目标的重合度 IoU，从 0.319 掉到了 0.238，框只是变大了，没有变准。

那怎么改。作者的办法是，只对真正需要放大的题降低输入分辨率。在 Thyme 的监督微调里，每题 grounding 次数从 0.88 降到 0.62，八个 benchmark 合计准确率 70.93%，原配方是 71.50%，符号检验 p 值 0.422，差别不显著。

在 HART 的强化学习设置里，作者换成可选 grounding，只在基础模型答错的题上鼓励放大。这个模型只在 61.92% 的题上做 grounding，答对 41.74%。HART 原配方在 99.96% 的题上都做 grounding，答对 34.98%。

还有一种配对训练，同一道题准备两份，一份要放大，一份直接回答。在七个 benchmark 上，每题 grounding 次数降到 0.32，准确率从 71.27% 降到 70.02%，p 值 0.125。

我的判断是，这篇最有价值的地方，是把 TWI 从“模型学会了看图思考”这种说法，拉回到一个具体的工程问题，就是输入图的像素预算不够。它没有否定 TWI，而是讲清楚了它在哪里有用，在哪里是白花算力。

### 局限

论文没有单独写局限一节，下面几点来自它的实验设置。所有实验都基于同一个底座 Qwen2.5-VL-7B，换成更大的模型或者别的模型家族，结论是否还成立，论文没有测。

消融用的是每个 benchmark 固定抽样 300 道题，V-Star Bench 和 MMVet 用全集，而很多差距只有零点几个百分点。效率实验里准确率的小幅下降，符号检验只说明不显著，不等于完全没有损失。

另外，论文拆的是框选、裁剪、放大这一类 TWI 步骤。相关工作里提到的、扩展了更多视觉操作的方法，没有在这里做消融。

### 未来方向

作者在结论里的说法是，TWI 更应该被看成一种学出来的分辨率补缺策略，而不是通用的推理框架。训练时只在输入缺细节的题上要求放大，就能减少不必要的 grounding，准确率几乎不受影响。

我的判断是，对做多模态的团队，最直接的启发是，先看业务里的图片分辨率，再决定要不要上 TWI。如果主要是普通尺寸的图片，多轮裁图的算力，很可能换不来分数。

我的判断是，还有一个问题论文没有回答。底座模型的视觉 token 预算越来越高以后，分辨率差本身会变小，TWI 的用武之地会不会继续缩小，值得后续工作验证。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Georgia Tech, the University of Southern California, Northwestern and UC San Diego, among others. It's called Demystifying Thinking With Images.

The question is simple. Multimodal models have learned to zoom into part of an image and reason over the close-up, and their scores went up. The authors ask where that gain actually comes from, and they argue nobody has really explained it.

### Problem

First, what Thinking With Images, or TWI, means. Partway through its reasoning, a vision-language model draws a box around the region that matters for the question. That's grounding. The system then cuts that region out and resizes it. That's focus. Finally the crop goes back to the model, which keeps reasoning with it. That's referring.

The figure on the first page shows one example. The model needs to read small text in a corner of the image. It draws one box, which makes things much clearer, but the information is still off in a corner, so it draws a second box, and then answers.

The authors call this a standard component of multimodal intelligence by now, and training it with supervised fine-tuning or reinforcement learning lifts scores on many benchmarks. What's unclear is why. Is it the precise box, the sharper crop, or simply extra rounds of reasoning, which means more compute at test time?

### Prior work

They pick three representative frameworks. Thyme has the model generate Python code that crops and edits images in a sandbox. DeepEyes skips supervised fine-tuning and learns grounding purely through reinforcement learning. Chain-of-Focus, or CoF, first fine-tunes on zoom trajectories across several image resolutions, then uses reinforcement learning to learn when more visual information is needed.

Method papers like these usually ablate only their own design choices. The authors also point to two concurrent studies that already question whether the gains depend on the returned image at all.

### Key idea

The approach here is to take TWI apart and remove one piece at a time, watching where accuracy drops. There are seven conditions, running from the full pipeline all the way down to plain single-pass question answering, called direct VQA.

The middle conditions are the interesting ones. Swap the crop for the whole original image. Or black out everything outside the box. Or return a completely black image. Another condition lets the model state its box but gives it no image back. And one drops TWI entirely and just lets the model think for more rounds.

The test is clean. If TWI were a general reasoning procedure, removing it should hurt on every benchmark. If it mainly supplies extra pixels, removing it should only hurt where the input image is missing detail.

### Method

All three frameworks are the Qwen2.5-VL-7B versions. Evaluation covers thirteen benchmarks, ordered by average image area. The four largest, including HRBench 8K and V-Star Bench, form the high-resolution group, and the other nine are the general group.

The ablations run at three levels. At test time, components are pulled from an already trained model. At training time, each condition is used from the very first step. And there is a controlled-resolution study: two thousand one hundred and five questions whose images are at least seven thousand six hundred eighty pixels on the long side, each downscaled to five sizes from two hundred fifty-six up to seven thousand six hundred eighty pixels. Same images, same questions, only the resolution changes.

To make sure they're dissecting the real thing, the authors first reproduce every framework from its released code. For CoF, the reproduced overall scores land within two point six five percentage points of the published ones.

### Results

Finding one. On the nine general benchmarks, averaged across the three frameworks, answering directly without TWI is actually one point three eight percentage points more accurate than the full pipeline.

The full pipeline only wins on the four high-resolution benchmarks, by six point four five points on average and by twelve point six two for Thyme. Extra rounds of reasoning without looking at any crop add less than one point for DeepEyes and CoF. So the advantage on large images doesn't come from thinking longer.

Finding two is more surprising. Take a trained model and replace its crop with the whole image, with a blacked-out background, or even with a solid black image. Averaged over frameworks, no replacement moves accuracy by more than zero point nine five points on either group of benchmarks.

Only on the very largest images does returning no image at all cost something, two point four four points on average. And grounding alone, without any image coming back, keeps seven point seven one of Thyme's twelve point six two point gain, and all of DeepEyes' gain. In other words, most of the benefit comes from the model stating where to look.

Finding three is about what the authors call the resolution gap: the long side of the image the crop is cut from, divided by the long side of the input. Hold the crop source at seven thousand six hundred eighty pixels and shrink the input from three thousand eight hundred forty to five hundred twelve. The gap widens from two times to fifteen times, and the TWI gain rises from one point nine nine to thirteen point two five points for CoF, and to eleven point seven for DeepEyes.

Shrink the input further, to two hundred fifty-six pixels, and the gain falls back, to seven point two eight for CoF and eight point eight three for DeepEyes. The authors' explanation is that an image that small likely no longer lets the model find the target. From this they argue that TWI helps under two conditions: the input must be clear enough to locate the evidence, and the crop must actually contain detail the input lacks.

Finding four: models ground far too often. In table one, DeepEyes grounds on one hundred percent of questions, and on seventy-three point nine seven percent of those, the same model gets the answer right without TWI. For CoF it's seventy-four point three three percent, and for Thyme sixty-one point four five.

The training experiments line up. On the high-resolution group, averaged over frameworks, the full pipeline beats the direct-VQA model by four point zero points, models trained with the crop replaced by only three point one six, and grounding-only models by two point seven seven. And on those benchmarks, replacing the crop costs more during training than at test time, which suggests the crop does most of its work while the model is being trained.

Super-resolution points the same way. On V-Star Bench, with images first shrunk to between two hundred fifty-six and one thousand twenty-four pixels, upscaling the input four times lifts DeepEyes by twelve point zero four points, but lifts the base model without TWI by fifteen point zero one, even more. A plain bicubic resize matches or beats the dedicated super-resolution model, Swin2SR, in eleven of twelve conditions. The authors conclude the gain comes from more pixels in the input, not from TWI and not from detail restored by super-resolution.

### Comparison

The authors also look at a method called HART. During reinforcement learning it lowers the input resolution for every question and forces grounding, and it reported a twenty-five point two point jump in how often its boxes cover the target. But that measure grows as boxes get bigger. In the authors' reproduction, coverage rises from fifty point six six to sixty-eight point nine one percent, while overlap with the target, measured as IoU, drops from zero point three one nine to zero point two three eight. The boxes got bigger, not more accurate.

So what's the fix? Lower the input resolution only on the training questions that actually need zooming. In Thyme's supervised fine-tuning, grounding steps per question fall from zero point eight eight to zero point six two, with pooled accuracy over eight benchmarks of seventy point nine three percent versus seventy-one point five for the original recipe. A sign test gives p equals zero point four two two, so the difference isn't significant.

In HART's reinforcement learning setup, they switch to optional grounding, rewarding a zoom only on questions the base model gets wrong. That model grounds on sixty-one point nine two percent of questions and answers forty-one point seven four percent correctly. The original HART recipe grounds on ninety-nine point nine six percent and answers thirty-four point nine eight percent correctly.

There's also a paired version, where each question appears twice in training, once needing a zoom and once answered directly. Across seven benchmarks, grounding drops to zero point three two steps per question, and accuracy goes from seventy-one point two seven to seventy point zero two percent, with p equals zero point one two five.

My read is that the paper's real value is pulling TWI back from the story of a model that has learned to think visually, to a concrete engineering problem: the input image doesn't fit the pixel budget. It doesn't reject TWI. It shows where it helps and where it just burns compute.

### Limitations

The paper has no separate limitations section, so these points come from its setup. Every experiment uses one base model, Qwen2.5-VL-7B. Whether the findings hold for larger models or other model families isn't tested.

The ablations use a fixed sample of three hundred questions per benchmark, with the full sets for V-Star Bench and MMVet, and many of the differences are fractions of a point. In the efficiency experiments, the small accuracy drops are not significant by a sign test, which is not the same as showing there is no loss.

And the paper dissects one kind of TWI step: box, crop, resize. Related methods that add other visual operations, which the paper mentions, aren't ablated here.

### Future work

The authors' own framing is that TWI is better seen as a learned strategy for filling a resolution gap than as a general reasoning scaffold. Asking for a zoom only on training questions where the input lacks detail cuts unnecessary grounding with little or no loss of accuracy.

My read is that the practical takeaway for multimodal teams is to check the image resolution in your evaluations and your product before adopting TWI. If your images are mostly ordinary sizes, the compute spent on repeated cropping may not buy you any accuracy.

My read is that one question stays open. As base models get larger visual token budgets, the resolution gap itself shrinks, and it's worth testing whether the room for TWI keeps shrinking with it.

That's today's Daily Frontier Papers. The paper is linked in the description.

