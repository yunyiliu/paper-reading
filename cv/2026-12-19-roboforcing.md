# RoboForcing: Streaming Action-Conditioned World Models across Embodiments

**人和机器人共用一个世界模型**

- 论文 Paper: [arXiv 2612.28590](https://arxiv.org/abs/2612.28590)
- 单位 Affiliation: Riemann Dynamics
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-19
- 视频 Videos: [YouTube 中文](https://youtu.be/S4rDhZriPhA) · [YouTube English](https://youtu.be/HQ81_5tgWHQ) · [B站](https://www.bilibili.com/video/BV14oULzFEfz)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 Riemann Dynamics 团队的论文，作者里还有几所高校的合作者，题目叫 RoboForcing。

它做的是一个视频世界模型，给它第一帧画面，再告诉它手或者机械臂接下来怎么动，它就把后面的画面一段一段地生成出来，而且人和机器人用的是同一个模型。

### 问题

先说什么是动作条件的视频世界模型。简单说，就是一个能回答“如果我这么做，画面会变成什么样”的视频生成模型。论文提到的用途，是评估机器人策略、做规划，以及生成训练经验。

但要真正用起来，光画面好看不够。论文说，它必须准确跟随给定的动作，还要低延迟地生成后面的画面。

第一个难点是数据。机器人数据自带动作标签，人的第一视角视频覆盖的操作技能和物理交互要广得多，可是人和机器人的动作定义在不同的空间里，很难用一个模型一起学。

第二个难点是速度。在闭环使用的时候，下一步动作可能取决于刚刚生成的画面，所以模型得能一段一段往后生成，而且要快。

### 以前的方法

Cosmos 系列把视频世界模型做大，面向物理 AI。DreamDojo 先从人类视频里学隐式动作，再迁移到目标机器人。WorldBridge 把机器人轨迹和人类第一视角数据放在一起学。

在速度这条线上，CausVid 把一次生成整段视频的双向模型，蒸馏成几步就出结果的自回归生成器。Self Forcing 直接在生成器自己滚出来的历史上训练，减少训练和推理的错位。

这篇论文的训练配方，沿用的是 Causal Forcing 和 Causal Forcing++ 这一路，先从块因果老师做一致性蒸馏，得到 4 步生成器，再让它在自己的 rollout 上，向一个双向模型做分布匹配。

### 核心想法

核心想法有两个。第一个是统一的动作表示，不管是人手还是机械夹爪，都把关键点投影到图像平面上，变成 2D 轨迹，再配上每一帧的相机位姿。

这样一来，人的视频和机器人的视频就有了同一种动作接口，可以放进同一个模型训练。头部的运动和机械臂末端的运动，都以相机运动的形式进入模型。

第二个想法是训练配方，看这张图。先训一个一次看完整段视频的双向模型，再训一个按时间块因果生成的老师，然后蒸馏成每块只要 4 步的学生，最后让学生在自己生成的视频上，向双向模型靠拢。

### 方法

先看模型本身。这是一个混合专家的扩散 Transformer，也就是 MoE，总参数 300 亿，每个 token 实际激活大约 29 亿。一共 48 层，每层有 128 个专家，每个 token 选其中 8 个，再加一个共享专家。

任务是这样定义的。输入第一帧、一段场景描述、关键点轨迹，和每个视角的相机参数，模型生成接下来的 80 帧，整段 81 帧，每秒 24 帧，大约 3.3 秒。

视频先被压缩到潜空间，时间上压 4 倍，一段视频变成 21 个潜变量，第一个对应第一帧，后面每个对应 4 帧。论文把每个潜变量叫一个 chunk，生成就是一个 chunk 一个 chunk 往后走。

动作怎么进模型。人手用的是 MANO 手部模型的关节点，机器人用法兰或者末端的一个点，加上两个指尖，一共 42 个关键点槽位，左右各 21 个。

每个关键点在 token 网格上画成一个高斯热力图，经过一个小的 MLP，在每一层之前加到视频 token 上。这个注入的投影一开始全是零，所以训练刚开始时，它不改变预训练的网络。

训练时还有一半的概率把动作注入关掉，让模型也学会只靠相机几何来生成。相机几何用的是 PRoPE，在每一层注意力里，编码两个 token 所在相机之间的相对投影变换。

接下来是三个训练阶段。第一阶段是双向模型 Bi-SFT，整段视频一起去噪，损失里手部区域的权重是其他地方的 10 倍，它后面会当作评委。

第二阶段是块因果的老师 Causal-TF。训练时把同一段视频的干净版和加噪版拼在一个序列里，每个加噪的 chunk，只能看它前面的干净 chunk、它自己和文字描述，这样一次前向就能训练全部 20 个 chunk。

第三阶段是蒸馏，分两步。先做一致性蒸馏，让学生只用 4 个噪声等级就完成去噪，得到 Causal-CD。

再做分布匹配蒸馏，也就是 DMD。双向模型 Bi-SFT 当真实分数，它的一个可训练副本当假分数，生成器在自己滚出来的视频上，被这两者的差推着，向双向模型的分布靠拢。

为什么要多这一步。论文的解释是，一致性蒸馏只是在跟因果老师学，而双向模型是两个老师里更强的那个。这一步跑 900 轮，得到最终模型 Causal-DMD。

推理时，每个 chunk 走 4 步去噪，再用一次前向写进 KV 缓存。一段 81 帧的视频，一共 101 次块前向，老师要 1621 次，少了 16 倍。

### 实验和效果

训练数据一共 7227 小时、618 万个片段，其中机器人数据 6068 小时，人的第一视角视频 1159 小时，分成 12 个来源组，仿真和真实的机器人都有。

评测用的是 99 个训练时没见过的案例，分四组，30 个人的第一视角片段，30 个机器人基准片段，33 个来自其他机器人数据源，还有 6 个人形机器人。

主要指标是 PSNR，衡量生成画面和真实画面在像素上有多接近，越高越好。另一个是手部关键点误差，用手部检测器 WiLoR 去读生成视频里的手，和真实关键点比，看手有没有按指令动，越低越好。

结果看表 3。最终的 4 步模型 Causal-DMD，和每块要 80 次前向的老师相比，全帧 PSNR 的逐案例中位数提升 0.45 分贝，99 个案例里有 63 个更好。

也就是说，学生每块只用老师二十分之一的前向，结果反而略好。一致性蒸馏得到的 Causal-CD 也超过了老师，提升 0.54 分贝。

手部关键点误差，Causal-DMD 是 0.075，是论文比较的模型里最低的，老师是 0.086，30 个案例里有 23 个比老师低。

分组看，四组的中位数提升都是正的。机器人基准组提升最大，1.03 分贝，达到 24.03 分贝，离双向模型不到 0.5 分贝。

再看训练过程。分布匹配并不是一路变好，第 80 到 300 轮，相对老师的增益一度是负的，后来才回升，到第 900 轮是 0.45 分贝。

### 和以前方法的对比

和外部模型的对比，作者选的是 Cosmos3 的 Nano 和 Super 两个版本，在 30 个人类案例上比手部关键点误差。

结果在表 5。RoboForcing 是 0.075，Cosmos3 Nano 是 0.230，Super 是 0.245，30 个案例全部更低，中位误差分别降低了百分之 67.4 和百分之 69.4。

这张图更直观。绿色的点是 RoboForcing，每个案例的误差都在 0.045 到 0.111 之间，而 Cosmos3 的两个版本，各有 25 个案例超过 0.15。

不过要注意，两边的输入形式不同，Cosmos3 拿到的是一个 57 维的手部动作，RoboForcing 拿到的是关键点热力图。同一个模型在加入关键点条件之前的早期版本，误差是 0.279，作者认为，这支持显式的关键点条件。

附录里还有两轮更早的对比，用的是早期的双向模型。在 42 个机器人案例上，全帧 PSNR 是 17.65，Cosmos3 Nano 和 Super 是 14.60 和 14.70。作者也说明，这几轮的设置各不相同，数字只能在同一轮里比。

我的判断是，这篇最有价值的，是把人和机器人的动作统一成图像平面上的关键点，再配上相机几何，这让大量人类视频能直接变成世界模型的训练数据。蒸馏部分，更多是把 Causal Forcing 这条已有路线，用到了一个 300 亿参数的跨具身模型上。

### 局限

论文没有单独的局限章节，下面几点，是从实验设置里能直接看到的。

第一，评测规模不大，一共 99 个案例，人形机器人只有 6 个，而且每段只有 3.3 秒。

第二，指标是 PSNR 和手部关键点误差，论文没有测试把它用在策略评估或者规划上的效果，而这些正是开头说的用途。

第三，流式和速度的优势，是用前向次数来衡量的，101 次对 1621 次，论文没有报告实际的生成耗时。作者也提到，真正的像素级流式，还需要 VAE 解码器能根据已有的部分输出画面。

第四，蒸馏后的模型并没有在所有指标上追上双向模型。全帧 PSNR 还是双向模型最高，20.89，Causal-DMD 是 20.01。分布匹配也不是全面收益，和 Causal-CD 直接比，手部区域 PSNR 的中位差是负 0.68 分贝。

### 未来方向

论文没有专门写未来方向，结论把这项工作定位成一套训练配方。

我的判断是，下一步最值得看的，是把它真正接进机器人策略的评估和规划里，看比 3 秒更长的连续生成会不会累积误差，以及人类视频的比例加大以后，机器人上的预测会不会更好。

我的判断是，也要看到，人类案例上的全帧 PSNR 只有 17 左右，生成画面离真实视频还有明显距离，拿它当模拟器来评估策略，可信度还需要验证。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from the Riemann Dynamics team, with co-authors from several universities, and it's called RoboForcing.

It's a video world model. You give it a first frame and tell it how a hand or a robot gripper will move, and it generates what happens next, chunk by chunk, with one model for both humans and robots.

### Problem

First, what is an action-conditioned video world model? Put simply, it's a video generator that answers the question: if I do this, what will I see? The paper lists the uses as evaluating robot policies, planning, and generating training experience.

To be useful, though, pretty video isn't enough. The paper says such a model has to follow the commanded actions accurately, and produce future frames with low latency.

The first problem is data. Robot data comes with action labels, while egocentric human video covers a much broader range of manipulation skills and physical interactions. But human and robot actions live in different spaces, which makes it hard to learn one model from both.

The second problem is speed. In closed-loop use, the next action can depend on frames the model just generated, so it has to generate step by step, and quickly.

### Prior work

There are a few lines of prior work. The Cosmos family scales up video world models for physical AI. DreamDojo learns latent actions from human videos and then adapts to target robots. WorldBridge trains on robot trajectories and egocentric human data together.

On the speed side, CausVid distills a bidirectional model, which generates a whole clip at once, into a few-step autoregressive generator. Self Forcing trains on the generator's own rollouts, to reduce the mismatch between training and inference.

RoboForcing's recipe follows the Causal Forcing and Causal Forcing plus plus line: consistency distillation from a block-causal teacher gives a four-step generator, which is then refined on its own rollouts against a bidirectional model.

### Key idea

There are two key ideas. The first is a shared action representation: whether it's a human hand or a robot gripper, the keypoints are projected onto the image plane as 2D trajectories, together with the camera pose of every frame.

That gives human and robot videos the same action interface, so one model can train on both. Head motion and end-effector motion both reach the model as camera motion.

The second idea is the training recipe, shown here. Train a bidirectional model that sees the whole clip, then a block-causal teacher, then distill the teacher into a four-step student, and finally pull the student, on its own generated video, toward the bidirectional model's distribution.

### Method

Start with the model. It's a mixture-of-experts diffusion transformer, with thirty billion total parameters and about two point nine billion active per token. It has forty-eight layers, and each one routes a token to eight of one hundred and twenty-eight experts, plus a shared expert.

The task is defined like this. Given the first frame, a scene caption, a keypoint trajectory, and camera parameters for every view, the model generates the next eighty frames of an eighty-one-frame clip at twenty-four frames per second, about three point three seconds.

The video is compressed into a latent space, four times in time, so a clip becomes twenty-one latents: the first one for the first frame, and each of the rest for four frames. The paper calls each latent a chunk, and generation moves forward one chunk at a time.

How do actions get in? Human hands use the joints of the MANO hand model, and robots use the flange or an end-effector point plus the two fingertips, for forty-two keypoint slots in total, twenty-one per side.

Each keypoint is drawn as a Gaussian heatmap on the token grid, passed through a small MLP, and added to the video tokens before every layer. The injection projections start at zero, so at the start of training they leave the pretrained network unchanged.

During training, the action injection is switched off half the time, so the model also learns to generate from camera geometry alone. The camera geometry itself is encoded with PRoPE, which makes attention between two tokens depend on the relative projective transform between their cameras.

Then come three training stages. Stage one is the bidirectional model, Bi-SFT, which denoises the whole clip at once, with the hand region weighted ten times in the loss, and it later serves as the judge.

Stage two is the block-causal teacher, Causal-TF. A clean copy and a noisy copy of the same clip sit in one sequence, and each noisy chunk can only see the clean chunks before it, itself, and the caption, so a single forward pass trains all twenty chunks.

Stage three is distillation, in two steps. First, consistency distillation teaches a student to denoise with only four noise levels, giving Causal-CD.

Then comes distribution matching distillation, or DMD. Bi-SFT serves as the real score and a trainable copy of it as the fake score, and the difference between the two pushes the generator, on its own rollouts, toward the bidirectional model's distribution.

Why the extra step? The paper's reasoning is that consistency distillation only follows the causal teacher, while the bidirectional model is the stronger of the two teachers. This step runs for nine hundred iterations and produces the final model, Causal-DMD.

At inference, each chunk takes four denoising steps, plus one forward pass to write it into the KV cache. An eighty-one-frame clip takes one hundred and one block forwards, against one thousand six hundred and twenty-one for the teacher, sixteen times fewer.

### Results

The training data is seven thousand two hundred and twenty-seven hours, six point one eight million clips: six thousand and sixty-eight hours of robot video and one thousand one hundred and fifty-nine hours of egocentric human video, in twelve source groups covering simulated and real single-arm, dual-arm and humanoid robots, a handheld gripper, and human hands.

Evaluation uses ninety-nine held-out cases in four groups: thirty egocentric human clips, thirty robot benchmark clips, thirty-three clips from other robot sources, and six humanoid clips.

The main metric is PSNR, which measures how close the generated frames are to the real ones, pixel by pixel, where higher is better. The other is hand keypoint error: a hand detector called WiLoR reads the hands in the generated video, and they're compared with the true keypoints to check that the hands followed the commands, where lower is better.

Table three has the headline. The final four-step model, Causal-DMD, beats its teacher, which needs eighty forwards per chunk, by a median per-case gain of zero point four five decibels in full-frame PSNR, and is better on sixty-three of ninety-nine cases.

In other words, the student uses one twentieth of the teacher's forwards per chunk and comes out slightly ahead. The consistency-distilled Causal-CD also beats the teacher, by zero point five four decibels.

On hand keypoint error, Causal-DMD scores zero point zero seven five, the lowest of the models the paper compares, against zero point zero eight six for its teacher, and it's lower than the teacher on twenty-three of thirty cases.

By group, the median gain is positive in all four. The robot benchmarks gain the most, one point zero three decibels, reaching twenty-four point zero three, within half a decibel of the bidirectional model.

The training curve is worth a look. Distribution matching doesn't improve steadily: between iterations eighty and three hundred, the gain over the teacher is negative, between minus zero point two four and minus zero point one eight decibels, and only recovers later, reaching zero point four five at iteration nine hundred.

### Comparison

For an outside comparison, the authors pick two versions of Cosmos3, Nano and Super, and compare hand keypoint error on the thirty human cases.

The numbers are in Table five. RoboForcing scores zero point zero seven five, Cosmos3 Nano zero point two three zero, and Super zero point two four five, and RoboForcing is lower on all thirty cases, cutting the median error by sixty-seven point four and sixty-nine point four percent.

This plot makes it clearer. The green dots are RoboForcing, with every case between zero point zero four five and zero point one one one, while each Cosmos3 version exceeds zero point one five on twenty-five cases.

One caveat is that the inputs differ. Cosmos3 gets the hand motion as a fifty-seven-dimensional hand action, while RoboForcing gets keypoint heatmaps. An earlier version of the same model, trained before keypoint conditioning, scores zero point two seven nine, which the authors take as support for explicit keypoint conditioning.

The appendix adds two earlier comparison rounds, using an early bidirectional checkpoint. On forty-two robot cases, its full-frame PSNR is seventeen point six five, against fourteen point six zero and fourteen point seven zero for Cosmos3 Nano and Super. The authors note that each round used its own settings, so numbers only compare within a round.

My read is that the most valuable part is turning human and robot actions into the same image-plane keypoints plus camera geometry, which lets large amounts of human video feed a world model directly. The distillation side mostly applies the existing Causal Forcing line to a thirty-billion-parameter, cross-embodiment model.

### Limitations

The paper has no separate limitations section, so these points come straight from the experimental setup.

First, the evaluation is small: ninety-nine cases in total, only six of them humanoid, and each clip is just three point three seconds long.

Second, the metrics are PSNR and hand keypoint error. The paper doesn't test the model for policy evaluation or planning, which are exactly the uses it opens with.

Third, the streaming speed advantage is measured in forward passes, one hundred and one against one thousand six hundred and twenty-one, and the paper reports no actual generation time. The authors also note that true pixel-level streaming would need the VAE decoder to produce frames from the partial latents available.

Fourth, the distilled model doesn't catch the bidirectional model everywhere. Full-frame PSNR is still highest for the bidirectional model, twenty point eight nine, against twenty point zero one for Causal-DMD. And distribution matching isn't a gain across the board: compared directly with Causal-CD, the median hand-region PSNR difference is minus zero point six eight decibels.

### Future work

The paper doesn't spell out future work. Its conclusion presents the work as a recipe: a shared action representation, plus a block-causal teacher, consistency distillation and distribution matching, giving a streaming generator with four steps per chunk.

My read is that the thing to watch is whether it gets plugged into real robot policy evaluation and planning, whether rolling out well beyond three seconds builds up errors, and whether more human video makes robot predictions better.

My read is also that the gap is real. Full-frame PSNR on the human cases is only around seventeen, so the generated frames are still clearly far from real video, and its value as a simulator for evaluating policies still has to be shown.

That's today's Daily Frontier Papers. The paper is linked in the description.

