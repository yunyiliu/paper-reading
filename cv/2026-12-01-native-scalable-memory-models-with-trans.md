# Native Scalable Memory Models with Transformers

**给视觉模型装上记忆**

- 论文 Paper: [arXiv 2611.37432](https://arxiv.org/abs/2611.37432)
- 单位 Affiliation: 华中科技大学 · 萨莱诺大学
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-01
- 视频 Videos: [YouTube 中文](https://youtu.be/2jWQb0e3mlA) · [YouTube English](https://youtu.be/cBpoCuC47pY) · [B站](https://www.bilibili.com/video/BV1YV1vznEHd)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇华中科技大学和萨莱诺大学的论文，提出了一个叫 Memory Transformer 的视觉模型，简称 MeT。

它想做的事情是，给视觉 Transformer 装上自带的记忆，而且记忆的大小可以单独调，不用跟着把整个模型变大。论文报告，只把记忆加宽，准确率就持续上涨，每帧的延迟几乎不变。

### 问题

先说背景。视觉 Transformer，也就是 ViT，处理一张图的办法，是把图切成小块，每一块变成一个 token，再加一个汇总全图的 CLS token，一层一层往上算。想让它更强，常见的做法就是加宽、加深。

但视频是一帧一帧来的。如果每一帧都单独算，前面看到的东西就留不下来。比如一个人是真的把东西翻过来，还是假装要翻，光看一帧很难分清。

所以论文问的是，怎么把一份持续的视觉记忆，放进逐层提取特征的过程里，让记忆容量本身，也变成一个可以扩展的维度。

### 以前的方法

以前的做法大致有几类。第一类是时空注意力，直接让不同帧之间互相看。还有一些视频模型，用双向的状态空间或者时间匹配，要先拿到整段视频，才能做出判断。

第二类是缓存，把过去的特征存下来当上下文，能记多少，取决于存多长、压缩多狠。还有一类是用少量记忆 token 或者槽位，把历史总结成几个向量往后传。

在流式识别里，很多方法先用视觉模型把每帧编码好，再在外面接一个时间模块。论文认为，这样的记忆主要是在最后整理证据，没有参与特征的形成。

### 核心想法

MeT 的想法可以看这张图。左边是普通 ViT，每一帧各算各的。右边是 MeT，在主干的多个深度上，都放了一份会往下一帧传的循环状态。

关键在于，这份状态的宽度是独立的。论文把它记作 H，模型主干的宽度记作 D。H 可以单独加大，主干不用变宽，也不用变深。

于是就有了两条变强的路，一条是把主干做大，一条是把记忆做宽。而且不管视频有多长，保留的状态大小是固定的。

### 方法

记忆具体长什么样，作者没有直接拍脑袋，而是先做了四种设计来比。

第一种叫 RG-LRU，用门控的线性循环，加上局部的时间卷积。第二种是窗口注意力，让每个 token 去看同一位置上，最近最多八帧的缓存。第三种是槽位记忆，用八个共享的槽位，存所有 token 的历史摘要。

第四种叫 PreLN-GRU。GRU 是一种经典的循环单元，靠门来决定记住多少、忘掉多少。四种都放在 ViT-Small 的第六层后面，用同样的配方训练。

结果在表 1。PreLN-GRU 在两个数据集上都是第一，比各自最强的替代方案，分别高 1.30 和 1.69 个百分点。所以后面的 MeT 全都用它。

它的计算只有两步。先把当前 token 的特征归一化，和上一帧的状态一起送进 GRU，得到新状态。再把新状态归一化，投影回主干的宽度，作为残差加到原来的特征上。

这里有个细节，投影层的参数一开始全是零。也就是说，刚装上去的时候，它不改变原来 ViT 的计算，然后在训练里慢慢学会怎么用记忆。

再看这张图。画面里每一个小块的位置，都有自己的一份状态，CLS 也有一份。但同一层里，所有位置、所有时间，共用一套 GRU 参数。记忆是各存各的，规则是同一套。

每个位置各记各的，会不会互不相通？不会。因为前后的 ViT 层会混合不同位置的特征，一个位置的历史，可以通过后面的层影响到其他位置。

接下来是放在哪。先看只放一处记忆的 ViT-Small，和第六层同时记小块和 CLS 相比，只记 CLS，SSv2 的准确率会掉 4.78 个百分点，说明小块的历史很重要。放得太深也不行，挪到第十二层，SSv2 要掉 5.75 个百分点，虽然 THUMOS14 反而涨了一点。

最后定下来的布局，是每三层放一次。12 层的 Small 和 Base 有四个记忆阶段，24 层的 Large 有八个。最后一个阶段只更新 CLS，因为后面已经没有空间层去混合小块的信息了。

### 实验和效果

实验用了两个数据集。THUMOS14 是在线动作识别，每一帧都要判断正在发生什么，只能看现在和过去，指标是 mAP，也就是平均精度均值。SSv2 是视频分类，一共 174 类，每段取 32 帧，看第一名猜对的比例。

MeT 的主干统一用 ImageNet-1K 预训练的 ViT 权重。扩展记忆的实验，一共三种模型大小，每种五档记忆宽度，合起来是十五种配置，准确率取三个随机种子的平均。

核心结果在图 5。三种大小、两个数据集，记忆每加宽一档，准确率都往上走，没有例外。从最窄到最宽，THUMOS14 涨 2.01 到 2.17 个点，SSv2 涨 1.66 到 2.21 个点。

代价方面，同一种模型大小里，每帧延迟的差别只有 0.03 毫秒。但记忆也不是免费的，比如 Small，从最窄到最宽，参数从 2240 万涨到 2800 万。

另一条路也走得通。默认配置下，Small、Base、Large 在 THUMOS14 上是 44.93、47.96 和 49.22，在 SSv2 上是 55.66、57.02 和 58.48。就算记忆宽度一样，主干大的也更好。

还有一个有意思的发现，记忆不是放得越密越好。Small 的 12 层全放上，THUMOS14 是 42.92，只放四处是 44.93，状态还少了百分之七十二点七。不过在 SSv2 上，全放要高 0.41 个点。

### 和以前方法的对比

先和没有记忆的 ViT 比。Large 这一档，THUMOS14 高 6.69 个点，SSv2 高 26.91 个点。最小的 MeT-Small，参数和每帧计算量不到 ViT-Large 的十分之一，两个数据集都比它高。

更有说服力的对手是 TRecViT，它也是每个 token 带循环状态，不过是在每个空间层前面都放一次。作者让两边用同样大小的主干、同样的初始权重。

结果是，三种大小下，MeT 在 THUMOS14 上高 2.01 到 2.28 个点，在 SSv2 上高 3.55 到 4.17 个点。

效率差得更多。Large 这一档，TRecViT 每路视频要保留 77.46 MB 的状态，MeT 是 5.66 MB，少了百分之九十二点七。每帧延迟从 18.46 毫秒降到 6.18 毫秒，大约快三倍。

和其他流式方法比，MeT-Large 的 49.22 也是最高的，后面几个在 44 到 46 左右。但它不是最省的，比如 MiniROAD 每帧只要 4.08 毫秒，状态只有 0.004 MB，准确率是 44.88。

论文还挑了例子。一个假装把东西翻过来的视频，ViT-Large 判断成真的翻了，TRecViT-Large 判断成展示东西是空的，MeT-Large 判断对了。撑杆跳的例子里，MeT 在动作区间的大部分时间，得分也更高，不过中间有几次明显的回落。

我的判断是，SSv2 上那个 26.91 的涨幅，不要太当真。对手 ViT 只是把各帧特征平均一下，没有任何时间建模，而且从 Small 到 Large 只涨了 0.98。真正该看的，是对 TRecViT 的那两到四个点，还有状态和延迟上的优势。

### 局限

论文没有单独的局限章节，下面几点，是从实验设置里能看到的。

第一，任务很窄。两个数据集都是动作识别，没有检测、分割，也没有视频问答这类需要长期记忆的任务。

第二，没有专门测记忆能撑多久。SSv2 每段只有 32 帧，THUMOS14 训练时，梯度也只回传 32 帧。状态大小不随视频变长，不等于信息能一直记住。

第三，对比的条件不完全对等。THUMOS14 上的几个流式方法，时间模块是在冻结的 ViT-Large 特征上训练的，这个 ViT-Large 事先在目标任务上训练过。MeT 则是主干和记忆一起微调。论文说，所有对手都在同样的数据划分上训练，用同样的协议评测。

第四，延迟不变，说的是加宽记忆的时候。和没有记忆的 ViT 比，Large 每帧从 4.04 毫秒变成 6.18 毫秒，多了大约一半。参数也从 3.03 亿涨到 3.62 亿。

### 未来方向

论文没有展开讲后续计划。结论里的说法是，持续的视觉状态可以当成一种能扩展的架构资源，让 ViT 的设计空间，不再只有模型大小这一个方向。

我的判断是，这个说法方向对，但证据还早。加宽记忆的同时，参数也在涨，论文没有做一组同样参数量的对照，比如把多出来的参数花在主干上，看谁更划算。而且每一条曲线的涨幅，都只有两个点左右。

我的判断是，最实用的结论反而很朴素。给一个预训练好的 ViT，每三层后面接一个 GRU，读出投影从零开始，再在目标任务上训练，就能变成逐帧处理的流式模型，按论文的默认配置，状态不到 6 MB。如果你在做监控、机器人或者直播理解，这个改法值得试一试。

我的判断是，下一步最该看的，是更长的视频，还有镜头大幅移动的场景。因为它的记忆绑定在画面的固定位置上，镜头一动，同一个位置前后看到的可能不是同一个东西，论文没有单独测这一点。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper, from Huazhong University of Science and Technology and the University of Salerno, introduces a vision model called the Memory Transformer, or MeT.

The idea is to build memory directly into a vision Transformer, with its own size dial, so you can grow the memory without growing the whole network. The authors report that widening the memory alone keeps raising accuracy, with almost no change in per-frame latency.

### Problem

Some background first. A vision Transformer, or ViT, cuts an image into patches, turns each into a token, adds one summary token called CLS, and processes them layer by layer. The familiar way to make it stronger is to make it wider or deeper.

But video arrives one frame at a time. Process each frame alone, and whatever you saw before is gone. Is that person really turning the object over, or only pretending to? From a single frame, that's hard to say.

So the question is how to put a persistent visual memory inside the feature hierarchy itself, in a way that makes memory capacity something you can scale.

### Prior work

There are several families of earlier work. One is spatiotemporal attention, where frames look directly at each other. Other clip-level models use bidirectional state spaces or temporal matching, and need the whole clip before they decide.

Another family caches past features as context, so capacity depends on how much history you keep and how hard you compress it. Others pass forward a few memory tokens or slots that summarize the past.

In streaming recognition, a common recipe is to encode each frame first, then add a temporal module on top. The authors' point is that this kind of memory mostly organizes evidence at the end. It doesn't help form the features.

### Key idea

This figure shows the alternative. On the left is an ordinary ViT, with every frame on its own. On the right is MeT, which keeps recurrent states at several depths of the backbone and hands them on to the next frame.

The key is that the width of that state is independent. The paper calls it H, and calls the backbone width D. You can raise H without making the backbone wider or deeper.

That gives two routes to a stronger model: a bigger backbone, or a wider memory. And however long the video runs, the retained state stays the same size.

### Method

What should the memory block look like? Rather than assume an answer, the authors built four designs and compared them.

The first, RG-LRU, combines gated linear recurrence with a local temporal convolution. The second is window attention, where each token reads a cache of up to eight earlier frames at its own position. The third keeps eight shared slots that summarize history across all tokens.

The fourth is PreLN-GRU. A GRU is a classic recurrent unit that uses gates to decide what to keep and what to forget. All four were placed after block six of a ViT-Small and trained with the same recipe.

Table 1 has the result. PreLN-GRU comes first on both datasets, beating the best alternative on each by one point three zero and one point six nine points. So MeT uses it throughout.

The computation is two steps. Normalize the token's current feature, and feed it to the GRU with the previous frame's state to get a new state. Then normalize that state, project it back to backbone width, and add it to the feature as a residual.

One detail matters here. The projection starts at zero. So when you first attach it, the original ViT computation is unchanged, and training gradually teaches the model how to use its memory.

Now look at this figure. Every patch position keeps its own state, and so does CLS. But within a layer, all positions and all time steps share one set of GRU parameters. Separate memories, one common rule.

Does that isolate the positions from each other? No. The ViT blocks before and after mix features across positions, so the history at one position can influence the others through later layers.

Next, where to put it. Start with a ViT-Small that has a single memory, compared with block six keeping both patches and CLS. With memory on CLS only, accuracy on SSv2 drops four point seven eight points, so patch histories matter. Going too deep hurts as well. Moving it to block twelve costs five point seven five points on SSv2, although THUMOS14 edges up.

The final layout places memory after every third block. Small and Base, with twelve blocks, get four stages. Large, with twenty-four, gets eight. The last stage updates only CLS, because there's no spatial mixing left after it.

### Results

Two datasets are used. THUMOS14 is online action recognition: label every frame using only the present and the past, scored by mean average precision. SSv2 is video classification with one hundred seventy-four classes, thirty-two frames per clip, scored by how often the top guess is right.

Every MeT backbone starts from ImageNet-1K pretrained ViT weights. The memory study covers three model sizes with five memory widths each, fifteen configurations in all, with accuracy averaged over three random seeds.

The core result is Figure 5. Across three sizes and two datasets, every step up in memory width raises accuracy, without exception. From narrowest to widest, the gain is two point zero one to two point one seven points on THUMOS14, and one point six six to two point two one on SSv2.

As for cost, latency within a given model size varies by only zero point zero three milliseconds per frame. Memory isn't free, though. MeT-Small goes from twenty-two point four million parameters at the narrowest setting to twenty-eight million at the widest.

The other route works too. At default settings, Small, Base and Large reach forty-four point nine three, forty-seven point nine six and forty-nine point two two on THUMOS14, and fifty-five point six six, fifty-seven point zero two and fifty-eight point four eight on SSv2. Even at equal memory width, the larger backbone wins.

One interesting finding: denser isn't always better. Put memory after all twelve blocks of the Small model and THUMOS14 comes out at forty-two point nine two. Use four places and it's forty-four point nine three, with seventy-two point seven percent less state. On SSv2, though, the all-block version is zero point four one points higher.

### Comparison

Start with the memoryless ViT. At Large size, MeT gains six point six nine points on THUMOS14 and twenty-six point nine one on SSv2. Even MeT-Small beats ViT-Large on both datasets, with less than a tenth of its parameters and per-frame compute.

The more telling rival is TRecViT, which also keeps a recurrent state per token, but applies it before every spatial block. The authors gave both the same backbone sizes and the same initial weights.

Across three sizes, MeT is ahead by two point zero one to two point two eight points on THUMOS14, and by three point five five to four point one seven on SSv2.

The efficiency gap is larger. At Large size, TRecViT holds seventy-seven point four six megabytes of state per video stream. MeT holds five point six six, which is ninety-two point seven percent less. Latency falls from eighteen point four six milliseconds per frame to six point one eight, roughly three times faster.

Against the other streaming methods, MeT-Large's forty-nine point two two is also the highest; they land between about forty-four and forty-six. But it isn't the cheapest. MiniROAD needs only four point zero eight milliseconds per frame and zero point zero zero four megabytes of state, and scores forty-four point eight eight.

The paper also shows examples. In a clip of someone pretending to turn something upside down, ViT-Large says it really was turned, TRecViT-Large says the person is showing that something is empty, and MeT-Large gets it right. In a pole vault, MeT's score is higher for most of the action, though with a few sharp dips along the way.

My read is that you shouldn't lean on that twenty-six point nine one gain on SSv2. The ViT baseline just averages frame features. It has no temporal modeling, and gains only zero point nine eight points from Small to Large. The numbers to look at are the two to four points over TRecViT, and the advantage in state and latency.

### Limitations

The paper has no limitations section, so these points come from the experimental setup.

First, the tasks are narrow. Both datasets are action recognition. There's no detection, no segmentation, and no video question answering that would call for long-term memory.

Second, there's no dedicated test of how long the memory lasts. SSv2 clips are only thirty-two frames, and on THUMOS14, training backpropagates through only thirty-two frames. A state that stays the same size isn't the same as information that stays remembered.

Third, the comparisons aren't fully matched. Several streaming methods on THUMOS14 trained their temporal modules on frozen features from a ViT-Large that had first been trained on the target task, while MeT fine-tunes backbone and memory together. The paper says every rival was trained on the same splits and evaluated with the same protocols.

Fourth, constant latency refers to widening the memory. Compared with a ViT that has no memory at all, the Large model goes from four point zero four to six point one eight milliseconds per frame, about half again as much. Parameters rise from three hundred three million to three hundred sixty-two million.

### Future work

The paper doesn't lay out next steps. Its conclusion is that persistent visual state can be treated as a scalable architectural resource, expanding the design space of ViTs beyond spatial model size.

My read is that the direction is right, but the evidence is early. Widening the memory also adds parameters, and there's no equal-parameter control, say, spending the same extra parameters on the backbone to see which pays off more. Each curve also gains only about two points end to end.

My read is that the most useful takeaway is a plain one. Take a pretrained ViT, add a GRU after every third block with its readout projection starting at zero, train it on the target task, and you have a frame-by-frame streaming model, with under six megabytes of state at the paper's default settings. If you work on monitoring, robots or live video, it's worth a try.

My read is that the next thing to check is longer video, and scenes with a lot of camera motion. The memory is tied to fixed positions in the frame. When the camera moves, the same position may be looking at a different object, and the paper doesn't test that separately.

That's today's Daily Frontier Papers. The paper is linked in the description.

