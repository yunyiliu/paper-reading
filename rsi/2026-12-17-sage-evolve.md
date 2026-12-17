# Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation

**自我进化能否持续更看评测**

- 论文 Paper: [arXiv 2612.24800](https://arxiv.org/abs/2612.24800)
- 单位 Affiliation: 上海人工智能实验室
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-17
- 视频 Videos: [YouTube 中文](https://youtu.be/KaYPKXHmPb4) · [YouTube English](https://youtu.be/geWNfF00W8g) · [B站](https://www.bilibili.com/video/BV1dAmozWECo)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇上海人工智能实验室的论文，叫 Sage Evolve，一个让大模型后训练自己转起来的框架。它属于 RSI，也就是递归自我改进这个方向，系统自己找弱点，自己造数据，自己训练，再把结果交给下一轮。

这篇的核心观点有点反直觉。作者认为，自我进化能不能持续下去，关键与其说在训练本身，不如说在评测，看评测能不能一直发现真正的能力短板。

先说结果。他们从 Qwen3.5-35B-A3B 的基座模型出发，这是一个总参数 350 亿、每次只激活 30 亿的 MoE 模型，跑了 24 轮自主后训练。最后的模型，在 RULER 128K 上拿到 97.8，MRCR v2 256K 拿到 95.8，IFBench 拿到 84.2，论文报告，这三项都是表里所有模型中最高的。

### 问题

先说背景。现在越来越多的工作，让 Agent 不光改提示词和工作流，还直接改模型权重，自己整理数据，调训练配方，跑训练。把这个过程闭成循环，升级后的模型和流程，再驱动下一轮优化，就是 RSI。

问题出在评测上。一个自动循环，如果反复拿同一个固定基准来挑分数最高的 checkpoint，就会放大评测噪声，造成适应性过拟合，也就是越来越会考这套卷子，而不是能力真的变强。如果测试题、评分细则暴露给训练那一侧，还会出现背题、数据污染，或者钻评分标准的空子。

还有一个更隐蔽的问题。就算换成动态出题，如果出题器读的是训练那一侧的反馈，围着模型当前的水平出题，那它测到的，还是模型真实的能力边界吗？作者的答案是，评测不光要跟着模型一起变，还要独立于训练反馈去变。

### 以前的方法

早期的自我改进，是让模型从自己生成的推理过程、自己判断的偏好里，一轮轮地学。后来扩展到优化 Agent 的脚手架，用进化搜索改写代码和算法。后训练这条线上，也已经有系统能自动整理数据，设计实验，跑训练。

这些工作大多用静态的、事先定好的基准来引导迭代。论文指出，把开发反馈和隐藏的留出集分开，能发现对开发集的过拟合，但任何被反复查询、用来选策略的留出集，最后也会被过拟合。另外，已有分析发现，增益一停，Agent 往往很难重新思考策略，容易陷入重复的小修小补。

### 核心想法

Sage Evolve 的核心，是一个双循环。一个循环负责训练模型，另一个循环负责观察模型的能力，评测这部分叫 Sage Atlas。看这张总览图，左边是七步的训练循环，右边是黑盒的动态评测。

Sage Atlas 在三个方向上改造了评测。从固定测试集，变成动态题库，从单一基准分数，变成细粒度的能力矩阵，从白盒暴露，变成严格的黑盒隔离。

黑盒的意思是，训练那一侧看不到题目、出题方法和评分细则，只拿到每个能力格子的汇总分数和诊断摘要。训练一旦停滞，Sage Atlas 就独立地补题或者加难，新暴露的短板，再指导下一轮训练。

### 方法

先看评测这一侧。能力矩阵，就是把核心能力和任务条件交叉，划成一个个格子。拿长上下文阅读理解举例，把现有的公开基准题映射上去，一开始只覆盖了 45.1% 的格子，经过几轮补题，V3 到了 79.2%，V5 到了 100%。

每一轮，Sage Atlas 把目标模型和一组不同家族的参考模型放在一起测，把格子分成健康、覆盖不足、接近满分分不出高低、需要复查这四类。目标模型独有的弱点，用来指导训练。

怎么把题加难，看这个例子。一道基于 11.2 万 token 论文的阅读理解题，原来的写法里有一个明显的线索，探测模型顺着线索就做对了，通过率 81.8%。系统读了探测模型的推理过程，找到这条捷径，把触发词改得更自然，原文、评分公式和过滤规则都不变，通过率降到了 18.2%。

为了防止假难度，也就是题目本身有歧义、缺前提才没人做对，还有三层防线。前两层是在同一段原文上对比改写前后的题，再做自动核对和跨家族盲审。第三层叫反向因果验证，模型做错一道题时，让别的家族的评审专门替它辩护，只要能找到说得通的理由，比如题目有歧义，或者标准答案错了，这道题就判为有缺陷。

为了让不同轮的分数还能比较，系统在一开始固定了一组锚点题，从不改写，每轮原样重测，所有历史题库只读存档。训练数据里，不允许出现任何受保护的测试题，也不允许出现从它们衍生的样本。

再看训练这一侧。每一轮固定走七步，从分析评测结果、规划实验，到构造和验证数据、训练，再交回黑盒评测。规划时要提出一个可以被证伪的假设，把变量、对照、算力预算和验收标准事先锁定。训练从冻结的基座 checkpoint 开始。

冷启动时，系统不是从零摸索。作者把人类后训练专家的经验，整理成可执行的技能，包括引入公开数据，针对性合成数据，升级已有数据。目前主要的手段是 SFT，也就是监督微调。作者观察到，没有冷启动策略，循环容易发散，试错的算力开销很高。

人类专家可以随时介入，暂停，回滚，纠正方向，但专家的建议先记为暂定，下游执行证明有效以后，才升级成正式规则。实验记忆是一棵树，规划下一步时先看祖先分支，避免重走失败的路。

执行流程本身也在进化。每一轮内部，流程版本冻结，到了轮与轮的边界，把反复出现的故障和验证过的修复，提炼成候选更新，通过功能检查和泛化审查，才在下一轮生效，否则保留旧版本。

### 实验和效果

主结果在表 1。长上下文提升最明显，MRCR v2 256K 是 95.84，基座模型只有 12.92，官方的 Qwen3.5-35B-A3B 是 39.32。IFBench 从基座的 46.06 提到 84.20。

但它不是每项都领先。更大的 DeepSeek-V4.1-Flash 在 LongBench v2 上是 68.59，高于它的 66.00。在 LiveCodeBench Pro、AdvancedIF、写作和翻译上，也都有对照模型比它高。

这张图是 24 轮迭代的过程，画的是每项到当前为止的最好成绩。MRCR v2 256K 在第 3 到第 6 轮猛涨，累计涨了 82.92。LongBench v2 前 12 轮卡在 56 左右，之后一步步涨到 66。

最关键的对照实验在这张图。同样从 RULER 128K 的 87.70 起步，一组用 Sage Atlas 动态观察来引导，另一组直接用固定的 RULER 来引导。前 5 轮两组涨得差不多。第 8 轮以后，静态那组陷入停滞，最高 94.74，一次都没过 95。动态那组在第 7 和第 19 轮评测刷新后两次突破，最高到 98.04，比静态组的峰值高 3.3 个百分点。

这里有个细节。静态组是直接拿 RULER 来引导的，最后比的也是 RULER，等于在自己盯着的考卷上，输给了不直接拿它来引导的那一组。

在 Sage Atlas 自己的题库上，它的平均分是 69.94，基座是 36.03。作者用这个说明，提升能迁移到刷新后的新题上。但同一张表里，Qwen3.8-27B 和 DeepSeek-V4.1-Flash 都比它高。

评测本身的质量也有数据。长上下文阅读理解的题库从 V1 到 V6，所有参考模型都满分的题，从 27.5% 降到 V6 的 5.0%，最强和最弱参考模型的差距，从 13.4 个百分点拉大到 27.1 个百分点。

工程上，两次生产环境的运行合计 26.1 天，15 个出过故障的阶段全部自动恢复，人类专家一共介入了 11 次，其中 6 次是回滚。

### 和以前方法的对比

和以前靠固定基准驱动的自我改进相比，这篇的评测不是一把固定的尺子，而是一个独立进化的黑盒系统。和只在固定数据池里调配比的自动后训练方法相比，它能引入和合成新数据，作者称这能突破固定数据集的上限。

不过要说清楚，论文的对照都是现成的模型，没有在同等算力下，和其他自动后训练系统直接比。在训练效果上，能单独说明某个设计作用的，只有动态和静态观察这一组对照，只在 RULER 128K 一个基准上，每组一条曲线。

我的判断是，这篇最值得记住的，是把评测当成和训练同样重要的系统来设计。在 RSI 里，谁来判断变强了，本身就是瓶颈，Sage Atlas 用黑盒隔离和锚点题，把裁判和被评判的一方分开了。

我的判断是，它离完全自主还有距离。专家介入了 11 次，冷启动技能来自人类经验，更准确的说法是，一个人还在环上、但介入在减少的系统。

### 局限

论文自己写明的范围是，目前这一版只做了基于 SFT 的后训练，规模是 35B。

还有两点要留意。第一，长上下文是这个循环的主要目标领域，评测质量的数据也只报告了这一个领域。第二，图 9 里动态组在 RULER 128K 上最高到 98.04，表 1 里最终模型是 97.78，论文没有说明最终模型取自哪一轮。

### 未来方向

作者说，下一步要扩展到更大的模型，覆盖更多领域、更细的能力矩阵，更广的数据来源，还有强化学习。

我的判断是，最值得看的，是加入强化学习以后。强化学习直接对着奖励信号优化，更容易钻评分的空子，黑盒评测这套设计，到那时才算真正经受考验。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the Shanghai Artificial Intelligence Laboratory. It's called Sage Evolve, a framework that lets large-model post-training run as a loop on its own. It belongs to RSI, recursive self-improvement: the system finds its own weak spots, builds its own data, trains, and hands the result to the next round.

The central claim is a little counterintuitive. The authors argue that whether self-evolution keeps going depends less on the training, and more on the evaluation, on whether it keeps surfacing real capability gaps.

The headline result first. They start from the Qwen three point five, thirty-five B A three B base model, a mixture-of-experts model with thirty-five billion parameters and three billion active, and run twenty-four rounds of autonomous post-training. The final model scores ninety-seven point eight on RULER one twenty-eight K, ninety-five point eight on MRCR v two at two fifty-six K, and eighty-four point two on IFBench. The paper reports each of those as the best of every model in its table.

### Problem

Some background. A growing line of work lets agents go beyond editing prompts and workflows, and change the model weights themselves, curating data, tuning recipes, running training. Close that into a loop, where the upgraded model and pipeline drive the next round, and you have RSI.

The trouble is evaluation. If an automated loop keeps picking checkpoints against the same fixed benchmark, always taking the top score, it amplifies evaluation noise and overfits adaptively. The model gets better at that particular test, not more capable. And if test items or grading rubrics leak to the training side, you get memorization, contamination, and rubric gaming.

There's a subtler problem too. Even with dynamically generated questions, if the question generator reads training-side feedback and builds items around the model's current level, is it still measuring the model's true capability boundary? The authors' answer: evaluation has to evolve alongside the model, but independently of the training feedback.

### Prior work

Earlier self-improvement work had models learn round after round from their own generated rationales and self-judged preferences. Later work moved to optimizing agent scaffolding, and to evolutionary search that rewrites code and algorithms. On the post-training side, there are already systems that automate data curation, experiment design, and training.

Most of these steer iteration with static, predefined benchmarks. The paper points out that separating development feedback from a hidden held-out set does catch overfitting to the development split, but any held-out set that's queried again and again to choose strategies eventually gets overfit as well. And earlier analysis found that once gains stall, agents struggle to rethink their strategy and fall into repetitive local tweaks.

### Key idea

The core of Sage Evolve is a dual loop. One loop trains the model, the other observes what the model can do, and that evaluation side is called Sage Atlas. In this overview figure, the seven-stage training loop is on the left, and the black-box dynamic evaluation is on the right.

Sage Atlas changes evaluation along three axes. From fixed test sets to dynamic item banks. From single benchmark scores to a fine-grained capability matrix. And from white-box exposure to strict black-box isolation.

Black-box means the training side never sees the items, the generation recipes, or the grading rubrics. It only gets aggregate scores per capability cell and diagnostic summaries with the item text stripped out. Whenever training plateaus, Sage Atlas independently fills under-covered cells or escalates difficulty, and the newly exposed gaps steer the next training round.

### Method

Start with the evaluation side. The capability matrix crosses core capabilities with task conditions to form a grid of cells. For long-context reading comprehension, mapping the existing public benchmark items onto it covered only forty-five point one percent of the cells. After rounds of gap filling, version three reached seventy-nine point two percent, and version five reached a hundred percent.

In each diagnostic round, Sage Atlas tests the target model alongside a cohort of reference models from several families, and sorts cells into four kinds: healthy, under-covered, saturated near the ceiling so models can't be told apart, and anomalous cells that need review. Weaknesses specific to the target model steer training. Bottlenecks shared by every model are kept as long-term frontier difficulty markers.

Here's how an item gets harder. A reading question over a hundred-and-twelve-thousand-token paper had an obvious cue in its wording, and probe models followed the cue to the answer, passing eighty-one point eight percent of the time. The system read the probe models' reasoning traces, found the shortcut, and made the trigger phrasing more natural, keeping the source paper, the scoring formula, and the filter rules fixed. The pass rate fell to eighteen point two percent.

To keep out fake difficulty, items nobody solves only because they're ambiguous or missing a premise, there's a three-layer defense. Layer one compares the revised item with the original on the same source passage. Layer two checks quotes and answers automatically, then has models from other families audit the item blind. Layer three is reverse causal verification: when a model fails an item, judges from other families are told to argue the failing model's case, and if they find any defensible excuse, like ambiguous wording or a wrong reference answer, the item is marked defective.

To keep scores comparable across rounds, the system freezes a set of anchor items at the start. They're never rewritten and are re-run verbatim every round, and all past item banks are archived read-only. Protected test items, and anything derived from them, are barred from the training data.

Now the training side. Every round runs the same seven stages: analyze the evaluation, update experience, plan the experiment, build data, validate data, train, and send the model back for black-box evaluation. In planning, the system checks the experiment tree, states one falsifiable hypothesis, and locks the variable, the controls, the compute budget, and the acceptance criteria upfront. Training starts from the frozen base checkpoint.

It doesn't start from scratch, either. The authors packaged what human post-training experts already know into executable skills, in three families: ingesting public data, targeted data synthesis, and upgrading existing data. For now, the main lever is SFT, supervised fine-tuning. The authors observed that without these cold-start strategies, the autonomous loop tends to wander and burns a lot of compute on trial and error.

Human experts can step in at any time to pause, roll back, or redirect. But their advice is first recorded as tentative, and only becomes a standing rule after downstream runs confirm it works. Experiment memory is a tree that records every run's configuration and outcome, and before planning the next trial the system checks ancestor branches so it doesn't repeat failed paths.

The execution workflow evolves too. Within a round, the workflow version is frozen. At the round boundary, recurring failures and verified fixes are distilled into candidate updates. A candidate has to pass functional checks and a generalization review before it takes effect in the next round. If it fails, the old version stays, and the rejection reason is logged.

### Results

The main results are in Table one. Sage Evolve thirty-five B A three B stands out most on long context. On MRCR v two at two fifty-six K it scores ninety-five point eight four, against twelve point nine two for the base model and thirty-nine point three two for the official Qwen three point five, thirty-five B A three B. IFBench goes from forty-six point zero six for the base to eighty-four point two, and LiveCodeBench v six is at eighty-six point eight six.

It doesn't lead everywhere, though. The larger DeepSeek V four point one Flash scores sixty-eight point five nine on LongBench v two, above its sixty-six. And on LiveCodeBench Pro, AdvancedIF, writing, and translation, at least one comparison model scores higher.

This figure tracks all twenty-four iterations, plotting the best score so far on each benchmark. MRCR v two at two fifty-six K shoots up between iterations three and six, for a total gain of eighty-two point nine two. LongBench v two sits around fifty-six for the first twelve iterations, then steps up repeatedly between iterations thirteen and twenty-four to reach sixty-six. IFBench makes a second jump around iterations thirteen and fourteen, from roughly sixty-six to over eighty-one.

The key controlled comparison is in this figure. Both runs start from eighty-seven point seven on RULER one twenty-eight K. One is steered by Sage Atlas's dynamic observation, the other directly by the fixed RULER benchmark. For the first five iterations, they rise about equally. After iteration eight, the static run stalls, peaking at ninety-four point seven four and bouncing between ninety-two point three two and ninety-three point nine one over the last nine rounds, never crossing ninety-five. The dynamic run breaks out twice, after evaluation refreshes at iterations seven and nineteen, and reaches ninety-eight point zero four, three point three points above the static peak.

One detail worth pausing on. The static run was steered by RULER and is scored on RULER. So on the very test it was aiming at, it lost to the run that wasn't steered by that test directly.

On Sage Atlas's own item bank, the model's three-domain average is sixty-nine point nine four, against thirty-six point zero three for the base and fifty-eight point one four for the official Qwen three point five, thirty-five B A three B. The authors take this as evidence the gains carry over to freshly refreshed questions. But in the same table, Qwen three point eight, twenty-seven B scores seventy-one point two three, and DeepSeek V four point one Flash scores seventy-seven point eight seven, both higher.

There's data on the quality of the evaluation itself. Across the long-context reading item bank from version one to version six, items every reference model gets fully right drop from twenty-seven point five percent to zero point seven at version five, and five percent at version six. Items where the weaker model beats the stronger one fall from seven point six to three point four percent. And the gap between the strongest and weakest reference models widens from thirteen point four to twenty-seven point one percentage points.

On engineering stability, two production runs spanned twenty-six point one effective days in total. All two hundred fifty-one finalized stages completed, and all fifteen stages that hit failures recovered automatically. Human experts stepped in eleven times, six of them rollbacks.

### Comparison

Compared with earlier self-improvement driven by fixed benchmarks, the difference here is that evaluation isn't a fixed ruler. It's a system that evolves on its own and stays a black box to training. And compared with automated post-training that only adjusts mixtures, filters, or ordering inside a fixed data pool, its skill library can bring in and synthesize new data, which the authors say breaks past the ceiling of a fixed dataset.

To be clear, though, every comparison in the paper is against existing released models. There's no matched-compute comparison with other automated post-training systems. On training results, the one experiment that isolates a design choice is the dynamic-versus-static run, on a single benchmark, RULER one twenty-eight K, with one trajectory per setting.

My read is that the lasting idea here is treating evaluation as a system as important as training. In RSI, deciding whether the model actually got better is itself the bottleneck, and Sage Atlas uses black-box isolation and anchor items to keep the referee separate from the player.

My read is also that this is still some distance from full autonomy. Experts stepped in eleven times across two runs, the cold-start skills come from human experience, and item writing and auditing lean on models from other families. It's more accurate to call it a system with humans still in the loop, but intervening less.

### Limitations

The scope the paper states for itself: this release covers only SFT-based post-training, at the thirty-five B scale.

Two more things to keep in mind. First, long context is the loop's primary target domain, and the evaluation-quality data is reported only for long-context reading comprehension. Second, in Figure nine the dynamic run peaks at ninety-eight point zero four on RULER one twenty-eight K, while the final model in Table one scores ninety-seven point seven eight, and the paper doesn't say which iteration the final model comes from.

### Future work

The authors say next steps are larger models, finer-grained capability matrices across more domains, broader data sources, and reinforcement learning.

My read is that the thing to watch is what happens once reinforcement learning is added. RL optimizes directly against a reward signal, which makes it more prone to gaming the grader, and that's when the black-box evaluation design really gets tested.

That's today's Daily Frontier Papers. The paper is linked in the description.

