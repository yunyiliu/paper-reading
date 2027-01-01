# Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?

**思维链变短靠的是计算量**

- 论文 Paper: [arXiv 2612.45939](https://arxiv.org/abs/2612.45939)
- 单位 Affiliation: 上海 AI 实验室 · 中科大等
- 方向 Direction: NLP
- 讲解日期 Covered: 2027-01-01
- 视频 Videos: [YouTube 中文](https://youtu.be/MXvcaMpNfrw) · [YouTube English](https://youtu.be/lXrN-dkCTdM) · [B站](https://www.bilibili.com/video/BV1Wo2YzKEAM)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇上海人工智能实验室、中国科学技术大学等单位的论文，题目是一个问句，循环，真的能缩短大模型的思维链吗？

最近有一种说法，让模型把同几层反复跑几遍，它就会在内部多想一会儿，写出来的推理更短，答得还更准。这篇论文做了一组对照实验，结论是，功劳不在反复用同一份参数，而在多花的那些计算。

### 问题

先解释两个词。思维链，也叫 CoT，就是模型在给出答案之前写出来的那一大段推理。

循环 Transformer，就是每生成一个 token，都把同一组层重复执行几遍。层数看起来变深了，参数却还是那一份，这叫参数复用。

论文提到，GLM-5.4 报告在部分推理测试上，输出短了 10% 到 14%。MiMiMo 报告在长流程任务上，每轮少生成 11% 到 36% 的 token。

于是很多人有了一个直觉，参数复用把中间的推理，藏进了模型内部的计算里，所以写出来的就少了。

但这里混着两件事。循环一加上去，参数是共用了，可每个 token 的计算量也跟着变大了。到底是哪一个在起作用？

### 以前的方法

作者说，以前的研究很少能把这些因素同时控制住。一类是从零训练的小模型，用的是合成任务或者很短的题，不是真实的长推理。

另一类是拿不同家族的模型互相比，可它们的预训练数据和底子本来就不一样。

还有一类，是拿普通模型和它改成循环之后的版本比。这样一改，权重共享、有效深度和计算量，三样东西同时变了，分不清是谁的功劳。

### 核心想法

这篇的思路很直接。既然想知道共用参数有没有用，那就固定每个 token 的计算量，只改一件事，参数共用，还是不共用。

做法是把循环拆开。比如原来同一组层跑三遍，现在复制成三份，各跑一遍，之后各自训练。计算量一样，起点一样，唯一的区别，是这几份参数还绑不绑在一起。

### 方法

具体有两套实验，看这张图。左边是第一套，拿本来就带循环的预训练模型，共用参数的叫 Shared，拆开的叫 Expanded。

右边是第二套，拿普通的、不带循环的模型，做出三个版本。原样不动的叫 Vanilla，改成循环的叫 Shared，同样深度但参数不共用的叫 Growth。

第二套的好处是，Vanilla 对 Shared，参数几乎一样多，只增加不到 0.5%，看的是多算几遍有没有用。Shared 对 Growth，计算量完全一样，看的是共用参数有没有用。

为了保证公平，拆开的每一份，都直接从共用的那份权重复制过来。作者核对过，训练开始之前，每一对模型的输出完全一致。

训练数据是一批数学题的长推理，一共 13324 条，平均每条两万四千多个 token。每个基础模型的各个版本，用同样的数据和同样的超参数，都训练 5 轮。

### 实验和效果

一共六个基础模型，微调出 16 个模型。测试用五个竞赛数学基准，加上一个研究生水平的科学问答 GPQA-Diamond，每个模型要生成 8720 条回答。

先看第一套，结果在表 1。四个循环模型，拆开之后准确率全部上升，平均分提高 1.91 到 4.22 个百分点。比如 Inkling-2-Mini，从 45.08 升到 49.31。

第二套在表 2。三组对比里，不共用参数的 Growth，也全部超过共用的 Shared。差距最大的是 Qwen3-4B，从 30.20 升到 37.39。

两套加起来，一共七组计算量相同的对比，七组都是不共用参数的更准。

那长度呢？同样是这七组，不共用参数的模型，平均输出也都更短，少则短 36 个 token，多则短 1005 个。也就是说，计算量拉平之后，共用参数既没有更准，也没有更短。

那为什么平均长度会变短？作者把两个模型对同一道题的回答，一对一配起来，分成四种情况，都对，都错，从错变对，从对变错，再看长度的变化来自哪一种。

答案是，主要来自对错的翻转。在六组增加计算量的对比里，翻转贡献了总降幅的 61.8% 到 91.9%。

原因看这张图就明白了。答对的回答，平均只有一万一千多到一万四千多个 token。答错的，平均三万左右，而且八成以上一直写到了 32K 的长度上限，被强行截断。

所以模型变强，就是把一批又长又错的回答，换成了较短的正确回答，平均长度自然就降下来了。

那原本就能答对的题，有没有变短？也有，但对总降幅的贡献小一些。只看两边都答对、而且都自然写完的回答，改成循环以后，长度缩短 7.7% 到 19%。

### 和以前方法的对比

再和以前的报告对一下。普通模型改成循环，确实又准又短，作者重现了这个现象。Qwen3.5-2B 用 LoopRes 这种改法，平均分从 25.36 升到 36.24，平均长度少了 1897 个 token。

但换成同样计算量、不共用参数的版本，平均分是 39.64，比普通模型少了 2137 个 token。好处还在，而且更大一点。所以作者认为，起作用的是计算量，而不是共用。

在两边都答对的题上，也没看到共用参数的额外好处。七组里有六组，不共用的版本长度持平或者更短。例外是 Nanbeige，拆开之后反而长了 2.9%。

作者还换了更严的判分标准，把所有被截断的回答都算错，七组的准确率排名，一组都没变。

不过，不共用参数是有代价的，就是内存。Ouro-2.6B 拆开之后，参数从大约 27 亿涨到 100 亿，是原来的 3.77 倍。

我的判断是，这不等于说循环没用。在参数几乎不增加的前提下，它能换来更高的准确率，这对内存紧张的场景很实在。该修正的是解释，而不是这个方法。

### 局限

再看局限。作者说，实验只看了监督微调之后的模型。如果接着做强化学习，共用和不共用会有什么差别，还不知道。

第二，这是在现成的预训练模型上，做后训练对比，不是从零开始，用同样的计算量各训一个。所以从头预训练会怎样，这篇回答不了。

还有一点要留意，在附录的表 9 里。如果按每道题来统计，三组改成循环的对比中，有两组在都答对的题上，缩短并不显著。我的判断是，这个次要的效果，没有标题数字看上去那么稳。

另外，训练数据只有数学，六个测试里五个是数学竞赛，生成长度也卡在 32K。换成写代码或者 Agent 任务，结论是否一样，论文没有测。

### 未来方向

往后看，作者点名的开放问题，是参数共用和 GRPO 这类强化学习怎么相互作用。

对做模型的人，论文给的建议很实际。内存紧张，就用循环，拿计算换准确率。内存够用，在同样的计算量下，不共用参数的版本准确率更高。

我的判断是，这篇最值得带走的是一个习惯。看到平均思维链变短，先别急着说模型学会了在心里想，先问两句，计算量是不是变了，答对的题是不是变多了。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper, from Shanghai AI Laboratory, the University of Science and Technology of China and others, asks a question in its title: does looping really reduce chain-of-thought length in reasoning models?

There's a popular story that if a model runs the same layers several times, it thinks more on the inside, so it writes less and still gets more right. This paper runs a controlled test of that story, and finds that the credit belongs to the extra compute, not to reusing the same weights.

### Problem

Two terms first. Chain of thought is the long stretch of reasoning a model writes out before it gives an answer.

A looped transformer runs the same block of layers several times for every token. The network gets effectively deeper, but there's still only one copy of the weights. That's called parameter reuse.

The paper cites two recent reports. GLM-5.4 saw outputs ten to fourteen percent shorter on selected reasoning tests. MiMiMo generated eleven to thirty-six percent fewer tokens per turn on long-horizon tasks.

That fed a common intuition: reusing parameters moves intermediate reasoning into hidden computation, so less of it has to be written down.

But two things are tangled together here. Add a loop, and you share weights, but you also spend more compute on every token. Which one is doing the work?

### Prior work

The authors say earlier studies rarely control for everything at once. Some train small models from scratch, on synthetic or short tasks rather than realistic long reasoning.

Others compare models from different families, which started out with different training data and different abilities.

And others compare a standard model with its own looped version. That changes weight sharing, effective depth and compute all at the same time, so you can't tell which one helped.

### Key idea

The idea here is simple. If you want to know whether sharing weights helps, hold the compute per token fixed, and change only one thing: whether the weights are shared.

To do that, they unroll the loop. Say one block used to run three times. Now you make three copies, run each once, and let them train separately. Same compute, same starting point. The only difference is whether those copies stay tied together.

### Method

There are two experiments, both in this figure. On the left, they take models that were pretrained with loops. The version with tied weights is called Shared, and the unrolled one is called Expanded.

On the right, they take standard models without loops, and build three versions. Vanilla is left alone. Shared adds a loop. Growth has the same depth as the loop, but with separate weights.

The second setup separates the two questions. Vanilla against Shared has almost the same number of parameters, less than half a percent more, so it tests extra compute. Shared against Growth has identical compute, so it tests weight sharing.

To keep it fair, every untied copy starts as an exact copy of the shared weights. The authors checked that before training, the two models in each pair give identical outputs.

The training data is long math reasoning, thirteen thousand three hundred and twenty-four examples, averaging over twenty-four thousand tokens each. For each base model, every version gets the same data and the same hyperparameters, for five epochs.

### Results

In total, six base models become sixteen fine-tuned ones. The tests are five competition math benchmarks plus GPQA-Diamond, a graduate-level science test, and each model generates eight thousand seven hundred and twenty responses.

Start with the first experiment, in Table 1. All four looped models get more accurate when unrolled, by one point nine one to four point two two percentage points on average. Inkling-2-Mini, for example, goes from forty-five point zero eight to forty-nine point three one.

The second experiment is in Table 2. In all three comparisons, Growth, with separate weights, beats Shared. The biggest gap is on Qwen3-4B, from thirty point two zero to thirty-seven point three nine.

Put together, that's seven comparisons at equal compute, and the untied model is more accurate in all seven.

What about length? In those same seven pairs, the untied models also write less on average, by anywhere from thirty-six to one thousand and five tokens. So once compute is equal, sharing weights makes the model neither more accurate nor more concise.

So why does average length drop at all? The authors pair up two models' responses to the same question and sort them into four groups: both right, both wrong, wrong to right, and right to wrong. Then they check which group the change comes from.

Mostly, it comes from answers that flip. In the six comparisons that add compute, flips account for sixty-one point eight to ninety-one point nine percent of the total drop.

This figure shows why. Correct responses average between about eleven thousand five hundred and fourteen thousand four hundred tokens. Wrong ones average around thirty thousand, and more than eighty percent of them run into the thirty-two K limit and get cut off.

So a stronger model swaps a batch of long, wrong answers for shorter, correct ones, and the average falls with it.

And the questions the model could already solve? Those get shorter too, but they account for less of the total drop. Looking only at responses where both models are right and finish naturally, adding a loop cuts length by seven point seven to nineteen percent.

### Comparison

Now set this against the earlier reports. Adding a loop to a standard model does make it more accurate and shorter, and the authors reproduce that. With a retrofit called LoopRes, Qwen3.5-2B goes from twenty-five point three six to thirty-six point two four, and drops one thousand eight hundred and ninety-seven tokens on average.

But the version with the same compute and separate weights reaches thirty-nine point six four, and sits two thousand one hundred and thirty-seven tokens below the standard model. The benefit is still there, and slightly larger. So the authors credit the compute, not the sharing.

On questions both models get right, they see no extra benefit from sharing either. In six of seven pairs, the untied model's responses are about as long or shorter. The exception is Nanbeige, where unrolling makes them two point nine percent longer.

The authors also tried stricter grading, counting every cut-off response as wrong. The accuracy ranking held in all seven pairs.

Separate weights do have a price, and it's memory. Unrolling Ouro-2.6B takes it from about two point seven billion parameters to about ten billion, three point seven seven times as many.

My read is that this doesn't make looping useless. Getting higher accuracy with almost no extra parameters is a real benefit when memory is tight. What needs correcting is the explanation, not the technique.

### Limitations

On to the limits. The authors only look at models after supervised fine-tuning. How shared and separate weights compare once you add reinforcement learning is still unknown.

Second, this is post-training on existing checkpoints, not two models pretrained from scratch with equal compute. So the paper can't say what happens in full pretraining.

There's also a detail in appendix Table 9. Averaged question by question, two of the three loop retrofits show no significant shortening on problems both models solve. My read is that this secondary effect is less solid than the headline range suggests.

Also, the training data is all math, five of the six tests are competition math, and generation stops at thirty-two K tokens. The paper doesn't test whether the same holds for coding or agent tasks.

### Future work

Looking ahead, the open question the authors name is how weight sharing interacts with reinforcement learning methods like GRPO.

For people building models, the advice is practical. If memory is tight, loop, and trade compute for accuracy. If you have the memory, separate weights are more accurate at the same compute.

My read is that the thing to take away is a habit. When average chain of thought gets shorter, don't jump to saying the model learned to think silently. First ask two things: did the compute change, and did it simply get more questions right?

That's today's Daily Frontier Papers. The paper is linked in the description.

