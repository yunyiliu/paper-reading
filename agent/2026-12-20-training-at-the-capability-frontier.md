# Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

**让Agent的表现决定练什么**

- 论文 Paper: [arXiv 2612.28290](https://arxiv.org/abs/2612.28290)
- 单位 Affiliation: 佐治亚理工学院、Google Cloud AI、Google Research
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-20
- 视频 Videos: [YouTube 中文](https://youtu.be/vTc1XmDFQBc) · [YouTube English](https://youtu.be/TENNzBzHa7o) · [B站](https://www.bilibili.com/video/BV1rrUWzGEeZ)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇佐治亚理工学院和谷歌的论文，讲的是怎么让搜索 Agent 在自己的能力边界上训练。

他们从 Qwen3.5-35B-A3B 出发，训练出一个叫 Cirrus-Search-35B 的搜索 Agent，核心思路是，让 Agent 自己的搜索尝试，来决定它下一轮练哪些题。

先说结果，论文报告，在联网搜索的 BrowseComp 基准上，它的准确率是 85.6%，底座模型是 61.0%。两个搜索 Agent 加一个验证者的多 Agent 配置，能到 89.1%。

### 问题

先说背景。搜索 Agent 要回答的问题，常常超出模型自己的知识，它得一页页去查，上一步的结果决定下一步查什么。

作者说，训练这样的 Agent 有三个难点。第一是环境，在真实网络上反复搜索，API 费用越积越多，延迟和并发限制也会卡住训练。论文估算，五万条轨迹、每条两百步，光搜索 API 就要超过一万美元。

第二是题目。每道题要有能验证的答案，又得逼当前的 Agent 查很久。可题目常常藏着捷径，查几次就能猜中。而且 Agent 变强以后，难题会变简单，就没什么可学了。

第三是长搜索本身。同一道题，有的尝试很短，有的特别长，一次更新可能要等最慢的那条。还有，靠一条线索碰巧猜对也拿满分，Agent 会学会看到第一个像样的答案就停。

### 以前的方法

以前的工作各有尝试。环境方面，有的用合成文章搭一个搜索库，有的索引大规模网页快照。

出题方面，MiroThinker 改写泄露答案的线索，FORT 用搜索 Agent 试做，再修改太好找的线索。REDSearcher 发现题目有第二个答案，就直接丢掉。

训练方面，Search-R1 只看最终答案对不对，Search Self-play 让同一个模型既出题又做题。

这篇的区别是，两套出题流程分别服务训练的不同阶段，而且用更新后的 Agent 自己的搜索尝试，来挑选和修改下一轮的题。

### 核心想法

核心想法就是这张图，一个自我改进的循环。出题、验证，放进训练池，训练出新的 Agent，再让新 Agent 去做候选题。

对它仍然难的题留下，暴露出捷径或歧义的题拿去修改。这样题目始终贴着 Agent 当前的能力边界。

另一个关键想法是，出题用的证据，同时当作训练时的打分清单，不只看答案对不对，还看理由讲没讲全。

### 方法

第一步，搭本地搜索环境。语料是 FineWeb 网页加英文维基百科，大约 6.45 亿个文档，部署下来大约 5 TB。

Agent 只有两个工具，search 和 visit。搜索用三个 BM25 关键词索引，分别查标题、全文和段落，融合排名后，再让大模型结合 Agent 当前的思路重排。访问页面时，另一个大模型按 Agent 说的目标抽出相关证据。

本地和真实搜索像不像。在 3923 条留出的查询上，本地前十条结果找回了真实搜索里 73.9% 的关键页面，只用全文 BM25 是 67.1%。摘要质量的盲评里，不算平局，本地版胜出 48.5%。

第二步，出题。从维基百科的超链接出发，用大模型把链接附近的句子抽成主语、关系、宾语这样的事实，连成证据图。比如，建筑师 George Edwards 设计了 Fulham 市政厅。

然后选一个被多条路径指向的实体当答案，从不同起点各取一条证据链，拼成一道多跳题。中间的实体只间接描述，免得 Agent 跳步。

有了证据图，就进入两套出题循环，就是这张图。

第一套是高吞吐循环。生成器一次写几道草稿，自动筛掉说出答案的，和简单 BM25 一搜就能找到答案的。大模型评审排序后，只把第一名交给只看得到题目的盲解者做一次。

工具调用很少就答出来，说明太简单，打回修改，查了很久才答对，就收下。附录给的门槛是 50 次工具调用。

第二套是验证引导循环，更慢也更严。图验证器让几个大模型分别检查每条线索有没有原文支持。搜索验证器拿着标准答案去搜，看有没有线索被违反，再找有没有第二个答案。最后还有盲解和终审。

同样算力下，高吞吐循环每小时产出的合格题，大约是验证引导循环的十倍。但盲评题目质量时，一个前沿大模型在 94.1% 的配对里更喜欢验证引导的版本。

所以分工是，监督微调，也就是 SFT，需要大量示范，用高吞吐的题。强化学习里一道有毛病的题会把 Agent 教坏，所以用验证过的难题。

SFT 阶段，老师模型对每道题跑几遍，只留答对的轨迹。犯了错又改回来的轨迹特别有价值，错的那一步留在历史里，但不算进损失。

上下文快满时，环境让 Agent 写一份进度笔记，在新的上下文里接着查，这叫上下文压缩。

第三步，强化学习，奖励是关键设计。每道题有一份私密清单，列出证明答案需要的事实，Agent 看不到。

最终报告漏掉清单里多少条，记一个比例。压缩笔记丢掉多少已经能查到的事实，再记一个比例。

作者发现，把这三个分数直接加权相加，Agent 会把两个辅助分刷上去，准确率却不涨。

所以最终奖励是这个式子，用答案对错把关。答错一律零分，答对的才按漏掉和丢掉的事实扣分。两个扣分系数是 0.2 和 0.1。

两个系数之和小于二分之一，保证答对和答错的最小差距，大于两个答对之间的最大差距，答案对错始终第一。

还有异步训练。同一道题的几次尝试凑齐就算一组，先拿完成的组更新，不等最慢的搜索。太旧的策略生成的 token，不参与训练。

### 实验和效果

实验设置。底座是 Qwen3.5-35B-A3B，先 SFT，再两轮强化学习。第一轮之后，用新 Agent 重做没解出的题，再从新的证据图出新题，练第二轮。

作者内部评测集的结果在这张图。底座 17.5%，SFT 之后 46.8%，第一轮强化学习之后 69.6%，重新出题再练之后 73.1%，第二轮多了 3.5 个百分点。

第二轮题目难了很多，训练中提升最多的是笔记保留事实的比例，大约 6.5 个百分点。发生过压缩的轨迹里，平均压缩次数从 2.2 次涨到 4.6 次。

公开基准上，固定语料的 BrowseComp-Plus，它只用 BM25 检索，准确率 95.54%，略高于公开排行榜第一名的 95.18%。

联网搜索的结果在表 2，只和 35B 及以下的模型比。BrowseComp 从 61.0% 提到 85.6%，HLE，也就是 Humanity's Last Exam 的纯文本子集，从 47.4% 提到 55.4%，两项都高于表里所有基线。

DeepSearchQA 是 88.0，排第三，WideSearch 是 79.5，排第二，分别落后 XYZ-Aquila-mini 1.5 和 1.3 个点。

多 Agent 配置用同一个模型，两个搜索者各自去查，一个验证者比较答案和证据，三项分数是 BrowseComp 89.1%，HLE 59.4%，DeepSearchQA 90.9%。

值得记住的是，所有后训练都在本地环境完成，评测时直接换成真实网络，没有再适配。

### 和以前方法的对比

和前沿大模型比，看开头这张图。BrowseComp 上，GPT-6 Astra 91.5%，Kimi K3 91.2%，Claude Opus 5 90.8%，多 Agent 版的 89.1% 离它们不远，单 Agent 版的 85.6% 还有距离。

要注意，表 2 里不少系统的分数，取自已经公开的报告，不是作者在同一设置下重跑的。

我的判断是，图 1 的 HLE 那一栏要打折扣。附录表 8 标明，不少前沿模型用的是 HLE 完整题集，Cirrus 用的是纯文本子集，两边不完全可比。

我的判断是，这篇最有价值的，是把出题、验题和打分绑在同一张证据图上，一份清单同时管了最终报告和压缩笔记。

### 局限

第一，它只合成了单答案的题，作者认为这可能是它在 DeepSearchQA 和 WideSearch 上落后的原因，这两个基准有要找出所有符合条件项目的题。

第二是语言。WideSearch 一半是中文题，训练数据里却没有中文搜索任务，中文题的 item F1 是 74.55%，英文题是 84.52%。

第三，本地环境只是近似。真实搜索的关键页面，约四分之一不在本地前十条里。另外，出题里不用搜索的大模型模块，和建清单、判答案、打分，用的都是 Qwen3.8-27B，论文没有单独报告这些判断的准确率。

第四，第二轮多了 3.5 个百分点，但同时换了题，每题的尝试次数也从 4 次加到 8 次，论文没有消融实验，拆出重新出题这一步单独贡献多少。

### 未来方向

作者提到的方向，是把出题扩展到多答案问题和更多语言，认为这能继续提高这两个基准上的表现。

我的判断是，这套思路不限于搜索，只要答案能拆成一份事实清单，就能让 Agent 自己的表现决定下一轮练什么。

我的判断是，也要看清差距，单 Agent 在 BrowseComp 上离最强的前沿模型还差大约 6 个点，多 Agent 版本是靠一次跑三个 Agent 才追近的。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Georgia Tech and Google, and it's about training a search agent right at the edge of what it can currently do.

The team starts from Qwen3.5-35B-A3B and trains a search agent called Cirrus-Search-35B. The core move: the agent's own search attempts decide which questions it trains on next.

The headline number first. On BrowseComp with live web search, the paper reports eighty-five point six percent accuracy, up from sixty-one for the base model. A multi-agent setup, two searchers plus a verifier, reaches eighty-nine point one.

### Problem

Some background. A search agent answers questions beyond what the model already knows, so it digs through page after page, and each result decides what it looks up next.

The authors name three obstacles. First, the environment: searching the live web over and over racks up API fees, and latency and concurrency limits stall training. Their estimate is that fifty thousand rollouts of two hundred steps each would cost over ten thousand dollars in search API fees alone.

Second, the questions. Each needs a verifiable answer, yet has to force the current agent into a long search. Questions often hide shortcuts, so a few queries are enough. And as the agent improves, hard questions turn easy and stop teaching anything.

Third, long searches. One attempt can be short and another very long, so an update may wait on the slowest one. And if a lucky guess off a single clue earns full credit, the agent learns to stop at the first plausible answer.

### Prior work

Earlier work has chipped away at each of these. For environments, some build a search collection of synthetic articles, others index large web snapshots.

For question writing, MiroThinker rewrites clues that give the answer away, and FORT has a search agent attempt drafts and revises clues that make the answer too easy. REDSearcher throws a question out when a solver finds a second valid answer.

For training, Search-R1 rewards only a correct final answer, and Search Self-play has one model both pose and solve questions.

What's different here: two question pipelines serve different stages of training, and the updated agent's own attempts pick and revise the next round's questions.

### Key idea

The core idea is this figure, a self-improvement loop. Write and verify questions, add them to a training pool, train a new agent, then let it attempt the candidates.

Questions it still finds hard stay in, and ones that expose a shortcut or ambiguity get revised. That keeps training right at the agent's capability frontier.

The second idea: the evidence used to write each question doubles as a grading checklist, so the agent is judged not just on the answer but on whether it justified it.

### Method

Step one is a local search environment. FineWeb pages plus English Wikipedia, about six hundred forty-five million documents, roughly five terabytes deployed.

The agent has two tools, search and visit. Search runs three BM25 keyword indexes over titles, full pages and passages, fuses the rankings, and a language model re-ranks using the agent's current reasoning. For visit, a second model pulls out the evidence the agent asked for.

How close is it to the real web? On three thousand nine hundred twenty-three held-out queries, the local top ten recovered seventy-three point nine percent of live search's key pages, versus sixty-seven point one for full-page BM25 alone. In a blind snippet comparison, the local snippet won forty-eight point five percent of non-tied pairs, essentially a draw.

Step two is writing questions. A language model turns the sentences around Wikipedia links into subject, relation, object facts, forming an evidence graph. For example, the architect George Edwards designed Fulham Town Hall.

An entity that several paths point to becomes the answer, and chains from different starting points are combined into one multi-hop question. Entities along the way are only described indirectly, so the agent can't skip steps.

From there, questions go through two synthesis loops, shown here.

The first is the high-throughput loop. A generator writes several drafts, and an automatic screen drops any that state the answer or give it up to a simple BM25 search. A critic model ranks the rest, and only the top draft goes to a blind solver that sees nothing but the question.

Solved with few tool calls, it's too easy and gets revised; solved after a long search, it's accepted. The appendix sets that line at fifty tool calls.

The second is the verification-guided loop, slower and stricter. A graph verifier has several models independently check each clue against its source. A search verifier takes the reference answer, looks for any clue it violates, then for a second answer that fits every clue. Blind solving and a final audit come last.

With the same compute, the high-throughput loop produced roughly ten times as many accepted questions per hour. But in a blind quality comparison, a frontier-scale model preferred the verification-guided versions in ninety-four point one percent of pairs.

So supervised fine-tuning, or SFT, which needs lots of demonstrations, uses high-throughput questions. In reinforcement learning one flawed question teaches bad habits, so RL gets the verified, harder ones.

For SFT, a teacher attempts each question several times, and only correct trajectories are kept. Ones where the teacher erred and recovered are especially useful: the wrong step stays in the history but is masked from the loss.

When the context is nearly full, the environment asks the agent to write progress notes and continue in a fresh context. That's context compaction.

Step three is reinforcement learning, and the reward is the key design. Each question has a private checklist of the facts needed to justify its answer, hidden from the agent.

One score is the share of checklist claims the final report misses. Another is the share of established claims the compaction notes drop.

The authors found that simply adding these to the answer reward with weights let the agent raise the side scores without getting more answers right.

So the final reward is this formula, gated on correctness. A wrong answer scores zero, and only correct answers lose points for missed or dropped claims. The two penalty weights are zero point two and zero point one.

Their sum stays below one half, so the smallest gap between a right and a wrong answer exceeds the largest gap between two right answers, and correctness always comes first.

Training is also asynchronous. Once all attempts on a question finish, that group is used for an update without waiting on the slowest search, and tokens from a policy too many versions old are left out of training.

### Results

The setup. Qwen3.5-35B-A3B gets SFT, then two RL rounds. After round one, the updated agent revisits unsolved questions, new ones are written from additional evidence graphs, and round two trains on those.

On the authors' internal evaluation set, shown here, the base model scores seventeen point five percent, SFT forty-six point eight, the first RL round sixty-nine point six, and after the new agent guided a fresh round of questions, seventy-three point one, three point five points more.

With round two's much harder questions, the biggest training gain was in claims retained across notes, about six point five percentage points. Among trajectories that compacted, average compactions rose from two point two to four point six.

On fixed-corpus BrowseComp-Plus, using only BM25, it scores ninety-five point five four percent, just above the top public leaderboard entry at ninety-five point one eight.

Live web results are in Table 2, against models of thirty-five billion parameters or fewer. BrowseComp goes from sixty-one to eighty-five point six, and HLE, Humanity's Last Exam, text-only split, from forty-seven point four to fifty-five point four, both above every listed baseline.

It scores eighty-eight on DeepSearchQA, third, and seventy-nine point five on WideSearch, second, trailing XYZ-Aquila-mini by one point five and one point three points.

The multi-agent setup runs the same model as two independent searchers and a verifier comparing their answers and evidence, scoring eighty-nine point one on BrowseComp, fifty-nine point four on HLE, and ninety point nine on DeepSearchQA.

Worth remembering: all post-training happened in the local environment, and the agent went to the live web with no further adaptation.

### Comparison

Against frontier models, back to the opening figure. On BrowseComp, GPT-6 Astra scores ninety-one point five, Kimi K3 ninety-one point two, Claude Opus 5 ninety point eight. The multi-agent version at eighty-nine point one is close, the single agent at eighty-five point six less so.

Keep in mind that many other scores in Table 2 are taken from published reports, not rerun under one shared setup.

My read is that the HLE column in Figure 1 deserves a discount. Appendix Table 8 marks many frontier HLE scores as full-set, while Cirrus uses the text-only split, so they aren't directly comparable.

My read is that the most valuable part is tying question writing, verification and grading to one evidence graph, with one checklist covering both final reports and compaction notes.

### Limitations

First, only single-answer questions were synthesized, which the authors suggest may explain the gaps on DeepSearchQA and WideSearch, since both include tasks asking for every item that fits.

Second, language. Half of WideSearch is Chinese, but training had no Chinese search tasks, and item F1 is seventy-four point five five percent on Chinese questions versus eighty-four point five two on English.

Third, the local environment is an approximation. About a quarter of live search's key pages weren't in the local top ten. Also, the non-search model modules in question writing, plus checklist building, answer judging and grading, all use Qwen3.8-27B, and the paper doesn't separately report how accurate those judgments are.

Fourth, round two added three point five points, but it also changed the questions and doubled attempts per question from four to eight, and no ablation isolates what the re-synthesis itself contributed.

### Future work

The authors point to extending synthesis to multi-answer questions and more languages, which they expect would help on those two benchmarks.

My read is that the recipe isn't limited to search: any task whose answer breaks into a checklist of facts could let the agent's own performance decide what it practices next.

My read is also that the gap is real. The single agent is about six points behind the strongest frontier models on BrowseComp, and the multi-agent version closes in by running three agents at once.

That's today's Daily Frontier Papers. The paper is linked in the description.

