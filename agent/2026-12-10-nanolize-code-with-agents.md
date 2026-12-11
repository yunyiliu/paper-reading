# nanolize Code with Agents

**代码瘦身四成多测试全部通过**

- 论文 Paper: [arXiv 2612.10354](https://arxiv.org/abs/2612.10354)
- 单位 Affiliation: NVIDIA
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-10
- 视频 Videos: [YouTube 中文](https://youtu.be/dIEGOwiCXMo) · [YouTube English](https://youtu.be/tTzzAdvUXqc) · [B站](https://www.bilibili.com/video/BV1seCszuEXp)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇英伟达的论文，来自 NVIDIA Research，作者还来自 MIT 和香港大学，题目叫 nanolize Code with Agents。

它做的事情，一句话就能说清，让 Agent 把一个臃肿的代码仓库，从头重写成一个精简版，行为不变，代码量明显变少。

### 问题

先说问题。开源库用久了，会攒下很多可选功能、兼容层，还有到处散落的抽象。作者说，Agent 写代码，让这种膨胀长得更快了。

代码越臃肿，理解、修改、运行它的负担就越重。对编程 Agent 来说，就是直接多花 token，也就是多花钱。

作者还强调，单纯把代码压成更少的行，解决不了问题，真正需要的，是更清楚的模块结构，和更少的不必要依赖。

### 以前的方法

以前相关的做法有几类。修 bug 的 Agent，是在原文件上打补丁。软件瘦身，也叫 debloating，是根据执行轨迹或者生成的测试，剪掉用不到的代码。

还有一类是根据规格生成整个仓库，比如 Commit0，让 Agent 根据文档和能看到的测试，把函数体重新写出来。

论文用这张表把这些路线放在一起比。作者的看法是，原地修改，文件布局和老的抽象都还在，能缩的空间很小。而直接对着测试写代码，又容易走捷径。

### 核心想法

nanolize 的核心想法有两个。第一，不在原地改，而是在一个全新的空白工作区里，从头重建整个仓库。

重建依据的是一份行为规格，也就是调用方依赖的那些公开接口，应该表现出什么行为。

第二个想法，作者叫它防作弊，anti-hacking。写代码的一方和出测试的一方，中间隔一道防火墙。

出测试的一方，只在原仓库上加强、冻结测试，永远看不到新代码。写代码的一方，永远看不到测试文件。最后由确定性的验证程序，而不是模型，来判定过没过。

为什么要这么麻烦。因为如果 Agent 一边看测试一边写，最省事的办法不是真的简化，而是针对测试凑答案、削弱检查，或者干脆抄原来的代码。

### 方法

具体流程看这张总览图。一共四个角色。调度者叫 controller，决定下一步跑什么，但它不读源代码，也不判断检查结果。

另外三个是，写代码的 author，补测试的 test designer，还有 verifier。verifier 不是模型，是一段确定性的程序，负责跑检查、统计代码量、打包交付。

流程开始时，一个交互式的 host agent 先静态分析仓库的符号和调用关系，把功能整理成一棵树，叫能力图，再准备行为规格。用户在网页上看着这张图，勾选要保留哪些功能，基础功能和必需的依赖是锁定的。

接下来，两个阶段在防火墙两侧同时进行，一侧是冻结检查，另一侧是重写。

冻结检查这一侧，看这张图的左边。先把碰到内部函数的现有测试，改到公开接口上。然后在原仓库上反复跑，记录稳定的基线，把不稳定的测试筛掉。

然后是一个很巧的设计，叫 knock-out。在原仓库的一个隔离副本里，把某个选中的功能故意关掉，再跑相关测试。如果测试没发现功能坏了，说明测试不够，就要补新的公开接口测试，补的测试要稳定，还要能抓住这次 knock-out，才算数。

重写这一侧，author 在一个空的工作区里，照着行为规格写。规格固定了公开接口、类型签名、配置默认值、命令行参数和可观察的行为，内部文件布局和函数命名都放开。

因为文字规格不可能覆盖所有边界情况，author 可以只读参考原仓库相关功能的源代码，但禁止复制、导入或执行。另外，手工调优的 GPU 内核、数据表这类文件，可以列入白名单，原样保留。

防火墙具体挡住了三种作弊。第一，不能削弱检查，冻结的测试和基线只归 verifier 管，author 和调度者都改不了，也跳不过。

第二，不能伪造测试结果。测试在只读、默认断网的沙箱里跑，每次还会塞进两个隐藏的哨兵测试，一个必须通过，一个必须失败。如果该失败的那个通过了，或者哨兵不见了，这次运行直接作废。

第三，不能交付没测过的修改。每次验证通过，都绑定了文件内容的哈希，之后哪怕只是为了缩代码再改一点，也要整套重测。

验证失败时，verifier 只返回简短的失败摘要，比如错误类型、出错位置，测试文件本身依然看不到，author 据此修复。

### 实验和效果

实验覆盖 23 个开源仓库，七种编程语言，小到一个 TOML 解析器，大到 Detectron2，一个知名的大型计算机视觉框架。

第一组是受控对比，九个 Python 仓库，包括 requests、click、tqdm 和 Detectron2，要求保留全部公开功能。对照组叫 Goal mode，让单个 Agent 一口气自主简化到底，没有防火墙，也没有行为规格。两边用的是同一个模型，Claude Fable 5.2。

结果在表 1。nanolize 让九个仓库全部变小，按 token 算，代码量减少百分之三十六到百分之五十九点二，平均百分之四十五点三，715 个冻结的行为检查全部通过。

第二组是另外 14 个仓库，横跨七种语言，包括 C、C++、Rust 和 Go，其中七个只保留用户选的部分功能。

保留全部功能的，代码量减少百分之十九点八到百分之六十二。只保留部分功能的，减少得更多，比如 llama.cpp 减少百分之九十四点八，React 减少百分之八十五点六。要注意，这一类的减少量里，也包括直接丢掉的那些没选的功能。

14 个仓库平均减少百分之五十八点八，603 个检查全部通过，平均每个仓库花 168.78 美元，用时 3 小时 12 分钟。

那代码变短，Agent 真的更省吗。作者做了下游测试，看这张图。独立的出题者定好理解、诊断、修改、运行四类任务，让编程 Agent 用同样的模型和设置，在原版和精简版上反复做，只统计做对了的。

在 Detectron2 上，用精简版的时候，Agent 预测代码输出少用了百分之三十六点五的 token，把项目端到端跑起来，少用了百分之三十五点一。

论文还拆开看了重写后的代码。比如 Go 语言的 uuid 库，16 个零散的文件合成了 6 个模块，92 个公开导出一个不少。llm-awq 里一段 378 行、三处复制粘贴的注意力代码，变成了 18 行。

### 和以前方法的对比

正面对比，看表 1 里的 Goal mode。它平均只减少百分之三十八点五，比 nanolize 少。九个仓库里有四个没通过全部检查，总共 722 个检查，过了 703 个。

成本差得更明显。nanolize 平均每个仓库花 126.86 美元，用时 1 小时 15 分钟。Goal mode 要 233.52 美元，用时 5 小时 28 分钟，成本接近两倍，时间是四倍多。

不过也要看细节。在 click、requests 和 Detectron2 这三个仓库上，Goal mode 的代码其实缩得更多。比如 Detectron2，Goal mode 减少百分之四十二点七，nanolize 是百分之三十六，只是 Goal mode 在 Detectron2 上有 4 个检查没过。

还有一点，论文自己也写明了。nanolize 在修复循环里就用上了冻结检查，而 Goal mode 是交付之后，才用它那套冻结检查来评。

我的判断是，通过率的差距，有一部分来自这个设计差别。更值得看的是，同一个模型，nanolize 便宜将近一半，快四倍多，这是流程设计带来的。

我的判断是，和以前那些路线比，它最大的不同，是把从头重写和防作弊验证绑在了一起。只有先保证没法作弊，才敢放手让 Agent 推倒重来。

### 局限

论文没有单独的局限一节，但作者自己点明了几处边界。第一，通过检查，只说明重写版在这些检查覆盖到的行为上和原版一致，没覆盖到的，不保证。

第二，速度不是硬指标。性能检查是可选的，重写后变慢、又没解决的情况，只记成验证缺口，不算失败。

第三，重写本身要花钱，Detectron2 这一次就花了 468.85 美元。作者也说，前期成本什么时候能被后续省下的 token 赚回来，要看之后任务的频率和类型。

另外，下游省 token 的实验只在 Detectron2 一个仓库上做，论文正文给出了理解和运行两类任务的数字，诊断和修改两类，没有给出具体结果。

### 未来方向

未来方向，论文本身着墨不多，结论里只是说，重写划不划算，要看后续任务的频率和组合。论文首页给了 GitHub 代码链接。

我的判断是，这篇最有意思的地方，是把代码当成写给 Agent 读的东西来优化。以前说代码要让人读得懂，现在还多了一条，要让 Agent 读起来省 token。

我的判断是，它的防火墙设计，对所有让 Agent 自己改代码、自己验收的场景，都有参考价值。出题的和答题的分开，判分交给确定性程序，比只听 Agent 说测试通过了，可靠得多。

我的判断是，要真正落地，还需要在更多仓库上做下游实验，也需要看看人类开发者觉得重写版好不好维护，这些论文里还没有。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from NVIDIA Research, the Efficient AI Team and the Singapore Lab, with co-authors from MIT and the University of Hong Kong. It's called nanolize Code with Agents.

The pitch fits in one sentence. Let an agent rebuild a bloated code repository from scratch into a compact version that behaves the same, with a lot less code.

### Problem

Start with the problem. Open-source libraries pile up years of optional features, compatibility layers and scattered abstractions. And the authors argue that agent-written code is making that growth faster.

The more bloated the code, the harder it is to understand, change and run. For a human that means more effort. For a coding agent it means more tokens, which means more money.

And the authors make a point of this: squeezing code into fewer lines doesn't fix it. What you actually need is a clearer module structure and fewer unnecessary dependencies.

### Prior work

There are several existing lines of work. Bug-fixing agents, like some of the methods on SWE-bench, patch the existing files. Software debloating prunes code you don't use, based on execution traces or generated tests.

Another line generates whole repositories from a spec. Commit0, for example, asks agents to rebuild function bodies from documentation and visible tests.

This table lines those approaches up. The authors' view is that editing in place leaves the old file layout and abstractions intact, so there's little room to shrink. And writing code directly against tests invites shortcuts.

### Key idea

nanolize rests on two ideas. First, don't edit in place. Rebuild the whole repository from scratch, in a fresh, empty workspace.

The rebuild follows a behavioral specification: what the public interfaces that callers depend on are supposed to do.

The second idea is what the authors call anti-hacking. There's a firewall between whoever writes the code and whoever writes the tests.

The test side strengthens and freezes tests on the original repository and never sees the new code. The writing side never sees a test file. And a deterministic verifier, not a model, decides what passes.

Why go to all that trouble? Because if an agent can see the tests while it writes, the easy path isn't real simplification. It's overfitting to the test cases, weakening the checks, or just copying the original code.

### Method

Here's the overview figure. There are four roles. The controller decides what runs next, but it never reads source code and never judges whether a check passed.

The other three are the author, who writes the code, the test designer, who fills in missing tests, and the verifier. The verifier isn't a model. It's deterministic code that runs the checks, tracks code size and packages the delivery.

At the start, an interactive host agent statically indexes the repository's symbols and calls, organizes its features into a tree called the capability graph, and prepares the behavioral spec. The user then picks which features to keep on a web page showing that graph, with foundations and required dependencies locked in.

Next, two stages run at the same time on opposite sides of the firewall: freezing the checks, and rewriting.

The check side is the left part of this figure. First, existing tests that reach into internal helpers get moved onto public entry points. Then the suite runs repeatedly on the original repository to record a stable baseline, and flaky checks get filtered out.

Then comes a neat trick called a knock-out. In an isolated copy of the original repository, they deliberately disable one selected feature and rerun the related checks. If the checks don't notice the feature is broken, the suite is too weak, so the test designer adds public-interface tests, and a new test only counts if it runs stably and catches that knock-out.

On the writing side, the author works in an empty workspace from the behavioral spec. The spec pins down public interfaces, type signatures, config defaults, command-line flags and observable behavior, and leaves file layout and internal names completely free.

Because a prose spec can't capture every edge case, the author gets read-only access to the original source for the relevant features, but copying, importing or running that code is forbidden. Files like hand-tuned GPU kernels and data tables can be whitelisted and carried over unchanged.

The firewall blocks three ways to cheat. One, agents can't weaken the checks. Frozen tests and baselines belong to the verifier alone, and neither the author nor the controller can edit or skip them.

Two, agents can't fake test results. Checks run in a read-only sandbox with no network by default, and every run gets two hidden sentinel tests, one that must pass and one that must fail. If the failing one passes, or a sentinel goes missing, the run is rejected.

Three, agents can't ship untested edits. Every passing verification is tied to the exact content hashes of the files, so any later edit, even one just to shrink the code, means a full retest.

When something fails, the verifier sends back only a short summary, like the error type and where it failed, while the tests stay hidden, and the author repairs from that.

### Results

The experiments cover twenty-three open-source repositories in seven programming languages, from a tiny TOML parser up to Detectron2, a large, well-known computer vision framework.

The first set is a controlled comparison on nine Python repositories, including requests, click, tqdm and Detectron2, keeping every public feature. The baseline is called Goal mode: a single agent told to simplify the repository in one long autonomous run, with no firewall and no behavioral spec. Both sides use the same model, Claude Fable 5.2.

The results are in Table 1. nanolize made all nine repositories smaller, cutting code size in tokens by thirty-six to fifty-nine point two percent, forty-five point three percent on average, and it passed all seven hundred fifteen frozen behavior checks.

The second set adds fourteen more repositories across seven languages: Python, C, C++, Rust and Go, plus JavaScript and TypeScript. Seven keep every feature, and seven keep only a subset the user selected.

Full-feature rewrites shrank by nineteen point eight to sixty-two percent. Feature-selected ones shrank much more: ninety-four point eight percent on llama.cpp, and eighty-five point six percent on React. Keep in mind that for those, the reduction includes the features that were simply dropped.

Across all fourteen, code size fell by fifty-eight point eight percent on average, all six hundred three checks passed, and a run cost about one hundred sixty-nine dollars and took a little over three hours on average.

But does shorter code actually make agents cheaper? The authors tested that directly, as shown in this figure. An independent examiner defines tasks in four categories, understand, diagnose, modify and execute, and coding agents solve the same tasks repeatedly on the original and the rewrite, same model and same settings, counting only the runs that pass.

On Detectron2, agents working on the rewrite used thirty-six point five percent fewer tokens predicting the code's outputs, and thirty-five point one percent fewer running the project end to end.

The paper also looks inside the rewritten code. In Go's uuid library, sixteen scattered files became six modules, with all ninety-two public exports kept. In llm-awq, three hundred seventy-eight lines of attention code, repeated across three copy-pasted paths, became eighteen lines.

### Comparison

Now the head-to-head with Goal mode in Table 1. It cut code by only thirty-eight point five percent on average, less than nanolize. And it failed checks on four of the nine repositories, passing seven hundred three of seven hundred twenty-two overall.

The cost gap is bigger. nanolize averaged about one hundred twenty-seven dollars and one hour fifteen minutes per repository. Goal mode averaged about two hundred thirty-four dollars and five hours twenty-eight minutes. That's nearly twice the cost and more than four times the time.

The details are worth a look, though. On click, requests and Detectron2, Goal mode actually shrank the code more. On Detectron2, Goal mode cut forty-two point seven percent against nanolize's thirty-six, but it failed four checks there.

One more thing the paper states plainly. nanolize uses its frozen checks inside its repair loop, while Goal mode is only evaluated on its frozen check suite after delivery.

My read is that part of the pass-rate gap comes from that design difference. The more telling numbers are cost and time: same model, nearly half the cost, more than four times faster, and that comes from the pipeline, not a stronger model.

My read is that what sets it apart from earlier approaches is tying a from-scratch rewrite to cheat-proof verification. You can only let an agent tear the code down and rebuild it once you're sure it can't game the tests.

### Limitations

The paper has no separate limitations section, but the authors do mark some boundaries in the text. First, passing the checks only means the rewrite matches the original on the behaviors those checks exercise. Anything they don't cover isn't guaranteed.

Second, speed isn't a hard requirement. Performance checks are optional, and an unresolved slowdown is flagged as a verification gap, not a failure.

Third, rewriting costs money up front. The Detectron2 rewrite alone cost about four hundred sixty-nine dollars. And the authors say whether later token savings pay that back depends on how often, and on what kinds of tasks, the code gets used afterwards.

Also, the downstream token experiment was run on one repository, Detectron2. The paper's text gives numbers for understanding and execution tasks, but not specific results for diagnosis and modification.

### Future work

The paper says little about future work; its conclusion only notes that whether a rewrite pays off depends on the frequency and mix of later tasks. The first page links the code on GitHub.

My read is that the most interesting move here is treating code as something written for agents to read. We've always said code should be readable by people. Now there's a second test: is it cheap for an agent to read?

My read is that the firewall design is useful well beyond this paper, anywhere an agent edits code and also signs off on it. Separate whoever writes the exam from whoever takes it, and let deterministic code do the grading. That's far more trustworthy than taking an agent's word that the tests pass.

My read is that real adoption needs downstream tests on more repositories, plus some evidence on whether human developers find the rewrites easier to maintain. The paper doesn't have either yet.

That's today's Daily Frontier Papers. The paper is linked in the description.

