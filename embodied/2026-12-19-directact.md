# DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising

**机器人动作不用再去噪**

- 论文 Paper: [arXiv 2612.29037](https://arxiv.org/abs/2612.29037)
- 单位 Affiliation: 北京大学
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-19
- 视频 Videos: [YouTube 中文](https://youtu.be/iqVWB1XzYIo) · [YouTube English](https://youtu.be/8tcydB0NXRo) · [B站](https://www.bilibili.com/video/BV1xoULzFEqA)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇北京大学牵头的论文，合作方是南方科技大学和新加坡国立大学，名字叫 DirectAct，标题的意思是，动作专家其实可以直接预测整段动作，不需要去噪。

它问的问题很简单，现在主流的机器人大模型，生成动作时要反复迭代好几步，这几步到底是不是非走不可。

### 问题

先说背景。机器人大模型里，现在有两类很热门。一类叫 VLA，也就是视觉语言动作模型，看画面、听指令、直接输出动作。另一类叫 WAM，世界动作模型，它在训练时还会学着预测未来的视频。

像 π0、π0.5 和 Fast-WAM 这些模型，结构上都分成两块。一个主干网络负责理解画面和任务，另一个单独的网络叫动作专家，负责生成接下来的一整段动作，这一段动作叫 action chunk。

动作专家用的是 flow matching，也就是流匹配。推理时从一团随机噪声出发，让网络预测每一步该往哪个方向走，也就是速度，再一步步积分，最后得到动作。

问题在于，机器人每重新规划一次，动作专家就得被调用好几次，论文里的基线默认是十次。作者想问的是，这种迭代去噪，对控制效果来说真的必要吗。

### 以前的方法

以前想省掉这部分计算，主要有三条路。一是少走几步积分，二是像 MeanFlow 这样，学一段时间区间上的平均速度，一步到位，三是拿一个老师模型做蒸馏，把多步压成少步或者一步。

也有工作直接回归动作，比如 OpenVLA-OFT 和 Light-WAM。但作者指出，这些研究的主干网络、动作解码器、监督方式和训练数据都不一样，所以很难单独看出，迭代生成到底贡献了多少。

### 核心想法

DirectAct 的想法非常直接。动作专家的网络结构一点不改，只改两样东西，输入和训练目标。

输入上，不再喂随机噪声，而是把动作内容的嵌入直接设成零，只保留位置编码，用来区分这是一段里的第几个动作。目标上，不再预测速度，而是直接拿示范数据里的整段动作来监督。

这样一来，推理时动作专家只要跑一次前向，不用采样噪声，不用积分，也不需要老师模型来蒸馏。

### 方法

这张图是两个测试平台。左边是 Fast-WAM，主干是 Wan2.2 视频生成模型，有 30 层。右边是仿照 π0.5 搭的一个 VLA，主干是 PaliGemma。两边的动作专家都通过注意力，读取主干算好的特征。

为了比得公平，作者在同一套结构里实现了四种方法。十步 flow matching 是基线，然后是 DirectAct，MeanFlow，还有一个叫 Endpoint FM 的对照组。

Endpoint FM 只在纯噪声那一端训练，也是一步出结果。作者证明，它等价于以随机噪声为条件的动作回归。它和 DirectAct 的关键区别，在于输入是随机噪声还是固定的零，所以正好可以用来检验，噪声输入到底有没有用。

在每一个设置里，参与比较的方法用同样的训练数据、同样的初始化、同样的训练预算，Fast-WAM 的视频预测目标也都保留。DirectAct 和 Endpoint FM 默认用的是 Huber 损失。

### 实验和效果

评测分三块。Fast-WAM 在 RoboTwin 上测，这是一个双臂操作的仿真基准，有 50 个任务，分成干净和随机化两种场景。π 式 VLA 在 LIBERO 上测，单臂操作，分四个子集。另外还有一台 Franka 机械臂上的四个真实任务。

先看 RoboTwin，在表 1。十步 flow matching 的平均成功率是 91.26%。同一套权重，积分步数减到四步，还有 90.61%，减到一步，就掉到 79.06%。

同样是一步出结果，几种方法差别很大。MeanFlow 是 79.14%，和一步积分差不多。Endpoint FM 是 88.89%。DirectAct 是 91.03%，和八步积分相当，比十步基线低不到 0.25 个百分点。

再看 LIBERO，在表 2。这里最好的是 MeanFlow，94.65%。DirectAct 是 94.15%，落后 0.5 个百分点，但比十步 flow matching 的 93.48% 还高一点。

学得快不快，看这张学习曲线。训练到 1.5 万步，大约一半的时候，DirectAct 在 RoboTwin 干净场景的成功率已经到 88.24%，比十步 flow matching 高 4.7 个百分点，比 Endpoint FM 高大约 7.5 个百分点。

有意思的是，DirectAct 和 Endpoint FM 的验证损失下降得差不多快，但闭环成功率是 DirectAct 更早升上去，训练结束时在两个基准上也都更高。作者据此认为，直接监督整段动作时，用固定的零输入，比用随机噪声更合适。

真机实验在表 6。每个任务试 50 次，四个任务平均下来，DirectAct 是 88.5%，十步 flow matching 是 89.5%，基本持平。

但细看各有输赢。翻转支架和往篮子里装东西，这两个任务要根据物体朝向调整抓法，DirectAct 更好，翻支架是 43 次对 37 次。圆柱插孔需要精细对准，flow matching 50 次全成，DirectAct 只成了 41 次，论文给的例子里，圆柱偏离中心，插不进去。

速度在表 7。和十步 flow matching 比，DirectAct 让动作专家快了 7.74 到 9.47 倍。但算上主干网络，整个策略只快了 1.19 到 1.98 倍，因为主干的计算还在。每一步训练的耗时，和 flow matching 差不多。

### 和以前方法的对比

确定性预测有个老问题。如果同一个画面下，示范里有两种都对的做法，直接回归可能会取个平均，结果两头都不靠。作者专门设计了实验来测这一点。

他们挑了 RoboTwin 里的五个任务，每个都有两条合理路线，比如堆积木，可以用左手抓，也可以用右手抓。把两条路线的动作逐步取平均再回放，五个任务里有四个失败。

然后在示范总数固定的前提下，设计了五种数据配方，见表 3。前三种每个场景只示范一条路线，配方 4 是同一个场景里两条路线都示范，配方 5 是同一场景把同一条路线示范两遍。

结果在表 4。每个场景只有一条路线时，DirectAct 和十步 flow matching 不相上下，在配方 1 和 2 里还排第一，在配方 3 和 5 里只落后 1.11 和 0.76 个百分点。

但到了配方 4，DirectAct 平均掉到 75.25%，十步 flow matching 是 90.56%。下降主要来自堆积木这个任务，DirectAct 的成功率从配方 5 的 95.96%，掉到 60.35%。

这张图解释了原因。在配方 4 的堆积木任务里，DirectAct 和 Endpoint FM 预测的开头一段动作，都往两条路线的中点靠，而 flow matching 和 MeanFlow 仍然贴近其中一条示范。

作者又做了个干预实验，见表 5。先替模型执行专家的前 24 个动作，再交还给模型。在配方 4 下，DirectAct 的成功率从 74% 升到 91.42%，和 flow matching 的差距从 15.33 个百分点缩到 0.75 个百分点。

我的判断是，这说明 DirectAct 的短板主要在开头选哪条路，而不在于把选定的路走好。作者在讨论里也提到，选路线和执行动作，对策略的要求可能不一样。

我的判断是，这篇的价值在于对照做得干净，同一套结构、同样的数据和预算，只换动作生成的方式。作者的结论也很克制，只说在他们研究的这两种结构里，迭代去噪不是有效生成动作的前提。

### 局限

作者自己列了局限。实验只覆盖两种结构、两个仿真基准和四个真机任务，多路线的分析也只在 Fast-WAM 和五个 RoboTwin 任务上做过。

能不能推广到大规模的机器人预训练、跨本体迁移和复杂的长流程操作，论文说还是开放问题。

另外从结果看，同一场景里有多种合理做法时，DirectAct 明显吃亏，真机上需要精细对准的插孔任务，它也比 flow matching 差。整个策略的提速只有 1.19 到 1.98 倍，大头的计算还在主干网络。

### 未来方向

作者提了两个方向。一是怎么把高层的路线选择，和确定性的动作执行结合起来。二是 DirectAct 现在沿用了原来为 flow matching 设计的动作专家，专门为一次前向简化结构，可能还能再省计算。

论文也从实验里给了采集数据的建议，示范总数固定时，覆盖更多场景更好，任务允许的话，示范的做法尽量保持一致。代码地址在论文首页给出。

我的判断是，如果这个结论在更大规模的预训练上也成立，VLA 的动作头可能会回到简单的直接回归，把多种做法之间的选择，交给上层去做。但目前的证据，还只来自这几个基准。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Peking University, with co-authors at the Southern University of Science and Technology and the National University of Singapore. It's called DirectAct, and the title makes the claim up front: action experts can just predict the action chunk, without denoising.

The question is simple. Today's leading robot models generate actions through several rounds of iteration. Do they actually need those rounds?

### Problem

Some background first. Two families of robot models are getting a lot of attention. Vision-language-action models, or VLAs, take in camera images and an instruction and output robot actions. World action models, or WAMs, also learn to predict future video during training.

Models like pi zero, pi zero point five and Fast-WAM share a two-part design. A backbone network understands the scene and the task. A separate network, called the action expert, generates the next stretch of actions, which is known as an action chunk.

The action expert uses flow matching. At inference it starts from random noise, predicts which direction to move, which is called the velocity, and integrates that step by step until it arrives at the actions.

The catch is that every time the robot replans, the action expert has to run several times. The baseline in this paper runs it ten times. So the authors ask whether this iterative denoising is really needed for good control.

### Prior work

Earlier attempts to cut that cost went three ways. Take fewer integration steps. Learn the average velocity over a time interval so you can jump in one step, which is what MeanFlow does. Or distill a teacher policy into a few-step or one-step student.

Some work has also regressed actions directly, such as OpenVLA-OFT and Light-WAM. But the authors point out that those studies differ in backbone, action decoder, supervision and training data, so it's hard to isolate how much the iterative generation itself contributes.

### Key idea

DirectAct's idea is about as direct as the name. Keep the action expert's architecture exactly as it is, and change only two things: the input and the training target.

For the input, instead of noise, the action content embeddings are set to zero. Only the positional encodings remain, so the expert still knows which step in the chunk it's predicting. For the target, instead of a velocity, the expert is supervised directly with the demonstrated action chunk.

So at inference the action expert runs one forward pass. No noise sampling, no integration, and no teacher distillation.

### Method

This figure shows the two test beds. On the left is Fast-WAM, whose backbone is the Wan two point two video model with thirty layers. On the right is a VLA modeled on pi zero point five, with a PaliGemma backbone. In both, the action expert reads the backbone's features through attention.

To keep the comparison fair, the authors implement four methods inside the same architecture. Ten-step flow matching is the baseline, then DirectAct, MeanFlow, and a control called Endpoint FM.

Endpoint FM is trained only at the pure-noise end, and it also produces actions in one step. The authors show it's equivalent to action regression conditioned on random noise. The key difference from DirectAct is whether the input is random noise or a fixed zero, which makes it a clean test of whether the noise input does anything.

Within each setting, the compared methods get the same training data, the same initialization and the same training budget, and Fast-WAM keeps its video prediction objective. DirectAct and Endpoint FM use the Huber loss by default.

### Results

There are three evaluations. Fast-WAM is tested on RoboTwin, a two-arm manipulation benchmark in simulation with fifty tasks, in a clean and a randomized domain. The pi-style VLA is tested on LIBERO, a one-arm benchmark with four suites. And there are four real tasks on a Franka robot arm.

RoboTwin first, in Table one. Ten-step flow matching averages ninety-one point two six percent success. With the same weights, cutting to four steps still gives ninety point six one. Cutting to one step drops it to seventy-nine point zero six.

Among the one-pass methods, the spread is large. MeanFlow gets seventy-nine point one four, about the same as one-step integration. Endpoint FM gets eighty-eight point eight nine. DirectAct gets ninety-one point zero three, on par with eight-step integration and less than a quarter of a point below the ten-step baseline.

On LIBERO, in Table two, MeanFlow is best at ninety-four point six five. DirectAct is at ninety-four point one five, half a point behind, and slightly ahead of ten-step flow matching at ninety-three point four eight.

Then learning speed, in this training curve. At fifteen thousand updates, roughly halfway through training, DirectAct already reaches eighty-eight point two four percent on RoboTwin's clean domain. That's four point seven points ahead of ten-step flow matching and about seven and a half ahead of Endpoint FM.

Here's the interesting part. DirectAct and Endpoint FM bring down validation loss at about the same rate, yet DirectAct's closed-loop success rises earlier, and it ends higher on both benchmarks. The authors take this as support for a fixed zero input, rather than random noise, when you supervise the action chunk directly.

On the real robot, in Table six, each task gets fifty trials. Averaged over the four tasks, DirectAct scores eighty-eight point five percent and ten-step flow matching eighty-nine point five. Essentially a tie.

Task by task, though, each side wins some. Bracket flipping and basket loading require adjusting the grasp to the object's orientation, and there DirectAct does better, forty-three successes against thirty-seven on bracket flipping. Cylinder insertion needs precise alignment. Flow matching succeeds in all fifty trials, DirectAct in forty-one, and in the paper's example the cylinder stays off center and won't go in.

Speed is in Table seven. Against ten-step flow matching, DirectAct makes the action expert seven point seven four to nine point four seven times faster. But the whole policy, backbone included, gets only one point one nine to one point nine eight times faster, because the backbone's compute is still there. Training time per update is about the same as flow matching.

### Comparison

Deterministic prediction has a well-known weak spot. If the demonstrations show two valid ways to act from the same view, a regressor can average them and land on something that matches neither. The authors built experiments specifically to test this.

They picked five RoboTwin tasks, each with two valid routes. In block stacking, for example, either the left arm or the right arm can grasp the block. Replaying the step-by-step average of the two routes fails in four of the five tasks.

Then, with the total number of demonstrations held fixed, they built five data recipes, shown in Table three. The first three demonstrate a single route per scene. Recipe four demonstrates both routes in the same scene. Recipe five demonstrates the same route twice per scene.

Results are in Table four. When each scene has only one route, DirectAct is on par with ten-step flow matching. It ranks first under recipes one and two, and trails by only one point one one and zero point seven six points under recipes three and five.

Recipe four is different: DirectAct averages seventy-five point two five percent, against ninety point five six for ten-step flow matching. Most of that drop comes from block stacking, where DirectAct falls from ninety-five point nine six percent under recipe five to sixty point three five.

This figure shows why. In block stacking under recipe four, the opening actions predicted by DirectAct and Endpoint FM drift toward the midpoint of the two routes, while flow matching and MeanFlow stay close to one of the demonstrations.

The authors then ran an intervention, in Table five. They execute the expert's first twenty-four actions for the policy and then hand control back. Under recipe four, DirectAct's success rises from seventy-four percent to ninety-one point four two, and the gap to flow matching shrinks from fifteen point three three points to zero point seven five.

My read is that DirectAct's weakness is mostly in picking a route at the start, not in carrying out a route once it's chosen. The authors say something similar in their discussion: choosing a route and executing actions may place different demands on a policy.

My read is that the paper's value is in how clean the comparison is: same architecture, same data and budget, only the action generation swapped. And the conclusion is appropriately modest. In the two architectures studied, iterative denoising isn't a prerequisite for effective action generation.

### Limitations

The authors list their limits. The experiments cover two architectures, two simulation benchmarks and four real tasks, and the multi-route analysis covers only Fast-WAM on five RoboTwin tasks.

Whether this carries over to large-scale robot pretraining, transfer across embodiments, and complex long-horizon manipulation, the paper says, is still an open question.

The results also show where DirectAct pays a price: when one scene admits several valid ways to act, it falls clearly behind, and on the real robot it does worse than flow matching at precise insertion. And the whole-policy speedup is only one point one nine to one point nine eight times, since most of the compute is still in the backbone.

### Future work

The authors point to two directions. One is combining high-level route selection with deterministic action execution. The other is that DirectAct still uses an action expert designed for flow matching, and simplifying it specifically for single-pass prediction could cut inference cost further.

The paper also draws advice for data collection: with a fixed demonstration budget, cover more scenes, and where the task allows, keep the demonstration strategy consistent. The code link is on the paper's first page.

My read is that if this holds up at larger pretraining scale, VLA action heads could go back to plain direct regression, with the choice between several valid behaviors handed to a higher-level layer. For now, though, the evidence comes from just these few benchmarks.

That's today's Daily Frontier Papers. The paper is linked in the description.

