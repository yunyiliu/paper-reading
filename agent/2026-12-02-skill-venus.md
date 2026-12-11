# Skill-Venus: Towards Agent-Oriented Skill Search

**让Agent边干活边找技能**

- 论文 Paper: [arXiv 2611.38132](https://arxiv.org/abs/2611.38132)
- 单位 Affiliation: 蚂蚁集团
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-02
- 视频 Videos: [YouTube 中文](https://youtu.be/cM3C8yZBzpI) · [YouTube English](https://youtu.be/MQ4tZ_8TZKc) · [B站](https://www.bilibili.com/video/BV1Rr1kzGE1N)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇蚂蚁集团 Venus 团队的论文，叫 Skill-Venus，讲的是 Agent 怎么在干活的过程中，自己去找技能。

先说结论。作者训练了一个只有 0.6B 参数的技能检索模型，论文报告，在三个不同的 Agent 上，和它的基座模型相比，平均任务得分提高了百分之 6.3，搜索次数少了百分之 26.4。

### 问题

先解释一下什么叫技能。Skill，就是一份打包好的操作说明，有时还带着脚本和模板，Agent 读了它，就知道某一类任务该怎么做。

问题是技能越来越多。论文引用的数据是，SkillsMP 这个技能索引网站，大约一年时间里，收录的技能从 1727 个涨到了 410 万个以上。

全塞给 Agent，上下文开销太大。Codex、Claude Code 这类工具，会先只给模型看技能简介，用时再加载全文，但论文指出，这解决不了从巨大的外部仓库里找出对的技能。

### 以前的方法

以前的技能搜索，基本是面向用户的。拿用户最开始那句任务描述当查询，开工之前一次性挑好几个技能，然后开始干活。

这背后有个假设，就是任务需要什么技能，从第一句话就能看出来。但复杂任务是分阶段的，Agent 调了工具，看了中间结果，遇到意外的报错，需要的能力就会变。

一个看起来和整个任务相关的技能，未必能解决某一步的具体操作。反过来，有些能力，要等看到中间结果，才知道需要。

另外，已有的技能检索数据，大多是完整的用户任务，配上语义相关的标签，只看像不像，不看用了有没有帮上忙。

### 核心想法

这篇的核心想法有两个。第一，把技能搜索本身做成一个技能，叫 meta-skill，也就是元技能。Agent 自己决定什么时候搜、搜什么、加载哪个，任务往前走，有了新需求就再搜一次。

第二，好的技能，不只是和查询相关，还要真能帮 Agent 推进任务。有的技能话题对得上，但流程和当前环境不兼容，或者对实际任务没用。作者把这叫做任务效用，也就是 utility。

### 方法

先看元技能怎么用。Agent 遇到一个需求，就写一个查询，调用 SEARCH，看返回的技能名字和简介，选中合适的，再调用 FETCH，拿到完整说明和配套文件，照着做。

附录给了元技能全文，比如查询要短，只表达一个意图，大多数任务控制在 5 次搜索以内，找不到合适的，就直接往下做。

难点在训练数据。得知道 Agent 干活时到底搜什么，以及哪些技能真帮上了忙。

所以第一步是造任务。作者从网上的技能合集和代码仓库收集技能，去重后得到一个 96.5 万个技能的仓库。

然后用 GLM-5.3-Flash，从单个技能，或者 2 到 5 个技能的组合出发，生成可执行任务，带输入、执行环境和评分器。

任务要过几道关。评分器得能拒掉故意做错的答案，任务得有模型做得出来。最关键的是效用过滤，同一个 Agent，同样的条件，一次不给技能，一次给源技能，至少有一组对比显示技能有正收益，任务才留下。

最后留下将近 10 万个可执行任务。

第二步是挖训练信号。让四个模型带着元技能跑这些任务，大约 39.2 万条轨迹进入标注。Agent 每加载一个技能，就截取之后最多 10 步的记录。

再让一个评审模型看三条标准。相关性，技能能不能回应这次搜索需求。采用，后面的动作能不能和技能内容具体对上，光读了不算。进展，用了以后有没有看得见的推进，比如修好一个报错。

最后得到大约 14.6 万个查询，15.6 万个正样本对，每一对都连着一次搜索，和 Agent 用来推进任务的那个技能。

第三步是训练。底座是向量检索模型 Qwen3-Embedding-0.6B。训练数据按 1 比 1，一半是这些 Agent 查询，一半是公开的 SkillRet 训练集，也就是完整的用户请求。Agent 查询每个配一个正样本和 7 个难负例。

损失函数有个小改动，叫 masked InfoNCE。普通对比学习会把同一批里别的样本当负例，可一个技能可能对好几个查询都是正确答案，当成负例，信号就打架。作者把已知的正确技能，一律从负例里拿掉。

评测上，作者还做了两个基准。SkillBench-Venus-S，用 Agent 真实发出的 1000 个查询做检索。SkillBench-Venus-E，是 250 个可执行任务，看 Agent 边搜边用能完成多少。

这个 E 基准确实对技能敏感。表 1 里 11 个模型，不给技能，平均部分得分 29.89，给了源技能是 72.44。

### 实验和效果

先看检索本身，在表 2。在 Agent 查询上，有个有意思的发现，最老的关键词检索 BM25，五项指标都比所有现成的向量模型强。作者的解释是，Agent 的查询通常很短，像关键词，可能更适合字面匹配。

几个专门做技能检索的模型，比通用的 Qwen3 向量模型也没明显优势。作者推测，它们是用完整任务描述训练的，和 Agent 每一步的查询不一样。

Skill-Venus 的 0.6B 模型五项全部第一。Hit@1，也就是排第一的结果就命中的比例，它是 42.0，BM25 是 38.1，基座只有 29.8。

换成完整的用户请求，在表 3 的 SkillRet 上，排名反过来，BM25 远远落后。Skill-Venus 五项里四项第一，前五召回率 85.04，略高于 R3 的 83.43。

再看端到端，在表 4。三个 Agent，Qwen3.8-27B、GLM-5.3-Flash 和 DeepSeek-V4.1-Flash，在两个基准上，每个任务独立跑三次取平均。

以 Qwen3.8-27B 为例，在 E 基准上，不给技能 32.7 分，用 Skill-Venus 边搜边用 71.54 分，直接装好正确技能 82.5 分。用基座模型搜是 62.57，用 BM25 是 70.33。

两个基准平均下来，三个 Agent 上，Skill-Venus 都是所有检索方法里最高的。和基座比，搜索次数也明显减少，比如 Qwen3.8-27B，平均从 9.57 次降到 6.15 次。

还有几组分析。检索模型从 0.6B 换成 8B，E 基准得分从 71.54 升到 74.02。训练查询从 1 万加到 14.6 万，Hit@3 从 46.9 涨到 51.5。

在蚂蚁内部最大的技能平台 Ant ToolCenter 上，用真实搜索日志测，和现有搜索服务相比，前五命中率相对提高百分之 12.74。

### 和以前方法的对比

跟以前比，区别有三点。查询，从用户的一句话，变成 Agent 每一步自己写的需求。监督信号，从像不像，变成有没有用。接入方式，从专门的路由模块，变成一个普通的技能文件。

但要看清提升幅度。对比基座模型，提升很明显，对比最简单的 BM25，差距就小了。三个 Agent 的两基准平均分，Skill-Venus 只比 BM25 高 1.46 到 1.77 分。

在外部基准 SkillEval-v1 上，各种检索方法的分数本来就挤在一起。以 Qwen3.8-27B 为例，用 Skill-Venus 是 73.54 分，用基座模型是 73.36 分，几乎一样。

我的判断是，这篇最有价值的，不是那个 0.6B 模型，而是它把技能检索的标准，从相关性换成了对任务的实际帮助，还给出了一条能大规模造这种数据的流水线。BM25 这么强也说明，Agent 写的查询和人写的很不一样，专门为它训练是对的。

### 局限

论文没有专门的局限章节，但从它自己的数据能看出几点。第一，离直接给正确技能还有差距。Qwen3.8-27B 两个基准平均，Skill-Venus 是 72.54，装好正确技能是 82.02。

第二，技能库越大越难找。在 5 万个技能里，Skill-Venus 的 Hit@3 是 69.8，扩到 96.5 万个，降到 51.5。

第三，在 SkillsBench 上，大约百分之 80 的轨迹只搜一次，各检索模型得分差不多，波动又大，作者把它从主实验里拿掉了。

第四，E 基准和训练任务出自同一条合成流水线，虽然是单独留出的，S 基准的相关性标签，也是大模型判的。

### 未来方向

论文说，代码、模型、训练数据、基准和技能库都已公开，技能库还会按几种规模发布。

论文也提到，同期的 SkillBrowser 和 JitSkill 也在做执行中的动态检索。作者还说，这些带效用分数的任务记录，以后也可能用来训练 Agent 本身。

我的判断是，技能生态越大，检索就越像 Agent 的基础设施。下一步值得看的是，检索模型和 Agent 能不能一起训练，让 Agent 学会写更好的查询。

我的判断是，对比 BM25 只多一两分，说明瓶颈不全在检索模型，还在 Agent 什么时候搜、找到后能不能用好。表 1 里，技能使用率超过百分之 95 的模型，完全完成率也只有七成左右。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the Venus Team at Ant Group. It's called Skill-Venus, and it's about agents finding their own skills while they work.

The headline: the authors train a skill search model with just zero point six billion parameters. Across three agents, they report average task scores six point three percent higher than its base model, with twenty-six point four percent fewer search calls.

### Problem

First, what's a skill? It's a packaged set of instructions, sometimes with scripts and templates, that tells an agent how to handle a certain kind of task.

And there are now a lot of them. The paper cites SkillsMP, a skill index, which grew from one thousand seven hundred twenty-seven skills to more than four point one million in about a year.

You can't hand all of that to an agent; the context cost is too high. Tools like Codex and Claude Code show the model short skill summaries and load the full text on demand. But that doesn't solve finding the right skill in a huge external repository.

### Prior work

Existing skill search is user-oriented. It takes the user's original request as the query, picks skills before the work starts, and then the agent gets going.

That assumes the first sentence tells you which skills a task needs. But complex tasks happen in stages. Once the agent calls tools, sees intermediate results and hits errors, its needs change.

A skill that fits the overall task may not help with the specific step at hand. And some needs only show up after an intermediate result.

The training data has the same blind spot. It mostly pairs complete user tasks with semantic relevance labels. It asks whether a skill looks similar, not whether it helped.

### Key idea

Two key ideas. First, turn skill search itself into a skill, a meta-skill. The agent decides when to search, what to search for, and what to load, and searches again when a new need comes up.

Second, a good skill doesn't just match the query. It has to help the agent make progress. A skill can match the topic but describe a procedure that doesn't fit the environment or doesn't work for the real task. The authors call this task utility.

### Method

Here's the meta-skill in action. When the agent hits a need, it writes a query and calls search. It reads the returned names and descriptions, picks one, and calls fetch to get the full instructions and files. Then it applies them.

The appendix prints the whole meta-skill. Keep queries short and single-intent, stay within about five searches for most tasks, and if nothing useful turns up, just carry on.

The hard part is training data. You need to know what agents actually search for mid-task, and which skills really helped.

So step one is building tasks. The authors collect skills from online collections and code repositories, merge duplicates, and end up with nine hundred sixty-five thousand skills.

Then GLM five point three Flash turns a single skill, or a group of two to five, into an executable task with inputs, an environment and a verifier.

Each task has to pass several checks. The verifier must reject deliberately wrong outputs, and some model must be able to solve it. The key check is utility. The same agent runs the task under matched settings, once with no skills and once with the source skills. A task stays only if at least one such comparison shows the skills helped.

That leaves nearly one hundred thousand executable tasks.

Step two is mining the training signal. Four models run these tasks with the meta-skill, and about three hundred ninety-two thousand trajectories go into annotation. Each time the agent loads a skill, the next ten steps at most are cut out.

A rubric judge then checks three things. Relevance: does the skill address this search need? Adoption: do the agent's later actions concretely follow the skill? Just reading it doesn't count. Progress: is there visible progress afterwards, like a fixed error?

The result is about one hundred forty-six thousand queries and one hundred fifty-six thousand positive pairs, each linking a search to a skill the agent used to move forward.

Step three is training. The base is Qwen3-Embedding zero point six B, a vector retrieval model. Batches alternate one to one between these agent queries and the public SkillRet training set of full user requests. Each agent query gets one positive skill and seven hard negatives.

The loss has one tweak, masked InfoNCE. Standard contrastive training treats other items in the batch as negatives. But one skill can be the right answer for several queries, so that sends conflicting signals. The fix: drop all known positives from the negative pool.

The authors also build two benchmarks. SkillBench-Venus-S has one thousand real queries issued by agents. SkillBench-Venus-E has two hundred fifty executable tasks, and measures how much the agent completes while searching as it goes.

The E benchmark really does depend on skills. Across eleven models in Table 1, mean partial credit goes from twenty-nine point eight nine with no skills to seventy-two point four four with the source skills.

### Results

Start with retrieval, in Table 2. On agent queries, there's a surprise: plain keyword search, BM25, beats every off-the-shelf embedding model on all five metrics. The authors' explanation is that agent queries are short and keyword-like, which may favor word matching.

The skill-specific search models don't clearly beat the generic Qwen3 embedding model either. The authors suspect that's because they were trained on full task descriptions, not step-level queries.

Skill-Venus at zero point six B leads on all five metrics. Its hit at one, the share of queries where the top result is relevant, is forty-two point zero, versus thirty-eight point one for BM25 and twenty-nine point eight for its base model.

On full user requests, in Table 3 on SkillRet, the ranking flips and BM25 falls far behind. Skill-Venus leads on four of five metrics, with recall at five of eighty-five point zero four, just above R3 at eighty-three point four three.

Now end to end, in Table 4. Three agents, Qwen3.8 twenty-seven B, GLM five point three Flash and DeepSeek V4.1 Flash, on two benchmarks, with three independent runs per task.

Take Qwen3.8 twenty-seven B on the E benchmark. No skills: thirty-two point seven. Searching with Skill-Venus: seventy-one point five four. Correct skills preinstalled: eighty-two point five. The base model gives sixty-two point five seven, and BM25 seventy point three three.

Averaged over both benchmarks, Skill-Venus scores highest of all search methods for all three agents. It also searches less than its base model. Qwen3.8 twenty-seven B drops from nine point five seven searches per task to six point one five.

A few more analyses. Scaling the search model from zero point six B to eight B lifts the E score from seventy-one point five four to seventy-four point zero two. Growing the training set from ten thousand to one hundred forty-six thousand queries lifts hit at three from forty-six point nine to fifty-one point five.

On Ant ToolCenter, Ant Group's largest internal skill platform, tested on real search logs, hit at five improves twelve point seven four percent over the existing search service, in relative terms.

### Comparison

Compared with earlier work, three things change. The query goes from the user's one-line request to the agent's own step-by-step needs. The signal goes from "does it look similar" to "did it help". And integration goes from a custom router to an ordinary skill file.

But look at the size of the gains. Against the base model they're large. Against plain BM25 they're small: averaged over both benchmarks, Skill-Venus leads by only one point four six to one point seven seven points across the three agents.

On the external benchmark, SkillEval-v1, all the search methods score close together. For Qwen3.8 twenty-seven B, Skill-Venus scores seventy-three point five four and the base model seventy-three point three six. Practically the same.

My read is that the real contribution isn't the zero point six B model. It's changing what skill search optimizes for, from relevance to actual help on the task, plus a pipeline that produces that data at scale. And BM25's strength shows agent queries really differ from human ones, so training for them is the right call.

### Limitations

The paper has no limitations section, but its own numbers show a few. First, there's a gap to just being handed the right skills. For Qwen3.8 twenty-seven B, averaged over both benchmarks, Skill-Venus scores seventy-two point five four and gold skills eighty-two point zero two.

Second, bigger libraries are harder to search. With fifty thousand skills, Skill-Venus gets a hit at three of sixty-nine point eight. At nine hundred sixty-five thousand it falls to fifty-one point five.

Third, on SkillsBench, about eighty percent of trajectories have just one search, the search models score about the same, and runs vary a lot, so the authors left it out of the main experiments.

Fourth, the E benchmark comes from the same synthesis pipeline as the training tasks, though it's held out, and the S benchmark's relevance labels come from language model judges.

### Future work

The paper says the code, models, training data, benchmarks and skill corpus are released, and the corpus will also come in several sizes.

It also notes concurrent work, SkillBrowser and JitSkill, on dynamic retrieval during execution. And the authors suggest the task records, with their measured utility, could help train agents themselves.

My read is that as skill ecosystems grow, retrieval becomes core agent infrastructure. What I'd watch next is whether search models and agents get trained together, so agents learn to write better queries.

My read is also that a one-to-two-point edge over BM25 means the bottleneck isn't only the search model. It's also when the agent searches, and whether it uses what it finds. In Table 1, models that used the source skills over ninety-five percent of the time still fully completed only around seventy percent.

That's today's Daily Frontier Papers. The paper is linked in the description.

