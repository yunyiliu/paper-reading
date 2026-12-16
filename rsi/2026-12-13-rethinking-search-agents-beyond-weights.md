# Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement

**模型一点不改框架自己进化**

- 论文 Paper: [arXiv 2612.15230](https://arxiv.org/abs/2612.15230)
- 单位 Affiliation: KlingAI Research
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-13
- 视频 Videos: —

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 KlingAI Research 的论文，题目是，重新思考搜索 Agent，权重之外，用递归自我改进来进化 harness。

RSI，也就是递归自我改进，指的是 AI 系统改进自己，再把改进后的版本当成下一轮的起点。这篇论文里，模型权重一点不动，被一轮轮改写的，是包在模型外面的 harness。

### 问题

harness 是什么。论文的定义是，包在模型外面的运行框架，包括提示词、工具接口、上下文管理、运行控制等等。搜索 Agent 每一步看到的上下文，都是 harness 给的。

所以同一个模型，换个 harness，结果可能差很多。论文引用的例子是，在 BrowseComp-Plus 上只换检索接口，准确率变化超过 14 个百分点，在 SWE-bench 上改上下文管理，平均通过率从 28% 提到 49%。

问题是，现在的 harness 大多靠人手工设计、凭经验调，成本高，换个模型就不太好用。

### 以前的方法

于是有了 Harness RSI。让一个大模型当优化器，看执行轨迹和评测反馈，找出错在哪，再改写 harness，权重不变，改完的版本就是下一轮的起点。每一轮都是三步，验证、归因、编辑。

这些方法主要在代码、数学这类有确定性判分的任务上验证过。放到开放网络搜索上，作者发现，三步全都会坏。这张图就是这三种失败。

第一，验证失败。检索工具挂了，模型可能会退回去用自己记住的知识接着答，不报错。报告又靠大模型裁判打分，同一份报告，换个裁判，甚至同一个裁判再打一次，分数都可能不同。优化器分不清是真进步还是噪声。

第二，归因失败。搜了很久、答案很差，这一个症状，可能来自工具超时，可能是网页提取被截断，也可能是上下文压缩丢了早期证据。按模块划分的 harness 没有先后顺序，不知道从哪查起。

第三，编辑失败。凭直觉的改动，效果很难预料。比如把上下文窗口调大，多出的空间大多被低价值的网页文字占掉，分数几乎不变。图里几个直觉式的改动，分数要么下降，要么基本不变，而一条要求先搜索的四行修改，提高了 8.02 分。

### 核心想法

作者的答案叫 SearchEvo，核心有两条。第一，把 harness 拆成七层，能改的和不能改的物理隔开。第二，只在练习集上进化，每轮只改一层，再用一个三态闸门决定留不留。

作者称，这是第一个面向开放网络搜索的、测试时的 harness 递归自我改进框架。测试时，意思是不训练模型，只改外面的框架。

### 方法

先看七层结构，这张图是整体框架。最底下三层是锁定的评测层，优化器碰不到。

沙箱，每个任务在新容器里跑，不能直接上网，请求都要走经过审计的工具。网关，代理所有搜索和抓取，用黑名单防止答案泄露，关掉跨运行缓存，记录上游错误。裁判，版本固定，没有输出、空输出或超时，一律记零分。

上面四层是可以进化的执行层。L4 检索工具，管怎么搜、怎么抓网页、怎么处理内容。L3 证据记忆，管证据在长轨迹里怎么保住，比如外部笔记和上下文压缩。L2 循环控制，管调用预算、输出检查，以及要不要跑多轮。L1 研究规划，就是系统指令，管任务怎么拆、写作和引用的标准。

为什么排顺序。证据是从下往上流的，下层出问题会传到上层，反过来不会。所以诊断要从下往上查。

再看进化循环。负责的是一个叫 Evolver 的外部大模型优化器，和被优化的搜索模型分开。每轮四步，诊断、编辑、运行、闸门。

诊断，先确认评测层没有基础设施故障，再按 L4 到 L1 的顺序，看不依赖裁判打分的行为信号，找出最底下那个明显出问题的层。

编辑有三个约束。每次主要只改一层。改之前先写下哪个信号、哪个指标应该变好，而不是看完分数再找理由。改动必须通用，不能出现基准名字、练习题的话题或具体例子。

运行和闸门。新版本在练习集上跑一遍，逐题和当前版本比。基础设施出故障，就作废重跑。分数明显提高，或者持平、但预期的改进确实出现了，就接受。其他情况拒绝、回滚。结果都记进一本进化账本。

还有一个升级机制。如果在 L1 和 L3 这种以提示词为主的层上连续被拒，到了上限，下一轮就改去写 L2 的可执行代码，比如加一个有上限的多轮核查循环。

最关键的隔离，是 25% 和 75% 的切分。进化只用 25% 的练习集，剩下 75% 是封存的盲测集，最后只测一次，结果不会回流。

### 实验和效果

实验用三个冻结的模型，5520 亿参数的 MoE 模型 DeepSeek-V4.1-Flash-1017，中等规模的 Qwen3.8-27B，和小模型 Qwen3.5-9B。

四个基准。DRACO 和 ResearchRubrics 写研究报告，按细则打分。BrowseComp100 是从 BrowseComp 抽的 100 道短答题，WideSearch 是 200 个填表格的搜索任务。DRACO 和 BrowseComp100 是域内，拿大约四分之一当练习集，另外两个是域外。

对手是六个开源 harness，Codex、Claude Code、Pi、DSH 这四个通用 Agent 命令行工具，加上 Agents-A1 和 MiroFlow 1.7 两个专门框架。

先看进化过程，这张图。只在 DRACO 的 25 道练习题上进化，三个模型在 DRACO 盲测集上每一步都在涨。DeepSeek 从 66.2 到 77.2，27B 从 61.1 到 72.7，9B 从 37.2 到 53.1，涨了 15.9 分。

把每一步的 harness 原样拿到进化时没用过的 ResearchRubrics，在 76 道盲测题上也是一路上涨，三个模型分别涨了 12.6、11.7 和 15.9 分。

主表是表 1，统一用 DeepSeek-V4.1-Flash-1017 当裁判。SearchEvo 在三个模型、每一列都是第一。

DeepSeek 上，DRACO 总分 77.69，ResearchRubrics 74.57，比最强的外部 harness 分别高 5.55 和 6.28 分。BrowseComp100 准确率 92%。

最值得说的是 27B。进化后的 Qwen3.8-27B，DRACO 74.12，ResearchRubrics 70.51，两项都超过了六个外部 harness 配 5520 亿参数模型的成绩。同一个 27B 模型上，BrowseComp100 准确率也从外部 harness 里最好的 56% 提到 73%。

效率也更好，这张图。DeepSeek 上，四个基准都超过六个基线，工具调用少了 2.4 到 6.1 倍。9B 上，工具调用最多少了 6.9 倍。

成本方面，按公开 API 价格估算，DeepSeek 在 WideSearch 上的端到端成本降了 57%，Item F1 还提高了 7.7 个百分点。

还有一个从零开始的案例，这张图。Qwen3.5-9B 从一个 11 行的最简提示词起步，八次候选修改，接受四次，回滚四次。

第一步，发现引用差是因为网页被截断，加了按目标提取网页的工具。第二步，发现数字和网址在写作前丢了，加了逐字记录事实和来源的证据账本。第三步，加了 25000 字符的最低长度，深度上去了，准确性却下降，于是退回，只保留综合分析的要求。最后，几次提示词修改都没用，系统转向执行控制，先写草稿，再做 3 到 6 次核查搜索。

最终，在 75 道封存的 DRACO 盲测题上提高 8.73 分，零样本迁移到 ResearchRubrics 的 101 道题，提高 4.29 分。

### 和以前方法的对比

和前沿模型比，作者让 DeepSeek 加 SearchEvo 不限步数进化，两个写报告的基准改用 Opus 5 当裁判，和公开报告里的分数比。ResearchRubrics 82.4，高于图里最强的 LongCat 2.5 的 81.0。DRACO 86.4，高于 ERNIE 5.5 的 84.9，但低于 Hunyuan 4 的 90.7。完整的 BrowseComp 上，准确率 88.3%。

要注意，这些对手的分数来自各自的技术报告和官方发布，不是同一套环境跑的。作者也说明，外部系统不公开逐题结果，只能比整体指标。

和以前的 Harness RSI 方法，论文没有做直接的实验对比，对手都是现成的 harness。区别在设计上，评测锁死，执行层分层排序，每次改一层，加三态闸门。

我的判断是，这篇最有价值的，是把自我改进循环里最容易出问题的评测环节单独锁死了。优化器改不了沙箱、网关和裁判，盲测集又不回流，分数上涨更可信。

我的判断是，也有几处要打折扣。主表的裁判 DeepSeek-V4.1-Flash-1017，本身也是被测模型之一。盲测集不大，DRACO 75 道题，BrowseComp100 只有 77 道。论文也没说 Evolver 用的是哪个模型，没有报告进化本身的花费。

### 局限

作者写了三条局限。第一，目前只做了文字的网络搜索和研究综述，多模态浏览、图形界面操作、多 Agent 协作还没做。

第二，互联网一直在变，harness 可能需要持续或定期重新适配。

第三，为了单独看 harness 的作用，模型权重是故意冻结的。

作者也提到风险，更强的网络 Agent 可能给网站带来过多自动流量，放大不准确或过时的信息，也可能被用来大规模未经授权地抓数据。他们建议配上访问控制、保守限速和透明的来源标注。

### 未来方向

未来方向，作者认为可以把 SearchEvo 和强化学习或后训练结合，让模型参数和框架一起进化。

我的判断是，这对做 Agent 的人很实际。只改 harness，27B 模型就在两个报告基准上超过了配现成框架的 5520 亿参数模型，说明很多团队的瓶颈可能不在模型，而在外面这层框架。接下来值得看的，是这种锁定评测的思路，能不能用到判分更模糊的任务上。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from KlingAI Research, and the title makes a bet: rethinking search agents beyond weights, by evolving the harness through recursive self-improvement.

RSI, or recursive self-improvement, means an AI system improves itself and uses the improved version as the starting point for the next round. Here the model's weights never change. What gets rewritten, round after round, is the harness around the model.

### Problem

So what's a harness? The paper defines it as the runtime framework around the model: prompts, tool interfaces, context management, runtime control and so on. Everything a search agent sees at each step comes through the harness.

So the same model in a different harness can behave very differently. In two examples the paper cites from other work, changing only the retrieval interface on BrowseComp-Plus moves accuracy by more than fourteen percentage points, and changing context management on SWE-bench lifts mean pass rates from twenty-eight to forty-nine percent.

The trouble is that most harnesses are still built by hand and tuned by trial and error. That's expensive, and a harness tuned for one model often transfers poorly to another.

### Prior work

Enter Harness RSI. A language model acts as the optimizer: it reads execution traces and evaluation feedback, works out what went wrong, and rewrites the harness, with weights held fixed. Each revised harness seeds the next iteration, and every round has the same three stages: verify, attribute, edit.

The catch is that these methods were mostly validated on tasks with deterministic checkers, like coding and math. Move them to the open web, and the authors find all three stages break. This figure shows how.

First, verification fails. When a search tool silently breaks, the model can fall back on what it memorized and keep answering, with no error raised. Reports are graded by language-model judges, and the same report can score differently with a different judge, or even with the same judge on a second pass. The optimizer can't tell a real gain from noise.

Second, attribution fails. A long search ending in a weak answer is one symptom with many possible causes: tool timeouts, pages truncated during extraction, or context compaction that threw away early evidence. A harness split into software modules has no causal order, so there's no obvious place to start looking.

Third, editing fails. Intuitive changes have unpredictable effects. Give the agent a bigger context window, for example, and the extra room fills up with low-value web text, so the score barely moves. In the figure, several intuitive edits lose points or cancel out, while one targeted four-line fix telling the agent to search first gains eight point zero two points.

### Key idea

The authors' answer is SearchEvo, built on two ideas. First, split the harness into seven layers and physically separate what may change from what may not. Second, evolve only on a practice set, change one layer per round, and let a three-state gate decide whether each change stays.

The authors claim it's the first test-time harness recursive self-improvement framework for open-web search. Test-time means no model training, only changes to the framework around it.

### Method

Start with the seven layers in this overview figure. At the bottom sit three locked evaluation layers the optimizer can't touch.

The sandbox runs each task in a fresh container with no direct internet, so every request goes through audited tools. The gateway proxies all search and fetch traffic, blocks sources that could leak answers, disables caching across runs and logs upstream errors. The judge is version-pinned, and missing, empty or timed-out outputs score zero.

Above them are four evolvable execution layers. L4, retrieval tools, covers searching, fetching and processing pages. L3, evidence memory, keeps evidence alive over long runs, with external notes and context compaction. L2, loop control, handles call budgets, output checks and whether to run more than one pass. L1, research planning, is the system instructions: how to break down the task, and standards for writing and citation.

Why the order? Evidence flows upward, so a defect low down spreads to the layers above, but not the other way round. So diagnosis starts at the bottom.

Now the loop. It's run by Evolver, an outer language-model optimizer, separate from the search model being improved. Each round has four steps: diagnose, edit, run, gate.

Diagnosis first confirms the locked layers had no infrastructure faults. Then it walks up from L4 to L1, reading behavioral signals that don't depend on the judge, and picks the lowest layer that is clearly failing.

Editing has three rules. Each edit targets one primary layer. Before running it, Evolver writes down which signal and which metric should improve, rather than explaining the edit after seeing the score. And every edit must stay general, with no benchmark names, practice-set topics or specific examples.

Then run and gate. The candidate runs on the practice set and is compared task by task with the current harness. If the infrastructure failed, the run is invalidated and repeated. If the score clearly improves, or holds while the predicted improvement shows up, it's accepted. Anything else is rolled back, and every outcome goes into an evolution ledger.

There's also an escalation rule. If edits to the prompt-heavy layers, L1 and L3, keep getting rejected up to a stall limit, the next round writes executable code in L2 instead, for example a bounded multi-pass verification loop.

The most important wall is the practice-test split. Evolution sees only twenty-five percent of the tasks, and the other seventy-five percent are a sealed blind test, evaluated once at the end, with nothing flowing back.

### Results

The setup uses three frozen models: DeepSeek-V4.1-Flash-1017, a five-hundred-fifty-two-billion-parameter mixture-of-experts model, the mid-size Qwen3.8 27B, and the compact Qwen3.5 9B.

There are four benchmarks. DRACO and ResearchRubrics ask for research reports graded against rubrics. BrowseComp100 is one hundred short-answer questions sampled from BrowseComp, and WideSearch is two hundred table-filling search tasks. DRACO and BrowseComp100 are in-domain, with about a quarter used for practice, and the other two are out-of-domain.

The baselines are six open-source harnesses: four general agent command-line tools, Codex, Claude Code, Pi and DSH, plus two specialized frameworks, Agents-A1 and MiroFlow 1.7.

First, the evolution curve in this figure. Evolution uses only the twenty-five DRACO practice tasks, and on the DRACO blind test all three models improve at every step. DeepSeek goes from sixty-six point two to seventy-seven point two, the 27B model from sixty-one point one to seventy-two point seven, and the 9B model from thirty-seven point two to fifty-three point one, a gain of fifteen point nine.

Carry each step's harness unchanged to ResearchRubrics, which evolution never saw, and on its seventy-six blind-test tasks the scores also climb, by twelve point six, eleven point seven and fifteen point nine points.

The main comparison is Table 1, with every run graded by the same judge, DeepSeek-V4.1-Flash-1017. SearchEvo comes first in every column for all three models.

On DeepSeek, it scores seventy-seven point six nine on DRACO and seventy-four point five seven on ResearchRubrics, five point five five and six point two eight points above the strongest external harness. It reaches ninety-two percent on BrowseComp100.

The standout is the 27B model. Evolved Qwen3.8 27B scores seventy-four point one two on DRACO and seventy point five one on ResearchRubrics, beating all six external harnesses running the five-hundred-fifty-two-billion-parameter model on both. On the same 27B model, BrowseComp100 accuracy rises from fifty-six percent, the best external harness, to seventy-three.

It's more efficient too, as this figure shows. On DeepSeek, it beats all six baselines on all four benchmarks with two point four to six point one times fewer tool calls. On the 9B model, calls fall by up to six point nine times.

On cost, estimated at public API list prices, DeepSeek's end-to-end cost on WideSearch drops fifty-seven percent while Item F1 rises seven point seven points.

There's also a from-scratch case study, in this figure. Qwen3.5 9B starts from an eleven-line minimal prompt, and of eight candidate edits, four are accepted and four rolled back.

First, poor citations are traced to truncated pages, and the system adds a goal-guided page extractor. Next, it finds numbers and URLs are lost before writing, and adds a ledger that stores facts verbatim with their sources. Then a twenty-five-thousand-character minimum length deepens the analysis but hurts accuracy, so the system reverts and keeps only the synthesis requirement. Finally, after several prompt edits fail, it switches to execution control: draft first, then run three to six targeted verification searches.

In the end it gains eight point seven three points on the seventy-five sealed DRACO blind-test tasks, and four point two nine points in zero-shot transfer to all one hundred and one ResearchRubrics tasks.

### Comparison

Against frontier models, the authors let SearchEvo on DeepSeek evolve without a step cap, switched the judge to Opus 5 for the two report benchmarks, and compared with published scores. On ResearchRubrics it reaches eighty-two point four, above the strongest result shown, LongCat 2.5 at eighty-one. On DRACO it reaches eighty-six point four, above ERNIE 5.5 at eighty-four point nine but below Hunyuan 4 at ninety point seven. On the full BrowseComp set, it scores eighty-eight point three percent.

Keep in mind those rival scores come from each system's own reports, not from runs in the same environment. The authors note that the other systems don't publish per-task results, so only overall metrics can be compared.

As for earlier Harness RSI methods, the paper doesn't test against them; every baseline is an existing harness. The differences are in the design: locked evaluation, ordered layers, one layer per edit, and the three-state gate.

My read is that the most valuable part isn't any single score. It's that the paper locks down the weakest link of any self-improvement loop, the evaluation. The optimizer can't touch the sandbox, gateway or judge, and the blind test never feeds back, which makes the gains more believable.

My read is also that some things deserve a discount. The main table's judge, DeepSeek-V4.1-Flash-1017, is also one of the models being tested. The blind test sets are small, seventy-five tasks on DRACO and seventy-seven on BrowseComp100. And the paper doesn't say which model Evolver is, or report what the evolution itself cost.

### Limitations

The authors list three limitations. First, the study covers text-based web search and research synthesis only, not multimodal browsing, graphical interfaces or multi-agent collaboration.

Second, the web keeps changing, so a harness may need continual or periodic re-adaptation.

Third, the weights are frozen on purpose, to isolate what the harness alone contributes.

They also flag risks. Stronger web agents could flood sites with automated traffic, amplify inaccurate or outdated information, or be misused for large-scale unauthorized data collection. They recommend access controls, conservative rate limits and transparent source provenance.

### Future work

Looking ahead, the authors suggest combining SearchEvo with reinforcement learning or post-training, so the model and the harness evolve together.

My read is that this is very practical for anyone building agents. Harness changes alone let a 27B model beat a five-hundred-fifty-two-billion-parameter model on off-the-shelf harnesses on two report benchmarks, which suggests many teams are bottlenecked by the framework, not the model. What I'd watch next is whether this locked-evaluation approach carries over to tasks where grading is even fuzzier.

That's today's Daily Frontier Papers. The paper is linked in the description.

