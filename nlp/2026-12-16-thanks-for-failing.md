# Thanks for Failing: Better Test-Time Search from Wrong Attempts

**把模型的错误变成搜索方向**

- 论文 Paper: [arXiv 2612.21487](https://arxiv.org/abs/2612.21487)
- 单位 Affiliation: Meta 超级智能实验室、加州大学伯克利分校等
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-16
- 视频 Videos: [YouTube 中文](https://youtu.be/YsirSiYtikQ) · [YouTube English](https://youtu.be/3_WATD9EGFY) · [B站](https://www.bilibili.com/video/BV1BpmUzBEkj)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 Meta 超级智能实验室和加州大学伯克利分校等单位的论文，题目叫 Thanks for Failing，意思是，谢谢你做错了。

它研究的问题很具体，模型做一道题，做错了，下一次该怎么用上这次的错误。作者提出的方法叫 FLEx，不用训练，只改解码的方式。

### 问题

先说背景。让大模型在推理时多花点算力，多试几次，叫 test-time scaling，测试时扩展。它不光用在评测上，也用在后训练里，比如拒绝采样，就是让模型多做几遍，只留下做对的拿来训练。

多试几次，基本有两种做法。一种是独立采样，每次都从原题重新开始，互不相干。另一种是顺序修改，把上一次的答案和反馈放进上下文，让模型接着改。

直觉上，看到自己的错误应该更好。但最近的研究发现，顺序修改常常还不如独立采样。原因是，之前的错误会把模型往同样的错误上带，探索也变少了。

作者把这个矛盾说得很清楚。独立采样答案更多样，但用不上之前的失败。顺序修改能看到失败，却容易被困在失败的思路里。他们要回答的问题是，模型能不能从失败中学到东西，又不被失败困住。

### 以前的方法

这篇用的工具叫对比解码，contrastive decoding。思路是让模型在两种条件下，各算一遍下一个 token 的打分，也就是 logit，再用两者的差来引导生成。以前的对比解码，对比的是两个不同的模型，同一个模型的不同层，或者加不加某个条件。

这些对比都是事先定好的，和模型在这道题上具体怎么做错的没有关系。FLEx 的区别是，对比来自模型自己在这道题上的失败记录。

### 核心想法

核心想法是一个假设。如果把一次失败的尝试放进上下文，会让模型下一个 token 的分布往某个方向偏，那反着这个方向走，也许就能避开这次失败带来的那种错误。

这张图是整体流程。同一个模型，同时看两份上下文。一份是干净的，只有原题，相当于独立采样。另一份带着之前失败的答案和反馈，相当于顺序修改。每个 token，都从这两份上下文算出的打分外推出来。

### 方法

具体来说，第一次尝试时两份上下文一样，FLEx 就是普通采样。如果做错了，干净的那份保持不变，失败的答案和验证器给的反馈，只追加到另一份里。错得越多，这份积累得越多。

每生成一个 token，模型在两份上下文上各跑一次，得到两组 logit。最终的打分是，干净上下文的 logit，加上一个系数 lambda，乘以两者之差。也就是从干净的预测出发，朝着远离失败影响的方向再多走一步。lambda 等于 0，就退回普通采样。

还有一个保险，叫可信度掩码。只保留在干净上下文里本来就足够可能的 token，免得外推之后选出一些离谱的词。

生成完一个答案，交给验证器。对了就停，错了就把这次的答案和反馈加进失败上下文，再来一轮。上下文快满的时候，随机保留一部分失败，比如保留 7 个，就能扩展到 256 次尝试。

两份上下文共用同一套权重，不需要第二个模型，也不需要训练。代价是，每个 token 要在两份上下文上各算一次。

### 实验和效果

实验设置。模型用了 Qwen3 的六个尺寸，从 4B 到 235B，其中两个是混合专家模型，另外在 8B 规模加了 Granite 3.3 和 Ministral 3，一共八个模型。

任务是三个领域，六个基准。数学有 2025 年和 2026 年的 AIME、2026 年 2 月的 HMMT，和 IMO-AnswerBench，反馈只告诉对错。指令遵循用 IFBench，反馈是违反了哪些约束。代码用 LiveCodeBench v6，反馈是测试用例的运行结果。

指标叫 solve@8，就是给八次机会，至少做对一次的题目比例。对比对象除了独立采样和顺序修改，还有三种把两者结合起来的做法，插值、用固定负面提示的对比解码，和用在线失败的对比解码。

结果在表 1。八个模型平均下来，solve@8 从独立采样的 42.81% 提到 46.15%，高了 3.34 个百分点。作者称，比顺序修改平均高 11.5 个百分点。

八个模型里，FLEx 有七个平均分最高。而且只有它，相对独立采样的 95% 置信区间，在每个模型上都不包含零，也就是说，每个模型上的提升在统计上都站得住。

举个具体的数，在 Qwen3 14B 上，独立采样平均 46.47，顺序修改只有 38.52，FLEx 是 51.09。

为什么有用。作者看了答案的多样性。在四个数学基准上，同样的尝试次数，FLEx 给出新答案的比例，比独立采样高 5.9 个百分点。只看三种方法都没做出来的题，差距扩大到 7.3 个百分点。顺序修改给出的不同答案则少得多。

附录里有个很直观的例子。一道 2025 年 AIME 的几何题，正确答案是 588。顺序修改被告诉了七次 1274 是错的，结果七次都又算出 1274。独立采样八次给了七个不同的答案，也没做对。FLEx 第一次答 924，第二次就答对了 588。

还有两个扩展实验。一个是，保留的失败越多，效果越好。在 Qwen3 4B 上，一个失败都不保留时，solve@8 是 35.5%，接近独立采样的 34.8%，把失败全部累积起来，能到 40.0%。

另一个是，同样用 Qwen3 4B，在两个数学基准上，把尝试次数加到 256 次。从第 2 次开始，FLEx 一直高于独立采样，最大差距 9.4 个百分点，出现在第 125 次。作者称，FLEx 大约 104 次，就达到了独立采样 256 次的覆盖率。

最后是后训练。作者用 Qwen3 4B，在 2 万道数学题上，每题采 8 条轨迹，分别用独立采样和 FLEx，只留做对的，拿来做监督微调。

在相同训练 token 预算下，保留全部正确轨迹的设置里，用 FLEx 数据训练的模型，在四个分布外数学基准上的平均 pass@8，比用独立采样数据高 8.7 个百分点。而用独立采样数据训练，pass@8 相比原模型，没有统计上显著的提升。

### 和以前方法的对比

表 1 也回答了，FLEx 的设计是不是必要。插值，就是把两份打分各取一半，在八个模型上平均分全部低于独立采样。固定的负面提示，比如告诉模型你是个粗心的学生，在八个模型上都没有显著超过独立采样。

最接近的是用在线失败、但直接相减的对比解码。它在三个模型上显著好于独立采样，在 Qwen3 4B 上平均 43.27，还略高于 FLEx 的 43.01。FLEx 的优势，是在八个模型上都稳定。

还有一个例外。Qwen3 的代码任务，最后选中的配置是反方向外推，从失败上下文出发，远离干净上下文。作者的解释是，代码的反馈带着具体出错的用例，信息量大，这时顺序修改本身就比独立采样强。把代码反馈换成只说对错，顺序修改在六个 Qwen3 尺寸里，只有一个还能赢独立采样。

我的判断是，这篇有意思的地方，是把失败从一段要读懂的提示，变成了一个要避开的方向。模型不用去理解自己错在哪，只要知道别往哪边走。在数学题这种只给对错的场景里，这一点很实用。

### 局限

论文没有单独的局限一节，下面几点是从正文和附录里整理的。第一，超参数要调。lambda 和掩码阈值，是按模型家族和任务领域，在验证集上从一个小网格里选的，不同模型取值差别不小，Qwen3 的代码任务连方向都要反过来。

第二，算力成本。每个 token 要在两份上下文上各算一次，失败上下文还越来越长。论文的比较是按尝试次数对齐的，没有报告按计算量或时间对齐的结果。

第三，提升幅度不算大。平均 3.3 个百分点，在 Qwen3 4B 上还被直接相减的版本略微超过。尝试次数到 256 次的末端，差距也在缩小，因为独立采样在简单题上追了上来。

### 未来方向

作者提到的方向有三个，把 FLEx 用在强化学习的 rollout 生成里，在更多模型家族、包括前沿模型上测试，以及找更高效的方式利用失败的预测。论文首页给出了代码仓库。

我的判断是，后训练那个实验比测试时的提升更值得关注。如果 FLEx 采出来的数据，确实能让模型训得更好，它最自然的位置就是拒绝采样和强化学习的数据管线，不过强化学习这一步，论文还没有做。

我的判断是，也要看到，这些结果来自 Qwen3、Granite 和 Ministral 三个开源模型家族，在只给对错反馈的数学题上最清楚。换到反馈更丰富的场景，最佳做法可能会变，代码任务已经说明了这一点。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Meta Superintelligence Labs, UC Berkeley and several other universities, and it has a friendly title: Thanks for Failing.

The question is narrow and practical. When a model gets a problem wrong, how should the next attempt use that mistake? The authors' answer is a method called FLEx, which needs no training and only changes how tokens are decoded.

### Problem

Some background first. Spending extra compute at inference time, by letting a model try several times, is called test-time scaling. It matters for evaluation, and it also feeds post-training, for example rejection sampling, where you sample many attempts and keep only the correct ones as training data.

There are two basic ways to take several attempts. Independent sampling starts every attempt fresh from the original problem. Sequential revision puts the previous attempt and its feedback into the context and asks the model to try again.

You'd expect seeing your own mistake to help. But recent work finds that sequential revision often loses to independent sampling. Earlier errors pull the model back toward the same errors, and it explores less.

The authors frame it as a tension. Independent sampling is more diverse but can't use past failures. Sequential revision sees the failures but tends to get stuck in them. So the question becomes: can a model learn from failed attempts without being trapped by them?

### Prior work

The tool they reach for is contrastive decoding. You run the model under two conditions, get two sets of next-token scores, called logits, and use the difference to steer generation. Earlier contrastive methods compared two different models, two layers of one model, or a prediction with and without some condition.

All of those contrasts are fixed in advance. They have nothing to do with how the model actually failed on this particular problem. FLEx builds its contrast from the model's own failure history on the problem at hand.

### Key idea

The key idea is a hypothesis. If putting a failed attempt in the context shifts the next-token distribution in some direction, then pushing the other way might steer the model away from the kind of mistake that failure represents.

This figure shows the whole loop. One model reads two contexts at once. The clean context holds only the problem, like independent sampling. The failure-conditioned context also holds the earlier failed attempts and their feedback, like sequential revision. Every token is sampled from an extrapolation of the logits those two contexts produce.

### Method

On the first attempt, the two contexts are identical, so FLEx is just ordinary sampling. If that attempt fails, the clean context stays untouched, while the failed attempt and the verifier's feedback are appended to the other one. Each new failure adds to it.

At every decoding step, the model runs on both contexts and produces two sets of logits. The final scores are the clean logits plus a weight, lambda, times the difference between clean and failure-conditioned logits. In other words, start from the clean prediction and step further away from whatever the failures were pulling toward. With lambda at zero, you're back to plain sampling.

There's also a safety check, a plausibility mask. Only tokens that were already reasonably likely under the clean context are kept, so the extrapolation can't promote strange tokens.

When an attempt finishes, a verifier checks it. If it's right, the search stops. If not, the attempt and its feedback join the failure context and the loop repeats. When that context gets too long, a random subset of failures is kept; keeping seven lets FLEx run up to two hundred fifty-six attempts.

Both contexts share one set of weights, so there's no second model and no training. The cost is that every token is computed on two contexts.

### Results

The setup. Six Qwen3 sizes from four billion to two hundred thirty-five billion parameters, two of them mixture-of-experts models, plus Granite three point three and Ministral three at the eight billion scale. Eight models in total.

Six benchmarks across three domains. For math, AIME twenty twenty-five and twenty twenty-six, the February twenty twenty-six HMMT, and IMO-AnswerBench, where feedback is only right or wrong. For instruction following, IFBench, where feedback lists the violated constraints. For coding, LiveCodeBench version six, where feedback is the test-case result.

The metric is solve at eight: the share of problems solved at least once in eight attempts. Besides independent sampling and sequential revision, there are three baselines that combine the two: interpolation, contrastive decoding with a fixed negative prompt, and contrastive decoding with online failures.

Results are in Table one. Averaged over the eight models, solve at eight rises from forty-two point eight one percent with independent sampling to forty-six point one five percent, a gain of three point three four percentage points. Against sequential revision, the authors report an average gain of eleven point five points.

FLEx has the best average on seven of the eight models. And it's the only method whose ninety-five percent confidence interval against independent sampling excludes zero on every model, so the gain holds up statistically everywhere.

One concrete row: on Qwen3 fourteen B, independent sampling averages forty-six point four seven, sequential revision only thirty-eight point five two, and FLEx fifty-one point zero nine.

Why does it work? The authors measured answer diversity. On the four math benchmarks, at the same number of attempts, FLEx produces new answers five point nine points more often than independent sampling. On problems all three methods failed, that gap grows to seven point three points. Sequential revision produces far fewer distinct answers.

The appendix has a vivid example. An AIME twenty twenty-five geometry problem, correct answer five eighty-eight. Sequential revision is told seven times that twelve seventy-four is wrong, and produces twelve seventy-four seven more times. Independent sampling gives seven different answers in eight tries, none right. FLEx answers nine twenty-four first, then five eighty-eight on the second try.

Two scaling studies follow. First, keeping more failures helps. On Qwen3 four B, keeping no failures gives thirty-five point five percent solve at eight, close to the thirty-four point eight percent baseline, while accumulating all of them reaches forty percent.

Second, again with Qwen3 four B, now on two math benchmarks, pushing to two hundred fifty-six attempts. From the second attempt on, FLEx stays above independent sampling, with the largest gap, nine point four points, at attempt one hundred twenty-five. The authors say FLEx reaches the coverage that independent sampling gets at two hundred fifty-six attempts after about one hundred four.

Finally, post-training. Using Qwen3 four B on twenty thousand math problems, the authors collected eight trajectories per problem with either independent sampling or FLEx, kept the correct ones, and used them for supervised fine-tuning.

At a matched training-token budget, keeping all correct trajectories, the model trained on FLEx data beats the one trained on independently sampled data by eight point seven points in average pass at eight across four out-of-distribution math benchmarks. Training on independently sampled data gave no statistically significant pass at eight gain over the base model.

### Comparison

Table one also tests whether each design choice matters. Interpolation, simply averaging the two sets of logits, has a lower average than independent sampling on all eight models. A fixed negative prompt, telling the model it's a careless student, never significantly beats independent sampling on any model.

The closest rival is contrastive decoding with online failures but plain subtraction instead of extrapolation. It significantly beats independent sampling on three models, and on Qwen3 four B it averages forty-three point two seven, slightly above FLEx's forty-three point zero one. FLEx's edge is that it's consistent across all eight.

One exception to note. For Qwen3 on coding, the selected setting flips the direction: it starts from the failure context and moves away from the clean one. The authors' explanation is that coding feedback includes a concrete failing test, which is informative enough that sequential revision already beats independent sampling. When they cut the coding feedback down to right or wrong, sequential revision beats independent sampling on only one of the six Qwen3 sizes.

My read is that the interesting move here is turning a failure from a hint the model must understand into a direction it should avoid. The model doesn't need to work out what went wrong, only which way not to go. That's useful wherever the only feedback is right or wrong, as in these math problems.

### Limitations

The paper has no separate limitations section, so these come from the main text and appendix. First, it needs tuning. Lambda and the mask threshold are chosen per model family and domain from a small grid on a validation set, the values vary quite a bit between models, and Qwen3 coding even needs the direction reversed.

Second, compute. Every token is computed on two contexts, and the failure context keeps growing. The comparisons are matched on number of attempts; the paper doesn't report results matched on compute or wall-clock time.

Third, the gains are moderate. Three point three points on average, and on Qwen3 four B the plain subtraction variant edges it out. At the far end of the two hundred fifty-six attempt curve the gap also narrows, as independent sampling catches up on easy problems.

### Future work

The authors name three directions: using FLEx to generate rollouts for reinforcement learning, testing more model families including frontier models, and finding more efficient ways to use failed predictions. The first page of the paper links a code repository.

My read is that the post-training result matters more than the test-time gain. If FLEx-collected data really trains better models, its natural home is the data pipeline for rejection sampling and reinforcement learning, though the paper hasn't tried reinforcement learning yet.

My read is also that these results come from three open model families, Qwen3, Granite and Ministral, and are clearest on math with right-or-wrong feedback. With richer feedback the best setting can change, as the coding results already show.

That's today's Daily Frontier Papers. The paper is linked in the description.

