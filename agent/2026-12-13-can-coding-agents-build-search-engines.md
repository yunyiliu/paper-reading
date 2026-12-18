# Can Coding Agents Build Search Engines?

**让 Agent 搭一个搜索引擎**

- 论文 Paper: [arXiv 2612.16984](https://arxiv.org/abs/2612.16984)
- 单位 Affiliation: 中国科学技术大学 · 北京智源人工智能研究院 · 斯坦福大学等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-13
- 视频 Videos: [B站](https://www.bilibili.com/video/BV143mXzaECz)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇中国科学技术大学、北京智源人工智能研究院和斯坦福大学等单位合作的论文，题目就是一个问题，编程 Agent 能不能自己搭出一个搜索引擎。

为此他们做了一个 benchmark，叫 Search-Engine Bench，47 个任务，测了 14 种模型加 Agent 框架的组合。最好的一组拿到 52.7 分，满分 100，所有开源权重模型都在 30 分以下。

### 问题

为什么挑搜索引擎。搜索是很多应用的底座，网页搜索、问答、广告，还有现在的 RAG，也就是检索增强生成，让大模型先查资料再回答。

不同场景的数据和需求差别很大，搜索系统往往要定制。论文说，这需要大量领域经验和专门的工程师，成本高，周期长，很难规模化。

而且搜索不是写对就行，既要搜得准，又要跑得快、占内存少，这几样经常互相打架。

### 以前的方法

以前评测编程 Agent 的 benchmark，主要看通用软件工程、命令行操作，或者专门的机器学习任务。

这些编程评测，大多用测试用例判对错，过了就算对。传统的信息检索 benchmark，评的是人事先设计好的模型，不考 Agent 自己从头搭系统。作者说，让 Agent 自主开发搜索引擎，这块基本没人测过。

### 核心想法

这篇的思路是，把真实的搜索开发需求，变成能自动打分的考题。题目只规定目标和限制，怎么实现，由 Agent 自己决定。

关键是开发和考试分开。Agent 开发时只能看到公开的验证数据，最后的分数，用的是它从没见过的私有测试问题。

### 方法

任务有两类来源，一类是生产环境里搜索系统反复遇到的瓶颈，一类是近期的顶级研究论文。每个候选题都由三位领域专家独立审核，再让编程 Agent 试跑，发现题目的毛病就修掉。

任务覆盖搜索的三个环节。31 个是核心搜索流程，也就是建索引、召回和排序。8 个是训练模型，比如 embedding 和重排模型。还有 8 个是搭 RAG 系统。

数据有文本、长文档、多模态、表格和知识图谱这样的结构化数据、代码和原始向量，还有高棉语、文言文这样的跨语言检索。

每个任务给 1 到 6 个小时开发，24 个在 CPU 上，23 个用单张 GPU，还有严格的内存上限。

评测分两个阶段。第一阶段，Agent 在限制网络的容器里开发，时间到了，只导出它声明的交付物。第二阶段，换一个全新的容器，在私有测试问题上运行，限制运行时间和内存。

打分规则很硬。程序要能跑起来，接口对，不超时，不超内存，还要通过合规审查，查有没有把答案写死，偷偷调用没授权的 API，改动冻结的模型权重，或者动评测程序。任何一项不过，这道题就是零分。

过了这两关，才按任务指标给 0 到 1 的连续分，比如检索质量，或者在质量达标的前提下比效率。47 道题平均，换算成 0 到 100 分。

参赛的有 14 个模型，6 个闭源，8 个开源权重，都开到最高推理强度。四个 GPT 模型用 OpenAI 的 Codex CLI，两个 Claude 模型和全部 8 个开源模型，都用 Anthropic 的 Claude Code，一共 658 次运行。

每个组合每道题只跑一次。作者说多跑成本太高，一个领先模型跑一遍，API 费用最高要 1339 美元。

### 实验和效果

先看总榜，在表 1。第一名是 Claude Fable 5.2 配 Claude Code，52.7 分，唯一过 50 分。后面是 Claude Opus 5.5 的 48.4，GPT-6.1 Sol 的 46.4，GPT-6 Astra 的 45.9。

开源权重模型全部低于 30 分。最好的是 DeepSeek V4.1 Flash，27.6 分，然后是 Kimi K3.1 Pro 的 26.6，Kimi K3 的 25.4。

作者做了显著性检验，前五个闭源组合和后面所有组合的差距都显著。但同一档里一到四分的差距，统计上分不出高下，比如 GPT-6.1 Sol 和 GPT-6 Astra。

钱的差别更大。GPT-6.1 Sol 和 GPT-6 Astra 分数差不多，花费却不到后者的五分之一，250.79 美元对 1339.08 美元。第一名 Claude Fable 5.2 跑完全部任务，花了 1154.29 美元。

分环节看，在图 4。核心搜索流程和 RAG 上，领先的闭源模型比开源模型高大约 20 分。但在训练模型这类任务上，开源的 Kimi K3 拿到 41.9，超过 Claude Fable 5.2 的 39.0，接近这一项第一的 Claude Opus 5.5 的 43.0。

作者的解释是，微调一个固定的模型有标准套路，差距就小，真正拉开差距的，是多阶段的系统设计。

差距最大的，是要同时满足质量和效率的 5 道题。Claude Opus 5.5 拿了 91.9，Claude Fable 5.2 拿了 90.5，GPT-6.1 Sol 掉到 52.7，开源模型最高只有 31.2。这类题，提速伤了质量，或者质量够了却超时，都是零分。

再看全部 658 次运行，在表 2。82.2% 交出了能跑、而且有分的系统，但只有 21.4% 达到 50 分，拿满分的只有 2.3%。

开源模型拿零分的比例，是闭源模型的三倍多，25.8% 对 7.1%。零分最常见的原因，是没达到质量门槛或基线。

作者还翻了 Agent 的操作记录找原因。他们从每个组合里挑出得分最低的三次，一共 42 次运行，总结出四个反复出现的瓶颈。

第一个，没按题目要求调整，套用常规做法。有道题要求最多返回十个支持页面，按 F1 打分，而 515 个测试问题里，有 299 个只要一页就够。DeepSeek V4.1 Flash 几乎每题都返回十页，在单页问题上，精确率只剩 10%。只保留它排第一的那一页重新打分，F1 从 0.243 涨到 0.578。

第二个，质量和速度顾此失彼。一道向量检索题，Kimi K3 每个测试问题都找全了十个近邻，但全部超过 15 毫秒的时限，零分。反过来，GPT-6.1 Sol 在另一道题上提速 18.7 倍，可排序质量 0.8876，没过 0.89 的门槛，也是零分。

第三个，用不好验证结果。还是那道题，Kimi K3 自己已经测出，不带过滤条件的查询光扫描就要 26 毫秒，超过了限制，它却转去优化别的查询，最后测试时，10 个不带过滤条件的查询全部超时。

第四个，过拟合公开数据。有道生物医学图谱检索题，公开验证只有 8 个问题，六个 Agent 都全对。但在 20 个新的测试问题上，GPT-6.1 Sol 答对 13 个，Step 5 Preview 一个都没对。

区别在测试习惯。Step 5 Preview 围绕 6 个固定模板写解析器，也只在模板里测。GPT-6.1 Sol 自己编了组合新条件的测试，公开题全对了，发现出错还是去修。

作者又让三个模型投票，在四个代表性组合上统计这些瓶颈，第四个最普遍，出现在 40.4% 到 66.0% 的运行里。

### 和以前方法的对比

这篇不提新算法，对比的是人设计的参考方法。有 26 道题的打分公式里嵌了参考线，前五个闭源组合在 88.5% 到 100% 的题上超过参考线，开源模型只在 42.3% 到 69.2% 的题上超过。不过，刚好达到参考线，平均只对应 11.7 分。

案例里也有 Agent 超过已发表方法的。一道训练 embedding 的题，Claude Opus 5.5 自己设计了构造对比训练数据的办法，指标做到 0.1202，超过参考方法 FollowIR-7B 的 0.1065。

也有反面例子。另一道题，GLM 5.3 在自己训练用的数据上自测，得到 0.9283，正式测试只有 0.8674，低于参考方法的 0.8863。

我的判断是，这篇最有价值的不是排名，而是把要在质量和成本之间权衡的搜索工程，做成了能复现、能防作弊的考题。榜首也只有五十多分，离把搜索系统放心交给 Agent，还很远。

### 局限

论文没有单独的局限章节，以下来自正文和附录。第一，每个组合每道题只跑一次，作者给了 bootstrap 置信区间，但单次运行的随机性还在。

第二，GPT 模型都配 Codex，其他模型都配 Claude Code，论文里没有同一个模型换框架的对照实验。

第三，47 道题打分规则各不相同，作者也说，跨题平均分既反映题目难度，也反映打分的松紧。他们换了五种归一化方式重新排名，排序和原来高度一致。

第四，失败原因的统计，靠三个模型投票，只在四个代表性组合上做，深入分析的也只有 42 次得分最低的运行。

### 未来方向

作者把四个瓶颈当作改进编程 Agent 的方向。数据和评测工具已经公开，也欢迎社区贡献新任务。

我的判断是，第四个瓶颈最值得做 Agent 的人注意。公开测试全对，不代表系统能用，会不会主动给自己出更难的测试，可能比会不会写代码更能区分 Agent 的水平。

我的判断是，也要看到，GPT 配 Codex、其他模型配 Claude Code，模型和框架的贡献混在了一起。开源模型如果配上专门调过的框架，分数可能不一样，这一点论文没有测。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Science and Technology of China, the Beijing Academy of Artificial Intelligence, Stanford and several other groups, and its title is a plain question: can coding agents build search engines?

To answer it, the authors built Search-Engine Bench: forty-seven tasks, run against fourteen combinations of model and agent harness. The best scored fifty-two point seven out of a hundred, and every open-weight model stayed below thirty.

### Problem

Why search? Because it sits underneath a lot of software: web search, question answering, advertising, and now RAG, retrieval-augmented generation, where a model looks things up before it answers.

Data and needs vary a lot between settings, so search systems usually get customized. The paper notes that this takes deep domain expertise and specialized engineers, which makes it slow, costly and hard to scale.

And a search system isn't done once it works. It has to be accurate, fast and lean on memory, and those goals pull against each other.

### Prior work

Existing coding-agent benchmarks mostly cover general software engineering, command-line workflows, or specialized machine learning tasks.

Those coding benchmarks mainly check correctness with binary tests: pass or fail. Classic retrieval benchmarks score models that humans designed offline, so they never ask an agent to build the system. Autonomous search engine development, the authors say, has been left largely unexplored.

### Key idea

The idea is to turn real search engineering needs into exam questions that grade themselves. Each task fixes the goal and the constraints, and leaves the design to the agent.

The key move is separating development from the exam. While building, the agent sees only public validation data. The final score comes from private held-out queries it has never seen.

### Method

Tasks come from two places: recurring bottlenecks in production search, and recent top-tier research papers. Three domain reviewers screened every candidate independently, then coding agents ran pilot trials, and defects in the tasks were fixed.

The tasks span the search stack. Thirty-one are core pipeline work: indexing, retrieval and ranking. Eight are model training, like embedding models and rerankers. Eight more build RAG systems.

The data covers text, long documents, multimodal and structured data like tables and knowledge graphs, source code and raw vectors, plus cross-lingual retrieval in languages like Khmer and Classical Chinese.

Each task gets one to six hours of development time. Twenty-four run on CPU and twenty-three on a single GPU, all under strict memory limits.

Evaluation has two stages. First, the agent develops inside a network-restricted container, and when time is up only its declared deliverable is exported. Second, a fresh container runs that deliverable on the private queries, with limits on runtime and memory.

The scoring is strict. The submission has to build, expose the right interface, stay inside time and memory limits, and pass a compliance audit that looks for hard-coded labels, unauthorized API calls, altered frozen weights, or tampering with the verifier. Fail any of those and the task scores zero.

Only then does it earn a continuous score from zero to one on the task metric, such as retrieval quality, or efficiency once a quality floor is met. The forty-seven scores are averaged onto a zero to a hundred scale.

Fourteen models took part, six proprietary and eight open-weight, all at maximum reasoning effort. The four GPT models ran in OpenAI's Codex CLI. Both Claude models and all eight open-weight models ran in Anthropic's Claude Code. That's six hundred fifty-eight runs.

Each configuration tried each task once. The authors say repeats were too costly: one pass for a single leading model cost up to one thousand three hundred thirty-nine dollars in API spend.

### Results

The leaderboard is in Table 1. First is Claude Fable five point two in Claude Code, at fifty-two point seven, the only score above fifty. Then Claude Opus five point five at forty-eight point four, GPT six point one Sol at forty-six point four, and GPT six Astra at forty-five point nine.

Every open-weight model is under thirty. DeepSeek V four point one Flash leads them at twenty-seven point six, then Kimi K three point one Pro at twenty-six point six and Kimi K three at twenty-five point four.

The authors ran significance tests, and the top five proprietary configurations beat everyone below them significantly. But gaps of one to four points within a tier can't be told apart, for example GPT six point one Sol versus GPT six Astra.

Cost differs far more. GPT six point one Sol matches GPT six Astra at under a fifth of the cost: about two hundred fifty-one dollars against about one thousand three hundred thirty-nine. The leader, Claude Fable five point two, spent about one thousand one hundred fifty-four dollars across all tasks.

By stage, in Figure 4: on core pipelines and on RAG, the leading proprietary models beat open-weight ones by roughly twenty points. On model training it flips. The open-weight Kimi K three scores forty-one point nine, ahead of Claude Fable five point two at thirty-nine and close to the stage leader, Claude Opus five point five, at forty-three.

The authors' explanation: standard fine-tuning recipes narrow the gap when you only adapt a fixed model, and what really separates agents is multi-stage system design.

The widest split is on the five tasks that demand both quality and efficiency. Claude Opus five point five scores ninety-one point nine and Claude Fable five point two ninety point five, while GPT six point one Sol drops to fifty-two point seven and the best open-weight model reaches thirty-one point two. Here, a speedup that hurts quality, or a good system that runs too slow, gets zero.

Across all six hundred fifty-eight runs, in Table 2, eighty-two point two percent produced a working system with a positive score. Only twenty-one point four percent reached fifty, and two point three percent got full credit.

Open-weight models scored zero more than three times as often as proprietary ones, twenty-five point eight percent versus seven point one. The most common cause of a zero was missing a quality threshold or baseline.

The authors also read through agent trajectories to see why runs failed. They took the three worst runs from each configuration, forty-two in all, and found four recurring bottlenecks.

One: defaulting to a standard design instead of fitting it to the task. One task asks for at most ten supporting pages, scored by F1, and for two hundred ninety-nine of its five hundred fifteen test questions one page is enough. DeepSeek V four point one Flash returned ten pages on almost every query, which cut precision to ten percent on the single-page questions. Rescoring its own rankings with only the top page lifts F1 from zero point two four three to zero point five seven eight.

Two: trading quality against speed and losing. On a vector search task, Kimi K three found all ten true neighbors for every test query, but every query blew the fifteen millisecond limit, so it scored zero. The other way round, GPT six point one Sol sped up another task eighteen point seven times, but its ranking quality of zero point eight eight seven six missed the zero point eight nine floor, and that was zero too.

Three: not acting on validation results. On that same task, Kimi K three had measured twenty-six milliseconds just to scan an unfiltered query, over the limit, yet it moved on to optimizing other queries. At test time, all ten unfiltered queries ran over.

Four: overfitting the public data. On a biomedical graph retrieval task, the public set had only eight questions, and six agents got all of them right. On twenty new test questions, GPT six point one Sol got thirteen, and Step five Preview got none.

The difference was testing habits. Step five Preview built a parser around six fixed templates and tested only inside them. GPT six point one Sol wrote its own tests with new combinations of conditions, and fixed failures even after it was perfect on the public questions.

Then three judge models voted on how often each bottleneck appeared in four representative configurations, and number four was the most widespread, in forty point four to sixty-six percent of runs.

### Comparison

There's no new algorithm here, so the comparison is with human-designed reference methods. Twenty-six tasks build a reference anchor into the scoring formula, and the top five proprietary configurations beat it on eighty-eight point five to a hundred percent of them, while open-weight models do so on forty-two point three to sixty-nine point two percent. But just matching an anchor is worth only eleven point seven points on average.

Some cases show an agent beating a published method. On an embedding training task, Claude Opus five point five came up with its own way to build contrastive training pairs and scored zero point one two zero two, above the reference method FollowIR-7B at zero point one zero six five.

And the opposite. On another task, GLM five point three evaluated on the very data it had trained on and logged zero point nine two eight three. The real test gave zero point eight six seven four, below the reference's zero point eight eight six three.

My read is that the value here isn't the ranking. It's that engineering where quality has to be traded against cost has become a reproducible, cheat-resistant exam. The leader scores just over fifty, so handing search systems to an agent and walking away is still a long way off.

### Limitations

The paper has no limitations section, so these come from the main text and appendix. First, each configuration ran each task once. The authors give bootstrap confidence intervals, but single-run randomness remains.

Second, the GPT models all ran in Codex and every other model in Claude Code, and the paper never swaps the harness for the same model.

Third, the tasks use different scoring rules, and the authors note that cross-task averages reflect both task difficulty and rubric strictness. Re-ranking with five alternative normalizations gave a closely matching order.

Fourth, the bottleneck counts rest on a vote by three judge models over four representative configurations, and the in-depth diagnosis covers only the forty-two lowest-scoring runs.

### Future work

The authors frame the four bottlenecks as directions for better coding agents. The benchmark data and evaluation toolkit are public, and they invite the community to contribute tasks.

My read is that bottleneck four deserves the most attention from people building agents. Passing every public test doesn't mean the system works, and whether an agent writes harder tests for itself may separate strong agents from weak ones better than whether it can write the code.

My read is also that pairing GPT with Codex and everyone else with Claude Code mixes up what the model contributes and what the harness contributes. Open-weight models in a harness tuned for them might score differently, and the paper doesn't test that.

That's today's Daily Frontier Papers. The paper is linked in the description.

