# Robots Should Not Start Over

**机器人别再每次从头来**

- 论文 Paper: [arXiv 2612.05284](https://arxiv.org/abs/2612.05284)
- 单位 Affiliation: 南京大学、蚂蚁集团等
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-07
- 视频 Videos: [YouTube 中文](https://youtu.be/iQMlyRbEN2I) · [YouTube English](https://youtu.be/4t6uhY6OxEY) · [B站](https://www.bilibili.com/video/BV1aqkSzJEiU)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇南京大学和蚂蚁集团等单位的论文，标题很直接，叫 Robots Should Not Start Over，机器人不应该每次都从头开始。

方法叫 SnowBall。它想让机器人把过去的尝试，不管成功还是失败，都变成下次能用的经验，而控制机器人的大模型本身是冻结的，参数一个都不改。

### 问题

先说背景。现在有一类做法，是把现成的视觉语言模型，也就是 VLM，直接放进机器人的控制回路，让它看着画面选动作。

作者指出，下一步的难点是，让执行中得到的反馈，在这一回合之外也有用。不然每个新回合，机器人都等于从头开始。

而且光把经验存下来还不够。同一个动作，上次成功了，这次换了抓取姿势、接触的几何形状或者任务背景，结果就可能不一样。不分条件地照搬，反而会把不合适的动作带进新任务。

### 以前的方法

相关工作有几条线。一条是让大模型写机器人控制程序，或者直接选动作，比如 Code as Policies。

另一条是记忆。Reflexion 在同一任务的多次尝试之间保留文字反思，ExpeL 从训练任务里总结经验。机器人领域也有 RoboMemory、PhysMem 这些工作，保存物理经验。

还有一条是训练出来的视觉语言动作模型，也就是 VLA，比如 π0 和 π0.5，直接从机器人数据里学动作。

作者说，SnowBall 也保存条件和证据，区别在于，执行的 VLM 能直接查看条件案例、可复用知识和整段历史，里面还可以有带适用条件的具体数值。

### 核心想法

核心想法一句话，经验要带着适用条件。

每条经验不只记录做了什么，还写清楚在什么条件下成立，有哪些证据。用的时候，模型把这些条件和眼前的情况对比，决定照搬、调整，还是不用。

用完之后，结果又反过来修订这条经验的内容和适用范围。经验指导执行，执行再修正经验，作者把它叫作一个递归的循环。

这张总览图，上面是 VLM 直接控制机器人，下面是原始证据怎么变成条件案例和可复用知识。

### 方法

具体分四块。第一块是控制接口。冻结的 VLM 直接输出数值动作，也就是机械臂末端的目标位姿和夹爪指令，再由运动学模型和运动规划器换算成关节指令。

模型还能做测量。有带深度的 RGB-D 相机时，它可以在图像上选一个点，查到这个点的三维位置，用来确定抓哪里、怎么抓。测量不需要动机器人。

动作有两种走法。一种是单步移动，走一小段就返回反馈。另一种是分阶段计划，先给预览，模型批准后执行到它指定的下一个观察点，再决定继续还是调整。

每次执行完，系统返回图像、机器人状态，还有一张执行回执，记录实际跑了哪些指令，这些连起来就是一条完整的执行记录。

第二块是经验的表示，分三层。最底层是原始证据，就是这些执行记录。中间是条件案例，描述一次具体的交互，保留相关条件、动作、反应和没弄清的地方。最上层是可复用知识，回答反复出现的控制问题，写明适用条件，并链接到证据。

比如一条知识可以描述，夹着的记号笔，笔尖相对机械臂末端在哪里，写字时就能放准。另一条可以说明，哪种抓法能让物体的开口露在外面，方便后面插入。

第三块是有条件地复用。回合开始前，一个单独的记忆 Agent 根据任务挑出相关经验。执行中，VLM 可以就下一步提问，系统用关键词和语义检索，把知识连同适用条件一起返回。

记录里的数值参数，只有在坐标系、配置和物理条件都对得上时，才直接复用。思路还适用、但几何形状不同时，模型会按当前测量重新选参数。

例子是，一块盘子曾经斜卡在柱子上，靠重新抓取再抬起解决了。后来一个圆环也卡在相似位置，模型检索到这个案例，用了同样的恢复策略，但抓取点按圆环自己的形状重新选。

第四块是递归修订。模型执行时可以标注用了哪条经验，记忆 Agent 就能拿结果去比对，给它加支持，或者修改内容和适用条件，支持和冲突的证据都会保留。

比如做吐司时，夹爪松开前还没确认面包片进了槽，结果面包片往外倒，后来出现在吐司机外面。这次反应被记成一个条件案例，作为松手前先检查面包片下沿这条知识的证据。

回合结束后，记忆 Agent 还会回看整段动作。比如一种抓法能把物体抬起来，却挡住了后面要插入的开口，这类任务层面的知识也会沉淀下来。

### 实验和效果

先看仿真。评测用 RoboDojo 基准的 42 个任务，跑 50 轮，每轮从空的经验库开始。每个回合最多调用执行 VLM 150 次，记忆 Agent 100 次。模拟器的特权信息和评测结果，两个模型都看不到。仿真里，执行用 GPT-6-astra，记忆管理用 GPT-6.1-Sol。

结果在表 1。SnowBall 平均分 62.91，成功率百分之 56.50，两项都排第一。第二名是 GO-3 Nano Preview，排行榜上一个带学习型动作策略的方法，平均分 61.90，成功率百分之 56.42，差距很小。

需要注意，表里其他方法是排行榜上报告的结果，用的是各自的评测协议，不是作者在同一条件下重跑的。分维度看，SnowBall 在记忆这一项最突出，得分 89.83。

再看没见过的设置。作者在四个任务上，每个任务用 20 个随机设置建一个经验库，固定住，在剩下的设置上和空库对比。三个随机种子合起来，四个任务全都更好，平均成功率从百分之 27.3 提到百分之 35.5。

经验也能跨任务传下去。一个经验库连续跑两轮 42 个任务，第二轮里有 19 个任务的动作引用了继承下来的知识，知识条目从 97 条增加到 164 条。

图 4 有个例子。叠积木时，规划器两次拒绝了路径，模型用上了之前见过的恢复办法，先把积木放到桌上，再换另一只手臂抓起来，完成堆叠。

然后是真机。作者用 Franka 机械臂做了四个任务，把鸭子放进纸盒，把苹果推到白纸上，写一个数字，往瓶子里倒水。

对照组是 Native Codex，也就是原生的 Codex Agent 循环。两边执行都用冻结的 GPT-6-astra，相机、底层控制和决策预算都一样。

每个任务做 10 次，SnowBall 从空库开始一路积累。40 次里它成功 30 次，Native Codex 成功 17 次，四个任务都是 SnowBall 更多。

作为参考，用 DROID 数据训练的 π0.5 和 π0 两个现成策略，放鸭子分别成功 19 次和 18 次，每个任务 20 次。但另外三个任务里，只有 π0.5 推成了两次苹果。

经验积累的效果也看得到。在只用成功经验更新的实验里，从第一次成功到第十次，控制决策明显变少，倒水从 67 次降到 39 次，总 token 下降了百分之 52 到 63。作者也说明，中间有起伏。

最后是跨机器人。在双臂 Piper 上用五个分拣果蔬的回合建库，只读地拿到 UR 和 ARX 上用。各 20 次试验，UR 从 11 次成功提到 14 次，ARX 从 7 次提到 9 次。

### 和以前方法的对比

消融实验看哪些设计真的有用。表 2 是控制接口，去掉深度、相机标定和几何测量，成功率从百分之 52.4 掉到 29.4，影响最大。只允许单步移动，掉到 48.4。

表 3 是经验库结构。完整三层库在四个任务上成功次数都最多，合起来百分之 34.7。去掉条件案例是 32.3，知识写进去就不再修改的只追加版本是 31.3。

我的判断是，这篇最有意思的地方，是完全不训练模型，把提升放在了模型外面这一层，也就是控制接口，以及经验怎么组织、怎么喂给模型上。真机上同一个执行模型，从原生 Codex 循环换成 SnowBall 这套框架，40 次里从 17 次成功变成 30 次，这一层的差别是实打实的。

我的判断是，也要看到，三层库只比两层版高 2.4 个百分点，比只追加版高 3.4 个百分点，条件案例和修订各自贡献多少，还需要更多实验确认。

### 局限

论文没有单独列局限，但从它自己的数据能看出几点。第一，表 1 里，精度和长流程两个维度，SnowBall 明显落后 GO-3 Nano Preview，精度得分 45.35 对 78.65，长流程 50.40 对 68.21。

第二，成本不低。表 3 里，单个回合平均用大约 366 万到 1823 万 token，四个任务里有三个在 1600 万以上。

第三，真机实验规模小。每个任务 10 次，跨机器人每种条件 20 次，ARX 只多了两次成功。

第四，绝对成功率还不高。在没见过的设置上，用了经验库，平均成功率也只有百分之 35.5。

### 未来方向

论文的结论是，过去的尝试可以在不改模型参数的情况下指导未来的动作，新回合开始了，机器人却不必从头再来。

我的判断是，下一步值得看两件事。一是降成本，一个回合上千万 token，离部署还远。二是这些经验能不能反过来训练 VLA，把记忆变成模型自己的能力。

我的判断是，对做机器人 Agent 的人，这篇给了一个实用的思路，记忆别只存成功案例，要存条件、存证据，也要允许被推翻。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Nanjing University, Ant Group and collaborators, and its title is the whole argument: Robots Should Not Start Over.

The system is called SnowBall. The goal is to turn everything a robot has already tried, successes and failures alike, into experience it can use next time, while the model that controls the robot stays frozen. Not a single weight changes.

### Problem

Some background first. A growing line of work drops an off-the-shelf vision-language model, a VLM, straight into the robot's control loop and lets it pick actions from what it sees.

The authors argue the next challenge is making the feedback from one execution useful beyond that execution. Otherwise every new episode is a fresh start.

And simply storing experience isn't enough. An action that worked last time can fail this time if the grasp, the contact geometry or the task context has changed. Reuse memory without accounting for that, and you carry the wrong action into the next task.

### Prior work

Related work runs along a few lines. One has language models write robot control programs or pick actions directly, in the style of Code as Policies.

Another is memory. Reflexion keeps verbal reflections across attempts at the same task, and ExpeL extracts insights from training tasks for later ones. In robotics, systems like RoboMemory and PhysMem store physical experience, some of it with supporting and opposing evidence.

A third line is trained vision-language-action models, or VLAs, such as pi zero and pi zero point five, which learn actions directly from robot data.

The authors say SnowBall also keeps conditions and evidence, like those memory systems. The difference is that the execution VLM gets direct access to the conditional cases, the reusable knowledge and the episode history, which can include concrete numbers along with the conditions under which they hold.

### Key idea

The core idea fits in one line: experience should carry its conditions.

Each piece of experience records not just what was done, but when it holds and what evidence backs it. At use time, the model compares those conditions with the scene in front of it and decides whether to reuse, adapt, or ignore it.

Then the outcome feeds back to revise that same entry, its content or its scope. Experience guides execution, execution refines experience. The authors describe it as a recursive loop.

In this overview figure, the top shows the VLM controlling the robot directly, and the bottom shows raw evidence turning into conditional cases and then reusable knowledge.

### Method

There are four parts. First, the control interface. SnowBall has a frozen VLM output numerical actions, meaning end-effector pose targets and gripper commands, and the robot's own kinematic model and motion planner turn those into joint commands.

The model can also take measurements. With a calibrated RGB-D camera, one that also measures depth, it can pick a point in the image and get that point's 3D position in the world frame, which tells it where and at what angle to grasp. Measuring doesn't move the robot.

Motion comes in two forms. A single bounded move runs a short step and reports back. A staged motion plan comes with a preview first; once the model approves it, the robot runs up to the next observation point the model chose, and the model decides whether to continue or adjust.

After every execution, the system returns images, the measured robot state, and an execution receipt listing the commands that actually ran. The request, the receipt and the before-and-after views together form one complete record.

Second, how experience is represented. The library has three layers. At the bottom is raw evidence, those execution records. In the middle are conditional cases, each describing one specific interaction, with the relevant conditions, the action, the response, and whatever stayed unresolved. At the top is reusable knowledge, which answers recurring control questions, states when it applies, and links back to its evidence.

The paper's examples: one entry can describe where a held marker's tip sits relative to the end effector, so the robot can place the tip when writing. Another can describe a grasp that keeps an object's opening clear for a later insertion.

Third, conditional reuse. Before an episode, a separate memory agent picks relevant experience from the task instruction. During execution, the VLM can ask a question about its next move, and the system uses keyword and semantic search to return matching knowledge along with its conditions.

Recorded numbers are reused only when the reference frame, the configuration and the physical conditions still match. When the strategy still applies but the geometry is different, the model picks new parameters from fresh measurements.

Here's the example. An earlier case recorded a plate stuck at a tilt on a peg, freed by regrasping and lifting. Later a ring got stuck the same way. The model retrieved the plate case and used the same recovery, but chose the grasp point from the ring's own geometry.

Fourth, recursive revision. When the model acts, it can tag which experience it relied on, so the memory agent can check the outcome against that entry. New observations can add support, or trigger a change to the content or the conditions, and a revised entry keeps both the supporting and the conflicting evidence.

In a toast-making task, for instance, the gripper opened before anyone had confirmed the slice was in the slot. The slice tipped outward and later turned up outside the toaster. The memory agent filed that as a conditional case, supporting an entry that says to check the slice's lower edge before letting go.

When an episode ends, the memory agent can also review the whole sequence to see how earlier choices shaped later steps. A grasp might lift an object fine but block an opening needed for an insertion later on, and that kind of task-level lesson gets kept too.

### Results

First, simulation. The benchmark is RoboDojo: forty-two tasks, run for fifty rounds, each round starting from an empty library. Each episode gets up to one hundred and fifty calls to the execution VLM and one hundred to the memory agent. Privileged simulator information and the benchmark's verdicts are kept away from both models and out of the library. In simulation, execution runs on GPT-6-astra and memory management on GPT-6.1-Sol.

The results are in Table 1. SnowBall averages a score of sixty-two point nine one and a success rate of fifty-six point five percent, first on both. Second is GO-3 Nano Preview, a leaderboard entry that uses a learned action policy, at sixty-one point nine and fifty-six point four two percent. That's a narrow margin.

One caveat: the other rows are leaderboard results under their own reported protocols, not reruns under the authors' setup. Broken down by dimension, SnowBall stands out most on memory, scoring eighty-nine point eight three.

Next, does experience help on settings it hasn't seen? For four tasks, the authors built a library from twenty random settings per task, froze it, and compared it with an empty library on the remaining settings. Across three seeds, all four tasks improved. Average success went from twenty-seven point three to thirty-five point five percent, or from one hundred and thirty-three to one hundred and seventy-one successes out of four hundred and eighty trials.

Experience also carries across tasks. In another run, one library went through two rounds of all forty-two tasks. In round two, actions in nineteen tasks cited knowledge inherited from round one, and the number of knowledge entries grew from ninety-seven to one hundred and sixty-four.

Figure 4 has an example. While stacking blocks, the planner rejected two paths to the stack. The model drew on a recovery it had seen before: set the block down on the table, pick it up with the other arm, and finish the stack.

Then real robots. On a Franka arm, the authors ran four tasks: put a duck in a paper box, push an apple onto a white paper area, write a digit, and pour water into a bottle.

The baseline is Native Codex, the stock Codex agent loop with its own history management and context compaction. Both sides use frozen GPT-6-astra for execution, with the same cameras, the same low-level control, and the same decision budget per task.

Ten trials per task, with SnowBall starting from an empty library and building it up as it goes. Out of forty trials, SnowBall succeeds in thirty, seventy-five percent, against seventeen, or forty-two point five percent, for Native Codex. SnowBall wins on every task.

For reference, the authors also ran two off-the-shelf policies trained on the DROID dataset, pi zero point five and pi zero, twenty trials per task. They're good at the duck, with nineteen and eighteen successes. But across the other three tasks, the only success is pi zero point five pushing the apple twice.

You can also watch experience build up. In a run that updated the library only after successes, the control decisions needed fell from the first success to the tenth: from sixty-seven to thirty-nine for pouring, and from forty-four to twenty-six for writing. Total tokens fell by fifty-two to sixty-three percent. The authors note it wasn't a smooth decline; both measures went up at points along the way.

Finally, across robots. On a dual-arm Piper, five produce-sorting episodes built a library, which was then handed, read-only, to a UR and an ARX robot. Over twenty trials each, UR went from eleven successes to fourteen, and ARX from seven to nine.

### Comparison

The ablations ask which design choices matter. Table 2 covers the control interface. Remove depth, camera calibration and geometric measurement, and success drops from fifty-two point four to twenty-nine point four percent, the biggest hit. Allow only single moves, no staged plans, and it drops to forty-eight point four.

Table 3 covers the library structure. The full three-layer library gets the most successes on all four tasks, thirty-four point seven percent pooled. Without the conditional-case layer it's thirty-two point three. An append-only version, where knowledge is never revised once written, gets thirty-one point three. The full library uses seventeen point nine percent fewer tokens per episode than the two-layer version, and eight point six percent more than append-only.

My read is that the interesting part is that nothing gets trained. The gains come from the layer around the model: the control interface, and how experience is organized and fed to it. On the real robot it's thirty out of forty against seventeen for the same model in a stock Codex loop, which shows this layer makes a real difference with the model held fixed.

My read is also that the margins in the library ablation are thin: two point four points over two layers, three point four over append-only. How much each piece, the cases and the revisions, really contributes needs more experiments.

### Limitations

The paper has no limitations section, but its own numbers point to a few. First, in Table 1, SnowBall trails GO-3 Nano Preview clearly on precision and long-horizon tasks: forty-five point three five against seventy-eight point six five on precision, and fifty point four against sixty-eight point two one on long-horizon.

Second, cost. In Table 3, a single episode averages roughly three point seven to eighteen point two million tokens, and three of the four tasks are above sixteen million.

Third, the real-robot experiments are small: ten trials per task, and twenty per condition for the cross-robot test, where ARX moves from seven successes to nine, a difference of two.

Fourth, absolute success is still modest. On unseen settings, even with the library, average success across the four tasks is thirty-five point five percent.

### Future work

The paper's conclusion is that past attempts can guide future actions without changing model weights. A new episode begins, but the robot need not start over.

My read is that two things are worth watching next. One is cost, since up to eighteen million tokens per episode is a long way from deployment. The other is whether experience gathered this way can be used to train VLAs, turning memory into the model's own skill.

My read, for anyone building robot agents, is that this paper offers a practical rule: don't just store what worked. Store the conditions, store the evidence, and let entries be overturned.

That's today's Daily Frontier Papers. The paper is linked in the description.

