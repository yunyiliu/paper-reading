# Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation

**过去写成文字眼前留给画面**

- 论文 Paper: [arXiv 2612.26075](https://arxiv.org/abs/2612.26075)
- 单位 Affiliation: 香港理工大学、OPPO 研究院
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-18
- 视频 Videos: [YouTube 中文](https://youtu.be/SNJDXlc6afQ) · [YouTube English](https://youtu.be/53f4NTiF5NM) · [B站](https://www.bilibili.com/video/BV1McUazkEai)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇香港理工大学和 OPPO 研究院的论文，标题叫 Harmonizing Past and Present，意思是，让过去和现在和谐相处。它研究的是流式视频理解。

这篇的核心发现很简单。给视频模型补充历史画面，能帮它回忆过去，却会干扰它看清眼前。作者的办法是，把过去写成文字，把眼前留成画面，再让模型自己当老师，把两种本事教给同一个学生。

### 问题

先说什么是流式视频理解，英文缩写 SVU。视频一直在播，用户随时提问，模型只能看到提问之前的内容，还要在固定的内存预算里回答，比如驾驶辅助、直播解说。

难点在于，输入没有上限，算力有上限。每进来一帧，就多一批视觉 token，KV cache，也就是模型存放上下文的缓存，跟着变大，内存和注意力的计算量都在涨。所以不可能把所有历史画面都留着。

更麻烦的是，问题分两类。一类问眼前，比如现在画面里是什么东西、写着什么字，这叫实时感知。另一类问过去，比如论文里的例子，直升机驾驶员耳朵上戴着什么，这叫回溯，backward tracing。两类都得答好。

### 以前的方法

以前的主流做法，是想办法把历史留下来，压缩视觉特征，建专门的记忆结构，或者管理历史的 KV cache，在预算之内看得更远。

但最近一篇叫 SimpleStream 的工作泼了冷水。它不用训练，只给模型看最近几帧，就能超过很多精心设计的流式系统，包括专门为流式训练过的模型。

这背后是一个矛盾。多给历史画面，回忆过去会变好，看眼前却会变差，过去和现在，在模型里互相打架。作者要回答的问题是，怎么让它们互相帮忙，而不是互相干扰。

### 核心想法

作者先做了一组分析。用 Qwen3-VL-8B 在 OVO-Bench 上，固定最近 4 帧不变，换不同的历史表示，几种不同方式挑出的历史帧，或者历史片段的文字描述，也就是 caption。

他们看的是 logit margin，就是正确选项和最强干扰项之间的分数差。图 1 显示，加历史画面，回溯题的分差变大，实时题的分差却变小，只有加文字描述，两类题都变好。比如在第 36 层，实时题的分差，只用最近帧是 7.55，加均匀历史帧降到 5.66，加文字描述升到 8.55。

第二个发现更有意思。作者在模型最后的隐藏状态上训练线性探针，也就是一个很简单的分类器，用来看答案信息在不在模型内部。用均匀采样和 CLIP 挑选的历史帧时，探针比模型自己答题分别高出 10.93 和 14.16 个百分点，文字描述只高 3.81。这说明历史画面里的答案线索，其实已经进了模型，只是模型自己没用上。

第三个发现是注意力。加文字描述时，模型对最近几帧的注意力更集中，归一化熵是 0.484，加各种历史画面时，都在 0.87 上下。

于是核心想法就出来了。过去用简短的文字记，眼前用原始画面看，这两种输入天然互补。而且它们正好可以当成两种特权信息，privileged information，也就是老师能看到、学生看不到的干净线索，用来让模型自我提升。

### 方法

方法叫 StreamDuo，分三步。第一步，整理输入。最近几帧原样保留，更早的历史帧均匀采样，切成按时间排列的小片段，再用冻结的原始模型，给每个片段单独写一段描述。

为什么每段单独写，而不是接着上一段写。作者说有两个好处，一是前面的幻觉不会传染到后面，二是描述和具体问题无关，可以边播边写，写好之后，以后所有问题都能复用。

第二步，双老师监督，Duo Supervision。实时老师只看问题和最近几帧，没有历史干扰。历史老师只看问题和文字描述，没有眼前画面的干扰。两个老师都是冻结的原始模型。

学生也从同一个模型初始化，但它看到的是混在一起的原始画面，历史帧和最近帧都有。作者说，老师看干净的信息，学生看嘈杂的画面，弥合这个差距，就逼着学生学会从历史画面里挖线索，同时不被历史分散注意力。

第三步，按证据分配老师。训练数据先离线过一遍，让 Qwen3-VL-235B 当验证器，分别只看描述、只看最近帧、两者都看，答完和标准答案对照。两者都看能答对，而且至少一种单独也能答对，这道题才留下。只靠描述能答对的，交给历史老师，只靠最近帧能答对的，交给实时老师，两种都能答对的，两个老师一起教。

这样从公开的视频问答数据里，筛出 56,081 道题，叫 StreamDuo 56K。其中只用历史老师的 9,813 道，只用实时老师的 28,244 道，两个老师都用的 18,024 道。

训练目标是 on-policy 自蒸馏。在答案的第一个位置，让学生的预测分布去贴近老师的分布，用的是 reverse KL。标准答案只用来分配老师，不进损失函数。训练只给语言模型加 LoRA，数据只过一遍。推理时，蒸馏后的模型看文字描述，加上 4 帧最近画面。

### 实验和效果

实验用 Qwen3-VL 的 4B 和 8B 模型，评测 OVO-Bench 的实时感知和回溯两部分，以及 StreamingBench 的实时视觉理解部分，每个问题只能看到提问时刻之前的视频。

先看 OVO-Bench，表 1。StreamDuo-8B 平均 74.51%，4B 是 72.65%。作者复现的 SimpleStream 是 67.53% 和 67.22%，表里最强的在线视频 Agent，OASIS-8B，是 67.68%，StreamDuo-8B 比它高 6.83 个百分点。人类是 92.77%。

拆开看，光把历史换成文字描述，不做训练，回溯部分就比 SimpleStream 高 4.04 和 6.73 个百分点。再加上双老师蒸馏，又涨了 5.25 和 5.70，合计 9.29 和 12.43。涨得最多的是历史幻觉检测，4B 到了 68.82%，8B 到了 72.58%。实时感知，4B 涨了 0.61，8B 基本没变。

StreamingBench 的实时视觉理解上，看表 2，StreamDuo 的 4B 是 82.67%，8B 是 83.31%，比 SimpleStream 高 2.33 和 2.85 个百分点。

表 3 对比了三种推理输入。不训练时，在最近帧之外再加历史画面，准确率反而下降，8B 从 67.12% 掉到 64.49%，加文字描述则升到 71.77%。蒸馏之后三种都涨，最好的还是文字描述，8B 比历史画面高 7.80 个百分点。

图 3 是一个例子。问题是新熨好的衬衫该放哪，正确答案是衣柜，可衣柜只出现在历史片段里。只看最近帧，模型选错了，加文字描述，正确选项的分差最大。作者把描述里的衣柜换成梳妆台，画面一点不动，答案就变成了梳妆台。可见模型回忆过去，靠的是描述里的事实。

速度方面，看表 4。在一段 360 秒的视频上，把 16 帧历史画面直接交给模型，上下文是 9,096 个 token，回答要 2.83 秒。换成文字描述，上下文少了 78.3%，回答只要 0.68 秒，比只看 4 帧的 SimpleStream 只多 0.03 秒。要注意，这不含写描述的时间，附录里单独测了，平均写一条描述的时间，都不到片段长度的一半。

泛化方面，看表 6。作者在 2B 到 32B 的 11 个模型上试了，覆盖 Qwen 和 InternVL 两个系列，全部有提升，最少 0.19 个百分点，最多 4.79。蒸馏后的 Qwen3-VL-4B，超过了不训练的 8B，蒸馏后的 Qwen2.5-VL-7B，超过了不训练的 32B。

### 和以前方法的对比

消融实验在表 5。只用历史老师、只用实时老师，或者让一个老师同时看两种输入，都不如分开的双老师。一个老师同时看两种输入，在 OVO-Bench 上低 1.28 和 2.25 个百分点，作者认为，是因为失去了专门的指导，这个老师自己也可能被注意力分散了。附录里，故意把老师分配反过来，StreamingBench 掉了 6.29 和 5.49 个百分点。

训练目标也比较了，看附录表 S4。同样的题和步数，reverse KL 在 OVO-Bench 上比用对错当奖励的 GRPO 高 2.28 和 1.68 个百分点，比只学标准答案的交叉熵高 0.82 和 0.54。作者的解释是，老师的分布里带着它对干扰选项的排序。

我的判断是，这篇最实用的结论，其实在训练之前，历史不要用画面存，用文字存，又快又准，不训练就比 SimpleStream 高 2.51 和 4.24 个百分点。双老师蒸馏在这个基础上，再加大约 3 个百分点，而且只需要一轮 LoRA 训练。

### 局限

作者自己写了两条局限。第一，写描述的时候，还不知道以后会问什么。如果描述漏掉了一个物体，而这个物体又已经离开了最近几帧，模型就没有原始画面可以找回来。

第二，图 3 也暴露了风险。描述里换一个词，答案就跟着翻，画面再清楚也没用，描述写错了，答案就会错。

### 未来方向

作者提出的方向是，保留一小部分历史画面，当问题需要比描述更细的细节时，让模型可以回头再看。

我的判断是，还有几点要注意。评测都是选择题，蒸馏也只在答案的第一个 token 上做，开放式问答没有测。训练数据里，提问时视频已播超过 180 秒的题只占 7.22%，OVO-Bench 里却接近一半。另外，筛题用的是大得多的 Qwen3-VL-235B，老师是模型自己，筛数据却借了大模型的力。

我的判断是，在 OVO-Bench 上，它离人类还差 18 个百分点左右，在 8B 上，双老师蒸馏对实时感知也没有带来提升，所以它主要补的是回忆过去这一半。对做实时视觉助手的人，先把历史换成文字描述，是一个成本很低、值得先试的改法。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from The Hong Kong Polytechnic University and the OPPO Research Institute. It's called Harmonizing Past and Present, and it's about streaming video understanding.

The core finding is simple. Feeding a video model more frames from the past helps it remember, but hurts its view of what's happening right now. The authors' answer is to write the past down as text, keep the present as pixels, and then let the model act as its own teacher for both skills.

### Problem

First, the setting. In streaming video understanding, or SVU, the video never stops. A user can ask a question at any moment, the model can only see what has streamed so far, and it has to answer inside a fixed memory budget. Think driving assistance, live commentary, or a real-time visual assistant.

The trouble is that the input is unbounded and the compute is not. Every new frame adds visual tokens, the KV cache, which is where the model keeps its context, keeps growing, and so do memory and attention costs. You can't keep every past frame.

And there are two kinds of questions. Some are about the present, like what object is on screen or what text it shows. That's real-time perception. Others are about the past, like the paper's example: what was the helicopter pilot wearing on his ears? That's backward tracing. A good system has to handle both.

### Prior work

Most earlier systems try to keep as much history as they can. Some compress visual features, some build dedicated memory structures, and some manage the historical KV cache, selecting, merging, or retrieving past representations to see further back within the budget.

Then a recent paper called SimpleStream poured cold water on all of this. With no training at all, just showing the model the last few frames, it beat many carefully engineered streaming systems, including models trained specifically for streaming.

That exposes a conflict. More visual history improves recall of the past but degrades perception of the present. Past and present fight each other inside the model. The question this paper asks is how to make them help each other instead.

### Key idea

The authors start with an analysis. Using Qwen3-VL-eight-B on OVO-Bench, they keep the last four frames fixed and swap in different kinds of history: uniformly sampled frames, frames picked with CLIP, frames with objects masked out by SAM3, and short text captions of past clips.

They measure the logit margin, the score gap between the correct option and the strongest wrong one. Figure one shows that adding past frames widens that gap on backward questions but narrows it on real-time questions. Only captions improve both. At layer thirty-six, the real-time margin is seven point five five with recent frames alone, drops to five point six six with uniform past frames, and rises to eight point five five with captions.

The second finding is more interesting. The authors train linear probes, very simple classifiers, on the model's final hidden states, to check whether the answer is in there somewhere. With uniform and CLIP-selected frames, the probe beats the model's own answers by ten point nine three and fourteen point one six points. With captions, by only three point eight one. So the clues in the past frames do reach the model. It just doesn't use them.

The third finding is about attention. With captions, attention over the recent frames is more concentrated, with a normalized entropy of zero point four eight four. With any of the visual histories, it sits around zero point eight seven.

That gives the core idea. Keep the past as short text and the present as raw frames, because the two complement each other. And those two clean views can double as privileged information, meaning clean evidence that a teacher sees and the student doesn't, which the model can use to improve itself.

### Method

The method is called StreamDuo, and it has three parts. First, the input. Recent frames are kept as they are. Older frames are sampled uniformly, split into short clips in time order, and a frozen copy of the original model writes a caption for each clip on its own.

Why caption each clip separately instead of chaining them? The authors give two reasons. A hallucination in an early caption can't leak into later ones. And because captions don't depend on any question, they can be written as the video plays and reused for every future question.

Second, Duo Supervision, which uses two teachers. The Realtime teacher sees only the question and the recent frames, with no history in the way. The History teacher sees only the question and the captions, with no current frames in the way. Both teachers are frozen copies of the original model.

The student starts from the same model, but it sees everything mixed together as raw frames, past and recent. The teachers get clean, separated evidence. The student gets the noisy full stream. According to the authors, closing that gap pushes the student to dig clues out of past frames while keeping its attention on the present.

Third, the right teacher for each question. Offline, Qwen3-VL-two-thirty-five-B acts as a verifier. It answers each training question with captions only, with recent frames only, and with both, and its answers are checked against the gold answer. A question is kept only if it's answered correctly with both inputs and with at least one input alone. Solvable from captions alone, it goes to the History teacher. From recent frames alone, to the Realtime teacher. From either, to both teachers.

Filtering public video question answering data this way gives fifty-six thousand and eighty-one questions, called StreamDuo fifty-six K. Nine thousand eight hundred and thirteen use only the History teacher, twenty-eight thousand two hundred and forty-four only the Realtime teacher, and eighteen thousand and twenty-four use both.

Training is on-policy self-distillation. At the first answer position, the student's predicted distribution is pulled toward the teacher's with a reverse KL loss. Gold answers are used only for routing and never enter the loss. Only LoRA adapters on the language model are trained, for a single pass over the data. At inference, the distilled model reads the captions plus four recent frames.

### Results

The experiments use Qwen3-VL at four B and eight B, evaluated on the real-time perception and backward tracing parts of OVO-Bench and on the real-time visual understanding split of StreamingBench. Each question only sees the video up to the moment it's asked.

On OVO-Bench, in Table one, StreamDuo eight B averages seventy-four point five one percent and the four B model seventy-two point six five. The authors' reproduction of SimpleStream gets sixty-seven point five three and sixty-seven point two two. The strongest online video agent in the table, OASIS-eight-B, gets sixty-seven point six eight, so StreamDuo eight B is ahead by six point eight three points. Humans score ninety-two point seven seven.

Breaking that down: just swapping past frames for captions, with no training, lifts backward tracing over SimpleStream by four point zero four and six point seven three points. The two-teacher distillation adds another five point two five and five point seven, for totals of nine point two nine and twelve point four three. The biggest gain is in hallucination detection about the past, which reaches sixty-eight point eight two percent at four B and seventy-two point five eight at eight B. Real-time perception goes up zero point six one at four B and stays about flat at eight B.

On StreamingBench's real-time visual understanding split, in Table two, StreamDuo scores eighty-two point six seven percent at four B and eighty-three point three one at eight B, ahead of SimpleStream by two point three three and two point eight five points.

Table three compares three inference inputs. Without training, adding past frames to the recent ones actually lowers accuracy, from sixty-seven point one two to sixty-four point four nine percent at eight B, while adding captions raises it to seventy-one point seven seven. After distillation all three improve, and captions stay on top, beating visual memory by seven point eight points at eight B.

Figure three is a worked example. The question is where to keep a newly ironed shirt, and the answer is the closet. But the closet only appears in earlier clips, not in the recent frames. With recent frames alone, the model picks a wrong answer. With captions, the correct option wins by the widest margin. Then the authors replace closet with dresser in the captions, leaving the frames untouched, and the answer flips from the closet to the dresser. The model really is recalling the past from the facts in the captions.

On speed, in Table four, on a three-hundred-sixty-second video, passing sixteen past frames directly means nine thousand and ninety-six context tokens and two point eight three seconds to answer. With captions instead, the context shrinks by seventy-eight point three percent and answering takes zero point six eight seconds, only a hundred and ten tokens and three hundredths of a second more than SimpleStream with four frames. One caveat: that timing excludes writing the captions. The appendix measures that separately, and in every setting tested, writing a caption took on average less than half the clip's length.

On generality, in Table six, the method was tried on eleven models from two B to thirty-two B, across Qwen2.5-VL, Qwen3-VL, Qwen3.5 and InternVL. All of them improved, by between zero point one nine and four point seven nine points. The distilled Qwen3-VL four B beats the untrained eight B, and the distilled Qwen2.5-VL seven B beats the untrained thirty-two B.

### Comparison

The ablations are in Table five. Using only the History teacher, only the Realtime teacher, or one teacher that sees both inputs at once, all fall short of the two separate teachers. The single joint teacher is one point two eight and two point two five points lower on OVO-Bench, which the authors attribute to losing specialized guidance, since a joint teacher's own attention may be diluted. In the appendix, deliberately swapping the teacher assignments costs six point two nine and five point four nine points on StreamingBench.

The training objective is compared too, in appendix Table S four. With the same questions and the same number of steps, reverse KL beats GRPO with a right-or-wrong reward by two point two eight and one point six eight points on OVO-Bench, and beats plain cross-entropy on the gold answer by zero point eight two and zero point five four. The authors' explanation is that the teacher's distribution ranks the wrong options, and a label that only marks the right one can't carry that.

My read is that the most useful result here comes before any training. Store history as text, not frames. It's faster, and without training it already beats SimpleStream by two point five one and four point two four points. The two-teacher distillation adds roughly three points on top, from a single round of LoRA training.

### Limitations

The authors list two limitations. First, the captioner has to decide what to write down before anyone asks a question. If a caption leaves out an object that has since left the recent frames, the model has no original frames to go back to.

Second, Figure three cuts both ways. Change one word in a caption and the answer flips, no matter how clear the frames are. A wrong caption means a wrong answer.

### Future work

The direction the authors propose is to keep a small set of past frames that the model can revisit when a question needs finer detail than the captions provide.

My read is that a few more caveats apply. Every evaluation is multiple choice, and the distillation only acts on the first answer token, so open-ended answers are untested. Questions asked after more than three minutes of video make up only seven point two two percent of the training data, but nearly half of OVO-Bench. And the data filtering relies on Qwen3-VL-two-thirty-five-B, a much larger model. The teachers are the model itself, but the curation borrows a bigger model's judgment.

My read is that StreamDuo is still about eighteen points behind humans on OVO-Bench, and at eight B the distillation doesn't improve real-time perception, so what it mainly fixes is the memory half of the problem. If you build real-time visual assistants, replacing past frames with captions is a cheap change worth trying first.

That's today's Daily Frontier Papers. The paper is linked in the description.

