# NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems

**Agent团队要不要总指挥**

- 论文 Paper: [arXiv 2612.06455](https://arxiv.org/abs/2612.06455)
- 单位 Affiliation: 伊利诺伊大学厄巴纳-香槟分校 等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-07
- 视频 Videos: [YouTube 中文](https://youtu.be/xHefiZOjf6Q) · [YouTube English](https://youtu.be/xeG3EV91k2g) · [B站](https://www.bilibili.com/video/BV19akSzXEiK)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇伊利诺伊大学厄巴纳-香槟分校牵头的论文，合作方还有斯坦福、哈佛和 Google 等，名字叫 NatureSwarm，向动物群体学习，组织大规模的多 Agent 系统。

它问的问题很实际，一个 Agent 团队，到底要不要设一个总指挥。论文的答案是，要看团队多大、用什么模型、通信靠不靠得住，以及模型回一次话要多久。

### 问题

现在很多多 Agent 系统，是照着公司的样子搭的，有一个经理 Agent 给其他 Agent 分配任务。论文把它叫中心协调者，它读每一份汇报，下每一道命令。

问题是，团队越大，它越忙。论文的例子是无人机在火场里搜救。8 架无人机，它读 8 份汇报，写 8 条命令。到了 128 架，它要在一次回复里，给每一架空闲的无人机派活。

这带来三个限制，负担、延迟和风险。它要替所有人做决定，它写回复的时候火还在烧，它一出故障，整个团队就停了。管理学里管这叫管理幅度，span of control。

但这个限制在大模型 Agent 团队里到底卡不卡，从多大规模开始卡，作者说几乎没人测过。

### 以前的方法

另一条思路来自动物。鸟群、蜂群、蚁群，都没有谁在指挥全局，每个成员只看身边的情况行动，群体照样能做决定、能分工。

比如蜜蜂找新巢，侦察蜂会亲自去看候选地点，越好的地方跳舞越卖力，等某个地点的侦察蜂数量够了一个门槛，也就是 quorum，蜂群才拍板。

但大模型 Agent 能读完上下文窗口里的所有汇报，完全可以设一个总指挥。有指挥可用的时候，动物那套机制还有没有用，这是一个新问题。

### 核心想法

这篇论文的做法是，同一批 Agent，用同一个模型，只改组织方式，也就是每个 Agent 能看到什么、由谁来做决定，然后比结果。

他们一共比了 12 种设计。4 种不是来自自然，比如中心协调者和公共留言板。另外 8 种各借一个动物机制，比如蜜蜂的 quorum、蚂蚁会挥发的痕迹、鸟群只跟最近的三个邻居。

NatureSwarm 是把这些机制组合起来。它按任务挑几种机制，测试前就固定。运行时，每个 Agent 根据自己当前知道的东西做决定，如果有总指挥，只在总指挥响应及时的时候才听它的。

### 方法

测试环境有三个。NatureEnv 是 24 个来自动物行为的群体决策任务。RescueEnv 是无人机火场搜救。PandemicEnv 用美国的公开数据，模拟各县应对一种新的病毒变种。

重点是无人机这个环境。被困的伤员要两架无人机同时到场才能救，火会蔓延，烧到的伤员就救不回来了，所以决策慢了或者派错了，都会直接丢分。团队变大的方式是，每加 8 架无人机，就多一个独立片区。

NatureSwarm 在这里，每架无人机自己带一份记录，记着哪些区域已经搜过，像蚂蚁靠留下的痕迹协调工作，还记着自己亲眼看到的伤员，像侦察蜂只为亲自看过的地点跳舞。

记录只和无线电范围内的邻居合并，别的无人机传来的报告，过 10 个时间步就淡出，就像信息素会挥发。每架无人机的语言模型，只从这份记录给出的选项里，为自己挑下一个任务。

有总指挥的版本，一开始听总指挥的，但出现三个信号之一，就永久切换成自己做主，9 架以上空闲无人机在排队等命令，一次回复里有一半命令用不上，或者 6 个时间步联系不上基站。作者说，这像蜜蜂的采集蜂卸货等得太久，就会换别的活干。

扩大规模的实验，主要用三个较小的模型，Gemini 2.5 Flash-Lite、Gemini 3.1 Flash-Lite 和 gpt-oss 20B，再加一个前沿模型 Gemini 4 Argon。

### 实验和效果

先看小团队。在 NatureEnv 里，换了 8 个模型，中心协调者的总分都是最高的，比第二名的蜜蜂设计高 9.8 分。8 架无人机的搜救里，协调者和 NatureSwarm 打平。

然后把团队从 8 架扩到 128 架。协调者一次调用的 prompt，从 965 个 token 涨到 13796 个。而响应阈值无人机，像社会性昆虫那样，需求超过自己的阈值才接活，每次只读一千一百个 token 左右。

结果是，较小模型当协调者时，和响应阈值无人机的差距，团队每翻一倍就拉大 10 个百分点。到 128 架，协调者只救出 41.3% 的伤员，响应阈值无人机救出 79.2%。

NatureSwarm 默认设置下，两个 Gemini 模型救出 81.6%。gpt-oss 20B 跑的 NatureSwarm 救出 72.9%，而它当协调者，只救出 15.0%。

换成前沿模型就不一样了。用 Argon，在世界会暂停、等模型回复的回合制设定下，协调者在 32 到 128 架时，比同模型的 NatureSwarm 多救 4.3 个百分点，到 1024 架都基本持平。不过在 1024 架时，Gemini 2.5 Flash-Lite 跑的去中心化团队，离它只差 3.0 个百分点以内，每局价格不到它的三分之一。

那协调者为什么会掉队。作者把因素拆开，只给协调者每架无人机自己片区的选项，下降幅度减少了 47%，而让它每个时间步都做决定，只减少了 9%。

把 8 架无人机的 prompt 填充到大团队那么长，损失只有每次翻倍损失的六分之一到五分之一。所以问题主要不在上下文长，而在一次回复要替整个团队派活。

论文贴了一个出错现场。32 架无人机的一局里，某个地点只有 1 个被困伤员，已经有 4 架无人机在路上或在现场，协调者的回复里明明复述了这两个事实，还是又派了 7 架过去。

作者还提出了一个管理幅度定律，协调者的救援比例，随团队规模的对数线性下降。只用 8 到 32 架的数据拟合，去预测 64 和 128 架，七个模型里有六个平均误差在 3.2 个百分点以内。例外是 gpt-oss 20B，掉得比预测还快。

按这个定律算，Gemini 2.5 Flash-Lite 的管理幅度是 9.4 架，Gemini 3.1 Flash-Lite 是 19.9 架，和实际观察到的大约 10 架和 21 架很接近。超过这个规模，协调者就不如响应阈值无人机了。

再看故障。无线电范围缩到四分之一，或者基站中途失联，NatureSwarm 默认设置比协调者分别多救 12.2 和 16.7 个百分点。和三种最强的中心化设计比，这两种故障下 NatureSwarm 都多救了 9.9 到 46.9 个百分点，不过通信正常时，有规划器辅助的协调者略好一点。

在真实时间设定下，模型写回复的时候火还在烧。这时 Argon 跑的 NatureSwarm，在 32 和 64 架时几乎救出了全部伤员，比 Argon 的协调者多 18.9 个百分点。

疫情任务里，从 16 到 1024 个县，NatureSwarm 比同模型的州级协调者，多避免了 43.8 个百分点的新变种感染。

最后是进化实验，把组织方式编码成基因组，按救援成绩一代代筛选。两个 Gemini 小模型跑的种群，赢家全是去中心化的，而 Argon 在 16 架无人机的设定下，保留了协调者。

### 和以前方法的对比

和常见的共享留言板比，NatureSwarm 也更好。128 架时，留言板救出 68.1%，NatureSwarm 是 81.6%。留言板上的无人机会去追别人贴出来的地点，最后只搜了 76% 的区域，NatureSwarm 是 92%。

我的判断是，这篇最有价值的地方，是把要不要设总指挥，变成了一个可以测量的问题。论文的建议很具体，用你打算用的模型和任务，先在 8、16、32 个 Agent 上测协调者，拟合出管理幅度，再决定怎么组织。

论文也说，更强的模型会把这个上限往后推，但等回复的代价和单点故障的风险还在。我的判断是，前沿模型加上等得起的任务，总指挥仍然合理，但至少要让 Agent 在联系不上指挥时能自己做主。

### 局限

作者列的局限不少。测试环境都是模拟的，模型只从模拟器列出的选项里选。每种设计只有一版 prompt，换一种写法，协调者掉队的规模可能会变。

规模化的结论，只基于两家开发者的三个较小模型和一个前沿模型。中心化设计在断联时都不会退回到本地决策。

管理幅度定律是在大部分实验跑完之后才提出的。事先写下的预测也有好有坏，比如预测 Argon 的协调者到 1024 架会落后，就没有应验。

### 未来方向

作者提了几个开放问题，前沿模型实时指挥机器人或者编程 Agent 时会怎样，NatureSwarm 能不能在运行中自己选机制，以及能力不同的模型混在一个团队里该怎么组织。代码已经在 GitHub 公开。

我的判断是，这篇提醒做多 Agent 的人，别默认照搬公司的组织架构。128 架无人机时，同样的小模型，只是让每架无人机自己挑任务，救出的伤员就接近翻倍。

我的判断是，也要看到弱点。这里的 Agent 只是从列好的选项里挑一个数字，离开放式的真实 Agent 工作还有距离，能不能迁移到真实的编程或机器人团队，还要看后续验证。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is led by the University of Illinois Urbana-Champaign, with collaborators at Stanford, Harvard, Google and elsewhere. It's called NatureSwarm, and it borrows from animal groups to organize large teams of language-model agents.

The question is a practical one. Should a team of agents have a boss? The paper's answer: it depends on how big the team is, which model runs it, how reliable the links are, and how long each model call takes.

### Problem

Many multi-agent systems today are modeled on a company. A manager agent hands out tasks to everyone else. The paper calls it a central coordinator: it reads every report and gives every order.

The trouble is that its job grows with the team. The paper's running example is drones searching a burning area for victims. With eight drones, the coordinator reads eight reports and writes eight orders. With one hundred and twenty-eight, a single reply has to assign every idle drone.

That means three limits: load, delay and risk. It decides for everyone, the fire spreads while it writes, and if it fails, the whole team stops. Management theory calls this the span of control.

Whether that limit actually binds a team of language-model agents, and at what size, has hardly been tested.

### Prior work

The alternative comes from nature. Bird flocks, bee swarms and ant colonies have no one directing the whole. Each member acts on what it senses nearby, and the group still makes decisions and divides labor.

Take honeybees choosing a new nest. Scouts inspect candidate sites themselves, dance harder for better ones, and the swarm commits only when enough scouts gather at one site, a threshold called a quorum.

But a language-model agent can read every report that fits in its context window, so an agent team can actually have the coordinator that animals lack. Whether leaderless mechanisms still help when a leader is available is a new question.

### Key idea

The setup is clean. Same agents, same model, and only the organization changes: what each agent gets to see, and who decides. Then compare outcomes.

They test twelve designs. Four don't come from nature, like the coordinator and a shared message board. The other eight each borrow one animal mechanism, like the bee quorum, ant marks that evaporate, or birds following their three nearest neighbors.

NatureSwarm combines these mechanisms. For each task it picks a few, fixed before testing. While it runs, each agent decides from what it currently knows, and if there is a coordinator, agents follow it only while it answers promptly.

### Method

There are three test beds. NatureEnv has twenty-four collective decisions drawn from animal behavior. RescueEnv is drone search and rescue in a wildfire. PandemicEnv uses public US data to simulate counties responding to a new virus variant.

The drone world is the heart of the paper. Trapped victims need two drones at once, and the fire kills anyone it reaches, so slow or mismatched decisions cost lives in the score. Teams grow by adding independent districts of eight drones each.

Here's how NatureSwarm works there. Each drone carries its own record of which areas have been searched, borrowed from the way ants and termites coordinate through traces of finished work. It also records victims it has seen with its own eyes, the way bee scouts only dance for sites they've inspected.

Records merge only with neighbors in radio range, and reports from other drones fade after ten time steps, like an evaporating pheromone trail. Each drone's language model then picks its own next task from the options this record offers.

In the version with a coordinator, the team starts out following it, but switches for good to deciding on its own at any of three signals: nine or more idle drones queued for orders, half of a reply's orders unusable, or six time steps without contact with the base. The authors compare it to honeybee foragers that switch tasks when they wait too long to unload.

The scaling experiments mainly use three smaller models, Gemini 2.5 Flash-Lite, Gemini 3.1 Flash-Lite and gpt-oss 20B, plus one frontier model, Gemini 4 Argon.

### Results

Start with small teams. In NatureEnv, the central coordinator scored highest with each of eight models, nine point eight points ahead of the runner-up, the bee design. In eight-drone rescue, the coordinator and NatureSwarm were level.

Then the teams grow from eight drones to one hundred and twenty-eight. The coordinator's prompt grows from nine hundred and sixty-five tokens to almost fourteen thousand. A response-threshold drone, which takes a task once the posted need passes its own threshold, the way social insects divide labor, reads roughly eleven hundred tokens per call, at every team size.

The result: for the smaller models, the gap between the coordinator and response-threshold drones widened by ten points with every doubling of team size. At one hundred and twenty-eight drones, coordinators rescued forty-one point three percent of victims. Response-threshold drones rescued seventy-nine point two.

NatureSwarm in its default setting rescued eighty-one point six percent with the two Gemini models. Run by gpt-oss 20B, it rescued seventy-two point nine, while gpt-oss 20B as a coordinator saved just fifteen percent.

A frontier model changes the picture. With Argon, in turn-based time where the world pauses for answers, the coordinator beat Argon's own NatureSwarm by four point three points from thirty-two to one hundred and twenty-eight drones, and stayed nearly level up to one thousand and twenty-four. But at one thousand and twenty-four drones, Gemini 2.5 Flash-Lite's decentralized teams came within three points of it, at under a third of the price per episode.

So why does the coordinator fall behind? The authors pulled the causes apart. Giving it only each drone's own district options removed forty-seven percent of the decline, while letting it decide every time step instead of every other one removed just nine percent.

Padding an eight-drone prompt to the length of a big team's cost only a sixth to a fifth of the loss per doubling. So the problem isn't mainly long context; it's assigning the whole team in one reply.

The paper shows one failure up close. In a thirty-two drone episode, one site had a single trapped victim and four drones already there or on their way, and the coordinator's reply restated both facts, then sent seven more.

The authors also propose a span-of-control law: the coordinator's rescue rate falls linearly with the logarithm of team size. Fitted only on eight to thirty-two drones, it predicted the sixty-four and one hundred and twenty-eight drone results within three point two points on average for six of seven models. The exception, gpt-oss 20B, fell behind faster than predicted.

By that law, the span of control is nine point four drones for Gemini 2.5 Flash-Lite and nineteen point nine for Gemini 3.1 Flash-Lite, close to the observed crossovers at about ten and twenty-one. Beyond that size, the coordinator loses to response-threshold drones.

Now failures. With radio range cut to a quarter, or the base going silent mid-mission, default NatureSwarm rescued twelve point two and sixteen point seven points more than the coordinator. Against the three strongest central designs, NatureSwarm rescued nine point nine to forty-six point nine points more under those failures, although with reliable links the planner-assisted coordinator did slightly better.

In real time, the fire keeps spreading while a model writes its reply. There, NatureSwarm run by Argon rescued nearly every victim with thirty-two and sixty-four drones, eighteen point nine points more than Argon's coordinator.

In the epidemic task, from sixteen to over a thousand counties, NatureSwarm averted forty-three point eight points more of the new variant's infections than state coordinators run by the same models.

Finally, evolution: organizations encoded as genomes, selected generation by generation for rescues. Every population run by the two small Gemini models ended with a decentralized winner, while Argon's populations, with sixteen drones, kept the coordinator.

### Comparison

NatureSwarm also beats the common shared message board. At one hundred and twenty-eight drones, the board rescued sixty-eight point one percent, against eighty-one point six. Board drones chased sites others had posted and ended up searching only seventy-six percent of the area, against ninety-two under NatureSwarm.

My read is that the real contribution is turning "should we have a boss" into something you can measure. The paper's advice is concrete: with your own model and task, measure the coordinator on eight, sixteen and thirty-two agents, fit the span of control, then decide how to organize.

The paper also says a stronger model pushes this limit out, but the cost of waiting and the risk of a single point of failure remain. My read is that with a frontier model and a task that can wait, a coordinator still makes sense, but agents should at least be able to act on their own when the coordinator goes quiet.

### Limitations

The authors list plenty of limitations. The test beds are simulations, and each model picks from options the simulator lists. Each design has a single prompt, and other wordings might shift where the coordinator falls behind.

The scaling results rest on three smaller models and one frontier model from two developers. None of the central designs falls back to local decisions when its links fail.

The span-of-control law was formulated after most experiments had run. And predictions written down in advance had a mixed record: the forecast that Argon's coordinator would fall behind by one thousand and twenty-four drones failed.

### Future work

Open questions include how such teams behave when frontier models direct robots or coding agents in real time, whether NatureSwarm can pick its mechanisms while a task runs, and how to organize teams that mix models of different ability. The code is on GitHub.

My read is that this is a warning against copying the corporate org chart by default. With one hundred and twenty-eight drones, the same small models nearly doubled their rescues just by letting each drone choose its own task.

My read is that there's a real weakness too. These agents just pick a number from a prepared list, which is a long way from open-ended agent work, and whether this transfers to real coding or robot teams still has to be shown.

That's today's Daily Frontier Papers. The paper is linked in the description.

