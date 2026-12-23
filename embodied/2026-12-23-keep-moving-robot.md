# Keep Moving, Robot

**机器人别停边走边想**

- 论文 Paper: [arXiv 2612.35234](https://arxiv.org/abs/2612.35234)
- 单位 Affiliation: 新加坡国立大学
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-23
- 视频 Videos: [YouTube 中文](https://youtu.be/BpXqo-PP3Io) · [YouTube English](https://youtu.be/lnFi2Jttmpw) · [B站](https://www.bilibili.com/video/BV1ZdUDz2EA9)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇新加坡国立大学的论文，标题很口语，叫 Keep Moving, Robot，意思是，机器人，别停下来。

它解决的是一个很实际的问题。用大模型直接控制机械臂的时候，机器人总是走一步，停一下，等模型想好了再走。作者提出的框架叫 AsyncRUA，模型本身不用重新训练，就能让机器人边动边想。

### 问题

先解释一个词，RUA，也就是 robot-use agent，可以理解成机器人版的电脑操作 Agent。电脑 Agent 看截图，决定点哪里，RUA 看摄像头画面和机器人当前的状态，直接输出动作指令。

这篇关注的是原生 RUA，视觉语言模型每推理一次，只输出一条末端执行器的指令。末端执行器就是机械臂最前面那只手，一条指令包括往哪儿平移，怎么转，夹爪开还是合。

通常的做法是同步循环。机器人执行完一条指令，拍新照片，报告状态，模型再生成下一条。这期间机器人只能干等，之前模型也在等机器人。作者引用的研究说，这些停顿可能占掉总时间的很大一部分。

论文第一张图左边，标着 Baseline 的两行，画的就是这件事。同步方式下，模型推理和机器人执行轮流进行，中间是一段接一段的等待。

还有第二个问题，更隐蔽。就算模型能瞬间给出下一条指令，控制器也要让机械臂在每个中间目标先停稳，再出发。哪怕前后两段几乎是同一个方向，也要先减速，再加速。

图里的速度曲线能看出来，同步方式下，开始等模型的时候，末端的速度已经接近零了。

### 以前的方法

以前怎么处理等待。很多 VLA，也就是视觉语言动作模型，一次会预测一串动作，叫 action chunk，所以可以在执行当前这一串的时候，异步地预测下一串。

但原生 RUA 每次只出一条指令，控制器只知道当前这一个目标。机器人得先慢下来，拍到新的画面，模型才有生成下一条所需要的观察。

针对 RUA 的加速，有的工作是让模型每轮少生成 token，比如限制推理长度，或者不输出推理。作者说，这能缩短每次停顿，但停顿还是一次次发生。还有的工作提前算好下一条指令，但要确认机器人到了终点才放行，机器人仍可能在当前目标前减速到停。

### 核心想法

作者的关键观察是，当前这条指令，其实已经告诉你，下一段动作大概从哪里开始。

把当前指令叠加到测得的状态上，就能估计下一轮开始时，手的位置、姿态和夹爪开合。然后让同一个冻结的模型，用这个估计状态，加上最新的画面和交互历史，提前预测下一条指令，这时机器人还在动。

这个预测有两个用处。一是改变下一段动作什么时候开始，二是改变当前这段动作怎么结束。

### 方法

具体分三个部分。第一个叫 Speculative Forecasting，推测式预测。机器人执行当前指令时，模型就起草下一条。等机器人拍下新画面，如果草稿已经好了，就马上执行草稿里的指令，不用等。

这张图画了五个轮次。第一轮没有草稿，只能等。之后的轮次，机器人拿到新观察，就先按草稿动起来，同时模型用新的观察，生成正式的指令。第四轮的草稿还没写完，机器人要先等它写完。

第二个部分叫 Command Correction，指令修正。拍上一张画面之后，场景可能变了，实际状态也可能和估计的不一样，所以草稿要用新观察检查一遍。

这里用到了推测解码，speculative decoding。简单说，就是把草稿交给模型，一次性并行核对，从头开始一致的部分直接接受，到第一个不一致的地方，模型写上它自己的 token。

每次改动之后，还会把草稿和已生成的内容重新对齐，因为数字可能变长或变短，对齐后，后面没变的部分还能接着用草稿。论文统计，在 LIBERO 上，开始刹车之后收到的 token，84.8% 来自草稿。

那什么时候该停。控制器把正式指令和草稿逐个字段比较，平移每个方向的容差是 1 厘米，旋转每个分量是 0.05 弧度，夹爪只看开合的方向。都在容差内，机器人就边走边调整，不刹车。一旦有一个字段超出容差，就发出刹车信号，机械臂保持当前位置，等正式指令出来再切换过去，作者把这个切换叫做 handoff。按草稿执行的这段时间，夹爪不会开合。

第三个部分叫 Motion Blending，运动融合，管的是平滑。如果当前这段和下一段方向差不多，控制器不等手停在中间目标，就提前把目标换成下一段的终点，有点像开车过弯，不用先停车。

条件是这样的，两段位移都至少 2 厘米，转角不超过 60 度，两条指令都不能改变夹爪，转动也不能太大。满足的话，机器人在离中间目标大约 1 厘米的地方，一边走，一边拍下一轮的画面。

### 实验和效果

先看实验设置。模型用的是 SPAR-9B 的 Fast 版本，不输出显式推理，全程冻结，用贪心解码，每个推理引擎一块 H100。机器人在 MuJoCo 仿真里跑，控制器 20 赫兹，模型思考的时候，仿真照常运行，尽量接近真实世界。

评测用三个基准，LIBERO、LIBERO-Plus 和 LIBERO-PRO，同一个任务，同步和异步从同一个初始状态出发，成对比较。两种方式用的是同一种推测解码方法，叫 suffix decoding。

主要结果在表 1。在 LIBERO 上，所有试验的平均用时，从 11.47 秒降到 7.92 秒，快了 1.45 倍，成功率是 99.45% 对 99.30%，基本持平。

LIBERO-Plus 上，从 12.91 秒降到 9.51 秒，快 1.36 倍，成功率 90.15% 和 90.50%。LIBERO-PRO 上，从 14.86 秒降到 11.59 秒，快 1.28 倍，成功率从 77.85% 到 79.40%。

作者在 LIBERO 上做了 bootstrap 统计，成功率差距的 95% 区间是负 0.6 到正 0.3 个百分点，包含零，加速倍数的区间是 1.43 到 1.46 倍。也就是说，变快是稳定的，成功率的差别在统计上看不出来。

换个角度看这张图。给每个任务 17 秒，异步方式完成了 98.45% 的试验，同步只有 84.30%。两边都成功的 1977 次试验里，1961 次是异步先完成。

时间省在哪儿，看表 2。同步方式下，每次切换指令平均要等 170.54 毫秒，异步降到 7.99 毫秒。85.26% 的切换，机器人一拿到观察，就立刻按草稿动起来，83.72% 的切换完全没有等待。每次试验的总等待时间，从 3.54 秒降到 0.171 秒。

再看平滑，表 3 统计的是第一次切换指令那一刻的末端速度。同步方式下，1695 次全部低于每秒 3 厘米，基本是停住的，不开运动融合的异步版本也一样。开了运动融合，有 1535 次还保持在每秒 0.2 米以上。

草稿到底准不准，看表 4。用离线轨迹算，草稿预测的平移误差，平均 0.99 厘米，中位数 0.58 厘米。对照方法是简单重复上一步的位移，平均误差 2.78 厘米。93.9% 的情况下，草稿的误差更小。

不过，草稿和正式指令逐个 token 完全一样的，只有 5.8%。65.34% 有改动，但都在容差内，不用刹车，28.86% 超出了容差。刹车信号发出以后，64.23% 是在刹车途中就切到了正式指令，真正停下来干等的，只有 3.29%。

消融实验在表 8。只开提前刹车，不开运动融合，平均用时几乎不变，8.97 秒和 9.01 秒。加上运动融合，降到 7.92 秒。单看运动融合这一项，和不融合的异步版本比，快 1.14 倍。

### 和以前方法的对比

和以前的方法比，区别在哪。异步 VLA 是靠一次预测一串动作来留出提前量，AsyncRUA 保留了原生 RUA 一次只出一条指令的接口，提前量来自预测下一条指令。

和那些提前算好下一条指令、但要确认到达才放行的做法比，它多了两件事。机器人不用等确认，就能先按草稿动，而且当前这段可以不减速到停，直接拐向下一段。

不过要注意，论文的实验只对比了自己的同步基线和几个消融版本，没有和这些相关方法在同一个基准上直接比。

我的判断是，这很像处理器里的分支预测，先按猜测执行，猜错了再纠正。它不用重新训练模型，换别的原生 RUA 原则上也能用，但收益多大，要看模型推理和机械臂运动的速度对不对得上。

我的判断是，表 9 里还有个细节，在 LIBERO-Plus 和 LIBERO-PRO 上，异步的执行时间其实变长了，省下的时间来自等待减少。我猜和按偏了的草稿多走的路有关，论文没有细分原因。

### 局限

作者自己写了两条局限。第一，速度快的时候，如果草稿偏了，机械臂可能在来得及刹车或者转向之前，就碰到了不该碰的东西。

第二，模型推理要跟得上机器人。如果草稿总是在当前动作结束之后才出来，机器人还是要花不少时间等。附录里有个敏感性分析，如果预测时间翻倍，在提前切换的那些轮次里，96.4% 的草稿会晚于下一次观察。

论文的影响声明也提到，机器人可能按偏了的草稿去动，所以要在人旁边用，需要额外的安全措施。

另外，所有实验都在仿真里，论文没有真机实验。只测了一个模型 SPAR，基准都是 LIBERO 系列。时间统计也不包括渲染和通信的延迟。

### 未来方向

论文没有单独写未来工作。从局限看，下一步要解决两件事，模型推理要跟上机械臂，高速运动的时候，要能及时刹车或者避开碰撞。

我的判断是，最值得看的是真机测试。仿真里，模型思考时世界照常运行，已经比较接近真实，但真实的相机、通信延迟和接触，都会让草稿更容易偏，那时候指令修正和刹车机制，才真正受考验。猜下一步、边做边核对，这个思路也不只适用于机械臂，每一步都要等大模型的 Agent，都可能用得上。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from the National University of Singapore, and it has a refreshingly casual title: Keep Moving, Robot.

The problem is one anyone who has watched a language model drive a robot arm will recognize. The robot moves, stops, waits for the model to think, then moves again. The authors' framework, AsyncRUA, lets the robot keep moving while the model thinks, without retraining the model.

### Problem

First, a term. An RUA, a robot-use agent, is the robot version of a computer-use agent. A computer-use agent looks at a screenshot and decides where to click. An RUA looks at camera views and the robot's measured state, and outputs a motion command directly.

This paper is about native RUAs, where the vision-language model produces one end-effector command per inference. The end-effector is the hand at the tip of the arm, and each command says how far to move it, how to rotate it, and whether to open or close the gripper.

The usual setup is a synchronous loop. The robot finishes a command, takes new pictures, reports its state, and only then does the model generate the next command. Meanwhile the robot sits idle, and before that, the model sat idle waiting for the robot. Work the authors cite says these pauses can take up much of an episode.

The Baseline rows on the left of the paper's first figure show exactly this. In the synchronous loop, inference and execution take turns, with a wait between every pair.

There's a second, subtler problem. Even if the model answered instantly, the controller still makes the arm settle at every intermediate target before setting off again. That's rest-to-rest motion: even when two moves point almost the same way, the arm decelerates and then accelerates again.

You can see it in the speed plot. Under the synchronous baseline, the hand is already nearly stopped by the time the wait for the model begins.

### Prior work

So how have people handled the waiting? Many VLAs, vision-language-action models, predict a whole sequence of actions at once, called an action chunk. That lets them predict the next chunk asynchronously while the robot works through the current one.

A native RUA, though, emits one command at a time, so the controller only knows the current target. The robot has to slow down and take a new picture before the model has what it needs for the next command.

For RUAs specifically, some earlier speedups cut the tokens generated per turn, by capping reasoning length or dropping explicit reasoning altogether. As the authors put it, that shortens each pause, but the pauses keep coming. Another approach computes the next command in advance but only releases it once the robot has confirmed reaching its endpoint, so the arm can still slow to a stop at the current target.

### Key idea

The key insight is that the current command already tells you roughly where the next motion will start.

Apply the current command to the measured robot state, and you get an estimate of where the hand will be at the start of the next turn: its position, its orientation, and whether the gripper is open. Then the same frozen model takes that estimated state, the latest camera views and the interaction history, and forecasts the next command while the robot is still moving.

That forecast does two jobs. It changes when the next motion can begin, and it changes how the current motion ends.

### Method

There are three pieces. The first is Speculative Forecasting. While the robot executes the current command, the model drafts the next one. When the robot takes its new observation, if the draft is ready, it starts executing the drafted command immediately.

This figure walks through five turns. On the first turn there's no draft, so the robot waits. On the later turns, the robot starts moving on the draft once it observes, while the model generates the real command from the new observation. On turn four the draft isn't finished yet, so the robot first waits for it.

The second piece is Command Correction. The scene may have changed since the earlier pictures, and the real state may differ from the estimate, so the draft has to be checked against the new observation.

This is where speculative decoding comes in. The model checks the whole draft in one parallel pass, accepts the longest prefix that matches what it would have written, and at the first mismatch it writes its own token instead.

There's a nice detail on top of that: after every change, the draft is realigned with what has been generated so far, because a revised number can get longer or shorter, and realigning lets the unchanged parts after it keep coming from the draft. On LIBERO, the authors report that eighty-four point eight percent of the tokens received after braking begins come from the draft.

So when does the robot stop? The controller compares the real command with the draft field by field, with a tolerance of one centimeter per translation axis, zero point zero five radians per rotation component, and for the gripper, only the direction counts. If every field is within tolerance, the robot just adjusts on the move. If any field falls outside, a brake signal fires, the arm holds its current pose, and the controller switches to the real command once it's ready, a switch the authors call the handoff. While the draft is being executed, the gripper doesn't open or close.

The third piece is Motion Blending, and it's about smoothness. If the current move and the next one point in nearly the same direction, the controller doesn't wait for the hand to settle at the intermediate target. It retargets early to the end of the next move, a bit like taking a corner without stopping the car.

The conditions are specific. Both moves have to be at least two centimeters long, the turn angle at most sixty degrees, neither command can change the gripper, and rotations have to be small. When those hold, the robot takes its next observation on the move, about one centimeter before the intermediate target.

### Results

The setup first. The model is the Fast variant of SPAR-9B, which skips explicit reasoning. It stays frozen, decodes greedily, and gets one H100 per inference engine. The robot is simulated in MuJoCo with a twenty hertz controller, and the simulation keeps running while the model thinks, to stay close to real-world conditions.

The benchmarks are LIBERO, LIBERO-Plus and LIBERO-PRO, and for each task, the synchronous and asynchronous runs start from the same initial state, so they're compared in pairs. Both schedules use the same speculative decoding method, suffix decoding.

The main results are in Table 1. On LIBERO, mean episode time over all trials drops from eleven point four seven seconds to seven point nine two, a one point four five times speedup, with success at ninety-nine point four five versus ninety-nine point three percent, essentially unchanged.

On LIBERO-Plus, it's twelve point nine one seconds down to nine point five one, one point three six times faster, with success at ninety point one five and ninety point five percent. On LIBERO-PRO, fourteen point eight six down to eleven point five nine, one point two eight times faster, with success going from seventy-seven point eight five to seventy-nine point four percent.

The authors ran a bootstrap on LIBERO. The ninety-five percent interval for the success-rate gap runs from minus zero point six to plus zero point three percentage points, which includes zero, and the speedup interval is one point four three to one point four six. In other words, the speedup is solid, and any change in success rate is too small to detect.

Here's another view in this figure. Give every task a seventeen-second budget, and the asynchronous schedule completes ninety-eight point four five percent of trials, against eighty-four point three for the synchronous one. Of the one thousand nine hundred seventy-seven trials both schedules solve, one thousand nine hundred sixty-one finish sooner asynchronously.

Where does the time come from? Table 2. Under the synchronous schedule, the robot waits an average of one hundred seventy milliseconds at every command transition, and asynchronously that drops to about eight milliseconds. In eighty-five point three percent of transitions the robot starts moving on the draft immediately, and eighty-three point seven percent have no wait at all. Total waiting per episode falls from three point five four seconds to zero point one seven one.

Now smoothness. Table 3 looks at the hand's speed at the moment of the first command transition. Under the synchronous schedule, all one thousand six hundred ninety-five trials are below three centimeters per second, basically stopped, and the asynchronous version without blending is the same. With blending on, one thousand five hundred thirty-five are still moving at zero point two meters per second or more.

How good are the drafts? Table 4. Measured offline, the forecast translation error averages zero point nine nine centimeters, with a median of zero point five eight. The comparison, simply repeating the last move, averages two point seven eight centimeters. The forecast has the lower error in ninety-three point nine percent of transitions.

Still, the draft and the real command match token for token only five point eight percent of the time. Sixty-five point three percent are revised but stay within tolerance, with no braking, and twenty-eight point nine percent fall outside it. Once a brake signal fires, sixty-four point two percent of the time the controller switches to the real command mid-brake, and only three point three percent end with the robot stopped and waiting.

The ablation is in Table 8. Turning on early braking without blending barely changes episode time, eight point nine seven versus nine point zero one seconds. Adding motion blending brings it down to seven point nine two. Blending alone, compared with the asynchronous version without it, is worth a one point one four times speedup.

### Comparison

How does this differ from earlier work? Asynchronous VLAs get their head start by predicting a whole chunk of actions. AsyncRUA keeps the native RUA's one-command interface and gets its head start by forecasting the next command.

Compared with methods that precompute the next command but release it only after the robot confirms arrival, it adds two things. The robot can start moving on the draft without waiting for confirmation, and the current move doesn't have to slow to a stop before turning into the next one.

One caveat: the experiments compare only against the authors' own synchronous baseline and their ablations. None of these related methods is run head to head on the same benchmarks.

My read is that this is branch prediction for robots: execute on a guess, correct it if the guess was wrong. Because the model isn't retrained, it should in principle carry over to other native RUAs, but how much it buys depends on whether inference speed and arm speed are well matched.

My read is also that Table 9 has a telling detail: on LIBERO-Plus and LIBERO-PRO, execution time actually goes up under the asynchronous schedule, and the savings come from less waiting. I suspect that's the extra distance covered on drafts that were off, but the paper doesn't break down the cause.

### Limitations

The authors list two limitations. First, at high speeds, if a draft is off, the arm could make unintended contact before the controller can brake or redirect it.

Second, the model has to keep pace with the robot. If drafts routinely arrive after the current motion ends, the robot still spends a lot of time waiting. A sensitivity check in the appendix shows that if forecasting took twice as long, the draft would arrive after the next observation in ninety-six point four percent of early transitions.

The impact statement adds that because the robot may act on a misaligned draft, using it near people would need safeguards against unintended contact.

A few more limits are visible in the setup. Everything is in simulation, and the paper has no real-robot experiments. Only one model, SPAR, is tested, and all the benchmarks are from the LIBERO family. The timing also excludes rendering and communication delays.

### Future work

The paper has no separate future-work section. Its limitations point to two next problems: inference that keeps pace with the arm, and reliable braking or collision avoidance at high speed.

My read is that the test that matters is a real robot. The simulation already keeps running while the model thinks, which is a fair approximation, but real cameras, network latency and contact will push drafts further off, and that's where command correction and braking will really be tested. And the broader idea, guess the next step and verify while doing it, isn't specific to robot arms. Any agent that waits on a model at every step could use it.

That's today's Daily Frontier Papers. The paper is linked in the description.

