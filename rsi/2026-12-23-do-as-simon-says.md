# Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots

**机器人动作Agent自己写**

- 论文 Paper: [arXiv 2612.35514](https://arxiv.org/abs/2612.35514)
- 单位 Affiliation: 伊利诺伊大学香槟分校 · Amazon FAR · 斯坦福大学
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-23
- 视频 Videos: [YouTube 中文](https://youtu.be/cwK4tFuVyb0) · [YouTube English](https://youtu.be/rOmyW3tkClI) · [B站](https://www.bilibili.com/video/BV1zdUDzmE2k)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇伊利诺伊大学香槟分校、Amazon FAR 和斯坦福大学的论文，叫 Do as SIMON Says，讲的是让编程 Agent 给人形机器人写全身动作，自己试、自己改，越做越好。

它属于 RSI，也就是递归自我改进。不过改进的不是模型权重，模型一直冻结，变的是 Agent 自己积累的经验、技能和工具代码，下一轮接着用。

### 问题

先说背景。人形机器人常用快慢分层的做法，底层一个高频跟踪器，照着一条参考动作去执行，上层负责生成这条参考动作。

跟踪器进步很快，瓶颈在上层，也就是动作从哪来。现有流程每做一个新任务，基本都要靠人遥操作、动作捕捉，或者专门拍视频。

难点有三个。第一，全身动作维度很高，要同时协调一个 6 自由度的浮动基座和 29 个关节，每秒 50 帧，还要保持平衡，让大模型直接写关节角，基本写不出来。

第二，运动学上没问题的动作，交给跟踪器在物理里执行，会因为接触、电机限制和跟踪延迟走样，这叫运动学和动力学的不匹配。

第三，每个场景都从头合成一遍，规模上不去。

### 以前的方法

以前也有让编程 Agent 写机器人代码的工作，主要在桌面机械臂上，写代码、运行、调试，再把验证过的代码存成可复用的技能。

但论文指出，以前的具身编程 Agent 主要针对固定底座的机械臂，或者底座和手臂分开控制，人形机器人的 Agent 则多半只能调用固定的技能接口，或者依赖人工验证、更新策略权重。

实验里最强的对比方法 ASPIRE 就是分开控制，Agent 指挥一个学好的走路策略，再配上上半身的逆运动学。

### 核心想法

SIMON 的核心想法有三条。第一，高自由度的全身动作，可以用可编辑的代码来生成。

第二，把参考动作和物理里实际执行的结果放在一起对比，就能看出失败背后的不匹配在哪。

第三，只用语言的递归自我改进，把验证过的反思、工具和技能，提炼成可以迁移的上下文，不更新任何权重。

这张总览图就是整个循环。Agent 写一个动作程序，运行得到每秒 50 帧的全身参考轨迹，交给物理验证器执行，拿回结果和诊断，再改程序。

### 方法

每个动作程序是一段 Python，分三部分，工具函数，比如逆运动学，把任务阶段串起来的组合器，还有根据场景算出的参数，比如下蹲深度，这样同一个程序能适应不同的物体和位置。

工具不够用时，SIMON 会自己写。它不能上网，也不能装额外的包，只用标准数值库，写出腿部逆运动学、轨迹优化求解器这类工具。

这张图右上角，就是它在真机冰箱任务里自己写的一个工具，下蹲时保持双脚不动的腿部逆运动学。

物理验证器用的是作者训练的全局跟踪器 HERO-S。它除了跟踪关节，还用里程计修正身体在世界坐标里的位置，并修正手的误差，因为脚踩在哪、手抓在哪，都是按世界坐标算的。

验证器返回的不只是成功或失败，还有第一个没满足的条件、轨迹、接触力和渲染画面。

每一轮迭代有七步。看诊断，按失败原因把场景聚类，挑最大一类，提出一个能被证伪的假设，改程序并离线检查，在一批场景上验证，只在变好的场景上保留新程序，最后记下验证过的经验。

递归的部分在这里。SIMON 维护四个文件。两个是本地记录，迭代日志记每次的假设和结果，frontier 记每个场景最好的程序，保证重试不会退步。

另外两个能带到下一轮。经验文件只收有试验证据的规律，没验证的猜想不收。技能库存解决过问题的参数化程序，带上适用的触发条件。

开新会话时，本地记录清空，经验和技能保留，下一轮在上一轮学到的东西上继续。几个会话还能同时跑，共享同一份经验和技能。

学完一类任务后，再让编程 Agent 把技能编译成独立的 Python 生成器，叫 SIMON-Gen，测试时不调用大模型，可以批量生成数据。

举个例子。机器人钻桌子底下，一开始的下蹲方案只解决了 54% 的场景，因为踝关节到了极限，身体降不下去，撞到后面的横杆。SIMON 把身体往后移 8 厘米，加大俯仰角，预测至少 70% 的剩余场景能过，结果过了 86%，没有再撞杆。

另一个例子，搬箱子放下时箱子歪了 49 度。SIMON 把手臂轨迹改写成二阶锥规划，重新求解，倾斜降到 0.4 度，5 次放置全部立稳，原来是 3 次。

### 实验和效果

作者搭了一个 1856 个随机场景的仿真基准，分三类，导航，包括楼梯、低矮空间和窄门，抓取放置没见过的家用物品，还有双手搬箱子。机器人是宇树 G1。

编程 Agent 用的是 Claude Opus 5.5，每组 128 个场景限时 4 小时，每个场景最多试 10 次。对比的编程 Agent 都自带学好的走路策略，SIMON 没有走路策略，也没有动作库。这里的从零指的是动作知识，底层 HERO-S 是预训练好的。

结果在表 I。单个会话的 SIMON 解决了 98.4% 的场景，每次运行花费 278 美元。

最强的对比方法 ASPIRE 是 76.5%，每解决一个场景的成本是 SIMON 的 1.8 倍。EmbodiedSWE 是 18.1%，CapAgent0 是 23.2%，不用 Agent 的纯运动学规划是 21.6%。

差距主要在需要全身配合的任务上，抓取放置是 70.1% 对 97.0%，搬箱子是 65.4% 对 98.2%。作者解释，只接受速度指令的走路策略，没法把深蹲和双手夹箱子配合起来。

消融实验在图 6。把自主调度换成固定顺序，完成率从 98.4% 掉到 39.7%。去掉经验和技能，掉到 67.2%，每解决一个场景的成本变成 22 倍。把 HERO-S 换成只管局部的跟踪器 SONIC，掉到 56.6%。

自我改进有没有用，看图 7。在抓取任务上，每个场景开一个全新会话，只带上积累的经验和技能，第一次尝试的成功率从前 5 个场景的 34.7%，涨到第 81 到 128 个场景的 77.3%，不带经验的孤立会话只有 20.7%。

SIMON-Gen 不调用大模型，在没见过的场景上一次成功率 91.6%，试 10 次 97.6%。对比的 EmbodiedSWE-Gen 每次运行花 443 美元调用大模型，试 10 次也只有 18.3%。

公开基准 SIMPLE 的 90 个测试布局，SIMON-Gen 零示范解决了 89 个，用 100 条示范训练的最好策略是 84 个，用一段人类视频加在线强化学习的 ATLAS 是 87 个。

HumanoidDojo 的 40 个任务上，48 小时探索之后，SIMON 成功率 48.3%，50 条示范训练的最好策略是 30.8%。在默认起点上，SIMON 是 48.8%，GPT-6-Astra 是 4.8%。

再看真机。用 SIMON-Gen 生成大约 60 万条数据，训练一个只看头部深度相机的视觉语言规划器，在 G1 上做导航和搬箱子，60 次成功 53 次。

更有意思的是直接在真机上学，不用仿真器和示范，权重不动，只靠头部 RGB-D 相机，带着仿真里学到的通用经验。六个两阶段任务，比如开冰箱拿可乐，平均完整成功率 60%，五个没见过的任务是 54%。

而且越做越快，每次尝试的思考时间，平均从第一次的 17.4 分钟，降到第 6 到第 10 次的 4.9 分钟。

### 和以前方法的对比

和以前的方法比，SIMON 不指挥现成的走路策略，而是直接写每秒 50 帧的全身动作，自己写求解器，学到的东西在会话之间传下去，还能编译成不用大模型的生成器。

附录里有个细节。在爬行任务上，只带文字经验、没有可执行的爬行技能，反而更慢，用了 811 次试验，而从空白开始、但给了现成爬行片段的会话，只用了 478 次。

我的判断是，这篇最值得关注的，是把递归自我改进放到了物理世界里。改进的对象是外置文件，经验要有试验证据，技能要真正解决过问题，所以每一轮的进步都能查到来源。

我的判断是，爬行的例子也说明，能执行的代码技能比文字经验更好迁移。

### 局限

作者自己列了几条局限。第一，规划器只用头部深度相机，侧身走时视野被切掉，近处还有遮挡，所以窄门和小物体抓取没有在真机上部署规划器。

第二，跑酷这类动作超出了冻结跟踪器的能力范围。第三，真机学习每次都要几分钟的 API 思考时间。

第四，在开放世界的视觉多样性下，编译出来的代码规则不够用，在 HumanoidDojo 上，SIMON-Gen 只有 14.1%。

还有两点。仿真里合成动作时，Agent 拿到的是完整的场景几何，这是特权信息，部署的规划器拿不到。HumanoidDojo 的主要成绩里，HERO-S 读的是仿真器给的骨盆位姿，完全不用仿真器位姿时，24 小时的成绩是 19.4%，仍然超过三个 50 示范策略和 GPT-6-Astra。

### 未来方向

作者提出一个双向飞轮，代码合成整理出验证过的数据，训练更强的跟踪器和策略，它们又扩大 Agent 能合成的动作范围。作者也提到，动作合成和跟踪器可以共同进化。

我的判断是，这相当于把递归再往下推一层。现在只有上层的代码和经验在自我改进，底层跟踪器是冻结的，如果底层也能跟着变，才更接近完整的递归自我改进。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from UIUC, Amazon FAR and Stanford, and it's called Do as SIMON Says. A coding agent writes whole-body motion for a humanoid robot, tests it, fixes it, and gets better as it goes.

It's a recursive self-improvement paper, RSI for short. But nothing here touches model weights. The model stays frozen. What grows is the agent's own store of lessons, skills and tool code, which the next round picks up and reuses.

### Problem

Some background first. A common setup for humanoids is a fast-and-slow hierarchy. At the bottom, a high-frequency tracker follows a reference motion. On top, something has to produce that reference.

Trackers have improved quickly. The bottleneck is the top layer: where does the motion come from? Today, nearly every new task needs human teleoperation, motion capture, or task-specific video.

There are three hard parts. First, whole-body motion is high-dimensional. You're coordinating a six-degree-of-freedom floating base and twenty-nine joints, fifty times a second, while staying balanced. Asking a language model to write raw joint angles directly doesn't work.

Second, a motion that looks fine kinematically drifts once a tracker runs it in physics, because of contact, actuator limits and tracking lag. That's the kinematic–dynamic mismatch.

Third, synthesizing every scene from scratch doesn't scale.

### Prior work

Coding agents that write robot code already exist, mostly for tabletop arms. They write, run and debug code, and save verified routines as reusable skills.

But the paper points out that those agents target fixed-base arms, or bases controlled separately from the arms. Humanoid agents so far mostly call fixed skill interfaces, or lean on human validation or policy weight updates.

The strongest baseline in the experiments, ASPIRE, follows that split design. The agent commands a learned walking policy and adds upper-body inverse kinematics on top.

### Key idea

SIMON rests on three ideas. One: high-dimensional whole-body motion can be produced by editable code.

Two: put the reference motion next to what actually happened in physics, and the mismatch behind a failure becomes visible.

Three: language-only recursive self-improvement. Verified reflections, tools and skills are distilled into transferable context, with no weight updates.

This overview figure is the whole loop. The agent writes a motion program, runs it to get a fifty-hertz whole-body reference, hands that to a physical verifier, gets back the outcome and diagnostics, and revises the program.

### Method

Each motion program is a piece of Python with three parts: tool functions, like inverse kinematics; a composer that chains the task phases; and parameters computed from the scene, like squat depth, so one program adapts to different objects and placements.

When the supplied tools fall short, SIMON writes its own. It has no web access and no extra packages, only standard numerical libraries, and it builds things like leg inverse kinematics and trajectory-optimization solvers.

Top right in this figure is one it wrote during the real-robot fridge task: leg inverse kinematics that keeps both feet in place during a squat.

The physical verifier is a global tracker the authors trained, called HERO-S. On top of tracking joints, it uses odometry to correct where the body is in the world, and corrects hand position error too. That matters because footsteps and grasps in a scene are specified in world coordinates.

And the verifier returns more than pass or fail. It reports the first unmet criterion, trajectories, contact forces and rendered frames.

Each iteration has seven steps. Inspect the diagnostics, cluster scenes by failure mechanism, pick the biggest cluster, state a falsifiable hypothesis, revise the program with offline checks, verify on a batch of scenes, keep the new program only where it beats the old one, and log the verified lesson.

Here's where the recursion lives. SIMON keeps four files. Two are local: an iteration log of hypotheses and results, and a frontier holding each scene's best program, so a retry can never regress.

The other two carry over. The experience file only admits rules backed by trial evidence; unverified guesses stay out. The skill library holds parameterized programs that have solved something, each with a trigger saying when it applies.

When a new session starts, the local files reset, but experience and skills stay, so each round builds on the last. Several sessions can even run at once, sharing the same experience and skills.

After a task family is learned, a coding agent compiles the skills into a standalone Python generator called SIMON-Gen. It makes no language-model calls at test time, so it can generate data in bulk.

Here's an example. Crouching under a desk, the first plan solved only fifty-four percent of scenes. The ankles hit their limit, the body couldn't get low enough, and it hit the rear rail. SIMON shifted the body eight centimeters back with deeper pitch and predicted at least seventy percent of the remaining scenes would pass. Eighty-six percent did, with no more rail contact.

Another one: setting a box down, it tilted forty-nine degrees. SIMON reformulated the arm motion as a second-order cone program and re-solved it. Tilt dropped to zero point four degrees, and all five placements stayed upright, up from three.

### Results

The authors built a simulated benchmark of eighteen hundred fifty-six randomized scenes in three families: navigation, including stairs, low clearance and narrow gaps; grasping and placing unseen household objects; and two-handed box carrying. The robot is a Unitree G1.

The coding agent is Claude Opus 5.5, with four hours per group of a hundred twenty-eight scenes and up to ten trials per scene. Every baseline coding agent gets a learned walking policy. SIMON gets no walking policy and no motion bank. "From scratch" here means motion knowledge; the HERO-S tracker underneath is pretrained.

Table I has the result. A single SIMON session solves ninety-eight point four percent of scenes, at two hundred seventy-eight dollars per run.

The best baseline, ASPIRE, reaches seventy-six point five percent, at one point eight times SIMON's cost per solved scene. EmbodiedSWE gets eighteen point one, CapAgent0 twenty-three point two, and a plain kinematic planner with no agent twenty-one point six.

The gap is widest where the whole body has to work together. Grasp-and-place is seventy point one versus ninety-seven. Box carrying is sixty-five point four versus ninety-eight point two. The authors' explanation: a walker that only takes velocity commands can't coordinate a deep squat with a two-handed squeeze.

The ablations are in Figure 6. Swap self-scheduling for a fixed scene order, and completion falls from ninety-eight point four to thirty-nine point seven percent. Remove the experience and skills, and it falls to sixty-seven point two, at twenty-two times the cost per solved scene. Replace HERO-S with SONIC, a tracker that only works locally, and it falls to fifty-six point six.

Does the self-improvement actually help? Look at Figure 7. On manipulation, give each scene a fresh session carrying only the accumulated experience and skills, and first-attempt success climbs from thirty-four point seven percent on the first five scenes to seventy-seven point three on scenes eighty-one through a hundred twenty-eight. Isolated sessions with no carried context get twenty point seven.

SIMON-Gen, with no language-model calls, solves ninety-one point six percent of unseen scenes on the first try, and ninety-seven point six within ten. The comparable EmbodiedSWE-Gen spends four hundred forty-three dollars per run on model calls and still reaches only eighteen point three within ten.

On the public SIMPLE benchmark's ninety test layouts, SIMON-Gen solves eighty-nine with zero demonstrations. The best policy trained on a hundred demos solves eighty-four, and ATLAS, which uses one human video plus online reinforcement learning, solves eighty-seven.

On the forty tasks of HumanoidDojo, after forty-eight hours of exploration, SIMON reaches forty-eight point three percent, against thirty point eight for the best fifty-demo policy. From the default starts, SIMON gets forty-eight point eight, and GPT-6-Astra gets four point eight.

Now the real robot. SIMON-Gen produces about six hundred thousand episodes, which train a vision-language planner that sees only the head depth camera. On a real G1 doing navigation and box carrying, it succeeds in fifty-three of sixty trials.

The more striking part is learning directly on the robot. No simulator, no demonstrations, frozen weights, just the head RGB-D camera, plus general lessons carried over from simulation. Across six two-stage tasks, like opening a fridge to fetch a can, full-task success averages sixty percent, and fifty-four on the five unseen tasks.

It also gets faster. Thinking time per trial, meaning coding plus verification, drops from seventeen point four minutes on the first trial to four point nine minutes on trials six through ten.

### Comparison

Compared with earlier work, SIMON doesn't command an off-the-shelf walker. It writes fifty-hertz whole-body motion directly, builds its own solvers, passes what it learns between sessions, and compiles it into a generator that needs no language model.

One detail in the appendix stands out. On crawling, carrying over text lessons without an executable crawl skill was actually slower: eight hundred eleven trials, versus four hundred seventy-eight for a session that started empty but was given ready-made crawl clips.

My read is that the real contribution is putting recursive self-improvement into the physical world. What improves is a set of external files, lessons need trial evidence, and skills must have actually solved something, so every gain can be traced to its source.

My read is that the crawling case also shows executable code skills transfer better than written lessons.

### Limitations

The authors list several limitations. First, the planner sees only through the head depth camera. Side-stepping clips the field of view and close range brings occlusion, so the planner wasn't deployed on hardware for narrow gaps or small-object picks.

Second, agile moves like parkour are beyond what the frozen tracker can do. Third, learning on hardware costs minutes of API thinking time per trial.

Fourth, with open-world visual diversity, compiled code rules run out of road. On HumanoidDojo, SIMON-Gen manages only fourteen point one percent.

Two more caveats. During simulated synthesis, the agent gets full scene geometry, which is privileged information the deployed planner never sees. And in the headline HumanoidDojo numbers, HERO-S reads the simulator's pelvis pose. With no simulator pose at all, the twenty-four-hour score is nineteen point four percent, which still beats three of the fifty-demo policies and GPT-6-Astra.

### Future work

The authors propose a two-way flywheel. Code synthesis curates verified data to train stronger trackers and policies, and those expand what the agent can synthesize. They also point to the motion synthesis and the tracker evolving together.

My read is that this pushes the recursion one level down. Right now only the top-level code and lessons improve, while the tracker stays frozen. If the tracker can improve along with them, that's much closer to full recursive self-improvement.

That's today's Daily Frontier Papers. The paper is linked in the description.

