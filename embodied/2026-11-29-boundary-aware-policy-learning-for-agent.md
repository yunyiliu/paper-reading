# Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation

**机器人失败常在交接那一刻**

- 论文 Paper: [arXiv 2611.32238](https://arxiv.org/abs/2611.32238)
- 单位 Affiliation: 电子科技大学、上海人工智能实验室、同济大学、上海创智学院
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-11-29
- 视频 Videos: [YouTube 中文](https://youtu.be/dhn9m1G_gzg) · [YouTube English](https://youtu.be/bBQZA4etzQY) · [B站](https://www.bilibili.com/video/BV1MT1LzXEFF)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇电子科技大学和上海人工智能实验室等单位的论文，题目是 Boundary-Aware Policy Learning，意思是，带着边界意识去训练机器人策略。

它盯住的是机器人系统里一个很具体的环节，大模型 Agent 应该在什么时候、什么位置，把机械臂交给一个学出来的控制策略。

### 问题

先说背景。现在一种流行的做法，是让多模态大模型当 Agent，通过调用工具来拍照、找物体、规划步骤，出错了再补救，这些都是任务层面的事。

但真正去抓、去按、去插，这种和物体接触的动作，Agent 做得并不好，学出来的视觉运动策略反而擅长。所以系统会把两者接起来，Agent 指挥全局，接触的部分交给策略，常见的就是 VLA，视觉语言动作模型。论文把这种组合叫做 Agent 编排的机器人操作。

问题出在交接那一刻。一个策略，只有从一部分起始状态出发才靠得住，Agent 却可能在这个范围之外把控制权交给它。作者把这个靠得住的范围，叫做策略的交接边界。

用整段任务训练出来的策略，交接边界又窄，又说不清楚。结果就是，Agent 往往从一开始就把整个任务丢给策略，策略失败了，Agent 调整一下机械臂再交一次，可这次又落在边界外面，于是又失败。

### 以前的方法

以前的系统，主要在 Agent 这一侧想办法。论文的主要对比对象 Harness VLA 就是这一类，策略冻结不动，让 Agent 通过探索去摸索什么时候、在哪交接，再把经验写进记忆。

还有一类干脆不用学出来的策略，比如 AGP 让 Agent 在运行时自己写程序控制机械臂，ORA 给 Agent 一套预设的感知和运动工具。

作者的看法是，在 Agent 这一侧加探索、加记忆、加验证，都改变不了边界本身，因为边界主要是由策略的训练数据决定的。

### 核心想法

所以这篇换了个方向，从策略这一侧下手。核心想法是，通过训练去定义交接边界，再把它扩大，而不是靠提示词约束 Agent，或者让 Agent 自己去试。

这张图是整体思路。a 部分是普通做法，边界又窄又模糊。b 部分是第一步，叫边界显式训练，让边界变宽、变清楚。c 部分是第二步，叫边界扩展的自我改进，让 Agent 可以更早交接。

### 方法

先看第一步。作者先给两边分工，策略只负责每个任务里和物体接触的那一小段，比如抓起订书机，其余的移动和搬运都归 Agent。

然后专门采集这些接触片段的示范，起点散布在目标物体周围的各种位姿上，这样边界就宽。在 RoboTwin 2.0 上，他们从 50 个任务里整理出 147 个子任务，一共 2699 条示范，大约 2.9 小时，用来微调预训练好的 π0.5 策略。

因为数据是按固定规则采的，边界也就说得清楚。交接协议把这些规则写进 Agent 的提示词，比如把夹爪放到抓取点上方 8 到 12 厘米，不需要示例图片，同一套规则用于所有任务。

每次交接是这样的，Agent 先用感知工具找到物体，用一次规划器运动把夹爪送进边界，然后调用策略，最多跑四个动作块，每块 50 个动作。跑完之后，Agent 看新的画面检查结果，如果失败，就重新把夹爪移回边界，再调用一次。

这样交接是可靠了，但也有代价，策略只管接触那一段，剩下的都要靠 Agent 一次次调用大模型，又慢又贵。

第二步就是解决这个问题。系统先跑出整个任务的成功轨迹，拿来当训练数据，但这些轨迹里有不少多余动作，比如反复调整机械臂姿态，或者策略失败后的重试。

所以作者用一个负责整理的 Agent，把每一段标成有用或者多余，留下有用的部分当参考，再让 Agent 在同一个场景里照着参考重新执行一遍，避免直接剪掉之后状态出现跳变。这样得到的数据叫 D1，每个任务 30 条，一共 1500 条。

然后把策略在原来的接触片段和 D1 上一起重新训练。这样它既能听整任务的指令从头做起，也保留了单独完成一个接触片段的能力。交接协议也跟着更新，Agent 先从初始位置把整个任务交给策略，卡住了或者出错了，再退回到逐段交接。

### 实验和效果

实验在两个仿真基准上做，RoboTwin 2.0 和 RoboDojo。在 RoboTwin 上，采数据和探索都在干净场景里，评测分两种，干净场景，和官方的随机化场景，随机化会换背景纹理、加干扰物、改光照。

作者自己跑的所有基于 Agent 的方法，包括他们自己的系统，Agent 都用 Claude Opus 5.5，高推理强度。

结果在表 1。在随机化场景下，这个系统成功率 98.4%，Harness VLA 是 72.0%，高 26.4 个百分点。在 RoboDojo 的三个子集上，平均 69.2%，比 Harness VLA 的 40.8% 高 28.4 个百分点。

有一组对比很说明问题。单独的 π0.5 整任务策略，干净场景是 85.8%，一随机化就掉到 40.0%，Harness VLA 也从 96.0% 掉到 72.0%，而这个系统在随机化场景没有下降。不过在干净场景里，它是 95.6%，比 Harness VLA 略低一点。

再看第二步自我改进。在 RoboTwin 全部 50 个任务上，每个回合的 API 成本平均降了 41.3%，时间降了 37.5%，大模型调用次数少了大约四成，成功率没有下降。

他们又在 30 个任务上做了第二轮，成本和时间再降 18% 到 27%，成功率保持在 98% 以上。

还有一个附带发现。用整理后的系统轨迹训练的策略，和用同样数量专家示范训练的策略，不带 Agent 单独跑，成功率差距在 3 个百分点以内。作者认为，这个系统本身也可以当成采集训练数据的工具。

### 和以前方法的对比

为什么能高出这么多，作者做了边界分析。先看策略本身，从训练时的起点出发，干净场景成功率 93.2%，随机化场景 89.8%，换成没见过的新起点，也有 83.7%。

再看 Agent 实际在哪交接。91.1% 的第一次交接，离训练轨迹在 40 毫米以内，在这个范围里，策略的成功率至少是 82.2%。也就是说，Agent 基本都把控制权交在了策略靠得住的地方。

反过来看 Harness VLA。它的 Agent 几乎每次都从初始位置把整个任务交出去，这些回合只有 71.5% 成功。Agent 调整机械臂后再交接时，夹爪平均离训练轨迹 80.1 毫米，这样的回合只有 36.8% 成功，作者也提醒，这些回合本身可能更难。

消融实验在这张图。只把 Harness VLA 的策略换成他们的，成功率从 72.0% 升到 93.0%。只给它加上交接协议，升到 86.0%。两样都加，才是 98.4%。两部分都有贡献，单看这组数字，换策略带来的提升更大。

这张图是一个把杯子放到杯垫上的例子。Harness VLA 一开始就交出整个任务，策略没抓住杯子，还把它碰下了桌，Agent 最后放弃。他们的系统在第一步之后，策略只负责抓杯子，这一回合用了 16 次大模型调用，191 秒。自我改进之后，Agent 一次调用策略就完成了整件事，只用了 4 次调用，135 秒。

我的判断是，这篇真正有意思的地方，是把交接这件事从提示词技巧，变成了可以用数据来设计的东西。边界由采集规则决定，同一套规则再原样告诉 Agent，两边说的是同一种语言。

### 局限

先说一个很重的依赖。表 2 换了 Agent 用的大模型，策略和协议都不变，其他四个模型的成功率在 67.7% 到 85.0% 之间，而 Claude Opus 5.5 是 98.7%。同一个模型降低推理强度，成功率也会掉到 80.3%。也就是说，Agent 用哪个模型，对结果影响很大。

而且便宜的模型不一定省钱。DeepSeek-V4.1-Flash 的 token 单价不到 GPT-6.1 Sol 的六分之一，但每个回合花了 0.62 美元，比后者的 0.26 美元还高，因为它失败更多，调用次数也更多。

系统在随机化场景的 500 个回合里失败了 8 次，其中四次用完了调用次数或时间上限，两次是 Agent 的规划器运动把物体碰倒。另外有一次，闹钟放在从正上方按不到的位置，Agent 只好用倾斜的姿态交接，和训练时的起点不一样，策略就没能完成。

作者自己写了两条局限。第一，整理数据时，失败和重试的片段都被扔掉了。第二，交接协议只用规则来描述边界，Agent 没法直接知道某个具体位置是否可靠。

还有一点，除了附录里一个真机演示，实验都在仿真里。那次真机演示只有一个任务，把梨和橘子放进白碗，作者也明确说，真机上的定量评测留给以后。

### 未来方向

未来方向上，作者提到两条。一是用 DAgger 或者离线强化学习，把被扔掉的失败片段变成教系统如何从错误中恢复的数据。二是让策略对当前状态输出一个置信度，像 SayCan 那样，让 Agent 能检查每次交接的位置。

我的判断是，这套思路对做机器人 Agent 的团队很实用，交接边界可以设计，也可以随着系统运行慢慢变宽。但接下来要看的是，换到真机，换成更便宜的 Agent 模型，它还能保住多少优势。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Electronic Science and Technology of China and the Shanghai AI Laboratory, among others. It's called Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation.

It zooms in on one small but decisive moment in a robot system: when, and from where, a language-model agent should hand the arm over to a learned control policy.

### Problem

Some background first. A popular recipe today uses a multimodal model as an agent. Through tool calls, it takes pictures, finds objects, plans the steps, and recovers when something goes wrong.

What the agent is bad at is contact: actually grasping, pressing, inserting. A learned visuomotor policy, often a vision-language-action model, or VLA, is good at exactly that. So recent systems combine them. The agent runs the task and hands physical interaction to the policy. The authors call this agent-orchestrated robot manipulation.

The trouble is the handoff. A policy only works reliably from a limited set of starting states, and the agent may hand over from outside that set. The authors call that reliable region the policy's handoff boundary.

A policy trained on whole tasks tends to have a boundary that's narrow and hard to describe. So the agent usually hands over the whole task from the very start. When the policy fails, the agent nudges the arm and tries again, but often from outside the boundary, so it fails again.

### Prior work

Existing systems mostly attack this from the agent side. The main baseline here, Harness VLA, keeps the policy frozen and lets the agent learn when and where to hand over through exploration, writing what works into a memory.

Other systems skip the learned policy altogether. AGP has the agent write its own control programs at run time, and ORA gives the agent a fixed set of perception and motion tools.

The authors' point is that exploration, memory and verification on the agent side can't change the boundary itself. The boundary is set mainly by the data the policy was trained on.

### Key idea

So this paper works from the policy side. The idea is to define the handoff boundary through training, then widen it, instead of constraining the agent with prompts or making it discover the boundary by trial and error.

This figure lays it out. Panel a is the usual setup, with a narrow, fuzzy boundary. Panel b is step one, boundary-explicit training, which makes the boundary wide and well defined. Panel c is step two, boundary-expanding self-improvement, which lets the agent hand over earlier.

### Method

Step one starts with a division of labor. The policy handles only the contact segment of each task, say, picking up the stapler, and the agent does everything else, including moving and carrying.

They then record demonstrations of just these contact segments, starting from many different poses around the target object, which is what makes the boundary wide. On RoboTwin 2.0 that's one hundred forty-seven subtasks drawn from fifty tasks, two thousand six hundred ninety-nine demonstrations, about two point nine hours, used to fine-tune a pretrained pi zero point five policy.

Because the data follows fixed collection rules, the boundary is easy to state. A handoff protocol puts those rules into the agent's prompt, for example, place the gripper eight to twelve centimeters above the grasp point. It needs no example images, and the same rules apply to every task.

A single handoff goes like this. The agent finds the object with its perception tools and moves the gripper into the boundary with one planner motion. Then it calls the policy for at most four action chunks of fifty actions each. Afterwards the agent checks fresh camera images, and if the segment failed, it moves the gripper back into the boundary and calls again.

That makes handoffs reliable, but there's a cost. The policy only covers the contact segment, so the agent has to do the rest through many slow, expensive language-model calls.

Step two goes after that cost. The system's own successful runs of whole tasks become training data, but those runs are messy, full of repeated pose adjustments and retries after a failed policy call.

So a separate curation agent labels each segment as useful or suboptimal and keeps the useful ones as a reference. The main agent then re-executes the task in the same scene following that reference, which avoids the abrupt jumps you'd get by simply cutting segments out. The result is a dataset called D1, thirty runs per task, one thousand five hundred in total.

The policy is then retrained on the contact segments and D1 together. It learns to do a whole task from the instruction while keeping its ability to do a single contact segment on command. The protocol is updated too. The agent now hands the whole task to the policy from the start, and falls back to segment-by-segment handoffs when progress stalls or a step fails.

### Results

Experiments run on two simulation benchmarks, RoboTwin 2.0 and RoboDojo. On RoboTwin, data collection and exploration happen in clean scenes, and evaluation is done both in clean scenes and under the official randomized setting, which changes textures, adds distractor objects and varies the lighting.

For every agent-based method the authors ran, theirs included, the agent is Claude Opus 5.5 at high reasoning effort.

The main results are in Table 1. In randomized scenes, the system reaches ninety-eight point four percent success, against seventy-two point zero for Harness VLA, a gap of twenty-six point four points. On RoboDojo, averaged over three subsets, it scores sixty-nine point two, against forty point eight, a gap of twenty-eight point four points.

One contrast is telling. The whole-task pi zero point five policy alone scores eighty-five point eight in clean scenes and drops to forty point zero under randomization. Harness VLA drops from ninety-six point zero to seventy-two point zero. This system doesn't drop at all. In clean scenes, though, its ninety-five point six is slightly below Harness VLA.

Now step two, self-improvement. Across all fifty RoboTwin tasks, API cost per episode falls by forty-one point three percent on average and time by thirty-seven point five percent, with roughly forty percent fewer language-model calls, and no drop in success.

A second round on thirty tasks cuts cost and time by a further eighteen to twenty-seven percent, with success staying above ninety-eight percent.

There's a side result too. A policy trained on curated system runs and one trained on the same number of expert demonstrations, both run without the agent, land within three percentage points of each other. The authors suggest the system can double as a data collector.

### Comparison

To explain the gap, the authors analyze the boundary directly. Their policy alone, from its training start poses, succeeds ninety-three point two percent of the time in clean scenes and eighty-nine point eight in randomized ones, and eighty-three point seven from new, held-out poses.

Then, where does the agent actually hand over? Ninety-one point one percent of first handoffs land within forty millimeters of the training trajectories, a range where the policy succeeds at least eighty-two point two percent of the time. In other words, the agent mostly hands over where the policy is reliable.

Harness VLA looks different. Its agent hands over the whole task from the initial pose in almost every episode, and only seventy-one point five percent of those succeed. When it adjusts the arm and hands over again, the gripper is on average eighty point one millimeters from the training trajectories, and only thirty-six point eight percent of those episodes succeed, though the authors note these episodes may also be harder.

The ablation is in this figure. Swapping in their policy alone lifts Harness VLA from seventy-two point zero to ninety-three point zero. Adding only the handoff protocol lifts it to eighty-six point zero. Both together reach ninety-eight point four. Both pieces help, and in these numbers the policy swap helps more.

This figure walks through one episode, placing a cup on a coaster. Harness VLA hands over the whole task at the start, the policy misses the cup and knocks it off the table, and the agent gives up. After step one, their policy only does the grasp, and the episode takes sixteen language-model calls and one hundred ninety-one seconds. After self-improvement, a single policy call does the whole thing, with four calls and one hundred thirty-five seconds.

My read is that the interesting move here is turning the handoff from a prompting trick into something you design with data. The collection rules define the boundary, and the same rules are handed to the agent, so both sides speak the same language.

### Limitations

First, a heavy dependency. In Table 2, with the policy and protocol unchanged, four other language models reach sixty-seven point seven to eighty-five point zero percent, against ninety-eight point seven for Claude Opus 5.5. Lowering that model's reasoning effort drops it to eighty point three. Which model drives the agent matters a lot.

And cheaper tokens don't mean cheaper runs. DeepSeek-V4.1-Flash costs less than a sixth of GPT-6.1 Sol per token, yet it spends sixty-two cents per episode against twenty-six, because it fails more and makes many more calls.

The system fails eight of its five hundred randomized episodes: four hit the limit on calls or time, and in two, the agent's planner motions knock an object over. In one other case, an alarm clock sits out of reach of a top-down press, so the agent hands over from a tilted pose unlike any training start, and the policy can't finish.

The authors list two limitations of their own. First, curation throws away the failed and repeated segments. Second, the protocol describes the boundary only as rules, so the agent can't directly tell whether a specific position is reliable.

And apart from one real-robot demo in the appendix, everything is in simulation. That demo is a single task, putting a pear and an orange into a white bowl, and the authors say quantitative real-robot evaluation is left for future work.

### Future work

The authors point to two next steps. One is using DAgger or offline reinforcement learning to turn the discarded failures into data about recovering from mistakes. The other is a policy that outputs its own confidence for the current state, in the spirit of SayCan, so the agent can check each handoff position.

My read is that this is a practical recipe for anyone building robot agents: the handoff boundary is something you can design, and widen as the system runs. What to watch is how much of the advantage survives on real hardware, and with a cheaper model driving the agent.

That's today's Daily Frontier Papers. The paper is linked in the description.

