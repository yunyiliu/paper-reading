# RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

**每道题一个外壳再练进模型里**

- 论文 Paper: [arXiv 2612.41368](https://arxiv.org/abs/2612.41368)
- 单位 Affiliation: KlingAI Research
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-27
- 视频 Videos: [YouTube 中文](https://youtu.be/6aJtvlOE8fI) · [YouTube English](https://youtu.be/c5MA3rQdstA) · [B站](https://www.bilibili.com/video/BV1MZ2jzhEMV)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 KlingAI Research 的论文，题目叫 RSI-Galaxy，副标题是，让通用 Agent 的 harness 进化、规模化，再内化到模型里。

先解释一下 RSI，也就是递归自我改进，指的是 AI 系统改进自己，再用改进后的版本去做下一轮改进。这篇论文自称是一个递归自我改进框架，它改的主要对象不是模型权重，而是 Agent 外面那层 harness。

### 问题

Harness 是什么。同一个大模型，放进不同的外壳里跑，表现可以差很多。这个外壳管着系统提示、计划、辅助工具、记忆和上下文压缩，Claude Code、Codex 这些，都属于 harness。

问题在于，不同任务对 harness 的要求是冲突的。多页的调查任务，需要严格保存进度。高风险的操作，需要限制改动范围，交付前还要检查。而一个很短的小任务，套上重量级的计划和压缩，反而变慢。任何一个固定的 harness，都只能折中。

### 以前的方法

以前自动优化 harness，大致有三条路。第一条叫 harness 进化，让程序自动改提示、流程、记忆和工具，但大多是在一个固定的 benchmark 上，进化出一个共用的 harness，换一个任务分布，就不太好用。

第二条叫 harness 规模化，训练时让模型见识各种 harness，但这些配置来自一个有限的、人手写的池子。第三条叫 harness 内化，把执行策略蒸馏回模型参数，但缺一个能大规模挖出难题示范的引擎。

### 核心想法

这篇的想法，是把三条路串起来，而且把针对性推到极端。给每一个任务，单独进化一个专属的 harness，在上万个任务上并行这么做，最后把成功的执行过程，训练进一个通用模型里，部署时不再需要专属外壳。

论文图 1 就是这三步，左边是进化，中间是规模化，右边是内化。

### 方法

先看进化。作者把 harness 拆成两层。底下是一个固定的主循环，负责轮次、工具调度、权限、记录轨迹这些基础设施，不允许改。设计上，它可以接到 Codex、Claude Code、DeepSeek Harness、Pi 和 ReAct 上，实验里实际用的是 ReAct 和 Codex。

上面是五个可以改的模块。Prompt 管任务规则和停止条件，Plan 管拆子目标，Tool 是自动写出来的辅助工具，Memory 管记住哪些中间状态，Compact 管上下文压缩时保留什么。Plan、Tool 和 Memory 可以不启用，简单任务就不用背这些包袱。

每个任务的进化循环有三个角色。生成者只看任务说明和工具接口，先起草一个 harness。跑一遍，私有评分器给出 0 到 1 的分数。没拿满分，就交给分析者，它只读公开的执行记录，指出哪一步出了问题，再由进化者做小范围修改。最多改 5 轮，拿到满分就停。

防作弊是重点。每个阶段都在全新的沙箱里跑，评分代码、参考答案和隐藏测试，只放在打分那一步，能传出来的只有一个分数。

另外，提交前可以先跑格式校验和辅助工具的测试用例，小错当场修，不占正式的修改轮次。

第二步，规模化。作者收集了 1000 多个开源的 MCP 服务，MCP 就是让模型调用外部工具的标准接口，覆盖 12 个领域。再让一个出题 Agent 直接和这些服务交互，生成 1 万多个任务，每个都带参考解和程序化的评分器。

在这些任务上各自进化，论文统计了 7245 个 harness，五个模块的策略组合，有 7185 种互不相同，占 99.2%。作者的意思是，人手写的配置池，只覆盖了很小一部分可能。

第三步，内化。把每个任务拿到满分的执行轨迹收集起来，用监督微调，也就是 SFT，训练一个学生模型。评测时，学生只用各个 benchmark 自带的标准 harness。

### 实验和效果

实验分两条线。第一条是测试时。驱动进化和执行任务的，是同一个模型，DeepSeek-V4.1-Flash-1017，所以分数差别只来自 harness。评测用三个公开基准，AutomationBench 600 题，MCPMark Verified 127 题，SkillsBench 87 题。

起点直接用原版的 ReAct 或 Codex harness，在每个任务上进化最多 5 轮，选出的 harness 冻结，再在新沙箱里重跑一次算分。

结果是六个组合全部提升。在 ReAct 上，三个基准分别提高 6.33、5.51 和 4.79 个百分点，平均从 73.55 提到 79.10。在 Codex 上，平均从 71.68 提到 76.15。

按难度分，提升主要在中等和困难任务上，简单任务本来就接近满分。作者也提醒，有些难度分组只有十几二十道题，百分比要谨慎看。

还有一个迁移实验。在 DeepSeek 上进化好的 ReAct harness，不做修改，直接给 GLM-5.3-Flash 和 Qwen4-35B-A3B 用，三个基准的平均分，分别提高 5.89 和 7.42 个百分点。

第二条线是训练时。在训练任务池上，初始 harness 能拿满分的是 52.4%，进化 5 轮后到 79.5%。作为对照，原版 harness 每个任务试 4 次，有一次满分就算，覆盖率是 47.8%。

更关键的是难题。池子里有 52.2% 的任务，原版试 4 次全部失败，这部分里，进化后有 65.4% 拿到了满分，这就是普通重试拿不到的训练数据。

而且进化后的轨迹更短。两边都做成功的任务，对话轮次的中位数，从 40 降到 24。

然后是内化的结果，在表 2。学生是 Qwen3.6-27B，训练数据都由 DeepSeek-V4.1-Flash 生成。只用原版成功轨迹训练的对照组，平均 56.55。混合版，也就是原版轨迹，加上只有进化才解出来的难题轨迹，平均 64.93，三个基准全部更高。训练前的基座只有 37.60。

分开看，混合版在 MCPMark 上是 79.53 对 73.23，AutomationBench 是 52.33 对 47.17，SkillsBench 是 62.92 对 49.26。全部换成进化轨迹的完整版，平均 60.98。

### 和以前方法的对比

作者还做了步数对齐的比较。在 MCPMark 上，对照组在第 60 步达到峰值 73.23，之后下降。同样在第 120 步，混合版是 77.95，完整版是 76.38。作者认为，优势来自轨迹多样性和难题覆盖，而不只是训练步数。

学到的还有执行习惯。在 AutomationBench 上，基座模型的失败大多是过早停下，只在 18% 的写操作任务里，会回头读一遍确认。混合版的这个比例是 88.6%。

论文给了一个案例。一个工业机器人控制器的发布任务，要按顺序过 8 道安全关卡。前两版 harness，模型都在中途用文字宣布下一步，然后就停了，改提示词也没用。第二轮修改，进化者把 8 步流程写成一个辅助工具，一次调用跑完，6 步拿到满分。

放到表 2 的外部模型里看，训练后的 27B 学生平均 64.93，高于作者用同一套评测测出的 Qwen3.8-27B，57.20。

我的判断是，表 2 里很多外部模型的分数，来自各自的报告和设置，作者也做了标注，真正干净的比较，是同一个 Qwen3.6-27B 上的这几组对照。

我的判断是，测试时的提升要打个折扣。进化是在 benchmark 的每道题上直接做的，每一轮都能拿到这道题的分数，作者自己也写了，同任务的分数仍然提供了适应信号。所以它说明的是，有反馈时能把单题做对，而不是事先设计出了更好的通用 harness。

### 局限

论文没有单独的局限章节，下面几点是根据论文内容整理的。第一，内化这一步，老师是 DeepSeek-V4.1-Flash，学生是 Qwen3.6-27B，是用老师的轨迹训练另一个模型，不是同一个模型改进自己，再进入下一轮。

第二，测试时的每个结果，都是冻结后只跑一次，有些分组题目很少，差几道题就是几个百分点。

第三，三组训练的数据量不一样，混合版一个 epoch 是 184 步，评测截到第 150 步，对照组是 120 步，最好的检查点在第 60 步。

第四，完整版出现了接口过度专门化，在 AutomationBench 上，有 23 个任务编造了不存在的工具名。

### 未来方向

论文没有专门写未来工作。方法里留了一个没用上的选项，拿到满分后再多跑一轮，精简步骤，作者为了省算力关掉了。

我的判断是，这篇最有价值的地方，是把 harness 当成数据引擎。收益不在给每道题定制外壳，而在用外壳解出普通重试解不出的难题，再训练进权重，部署时外壳就可以拿掉。

我的判断是，要算完整的递归自我改进，下一步应该看，内化后的模型能不能再来驱动这个进化循环，进化出更好的 harness，再训练下一代，这一步论文还没有做。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from KlingAI Research. It's called RSI-Galaxy, and the subtitle lays out the plan: evolve, scale and internalize the harness for general agents.

RSI stands for recursive self-improvement: a system improves itself, and the improved version does the next round of improving. The paper calls itself a recursive self-improvement framework, but the main thing it improves isn't the model's weights. It's the harness around the agent.

### Problem

So what's a harness? Put the same model inside different wrappers and you can get very different results. The wrapper controls the instructions, planning, helper tools, memory, and how context gets compacted. Claude Code and Codex are both harnesses.

The trouble is that tasks want conflicting things from a harness. A long investigation needs disciplined progress tracking. A high-stakes operation needs strict limits on what it may change, and a check before handoff. A short, simple task just gets slower under heavy planning and compaction. Any single fixed harness has to compromise.

### Prior work

Earlier attempts to automate harness design follow three lines. The first is harness evolution, where a program rewrites prompts, workflows, memory and tools. But most methods evolve one shared harness on a fixed benchmark, and it transfers poorly once the task mix changes.

The second is harness scaling: expose the model to many harnesses during training. But those come from a small, hand-written pool. The third is harness internalization, distilling the harness's behavior into the weights. What's missing is an engine that mines hard-case demonstrations at scale.

### Key idea

This paper chains the three together and pushes specialization to the extreme. Evolve a dedicated harness for every single task, do it in parallel across more than ten thousand tasks, then train the successful runs into one general model that no longer needs custom wrappers.

Figure 1 shows the three stages: evolve on the left, scale in the middle, internalize on the right.

### Method

Start with evolution. The harness is split into two layers. The bottom is a fixed main loop that handles turns, tool dispatch, permissions and trace logging, and it never changes. It's designed to plug into Codex, Claude Code, DeepSeek Harness, Pi and ReAct, though the experiments run on ReAct and Codex.

On top sit five editable modules. Prompt holds the task rules and stopping conditions. Plan breaks the task into subgoals. Tool is helper code the system writes for itself. Memory decides which working state to keep. Compact decides what survives when context is summarized. Plan, Tool and Memory can be switched off, so simple tasks travel light.

Each task's loop has three roles. A generator sees only the task instruction and tool interfaces, and drafts a first harness. It runs, and a private grader returns a score between zero and one. Anything short of full marks goes to an analyst, which reads only the public trace and points to the step that went wrong. Then an evolver makes a small patch. At most five revisions, and the loop stops at the first full score.

Guarding against reward hacking is central. Every stage runs in a fresh sandbox. Grading code, reference answers and hidden tests live only in the scoring stage, and the only thing that leaves it is a single number.

Before submitting, the roles can also run schema checks and each helper tool's test cases, fixing small bugs without spending a formal revision.

Stage two is scaling. The authors gathered more than a thousand open-source MCP services. MCP is the standard interface that lets a model call outside tools, and these cover twelve domains. An authoring agent then works with those services to generate more than ten thousand tasks, each with a reference solution and a programmatic grader.

Evolving across all those tasks produces a lot of variety. Of seven thousand two hundred forty-five harnesses the paper classified, seven thousand one hundred eighty-five use a distinct combination of module strategies, ninety-nine point two percent. The point: hand-written pools cover only a sliver of what's possible.

Stage three is internalization. Collect the full-score trajectory from every solved task and use supervised fine-tuning, SFT, to train a student. At evaluation, the student gets only each benchmark's standard harness.

### Results

Two tracks of experiments. First, test time. One model, DeepSeek-V4.1-Flash-1017, both drives the evolution and executes the tasks, so score differences come from the harness alone. Three public benchmarks: AutomationBench with six hundred tasks, MCPMark Verified with one hundred twenty-seven, and SkillsBench with eighty-seven.

The starting point is the unmodified ReAct or Codex harness. Each task gets up to five rounds, and the chosen harness is frozen and re-run once in a fresh sandbox.

All six combinations improve. On ReAct, the benchmarks rise by six point three three, five point five one and four point seven nine percentage points, and the average goes from seventy-three point five five to seventy-nine point one. On Codex, the average goes from seventy-one point six eight to seventy-six point one five.

By difficulty, most of the gain is on medium and hard tasks, since easy ones were near the ceiling. The authors warn that some difficulty groups have only a dozen or two tasks, so those percentages are shaky.

Then a transfer test. The ReAct harnesses evolved on DeepSeek are handed, unchanged, to GLM-5.3-Flash and Qwen4-35B-A3B. Their three-benchmark averages rise by five point eight nine and seven point four two points.

The second track is training. On the training pool, the starting harnesses reach full score on fifty-two point four percent of tasks, and after five rounds, seventy-nine point five. For comparison, the stock harness, given four tries per task, covers forty-seven point eight percent.

The hard cases are the real story. Fifty-two point two percent of the pool fails all four stock tries. Within that slice, evolution reaches full score on sixty-five point four percent. That's training data plain retries never produce.

The evolved runs are also shorter. On tasks both methods solve, the median number of turns falls from forty to twenty-four.

Now internalization, in Table 2. The student is Qwen3.6-27B, and all its training data comes from DeepSeek-V4.1-Flash. A control trained only on successful stock runs averages fifty-six point five five. The Hybrid version, stock runs plus hard cases only evolution solved, averages sixty-four point nine three and wins on all three benchmarks. The untrained base sits at thirty-seven point six.

Benchmark by benchmark, Hybrid scores seventy-nine point five three versus seventy-three point two three on MCPMark, fifty-two point three three versus forty-seven point one seven on AutomationBench, and sixty-two point nine two versus forty-nine point two six on SkillsBench. The Full version, with evolved runs everywhere, averages sixty point nine eight.

### Comparison

The authors also compare at matched training steps. On MCPMark, the control peaks at step sixty with seventy-three point two three, then declines. At step one hundred twenty, Hybrid is at seventy-seven point nine five and Full at seventy-six point three eight. The authors read this as the edge coming from diversity and hard-case coverage, not just more steps.

The student also picks up habits. On AutomationBench, the base model mostly fails by stopping early, and reads back its work after a write on only eighteen percent of tasks with writes. Hybrid does it on eighty-eight point six percent.

The paper walks through one case. An industrial robot controller release has to pass eight safety gates in order. With the first two harness versions, the model announces the next stage in prose and then just stops, and prompt edits don't fix it. In the second revision, the evolver turns the whole procedure into one helper tool, and the task finishes with full marks in six steps.

Against the outside models in Table 2, the trained 27B student's sixty-four point nine three beats Qwen3.8-27B, which the authors measured with the same protocol at fifty-seven point two.

My read is that many outside numbers in Table 2 come from other reports and setups, which the authors flag. The clean comparison is the controlled set of runs on the same Qwen3.6-27B base.

My read is also that the test-time gains need a discount. Evolution runs directly on each benchmark task, and every round sees that task's score. The authors themselves note that same-task scoring still supplies an adaptation signal. So this shows a harness can get a given task right with feedback, not that it designed a better general harness in advance.

### Limitations

The paper has no limitations section, so these come from its own setup. First, in internalization the teacher is DeepSeek-V4.1-Flash and the student is Qwen3.6-27B. That's training one model on another's trajectories, not one model improving itself and entering the next round.

Second, every test-time result is a single run of the frozen harness, and in small groups a couple of tasks move the number by several points.

Third, the training sets differ in size. Hybrid's epoch is one hundred eighty-four steps, cut at step one hundred fifty, while the control's is one hundred twenty, with its best checkpoint at step sixty.

Fourth, the Full version over-specializes to one interface. On AutomationBench it invents nonexistent tool names on twenty-three tasks.

### Future work

The paper doesn't spell out future work. Its method includes an option the experiments skip: after the first full score, run one more round to trim steps. It was turned off to save compute.

My read is that the real value here is the harness as a data engine. The payoff isn't a custom wrapper per task. It's using wrappers to crack hard cases retries can't, then training those runs into the weights so the wrapper can be dropped.

My read is that for full recursive self-improvement, the next step is to have the internalized model drive the evolution loop itself, evolve better harnesses, and train the next generation. The paper doesn't do that yet.

That's today's Daily Frontier Papers. The paper is linked in the description.

