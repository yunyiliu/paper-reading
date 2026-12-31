# Reelvolve: Recursively Self-Evolving Code-Video Agents

**做视频的AI改写自己的流程**

- 论文 Paper: [arXiv 2612.45391](https://arxiv.org/abs/2612.45391)
- 单位 Affiliation: 腾讯在线视频
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-31
- 视频 Videos: [YouTube 中文](https://youtu.be/oyny68GzaD0) · [YouTube English](https://youtu.be/WWnLw-xwn4g) · [B站](https://www.bilibili.com/video/BV1Mg2xzsEoE)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇腾讯在线视频的论文，名字叫 Reelvolve，讲的是一个做视频的 Agent，怎么一轮一轮改写自己的制作流程。

这属于 RSI，也就是递归自我改进。论文想回答的问题是，Agent 能不能靠自己做实验，学会哪些事该用代码管，哪些事该放手交给视频模型。

### 问题

先说背景。只靠文字和参考图，视频模型很难做到精确控制，比如谁在第几秒出现，镜头什么时候切。

于是有了代码视频 Agent。它先写一段三维场景程序，渲染出一个粗糙的预演，论文叫代理视频，再拿它去引导视频模型，生成最后的成片。

麻烦在于，视频模型很难分清，预演里哪些是要求，哪些只是凑合。结果有两种毛病，一种是跟得不够，动作和时间点跑偏了，另一种是跟得太死，把粗糙的模型和僵硬的动作也照搬进成片。

论文举了接力赛的例子。只规定两个人的跑动路线，交棒的瞬间就说不清楚。把手部动作也做出来，时间清楚了，但简化动画的僵硬感，也可能一起带进成片。

### 以前的方法

以前的代码视频 Agent，一般用一套固定的制作流程。比如 Coda-DaVinci，它从系统实验里，给不同类型的物体，总结出不同的建模和生成策略。

视频方向也有自我改进的工作，但论文说，它们主要是改文字写的导演策略，或者只改三维场景这一环。只优化其中一环，前后可能对不上，整体效果反而变差。

### 核心想法

Reelvolve 的想法是，让制作流程本身变成一个可以进化的程序。看这张图，以前的程序是锁住的，这里的程序，每一轮都可以被改写。

负责改写的，是另一个 Agent，叫改进者。它看成片的反馈，自己提假设，做实验，再改程序。整个过程里，所有基础模型的参数都不动，改的是程序。

### 方法

具体来看。这个制作程序分两段，前一段负责搭场景，写代码，渲染预演，后一段负责组织提示词和参考图，告诉视频模型，每样东西该怎么用。

第一个设计，是用回放来做对照实验。每次制作的中间结果都会存下来，改进者可以选一个步骤接着跑，不用全部重来。

它也可以只改一个输入，其他都不动。比如成片里，接棒选手的马尾辫像积木一样，它就可以猜，是不是彩色预演带偏了视频模型，然后只把预演的颜色调淡，再生成一次，对比两个结果。

第二个设计，是改动可以分三个层级。小的改行为指令，中等的写新工具和代码库，大的重排工作流程。改到哪一层，由改进者根据证据自己决定。

第三个设计，是打分。一个多模态模型当裁判，看四个方面，任务和控制的符合程度占百分之五十，动作自然度和外观各占百分之二十，画面质量占百分之十。

新程序要换掉旧程序，总分必须更高，单项下降不能超过 3 分，严重失败的任务数量也有限制。改进者看不到评测题目，只知道过没过，以及一份相对表现的摘要。

第四个设计，叫双重继承。通过的程序，会成为下一轮的起点。没通过的，实验记录、假设和分析工具也会留下来，失败的一轮，也不白跑。

进化结束以后，只部署最后那个程序。做新任务时，不需要改进者，也不需要裁判，视频模型只调用一次。

### 实验和效果

作者还做了一个评测集，叫 CVRSI-Bench，一共 122 个视频任务，拆成 1653 条可以逐一检查的要求。其中 92 个用来开发，30 个用来评测。

视频模型用了两个，MiniMax H3 和 Seedance 2.5，各自独立进化七轮。改进者默认用 Claude Opus 5.5，裁判是 Gemini 4 Argon。每一轮抽 8 个开发任务，改进者最多调用 24 次视频模型。

先看 MiniMax H3。初始程序的总分是 71.7，七轮之后是 76.8，涨了 5.1 分，论文摘要里说的提升 7.1%，是相对的比例。

涨在哪里呢。主要是外观，从 46.4 升到 66.4。控制的符合程度，本来就有 87.5，只升到 88.1。也就是说，这一组主要治好的，是跟得太死的毛病。

换成 Seedance 2.5，总分从 76.6 升到 81.2。这一次，控制的符合程度也有明显提升，从 89.0 升到 93.3。

再回到 MiniMax H3 这一组，第一轮的故事很有意思。有一个雪地救援的任务，明明要求写实，成片里的滑雪者和缆车，却还是粗糙的模型感。改进者就拿 8 个任务做实验，只把预演改成灰度，5 个外观变好，2 个不变，1 个变差。

变差的那个，要的是平涂颜色的二维动画。于是它写下一条规则，实拍风格用灰模，赛璐璐动画保留颜色，还配了去色工具和自动检查。这一轮，总分涨了 2.57，是七轮里最多的。

七轮里，有五轮的改动被采纳。第三轮没有提交，第五轮把预演加速百分之十二，总分掉了 1.27，被拒绝了。论文说，这两轮留下的假设和证据，都被后面的轮次继承了。

再看这个树篱迷宫的例子。最初，成片几乎照抄预演里粗糙的人物和植物。第一轮换成灰模，画面真实了，但多出一个拱门，狗也没有坐下。到第七轮，拱门只剩一个，动作也对了。

### 和以前方法的对比

和以前的方法比，最强的对手是 Coda-DaVinci。在 MiniMax H3 上，Reelvolve 是 76.8，对手是 76.2，只高 0.6 分。在 Seedance 2.5 上，是 81.2 对 78.9，高 2.3 分。而且不是每一项都赢，前一组的动作自然度，后一组的外观，都是 Coda-DaVinci 更高。

差别更大的是成本。Coda-DaVinci 做每个任务时，会按反馈修改再重新生成，两组平均生成 6.0 个和 3.8 个视频，Reelvolve 只生成一个。大模型调用的费用，在 MiniMax H3 上，每个任务是 1.4 美元对 34.7 美元。不过要注意，这没有算进化阶段的开销。

消融实验也值得看，用的还是 MiniMax H3。如果只换上进化后的后半段，搭场景还用旧的，总分反而掉 1.5 分。搭场景也换成进化后的，同样的后半段，就能带来 1.4 分的提升。作者用这个说明，两段要一起进化。

作者还把 MiniMax H3 上进化好的程序，直接交给别的大模型来用，视频模型不换，也不再继续进化。换成 Claude Opus 5.5，总分比初始程序高 3.1 分，换成 DeepSeek V4.1 Flash，高 7.0 分。

我的判断是，这篇更有说服力的是成本，而不是分数。它把每个任务里的反复试错，提前到离线阶段去做，再把经验写进程序里反复用。

### 局限

论文没有单独写局限这一节，但有几点要留意。第一，作者自己承认，视频生成的随机波动，常常和一轮改进的幅度差不多大。而第六轮的提升，只有 0.15 分。

第二，每一轮挑选程序，和最后报告成绩，用的是同一组 30 个任务。改进者虽然看不到题目，但留下来的程序，本来就是按这组题的分数挑出来的。

第三，进化时给反馈的，和最后打分的，是同一套裁判。作者也提醒，裁判如果有盲区，Agent 就可能被带偏，走向更差的策略。

第四，迁移也不是样样都好。换成 Claude Opus 5.5 之后，总分虽然涨了，控制的符合程度却掉了 3.2 分。作者也说，针对某个模型学到的具体策略，很可能会随着模型进步而改变。

### 未来方向

往后看，作者认为，更准、更全面、更贴近人类偏好的裁判，是一个长期的研究方向。他们还发现，不同的模型当改进者，有不同的偏好，有的喜欢加细节，有的喜欢去掉颜色，所以应该让 Agent 主动提出相反的假设，再去找反例。

我的判断是，这里的递归，要看清楚是哪一层。被改进的是制作程序，改进者用的模型是固定的，它会积累知识和分析工具，但它自己并不是进化的目标。

我的判断是，下一步最该补的，是一组从没参与过挑选的新任务，再加上重复实验。对 0.6 分这样的差距来说，这一点尤其重要。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Tencent's online video unit. It's called Reelvolve, and it's about a video-making agent whose production process gets rewritten, round after round, based on its own results.

That puts it in RSI, or recursive self-improvement. The question is whether an agent can run its own experiments and learn what code should control, and what it should leave to the video model.

### Problem

Some background. With only text and reference images, video models struggle with precise control, like who appears at which second, or exactly when the camera cuts.

So people built code-video agents. The agent writes a 3D scene program, renders a rough preview called a proxy video, and uses that to guide the video model toward the final clip.

The trouble is that the video model can't easily tell which parts of the preview are requirements and which are just crude stand-ins. So it fails in two ways. It under-follows, and motion or timing drifts. Or it over-follows, and copies the blocky shapes and stiff movement too.

The paper's example is a relay race. Specify only the runners' paths, and the moment of the handoff stays vague. Animate the hands as well, and the timing is clear, but the stiffness can carry over into the final video.

### Prior work

Conventional code-video agents follow a fixed production process. Coda-DaVinci, for example, uses systematic experiments to work out different modeling and generation strategies for different kinds of entities.

There is self-improvement work in video too. But the authors say it mostly evolves directing strategies written as text, or improves only the 3D scene code. Tune one stage alone, and it can stop fitting the other, which can make the overall result worse.

### Key idea

Reelvolve's idea is to make the production process itself a program that can evolve. In this figure, the conventional agent's program is locked. Here, it can be revised every round.

The rewriting is done by a separate agent, called the improver. It looks at feedback on finished videos, forms hypotheses, runs experiments, and edits the program. No foundation model's parameters change at any point. What gets revised is the program.

### Method

Here's how it works. The production program has two stages. The first builds the scene: it writes code and renders the preview. The second assembles the prompt and reference images, and tells the video model how to use each input.

The first design choice is replay. Intermediate results from production runs are saved, so the improver can resume from a chosen step instead of redoing everything.

It can also change one input and hold the rest fixed. Say a runner's ponytail comes out blocky. The improver might suspect the colored preview. So it mutes the preview's color, generates again, and compares the two videos.

The second choice is that edits come in three sizes. Small ones revise behavioral instructions. Medium ones add tools and code libraries. Large ones reorganize the workflow. The improver picks the level based on its evidence.

Third, scoring. A multimodal model acts as judge on four dimensions. Task and control compliance counts for fifty percent, motion and appearance for twenty percent each, and visual quality for ten.

To replace the current program, a candidate needs a higher overall score, no dimension may drop by more than three points, and any rise in severe failures is capped. The improver never sees the evaluation tasks. It gets only the decision and a summary of relative performance.

Fourth is what they call dual inheritance. An accepted program becomes the next starting point. But even when a candidate is rejected, the experiment records, hypotheses, and analysis tools carry forward. A failed round still teaches something.

Once evolution ends, only the final program is deployed. On a new task there's no improver and no judge, and the video model is called just once.

### Results

The authors also built a benchmark, CVRSI-Bench. It has one hundred twenty-two video tasks, broken into one thousand six hundred fifty-three checkable requirements. Ninety-two tasks are for development, and thirty are for evaluation.

They used two video models, MiniMax H3 and Seedance 2.5, with seven separate rounds of evolution for each. The default improver is Claude Opus 5.5, and the judge is Gemini 4 Argon. Each round samples eight development tasks and allows up to twenty-four video model calls.

Start with MiniMax H3. The initial program scores seventy-one point seven overall. After seven rounds, it's seventy-six point eight. That's five point one points. The seven point one percent in the abstract is the relative gain.

So where did the gain come from? Mostly appearance, which went from forty-six point four to sixty-six point four. Control compliance was already eighty-seven point five, and only reached eighty-eight point one. In this setting, what mainly got fixed was over-following.

With Seedance 2.5, the overall score rose from seventy-six point six to eighty-one point two. This time control improved clearly too, from eighty-nine point zero to ninety-three point three.

Back on MiniMax H3, round one is a nice story. A snow rescue task asked for photorealism, but the skiers and gondola still looked like crude models. So the improver took eight tasks and changed only the preview, to grayscale. Appearance improved on five, stayed the same on two, and got worse on one.

The one that got worse called for flat-color 2D animation. So the improver wrote a rule: gray clay for live action, keep color for cel animation. It added tools to strip color, plus an automatic check. That round gained two point five seven points, the most of any round.

Five of the seven rounds were accepted. Round three submitted nothing. Round five sped up the preview by twelve percent, lost one point two seven points, and was rejected. The paper says hypotheses and evidence from both rounds were passed on to later ones.

You can see the progress in this hedge maze. At first, the final video closely copies the crude figures and plants. In round one, with a gray preview, it looks real, but there's an extra arch, and the dog doesn't sit. By round seven, there's one arch, and the actions are right.

### Comparison

The strongest rival is Coda-DaVinci. On MiniMax H3, it's seventy-six point eight for Reelvolve against seventy-six point two, a gap of just zero point six. On Seedance 2.5, it's eighty-one point two against seventy-eight point nine, a gap of two point three. And it isn't a clean sweep. Coda-DaVinci still wins on motion in the first setting, and on appearance in the second.

The bigger difference is cost. Coda-DaVinci revises and regenerates within each task, averaging six point zero and three point eight videos in the two settings. Reelvolve generates one. On MiniMax H3, language model calls cost one dollar forty per task, against thirty-four dollars seventy. But note that this leaves out the cost of evolution itself.

The ablation, also on MiniMax H3, is worth a look. Put in only the evolved second stage, with the old scene building, and the overall score drops by one point five. With the evolved scene building in place, that same second stage adds one point four. The authors take this as evidence that the two stages should evolve together.

They also handed the program evolved on MiniMax H3 to other language models, with the same video model and no further evolution. With Claude Opus 5.5, it beat the initial program by three point one points. With DeepSeek V4.1 Flash, by seven point zero.

My read is that the cost result is more convincing than the score. Reelvolve moves the trial and error out of each task and into an offline phase, then stores the lessons in a program it can reuse.

### Limitations

The paper has no separate limitations section, but a few things deserve attention. First, the authors acknowledge that the randomness of video generation is often about as large as a single round's improvement. And round six gained only zero point one five points.

Second, the same thirty tasks are used to select programs each round and to report the final score. The improver can't see those tasks, but the surviving programs were chosen by how they scored on them.

Third, the same judging setup gives feedback during evolution and hands out the final scores. The authors themselves warn that blind spots in a judge can push an agent toward worse strategies.

Fourth, transfer isn't uniformly good. With Claude Opus 5.5, the overall score went up, but control compliance fell by three point two points. The authors also expect that specific strategies learned for one model will likely shift as models advance.

### Future work

Looking ahead, the authors call better judges a long-term research direction: more accurate, broader, and closer to human preferences. They also found that improver models have habits. Some like to add detail, others like to strip color away. So they suggest prompting the agent to propose opposing hypotheses and look for counter-evidence.

My read is that you should be clear about which layer is recursive here. The production program is what improves. The improver runs on a fixed model. It accumulates knowledge and analysis tools, but it isn't itself a target of evolution.

My read is that the most useful next step is a fresh set of tasks that never took part in selection, plus repeated runs. For a gap of zero point six points, that matters a lot.

That's today's Daily Frontier Papers. The paper is linked in the description.

