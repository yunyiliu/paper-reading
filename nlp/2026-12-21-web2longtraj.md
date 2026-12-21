# Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora for Mid-Training

**不搭环境从网页挖轨迹**

- 论文 Paper: [arXiv 2612.29491](https://arxiv.org/abs/2612.29491)
- 单位 Affiliation: 腾讯 Tencent Hy Team
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-21
- 视频 Videos: [YouTube 中文](https://youtu.be/5-CeJ-XxSD8) · [YouTube English](https://youtu.be/RfBRV6JUuRw) · [B站](https://www.bilibili.com/video/BV18XScz8Ejw)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇腾讯 Hy 团队的论文，叫 Web2LongTraj，意思是从网页到长程轨迹。

训练能干长活的 Agent，需要大量长程轨迹数据，而这种数据很贵。作者的办法是，不搭环境，直接从网页里挖。

### 问题

先说背景。大模型越来越多地被当成 Agent，做调试、网页操作、多步骤软件流程这类长任务。轨迹，就是 Agent 每一步的思考、调用的工具、看到的返回结果，连起来的完整记录。

会话一长，问题就来了。早先定下的约束会被忘掉，做完的任务里的假设，会干扰新的请求。模型得在很长的上下文里，找回之前的决定，分清同一个会话里的几个任务。

### 以前的方法

常见做法是先搭一个能执行的环境，让模型在里面跑，合成轨迹。监督信号可控，但每进一个新领域，都要定制工具、设计环境、写验证流程，成本很高。

而且环境设计成什么样，模型就只能见到什么样的任务和失败方式，多样性被环境卡住了。

ToolLLM、TOUCAN 这些数据，都围绕预定义接口或可执行环境来造。最接近的 MidTool 和 GEM 从自然文档出发，但会让模型生成轨迹，GEM 还模拟工具返回。

这篇的区别是，只挑本身就记录了动作和结果的网页，重建成轨迹，然后重点解决，怎么把短轨迹变长。

### 核心想法

作者的观察是，论坛帖子、issue 讨论、notebook、执行日志里，常常是有人提出问题，有人动手操作，贴出输出，再一步步改，这本身就是 Agent 交互的结构。

过程已经在那儿了，缺的只是 Agent 的格式。所以 Web2LongTraj 走语料优先，先挖出短轨迹，再用两个操作把它们拉长。

这张总览图，左边是挖掘，右边是扩展。AnchorStretch 把同一个任务里的依赖拉远，ArtifactStitch 把相关的任务拼成一个会话。

### 方法

第一阶段挖短轨迹，要过三道关。这张图从左到右，从 3.17 亿条网页记录，一路筛到大约 115 万条轨迹。

第一关，值不值得处理。用 Qwen3.6-35B-A3B 从六个维度打分，再加一个结构上限，别的维度分再高，也补不了结构缺陷。4 分以上才留下，只占 2.1%，一共 668 万条。

第二关，是不是真有一条轨迹。用 GLM-5.2-FP8 把记录重建成 ReAct 格式，也就是思考、动作、观察交替出现，至少两轮动作和观察。留下大约 189 万条，平均 1657 个 token。

第三关最关键，每一条观察，是不是真的机器输出。作者说，最危险的失败，是把人写的总结，伪装成工具的返回。比如帖子里一句“成功了”，就不是命令真正打印的东西。

判断的模型只看观察这段文字，看它像不像 shell、编译器、API 的原始输出。有 22.26% 的观察被判成转述。一条不合格，整条轨迹就扔掉，所以 39.02% 的轨迹被拒，剩下大约 115 万条，共 19 亿 token，叫 SeedTraj。

但这些轨迹都很短，平均 1600 个 token 左右，就一个任务。它教不了模型隔了一大段工作再找回早先的依赖，也教不了在一个会话里管好几个任务。

第二阶段解决这个。先说 AnchorStretch，拉伸锚点。在一条轨迹里，找到前面的一个关键事实，叫锚点，再找到后面明确依赖它的一步，从中间切开。

然后在切口中间，塞进完整的、话题相近的其他轨迹。依赖本身不变，距离从 1600 个 token 左右，拉到 5 万 2 千、10 万 9 千，最远 22 万 7 千个 token。

为什么要话题相近。插进去的内容不相关，模型靠话题变化就能找到主线。相近的内容会造成干扰，模型必须真的把前面的事实找回来。

依赖是不是真的，有两道检查。切分由一个模型提出，收不收，由另一个独立的审稿模型决定，只留下 23.2%。作者还做了对照，去掉前面的锚点，后面那一步的评判通过率大约掉 60 个百分点。

再说 ArtifactStitch，按产物缝合，产物指的是带扩展名的文件名。每条轨迹是图上的一个节点，两条轨迹用到同一个文件，环境又兼容，比如不把 Windows 和 Linux 混在一起，就连一条边。

像 test.py 这种通用文件名，很多不相关的记录里都有。所以只保留这样的文件，它连起来的轨迹对在语义上也常是近邻，概率至少是随机配对的 2400 倍。

然后在图上走有限长度的路径，切成一个个会话，任务之间加一句模板化的用户话术。轨迹正文一字不改，这一步不用语言模型生成内容。最后得到 13164 个会话，平均每个 5.1 个任务。

相邻任务的文件、工具、词汇都差不多，但目标不同。模型得自己分清任务边界，又不能把上一个任务的假设带到下一个请求里。

两个操作加起来，把 19 亿 token 的短轨迹，扩展成 106 亿 token 的长程轨迹，五倍多，没有新建任何环境。

### 实验和效果

实验用 Olmo 3，因为它的训练配方完全公开，能做严格对照。从 Olmo-3-7B 预训练完的检查点开始，重做中期训练，也就是预训练和微调之间的继续训练，预算固定 600 亿 token，上下文最后扩到 256K。

对照组用官方的长文本数据，实验组用自己的数据替换同样数量的 token。之后分别做两种微调，普通的 Instruct SFT，和带思考过程的 Think SFT。

评测有八个基准，覆盖工具调用、多步交互、长历史记忆、长上下文和代码，比如 BFCL、Tau2-bench 和 LongMemEval。

主结果在表 1。7B 模型上，完整配方在两种微调下，八个基准全部超过对照组，平均分别提高 4.7 分和 9.9 分。

看几个数字。Think 设置下，InterCode-Bash 从 60.9 到 78.1，Tau2-bench 从 17.7 到 27.2，LongMemEval 从 21.7 到 33.9。

两个操作各有所长。AnchorStretch 对工具调用和长历史记忆帮助最大，ArtifactStitch 对 Tau2-bench 这种多轮任务帮助最大。7B 的十六组比较里，完整配方十五组最好，其中一组并列。

换成 32B 模型，预算 400 亿 token，八个基准也全部提高，平均提高 3.4 分和 5.8 分，比 7B 小一些。

叠加实验里，不做替换，直接在完整的 1500 亿 token 官方配方上，再加 120 亿 token，八个基准也全部提高。

通用能力方面，五个基准的平均分，Instruct 设置下提高 0.4 分，基本持平，MMLU 和 IFEval 略低，但在一分以内。Think 设置下提高 3.3 分，其中 BBH 提高 9.3 分。

作者也查了数据泄漏，人工复核后，和 13 个评测基准没有任务级别的重合。

### 和以前方法的对比

最有意思的，是和环境优先的数据比。作者用 TOUCAN 加 Open-SWE-Traces 做了强基线，一个来自 MCP 服务器，一个是软件工程 Agent 的轨迹，同样套上两个扩展操作，预算一样。

结果在附录表 8。十六项里，Web2LongTraj 高了十五项，唯一低的是 Instruct 设置下的 BFCL，29.5 对 29.7。很多项差距不到一分，最大的是 Instruct 下的 MBPP+，52.1 对 47.1。

消融实验在表 3。把轨迹换回原始网页文本，两种设置下八个基准全都变差。去掉观察审核，也是每个基准都变差。

对 AnchorStretch，如果只把同样的轨迹按顺序拼长，不在依赖处切开，LongMemEval 反而低于只用短轨迹的对照。在依赖处切开，LongMemEval 提高 9.8 分和 8.1 分。

改成让构造模型给自己打分，不用独立审稿，八个基准也都变差。和同样 token 数的短轨迹对照比，Think 设置下 LongMemEval 的领先，从 64K 时的 2.4 分，扩大到 256K 时的 6.1 分。

我的判断是，这篇最大的贡献，是换了数据来源。以前要 Agent 轨迹，默认得先搭环境，这篇说明，网上现成的排错记录，经过严格筛选和审核，至少在这个规模的开源模型上，能当环境数据的补充，在 7B 的同预算对比里还略好一些。

我的判断是，AnchorStretch 的消融也是个通用提醒，训练长上下文，光把文本拼长没用，长距离上得真的有依赖。

### 局限

论文没有单独写局限，下面几点是我从论文里看到的。

第一，所谓忠于原文，有个前提。按附录里的编译提示词，原帖只说了一句“成功了”，编译模型就要重建出这条命令会打印的输出。第三关只看格式，不判断内容对不对。所以一部分工具返回，可能是模型重建的文本，论文没有报告占多少。

第二，绝对分数还很低。7B 模型在 Instruct 设置下，Tau2-bench 只有 12.6，BFCL 是 29.5。实验也只做到 32B。

第三，每个配置只评测一次，用贪心解码，没有误差范围。有些提升不到一分，比如 32B 在 Instruct 设置下的 BigCodeBench，36.8 到 37.3。LongMemEval 和 CL-bench 的评委换成了 Qwen3-32B，和官方评委的一致率是 96.1% 和 85.0%。

第四，整条流水线靠大模型做判断，打分、编译、审核、审稿都是模型，论文没有报告算力成本。另外，数据放在中期训练还是微调，差别很小，八项平均只差 0.3 分和 0.4 分。

### 未来方向

论文没有专门列未来工作。作者在摘要里的定位是，语料优先，是环境优先合成的实用补充，不是替代。

我的判断是，最值得看的是两条路线怎么结合，用便宜、覆盖广的网页轨迹在中期训练打底，再用能执行、能验证的环境轨迹做后训练。

我的判断是，还要看它在更大的模型、更长时间运行的 Agent 任务里能不能保持收益，因为 32B 上的提升已经比 7B 小了。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the Tencent Hy Team. It's called Web2LongTraj, as in from the web to long trajectories.

Training agents that can handle long jobs takes a lot of long trajectory data, and that data is expensive. The authors' answer: don't build environments, mine the web instead.

### Problem

Some background. Language models are increasingly used as agents for long tasks like debugging, web interaction and multi-step software work. A trajectory is the full record of what the agent did: its reasoning at each step, the tools it called, and what came back.

Long sessions cause trouble. Early constraints get forgotten, and assumptions from finished tasks leak into new requests. The model has to recover earlier decisions across a long context and keep several related tasks apart.

### Prior work

The usual approach is to build an executable environment, let a model run inside it, and synthesize trajectories. The supervision is controllable, but every new domain needs custom tools, environment design and verification, and that gets expensive.

And the model only ever sees the tasks and failure modes the environment was designed to produce. The environment caps the diversity.

Datasets like ToolLLM, APIGen-MT and TOUCAN are all built around predefined interfaces or executable environments. The closest work, MidTool and GEM, also starts from natural documents, but has models generate the trajectories, and GEM simulates the tool responses too.

The difference here is that the authors only take web records that already contain real actions and outcomes, rebuild them as trajectories, and then focus on making short trajectories long.

### Key idea

The observation: forum threads, issue discussions, notebooks and execution logs often show someone posing a problem, someone running commands, posting the output, and iterating. That's already the shape of an agent interaction.

The process is there. What's missing is the agent format. So Web2LongTraj goes corpus-first: mine short trajectories, then stretch them with two operators.

In this overview figure, mining is on the left and expansion on the right. AnchorStretch pushes a dependency within one task further apart, and ArtifactStitch joins related tasks into one session.

### Method

Stage one mines short trajectories through three gates. Left to right, this figure goes from three hundred seventeen million web records down to about one point one five million trajectories.

Gate one asks whether a record is worth compiling. Qwen3.6-35B-A3B scores it on six dimensions, such as procedurality, actionability and observability, under a structural ceiling, so high scores elsewhere can't make up for a structural defect. Only records scoring four or above survive, two point one percent, or six point six eight million seeds.

Gate two asks whether a trajectory is really there. GLM-5.2-FP8 rebuilds each record in ReAct format, alternating reasoning, actions and observations, with at least two action-observation cycles. About one point eight nine million trajectories come out, averaging one thousand six hundred fifty-seven tokens.

Gate three is the key one: is every observation real machine output? The authors say the dangerous failure is a human summary dressed up as a tool response. A forum line saying "it worked" is not what a command actually prints.

The judge sees only the observation text and decides whether it reads like raw output from a shell, a compiler or an API. It flags twenty-two point two six percent of observations as narration. One bad observation sinks the whole trajectory, so thirty-nine percent of trajectories are rejected, leaving about one point one five million, or one point nine billion tokens. The authors call this pool SeedTraj.

But these are short, around sixteen hundred tokens, one task each. They can't teach a model to recover an early dependency after a lot of intervening work, or to juggle several related tasks in one session.

That's what stage two is for. First, AnchorStretch. In a trajectory, find an early key fact, the anchor, and a later step that clearly depends on it, and cut between them.

Then insert complete, topically similar trajectories into the gap. The dependency itself doesn't change, only its distance, from roughly sixteen hundred tokens to fifty-two thousand, one hundred nine thousand, or as far as two hundred twenty-seven thousand tokens.

Why similar topics? If the inserted material is unrelated, a topic shift gives away where the main thread resumes. Similar material creates interference, so the model has to actually retrieve the earlier fact. Retrieval combines lexical matching with semantic neighbours from Qwen3-Embedding-8B.

Two checks make sure the dependency is real. One model proposes the split, but a separate reviewer model decides whether to keep it, and keeps only twenty-three point two percent. In a control test, removing the earlier anchor drops the grader's pass rate on the later step by about sixty percentage points.

Next, ArtifactStitch, where an artifact means a file name with its extension. Each trajectory is a node in a graph, and two trajectories get an edge if they touch the same file and their environments are compatible, so no mixing Windows with Linux.

Generic names like test dot py show up in plenty of unrelated records. So a file is kept only if the trajectory pairs it links are also frequent semantic neighbours, at least two thousand four hundred times more likely than random pairs.

Then bounded walks over the graph are split into sessions, with a short templated user turn between tasks. Trajectory bodies are copied unchanged, and no language model generates content in this step. The result is thirteen thousand one hundred sixty-four sessions, averaging five point one tasks each.

Adjacent tasks share files, tools and vocabulary but have different goals. The model has to find the task boundaries without carrying assumptions from the last task into the next request.

Together, the two operators turn a one point nine billion token pool into ten point six billion tokens of long trajectories, more than five times as much, without building a single new environment.

### Results

The experiments use Olmo 3, because its training recipe is fully open, which allows clean controls. Starting from the Olmo-3-7B checkpoint right after pretraining, they redo mid-training, the continued training between pretraining and fine-tuning, on a fixed sixty billion token budget, with the context window finally extended to two hundred fifty-six K.

The control uses Olmo 3's official long-context data, and each recipe swaps in an equal number of its own tokens. Each checkpoint then gets two kinds of fine-tuning: a regular Instruct SFT and a Think SFT with explicit reasoning.

There are eight benchmarks: BFCL for tool calling, InterCode-Bash and Tau2-bench for multi-step interaction, LongMemEval and AMA-Bench for long-history memory, CL-bench for long-context tasks, plus two coding benchmarks.

Main results are in Table 1. On the seven B model, the full recipe beats the control on all eight benchmarks under both fine-tuning settings, by four point seven and nine point nine points on average.

Some numbers. Under Think SFT, InterCode-Bash goes from sixty point nine to seventy-eight point one, Tau2-bench from seventeen point seven to twenty-seven point two, and LongMemEval from twenty-one point seven to thirty-three point nine.

The two operators help in different places. AnchorStretch helps most on tool calling and long-history memory, ArtifactStitch on multi-turn tasks like Tau2-bench. Across the sixteen seven B comparisons, the full recipe is best in fifteen, one of them a tie.

At thirty-two B, with a forty billion token budget, all eight benchmarks improve again, by three point four and five point eight points on average, a bit less than at seven B.

In an additive test, with no replacement, adding twelve billion tokens on top of the full one hundred fifty billion token official recipe also improves all eight benchmarks.

On general capability, the five-benchmark average rises by zero point four points under Instruct SFT, essentially flat, with MMLU and IFEval slightly lower but within a point. Under Think SFT it rises by three point three, including nine point three on BBH.

The authors also checked for contamination against all thirteen evaluation benchmarks with three methods, and after manual review found no task-level overlap.

### Comparison

The most interesting comparison is against environment-first data. The authors build a strong baseline from TOUCAN plus Open-SWE-Traces, one from MCP servers and one of software-engineering agent traces, packed with the same two operators on the same budget.

That's Table 8 in the appendix. Web2LongTraj is higher on fifteen of sixteen entries, and the one loss is BFCL under Instruct SFT, twenty-nine point five against twenty-nine point seven. Many gaps are under a point, and the biggest is MBPP plus under Instruct, fifty-two point one against forty-seven point one.

The ablations are in Table 3. Swapping trajectories back to raw web text makes all eight benchmarks worse under both settings. Dropping the observation audit also makes every benchmark worse.

For AnchorStretch, if the same trajectories are just concatenated without cutting at the dependency, LongMemEval actually falls below the short-trajectory control. Cutting at the dependency raises LongMemEval by nine point eight and eight point one points.

Letting the construction model score its own splits, instead of an independent reviewer, makes all eight benchmarks worse. And against a token-matched short-trajectory control, the Think SFT lead on LongMemEval widens from two point four points at sixty-four K to six point one at two hundred fifty-six K.

My read is that the main contribution is a new data source. The default assumption has been that agent trajectories need an environment first. This paper shows that troubleshooting records already on the web, filtered and audited strictly, can complement environment data, at least for open models at this scale, and even edge it out in the seven B same-budget comparison.

My read is that the AnchorStretch ablation is also a general lesson for long-context training: making text longer isn't enough, there has to be a real dependency across the distance.

### Limitations

The paper has no limitations section, so these are points I drew from the paper itself.

First, faithfulness to the source comes with a caveat. Per the compilation prompt in the appendix, when a post only says something like "it worked", the compiler is told to reconstruct the output the command would actually print. Gate three judges only the form, not whether the content is correct. So some tool responses may be text a model reconstructed, and the paper doesn't say how many.

Second, absolute scores are still low. Under Instruct SFT the seven B model gets twelve point six on Tau2-bench and twenty-nine point five on BFCL. Experiments stop at a thirty-two B open model, so how this carries to bigger models is unknown.

Third, each configuration is evaluated once with greedy decoding, with no error bars. Some gains are under a point, like thirty-two B BigCodeBench under Instruct, thirty-six point eight to thirty-seven point three. And LongMemEval and CL-bench were graded by Qwen3-32B instead of their official judges, with ninety-six point one and eighty-five percent agreement.

Fourth, the whole pipeline relies on models for judgment, scoring, compiling, auditing and reviewing, and the paper doesn't report its compute cost. Also, putting the data in mid-training rather than fine-tuning makes only a small difference, zero point three and zero point four points on the eight-benchmark average.

### Future work

The paper doesn't list future work. In the abstract, the authors position corpus-first construction as a practical complement to environment-first synthesis, not a replacement.

My read is that the thing to watch is how the two approaches combine. Web trajectories are broad and cheap, environment trajectories can be executed and verified, so using web data to lay the foundation in mid-training and environment data for fine-grained post-training is a natural next step.

My read is that we also need to see whether the gains hold for larger models and for genuinely long-running agent tasks, since the improvement at thirty-two B is already smaller than at seven B.

That's today's Daily Frontier Papers. The paper is linked in the description.

