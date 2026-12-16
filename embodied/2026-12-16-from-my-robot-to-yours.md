# From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

**机器人经验不靠权重传**

- 论文 Paper: [arXiv 2612.17072](https://arxiv.org/abs/2612.17072)
- 单位 Affiliation: OpenSauce 团队（多所高校与企业）
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-16
- 视频 Videos: [YouTube 中文](https://youtu.be/m8VP73bxQSg) · [YouTube English](https://youtu.be/TCZ-1Xf_9tY) · [B站](https://www.bilibili.com/video/BV1BpmUzBEYm)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 OpenSauce 团队的论文，作者来自多所高校和企业，标题叫，从我的机器人到你的机器人，把本地经验变成可迁移的机器人技能。

一句话概括，它想用 coding agent，也就是会自己写代码、跑代码、再改代码的 AI，把一个实验室调机器人攒下的经验，打包成别的机器人也能用的技能，不用新数据，也不用重新训练模型。

### 问题

先说问题。在机器人上把一个操作任务调稳定，开发者可能要花几天到几周，写代码，测试，再排查失败。

这一路攒下的经验，比如任务该怎么拆，方案依赖哪些条件，通常会怎么失败，大多留在开发日志、代码版本和开发者的脑子里。换一个实验室，换一台机器人，换一套相机，这些经验基本带不过去。

### 以前的方法

现在的主流做法，是把经验装进模型权重里。比如 VLA，也就是视觉语言动作模型，还有 WAM，世界动作模型，它们从演示数据里学，再跨很多机器人做预训练。

问题在于，换了新机器人、新相机或者新场景，通常还要重新采集演示，再用 GPU 微调。而且调试中学到的东西，比如某个策略为什么失败，根本不会出现在演示数据里。

另一条路，是让 coding agent 直接操作机器人，这类叫 robot-use agent。但论文指出，它们通常每次都从头开始，一个 agent 在一台机器人上学到的东西，传不到下一个。

### 核心想法

作者打了个厨房的比方。厨师换了厨房，不用重新学做饭，朋友想做这道菜，也不需要厨师的手。真正能传下去的是菜谱，步骤的顺序，中途要检查什么，常见错误怎么补救。

所以核心想法是，把经验从权重里拿出来，写成明确的任务技能，也就是 task skill，再让另一个 agent 拿着它，适配到自己的机器人上。名字也来自这个比方，每个实验室的经验是它的独门酱料，OpenSauce 就是把它公开出来。

### 方法

方法的关键，是把两样东西分开。一样是任务技能，只讲任务怎么做，不提具体平台。另一样叫环境 MCP，只描述某一台机器人或者某个仿真器，有哪些接口，能力边界在哪，不提具体任务。

MCP 这个名字，借自软件 agent 调用外部工具的协议。不过论文说得很清楚，这里的环境 MCP 不一定要实现那套协议，一个 Python 模块也算。

为什么要分开。如果直接分享完整程序，N 个任务乘 M 个平台，最多要写 N 乘 M 份。分开之后，只要 N 加 M 份，每个技能和每个平台都只写一次。

这张图是一个例子。左边是通用抓放的技能，写着适用条件，比如物体能被定位，两根手指能接触到；中间是 RoboSuite 仿真里 Panda 机械臂的环境 MCP；右边是 agent 把两者结合起来，写出的程序。

一个技能里有四样东西，任务策略，适用条件，开发中遇到的失败和修法，还有参考代码。作者强调，这只是一种简单的格式，不代表每一部分都必要，也不代表最优。

技能怎么来。在源实验室，coding agent 反复写代码、执行、看结果、再修改。默认在源任务第一次成功的时候停下，然后让它把这一路的经验提炼成技能。

提炼分几步，收集开发记录，从最终方案里提取策略，从失败和修改里提取失败模式，列出适用条件，再把参考代码改写成不依赖源平台的形式。

作者特别指出，最终代码只记录了答案，没有记录得出答案的过程，而失败的尝试，恰恰暴露了策略依赖哪些假设。

到了接收方，本地的 coding agent 拿到技能、目标平台的环境 MCP 和任务描述。它先核对适用条件哪些满足，再决定每一步是复用、改写还是重做，然后执行，遇到失败，先对照技能里记下的失败模式。

最后得到的是一个程序。作者称，大多数任务运行时不需要再问模型，所以比每一步都要调用模型的 robot-use agent 快得多。实验里，程序跑起来以后，也不再调用 agent。

### 实验和效果

实验设置。对比的基线，是同一个 coding agent，拿到同样的环境 MCP 和任务描述，只是没有技能，从零开始写。默认用的是 Codex 加 GPT-6.1-sol。

每次适配都在全新的上下文里开始，第一次完整做成任务就停下，把代码冻结，然后在独立的测试回合上算成功率。

迁移路线有三类。仿真到仿真，比如从 RoboDojo 到 RoboSuite 和 RLBench；仿真到真机，从 RoboDojo 到真实的 NERO 机器人；真机到真机，从 ARX LIFT3 到 NERO。这张表列出了每条路线上变了什么，机器人本体、相机、场景都可能不同。

结果在表 2。仿真到仿真的 9 组任务，平均测试成功率从 41.1% 提到 93.3%，适配时间少了 33.5%，token 用量少了 47.7%。

仿真到真机的 4 组，成功率从 30.0% 提到 89.4%，适配时间少了 46.5%。真机到真机，从 30.0% 提到 94.4%，适配时间少了 45%。

作者认为，最重要的发现是可靠性。从零写的程序，都至少成功过一次，但在 13 组仿真到仿真和仿真到真机的任务里，有 8 组后面的测试一半以上都失败了。有技能的话，13 组里有 11 组测试成功率至少 80%。

比如 LIBERO 里一个把杯子放进微波炉再关门的任务，两种条件都做成过一次，但从零写的程序，10 次测试只成功 1 次，用技能适配的，10 次全部成功。

真机上的通用抓放更能说明问题。目标的 8 种物体，在源仿真里一个都没出现过。40 次测试，成功从 24 次提到 39 次，成功执行的平均用时，从 130 秒降到 58 秒。

作者的总结是，迁移过去的是任务逻辑，不是轨迹。技能提供操作顺序、接触规则和检查点，具体的抓取点和姿态，由目标程序根据自己看到的画面来算。

### 和以前方法的对比

接下来，是和学习类方法的正面对比，对手是 VLA 模型 Pi 0.5 和世界动作模型 FastWAM。任务是从 RoboDojo 迁到 RoboSuite 的三个任务，它们每个任务用 1000 条演示训练，三个任务加起来最多用了约 406 个 GPU 小时。

结果，OpenSauce 在三个任务上的测试全部成功，总的 API 花费是 0.88 美元。学习类方法里最强的是 Pi 0.5，平均成功率 61.3%，训练算力折合约 192 美元。

有意思的是，先让 Pi 0.5 和 FastWAM 在同样的 RoboDojo 源任务上训练，再去微调，并没有帮上忙，平均成功率分别变化了负 6.7 和正 0.3 个百分点。同样的源经验，写成技能能迁过去，装进权重却迁不过去。

抗干扰测试用的是 LIBERO-Plus，它会改相机视角、光照、背景、物体摆放这些。OpenSauce 平均 83.3%，Pi 0.5 是 70.7%，FastWAM 是 60.5%，三个任务上都是 OpenSauce 最好。

还有一个很实用的结果。技能提炼好之后，适配可以换成便宜的模型。在 11 个任务上，开源权重的 DeepSeek V4.1 Flash 虽然用时更长，但平均成本降了 73.9%，成功率 83.6%，GPT-6.1-sol 是 90.9%。

论文还研究了技能该怎么提炼，发现很像训练模型的问题。比如在 4 个任务上一起修订一个技能，比分别提炼再合并好得多，在 RoboDojo 上，合并版一个任务都没做成，联合版 4 个全做成了。

再比如任务变体的顺序，从难到易，比从易到难，在 6 个任务上总开发时间少了 51%。

什么时候冻结技能也有讲究。在一组迁移里，源任务首次成功就冻结最好，继续打磨反而让目标成功率从 80.0% 降到 43.3%；另一组正好相反，打磨到 5 次全成再冻结，成功率从 26.7% 升到 73.3%。

这张表列出了对应关系，冻结时机像早停，联合提炼像多任务学习，难度顺序像课程学习，技能用到不匹配的任务上，也可能像预训练一样出现负迁移。

我的判断是，这篇最有价值的地方，是把机器人经验的载体，从权重换成了能读懂的文本和代码。它和 VLA 也不是非此即彼，作者自己就提到，技能可以负责组织流程，在难以写成代码的环节，再调用学习到的模型。

我的判断是，和 VLA 的对比要谨慎看。OpenSauce 在 RoboSuite 上的 100%，每个任务只测了 5 次，成本也两边都只算了目标端，源端提炼技能和采集演示都没算进去。而且对比的三个任务，是装螺母、堆叠和抓放，更复杂的灵巧操作还没有测。

### 局限

作者自己列了几条局限。第一，真机实验只有两种机器人，仿真到真机和真机到真机的目标都是同一台 NERO。正文还说明，这两组报告的无技能基线结果完全相同。

第二，技能都是作者团队自己，按独立部署的规则去适配的，还没有足够多外部实验室的开发者，在自己的机器人上试过。

第三，只用了一种简单的技能格式和提炼流程，没有研究什么设计最好，程序运行时也还没有调用 VLA 这类学习到的策略。

另外，技能复用也会出问题。在 9 个和源任务无关的 RLBench 任务上，参考通用抓放技能来开发，平均测试成功率反而从 88.5% 降到 74.6%。论文也提醒，共享技能里如果有错误逻辑或者提示注入，可能影响真机执行。

### 未来方向

未来方向，作者提了几个开放问题。适配时，哪些规则该复用，哪些环节该交给学习到的感知或控制模块；哪些决定还得靠强模型；以及部署中的少见失败，能不能用来改进技能。

他们还设想，技能适配出的程序能在真机上自己跑，不用遥操作，所以反过来，有可能给 VLA 和世界动作模型采集训练数据。平台和实验用的技能包，以 Apache 2.0 协议开源。

我的判断是，真正的门槛可能不在技术，而在社区。技能平台要有用，得有足够多的实验室愿意上传技能和复现记录，包括失败的。跨实验室的证据，还要等外部开发者真正用起来。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is a technical report from the OpenSauce team, with authors from a long list of universities and companies. The title: From My Robot to Yours, turning local experience into transferable robot skills.

The pitch fits in one sentence. Use coding agents, AI that writes code, runs it and fixes it, to turn what one lab learned getting a robot task working into a skill another lab can use on a different robot, with no new data and no retraining.

### Problem

Start with the pain point. Getting a manipulation task to work reliably on a robot can take a developer days to weeks of writing code, testing it, and debugging failures.

Along the way they learn how to structure the task, what the solution depends on, and how it breaks. But that knowledge lives in logs, old code versions, and the developer's head. Change the lab, the robot, or the cameras, and most of it is lost.

### Prior work

The dominant answer today is to put experience into model weights. Vision-language-action models, or VLAs, and world action models, or WAMs, learn from demonstrations and are pretrained across many robots.

The catch is that a new robot, camera, or scene usually still means new demonstrations and GPU fine-tuning. And what a developer learns while debugging, like why a strategy fails, never shows up in a demonstration at all.

The other option is to let a coding agent drive the robot directly, a so-called robot-use agent. But as the paper points out, each run typically starts from scratch, and what one agent learns on one robot isn't passed on to the next.

### Key idea

The authors use a kitchen analogy. A chef who moves to a new kitchen doesn't relearn cooking, and a friend who wants to cook the chef's dish doesn't need the chef's hands. What travels is the recipe: the order of steps, what to check along the way, and how to fix the usual mistakes.

So the key idea is to pull experience out of the weights and write it down as an explicit task skill, which another agent can then adapt to its own robot. The name comes from the same analogy: every lab's experience is its secret sauce, and OpenSauce opens it up.

### Method

The core design move is to separate two things. A task skill says how to solve a task without naming any platform. An environment MCP describes one robot or simulator, its interfaces and its operating limits, without naming any task.

MCP is borrowed from the protocol software agents use to call external tools. But the paper is clear that an environment MCP doesn't have to implement that specification. A plain Python module counts.

Why split them? Sharing complete programs means up to N times M programs for N tasks on M platforms. Split them, and you need only N plus M, with each skill and each platform written up once.

This figure shows one example. On the left, a general pick-and-place skill, with conditions like the object can be located and two finger contacts are reachable. In the middle, the environment MCP for a Panda arm in the RoboSuite simulator. On the right, the program the agent writes by combining the two.

A skill has four parts: the strategy, the conditions under which it applies, the failures seen during development with their fixes, and reference code. The authors stress this is one simple format, not a claim that every part is needed or that it's optimal.

Where do skills come from? In the source lab, a coding agent loops through writing code, running it, watching the result, and revising. By default it stops at the first success on the source task, and then distills that whole journey into a skill.

Distillation has a few steps: gather the development record, extract the strategy from the final solution, extract failure modes from the failed attempts and the fixes that followed, list the conditions the strategy needs, and rewrite the reference code so it no longer depends on the source platform.

The authors make a sharp point here. Final code records only the answer, not the path to it, and it's the failed attempts that expose which assumptions a strategy depends on.

On the receiving side, a local coding agent gets the skill, the target's environment MCP, and a task description. It checks which conditions hold, decides for each stage whether to reuse, adapt, or rebuild it, runs the code, and when something fails, first checks the failure modes the skill already recorded.

The output is a program. The authors say most tasks don't need to query the model while running, which makes this much faster than robot-use agents that consult the model at every step. In the experiments, the programs run without any agent calls once rollout starts.

### Results

The setup. The baseline is the same coding agent with the same environment MCP and the same task description, just no skill, building from scratch. The default adapting agent is Codex with GPT-six-point-one-sol.

Every adaptation starts in a fresh context, stops at the first complete success, freezes the code, and is then scored on independent test trials.

There are three kinds of transfer route. Sim-to-sim, for example RoboDojo to RoboSuite and RLBench. Sim-to-real, from RoboDojo to a real NERO robot. And real-to-real, from an ARX LIFT3 robot to NERO. This table lists what changes along each route: the robot body, the cameras, and the scene can all differ.

The results are in Table 2. Across nine sim-to-sim task groups, mean test success rises from forty-one point one percent to ninety-three point three, adaptation time falls by thirty-three point five percent, and token use by forty-seven point seven percent.

Across four sim-to-real groups, success goes from thirty percent to eighty-nine point four, with adaptation time down forty-six point five percent. Real-to-real goes from thirty percent to ninety-four point four, with adaptation time down forty-five percent.

The authors' biggest takeaway is reliability. Every from-scratch program had succeeded once. Yet in eight of thirteen sim-to-sim and sim-to-real groups, it then failed more than half its test trials. With a skill, eleven of the thirteen groups reached at least eighty percent test success.

Take a LIBERO task where the robot loads a mug and closes the microwave. Both conditions got it working once. Then the from-scratch program passed one of ten test trials, and the skill-based program passed all ten.

General pick-and-place on the real robot makes the point even better. None of the eight target objects appeared in the source simulation. Over forty test trials, successes went from twenty-four to thirty-nine, and mean time per successful run dropped from one hundred thirty seconds to fifty-eight.

The authors sum it up this way: what transfers is task logic, not trajectories. The skill supplies the order of operations, contact rules, and checks. The target program works out the actual grasps and poses from what its own cameras see.

### Comparison

Next, a head-to-head with learning-based methods: the VLA pi-zero-point-five and the world action model FastWAM. The task is three RoboDojo-to-RoboSuite transfers, with the learned policies trained on a thousand demonstrations per task and up to about four hundred and six GPU-hours across the three tasks.

OpenSauce passes every test trial on all three tasks, for a total API cost of eighty-eight cents. The best learned policy, pi-zero-point-five, averages sixty-one point three percent, with training compute costing about one hundred ninety-two dollars.

Here's the striking part. First training pi-zero-point-five and FastWAM on the same RoboDojo source tasks, then fine-tuning, didn't help. Mean success moved by minus six point seven and plus zero point three points. The same source experience transferred as a skill, but not as pretrained weights.

For robustness, they use LIBERO-Plus, which perturbs camera viewpoint, lighting, background, object layout and more. OpenSauce averages eighty-three point three percent, pi-zero-point-five seventy point seven, and FastWAM sixty point five, and OpenSauce is best on all three tasks.

There's also a very practical result. Once a skill exists, a cheaper model can adapt it. On eleven tasks, the open-weight DeepSeek V4.1 Flash took longer, but cut mean cost by seventy-three point nine percent, with eighty-three point six percent success against ninety point nine for GPT-six-point-one-sol.

The paper also studies how to distill skills, and the findings look a lot like model-training questions. Revising one skill jointly across four tasks beat distilling four skills separately and merging them. On RoboDojo, the merged skill solved none of the four tasks, and the jointly revised one solved all four.

The order of task variants mattered too. Going from hard to easy instead of easy to hard cut total development time across six tasks by fifty-one percent.

So did when you freeze the skill. In one transfer setting, freezing at the first source success was best, and polishing further dropped target success from eighty to forty-three point three percent. In another, polishing until five out of five raised it from twenty-six point seven to seventy-three point three.

This table lines up the parallels: freeze timing as early stopping, joint distillation as multi-task learning, ordering as curriculum learning, and possible negative transfer when a skill is reused on a poorly matched task.

My read is that the real contribution is moving robot experience out of weights and into text and code that people can read. And it isn't either-or with VLAs. The authors themselves suggest a skill could organize the workflow and call a learned model only for the phases that resist explicit code.

My read is also that the VLA comparison needs care. OpenSauce's hundred percent on RoboSuite comes from five test trials per task, and the costs on both sides are target-side only, so neither skill distillation nor demonstration collection is counted. The three tasks were nut assembly, stacking and pick-and-place. Harder dexterous manipulation hasn't been tested.

### Limitations

The authors list their own limitations. First, the real-robot experiments cover only two robots, and both real settings use the same NERO as target. The results section also notes that those two settings report identical no-skill baseline numbers.

Second, the skills were adapted by the authors' own team under their independent deployment protocol. Not enough outside developers have yet tried them on their own robots.

Third, they use one simple skill format and distillation procedure without asking which design is best, and the programs don't yet call learned policies like VLAs at run time.

Skill reuse can also backfire. On nine RLBench tasks unrelated to the source, using the general pick-and-place skill as a reference actually lowered mean test success from eighty-eight point five to seventy-four point six percent. The paper also warns that faulty logic or prompt injection in a shared skill can affect what a physical robot does.

### Future work

Looking ahead, the authors pose open questions. Which rules should be reused, and which stages handed to learned perception or control modules? Which decisions still need a strong model? And can rare failures seen in deployment be used to improve a skill?

They also suggest that because adapted programs run on real robots without teleoperation, they could become data engines for training VLAs and world action models. The platform and the experiment skill packages are released under the Apache 2.0 license.

My read is that the hard part may be community, not technology. A skill hub only works if many labs upload skills and reproduction records, failures included. Real cross-lab evidence will come only when outside developers start using it.

That's today's Daily Frontier Papers. The paper is linked in the description.

