# Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models

**写段代码赢了视频模型**

- 论文 Paper: [arXiv 2611.34813](https://arxiv.org/abs/2611.34813)
- 单位 Affiliation: 伦敦大学学院、南洋理工大学、卡内基梅隆大学等
- 方向 Direction: CV
- 讲解日期 Covered: 2026-11-29
- 视频 Videos: [YouTube 中文](https://youtu.be/SJUmh5zz3Hg) · [YouTube English](https://youtu.be/gk4JQYlmIEQ) · [B站](https://www.bilibili.com/video/BV1Tu1LzHEpG)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇伦敦大学学院、卡内基梅隆大学等高校合作的论文，题目叫用代码解决视觉，副标题很直接，写代码的 Agent，比视频生成模型更会做视觉推理。

它问的是这样一个问题，同一道看图做题的任务，是让视频模型直接把答案视频生成出来更靠谱，还是让 coding agent 写一段程序，把答案视频渲染出来更靠谱。

### 问题

先说背景。最近有一条研究方向，把视频生成模型当成视觉推理器。给它第一帧画面和一句文字指令，看它生成的视频，能不能把指定的任务做完。

这条路被看好的理由是，推理直接发生在画面里，一帧一帧展开，不用绕道语言或者代码。但作者指出，这条原生的路线是不是真的更可靠，一直没有人在同样条件下，拿符号化的方法正面比过。

### 以前的方法

先看视频模型这边。论文用的考卷叫 VBVR-Pro-Bench，有 100 类任务，每类 5 道题，一共 500 道，覆盖抽象、感知、空间、变换和知识五个认知类别。每道题都有符号化的标准答案，用规则打分，不靠另一个大模型当裁判。

目前的视频模型离满分还很远。排行榜上最强的那个，是专门在这个基准的任务类型上做过强化学习的模型，奖励就是评测器本身的打分。

另一条线是用写代码来做视觉推理，比如 Visual Programming 和 ViperGPT，让语言模型把视觉模块的调用拼成可以执行的 Python 程序。不过这些系统输出的是文字答案，不是视频。

### 核心想法

作者的出发点是一个观察，这个基准里的大多数题，正确的输出其实是第一帧加指令的一个确定性函数。

视频模型要在去噪生成像素的过程中，把这个函数隐式地学出来。而会写代码的模型，可以把这个函数明明白白写出来，渲染交给解释器去做。

所以他们只换一样东西，就是答案的载体，从像素换成程序，评测的其他部分全部保持不变。

### 方法

具体设置是这样。coding agent 拿到和视频模型一样的第一帧和指令，再加上视频的格式要求，也就是画面尺寸、帧率、帧数和时长，然后写一段程序，把答案视频渲染出来。

限制很严。它看不到标准答案、出题程序和任务元数据，不能调用任何图像或视频生成模型，只能在一个只有 CPU 的沙箱里，用常见的 Python 图像库，限时 30 分钟，每道题只有一次机会。

打分用的是官方评测工具，原封不动，用经典计算机视觉和 OCR 把视频和标准答案对比，给出 0 到 1 的分数。交不出视频就记零分，和视频模型生成失败的待遇一样。

参赛的闭源 Agent 有三个，Codex 配 gpt-6-astra，Claude Code 配 Fable 5.1，Gemini CLI 配 Gemini 3.1 Pro。都是厂商自己的命令行工具，用非交互模式和默认设置，不加系统提示词，也不加任何技能。

另外，作者还用开源的 OpenCode 框架跑了 24 个开源权重模型，其中 DeepSeek R1 在 Bedrock 上调用不了工具，实际计分的是 23 个。视频模型这边的分数，直接取自已经公布的排行榜，作者没有重跑。

### 实验和效果

结果在表 2。前三名全是闭源 coding agent，Codex 0.923，Claude Code 0.894，Gemini CLI 0.893，三个都在全部 500 道题上交出了视频。

最强的视频模型，就是那个在本基准任务上做过强化学习的 Wan2.2 版本，得分 0.670，比 Codex 低 0.253。第二强的视频模型，还要再低 0.108。

开源模型里最好的是 GLM-5，0.572，在全部 37 个系统里排第五，除了那个强化学习版本，比其他所有视频模型都高。Kimi K2.5 是 0.557，排第七。

再看分类别的成绩，表 3。三个闭源 Agent 在五个类别上都超过 0.8，每一类都比最强的视频模型高。差距最小的是变换类，最大的是感知类，视频模型在感知类只有 0.488。

作者提醒，感知类的差距要打折看。这类题主要是找物体、量尺寸，连通域分析、颜色过滤这些规则代码就能精确做到，会放大优势。反过来，变换类差距小，可能说明让物体随时间变化，视频模型从视频数据里学起来更自然。

开源模型分数低，主要原因不是答错，而是交不出卷。分数和交出的视频数量高度相关，相关系数是 0.93。有四个模型从头到尾不调用工具，只用文字回答，有的写了个代码框架就退出了。Qwen3-Coder-Next 有 93 道题跑到 30 分钟超时，不过其中只有两道没在超时前写出视频。

成本差别也很大。三个闭源 Agent 分数相差在 0.03 以内，但和 Codex 比，Claude Code 的工具调用大约是三倍，输入 token 大约四倍，Gemini CLI 调用大约八倍，token 大约十二倍。作者也说明，因为分词器和缓存不同，跨 Agent 的 token 数只能作参考。

两个最强的开源 Agent，每道题调用工具大约 40 到 50 次，输入 token 是 Codex 的二十多倍，分数却低了 0.3 以上。所以作者认为，超过交卷所需的最低限度之后，调用次数并不能预测分数。

论文还看了程序本身是怎么得出答案的。他们把三个闭源 Agent 做对的 1385 个程序，拿到同一类任务的另一道题上重新运行。

如果程序会自己去读新图片、量出新答案，就叫描绘式，depictive。如果程序里写死了坐标、颜色这些常数，换一道题还是画出原来那个、已经错了的答案，就叫命题式，propositional。这两个词，借自认知科学里关于心理意象的一场争论。

论文用这张图举了一个例子。题目是一排三个橙色的圆，一个比一个大，第四个位置空着，要从四个候选里选出对的那个。Claude Code 写的程序会量出三个圆的宽度，21、39、57 像素，算出每次加 18，预测下一个是 75，再逐个检验候选，这是描绘式。Codex 在会话里就把答案定下来了，程序里只有固定的像素坐标和画图指令，这是命题式。两个 Agent 选的是同一个答案，得分也一样。

按任务类别看，感知类有 67% 的程序是描绘式，变换类是 45%。抽象类降到 33%，知识类 27%，这两类的命题式比例最高，分别是 26% 和 28%。三个 Agent 之间也不一样，Claude Code 的程序 61% 是描绘式，Codex 只有 35%。但哪种方式都不代表分数更高，Codex 总分最高，可它在抽象类里只有 24% 的程序是描绘式。

### 和以前方法的对比

放回以前的工作里看，作者说这篇有三点不同。考题是答案确定、可以自动验证的推理基准，Agent 是现成的命令行工具，不做任何改造，而且直接和视频模型同榜打分，其中包括专门在这个基准上训练过的模型。

作者的结论是，至少对答案能由第一帧和指令算出来的任务，写程序目前比生成视频可靠得多。但他们也强调，这只描述现状，不代表视频模型在原理上学不会。

我的判断是，这篇最有价值的地方，是给视频模型会推理这个说法，提供了一个很强的对照组。以后再看到视频模型在视觉推理基准上的好成绩，都值得问一句，写个程序能不能做得更好。

我的判断是，对实际选工具的人来说，成本那组数字也很有参考价值。三个闭源 Agent 分数几乎一样，花销却差了将近一个数量级。

### 局限

作者自己讲了几条局限。第一，VBVR-Pro-Bench 虽然是为视频模型设计的，但题目本身是代码生成、代码渲染的，颜色平整，几何精确，评测确定，这恰好是程序最擅长的场景。Agent 可以把画面拆成颜色掩码、连通域和网格，等于还原出画面背后的符号描述。

第二，这不一定能迁移到真实世界。真实场景里物体有纹理、有遮挡、光照会变，没有符号化的标准答案，很多答案也不是改几个区域就能画出来的，离不开生成模型。

第三，比较本身不对称。Agent 能用工具、有沙箱、可以反复迭代最多 30 分钟，视频模型只生成一次。而且不同 Agent 之间，成本相差一个数量级以上。

另外要注意，视频模型的分数取自已经公布的排行榜，表里列的是排行榜上 14 个视频模型里分数最高的 11 个。

### 未来方向

未来方向，作者提了几条。评测器是确定性的，本身就可以当奖励，下一步可以用 GRPO 去训练写代码的策略，就像 VBVR-Pro 对视频模型做的强化学习那样。

也可以把设置从单张第一帧，扩展到视频接视频的三维场景，比如要求模型接着一段 Blender 渲染的视频往下生成，同时保持物体恒存、不能互相穿透。不过那类基准目前主要靠人来打分，得先有可验证的评分器。

还有两个开放问题，这个优势在真实视频上还成不成立，以及把 coding agent 和生成式渲染器组合起来的混合系统，能不能兼得两边的长处。

我的判断是，最后这条混合路线最值得关注。代码负责把结构和逻辑算对，生成模型负责真实感，可能比单押一边更实际。不过论文没有做这个实验。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from a group spanning University College London, Carnegie Mellon, Nanyang Technological University and several others. The title is Solve Vision with Code, and the subtitle doesn't hedge: coding agents are stronger visual reasoners than video models.

The question is simple. Give the same visual puzzle to two systems. Is it more reliable to have a video model generate the answer video directly, or to have a coding agent write a program that renders it?

### Problem

Some background. A recent line of work treats video generation models as visual reasoners. You hand the model a first frame and a text instruction, and check whether the video it generates actually carries out the task.

The appeal is that the reasoning happens natively, inside the frames, without detouring through language or code. But the authors point out that nobody had tested whether this native route is really more reliable, against a symbolic alternative, under the same conditions.

### Prior work

Start with the video side. The test here is VBVR-Pro-Bench: one hundred task families, five instances each, five hundred puzzles in total, spread over five categories, abstraction, perception, spatiality, transformation and knowledge. Every puzzle has a symbolic ground truth and is scored by rules, not by another model acting as judge.

Video models are still well below the ceiling. The strongest entry on the leaderboard was trained with reinforcement learning on the benchmark's own task families, using the evaluator's score as the reward.

The other line of work uses code for visual reasoning. Visual Programming and ViperGPT have a language model compose calls to vision modules into executable Python. But those systems produce text answers, not videos.

### Key idea

The authors start from one observation. For most tasks in this benchmark, the correct output is a deterministic function of the first frame and the prompt.

A video model has to learn that function implicitly, somewhere inside the denoising process. A model that writes code can state the function explicitly and let an interpreter do the rendering.

So they change exactly one thing, the medium of the answer, from pixels to a program, and hold everything else about the evaluation fixed.

### Method

Here's the setup. The coding agent gets the same first frame and prompt as the video model, plus the output format, meaning frame size, frame rate, frame count and duration. It then writes a program that renders the answer video.

The rules are strict. No access to the ground truth, the task generator or the task metadata. No image or video generation models. A CPU-only sandbox with standard Python imaging libraries, a thirty-minute time limit, and one attempt per puzzle.

Scoring uses the official evaluation kit, unmodified, which compares the video to the ground truth with classical computer vision and OCR and returns a score between zero and one. No video means a zero, exactly as it would for a video model that fails to generate.

There are three closed-model agents: Codex running gpt-6-astra, Claude Code running Fable 5.1, and Gemini CLI running Gemini 3.1 Pro. Each is the vendor's own command-line tool, in non-interactive mode with default settings, with no added system prompt and no skills.

On top of that, the authors ran twenty-four open-weight models through the open-source OpenCode harness. One of them, DeepSeek R1, can't call tools on Bedrock, which leaves twenty-three scored. The video-model numbers come straight from the published leaderboard and were not rerun.

### Results

The headline is Table 2. The top three spots all go to the closed coding agents: Codex at zero point nine two three, Claude Code at zero point eight nine four, Gemini CLI at zero point eight nine three. All three delivered a video on every one of the five hundred puzzles.

The best video model is the reinforcement-learning-trained Wan2.2 variant, at zero point six seven zero. That's zero point two five three below Codex. The next-best video model is another zero point one zero eight behind.

Among open-weight models, GLM-5 leads at zero point five seven two. That puts it fifth of all thirty-seven systems, above every video model except the RL-trained one. Kimi K2.5 follows at zero point five five seven, in seventh.

Now the categories, in Table 3. All three closed agents score above zero point eight in every category, and beat the best video model in each one. The margin is smallest on transformation and largest on perception, where the video model scores only zero point four eight eight.

The authors flag that perception margin themselves. Those tasks are mostly about locating and measuring objects, which rule-based code, connected components and color filters, can do exactly, so the advantage is inflated. And the small transformation gap may mean the reverse: changing objects over time is something video models may pick up more naturally from video data.

For the open-weight models, low scores mostly come from not delivering anything, rather than from wrong answers. Score tracks the number of videos delivered, with a rank correlation of zero point nine three. Four models never call a tool at all and just answer in prose, and others write a code skeleton and quit. Qwen3-Coder-Next hits the thirty-minute limit on ninety-three puzzles, but had already written a video on all but two of them.

Cost varies a lot too. The three closed agents land within zero point zero three of each other, yet relative to Codex, Claude Code uses about three times the tool calls and four times the input tokens, and Gemini CLI about eight times the calls and twelve times the tokens. The authors note that token counts are only indicative across agents, since tokenizers and caching differ.

The two strongest open-weight agents make roughly forty to fifty tool calls per puzzle, with more than twenty times Codex's input tokens, and still score more than zero point three lower. So, the authors conclude, beyond the minimum needed to deliver a video, call count doesn't predict score.

The paper also looks at how the programs reach their answers. The authors took the one thousand three hundred and eighty-five programs with which the closed agents solved their own puzzle, and re-ran each one on a different puzzle from the same task family.

If the program reads the new image and measures its way to a new answer, they call it depictive. If it has coordinates and colors hard-coded, and draws the same, now wrong, answer on the new puzzle, they call it propositional. Both terms are borrowed from a long-running debate in cognitive science about mental imagery.

This figure shows an example. The puzzle is a row of three orange circles, each bigger than the last, with an empty fourth slot and four candidate answers. Claude Code's program measures the widths, twenty-one, thirty-nine and fifty-seven pixels, finds the step of eighteen, predicts seventy-five for the next one, and tests each candidate against that, so it's depictive. Codex settles the answer during its session, and its program contains only fixed pixel coordinates and drawing commands, so it's propositional. Both agents pick the same candidate and get the same score.

By category, sixty-seven percent of perception programs are depictive, and forty-five percent of transformation programs. That falls to thirty-three percent for abstraction and twenty-seven for knowledge, which also have the highest propositional shares, twenty-six and twenty-eight percent. The agents differ as well, with sixty-one percent of Claude Code's programs depictive against thirty-five percent for Codex. But neither mode predicts the score, since Codex scores highest overall with only twenty-four percent of its abstraction programs depictive.

### Comparison

Against earlier work, the authors name three differences. The target is a verifiable reasoning benchmark with determined answers, the agents are off-the-shelf command-line tools used without modification, and they are scored on the same leaderboard as video models, including models trained on that benchmark.

Their conclusion: at least for tasks whose answer can be computed from a first frame and a prompt, writing a program is currently a much more reliable route than generating video. They're also careful to say this describes the present, not a limit in principle on what video models can learn.

My read is that the paper's main value is a strong control group for the claim that video models reason. Next time a video model posts a good number on a visual reasoning benchmark, it's worth asking whether a short program would do better.

My read is also that the cost numbers matter for anyone choosing a tool. Three agents with nearly identical scores differ by close to an order of magnitude in what they spend.

### Limitations

The authors list several limitations. First, VBVR-Pro-Bench was built for video models, but its puzzles are generated and rendered by code, with flat colors, exact geometry and deterministic scoring, which is exactly where programs shine. The agents can break a frame into color masks, connected components and grid cells, effectively recovering the symbolic description it was rendered from.

Second, this may not carry over to the real world. Real scenes have texture, occlusion and changing light, there's no symbolic ground truth, and many answers can't be produced by editing a few regions without a generative model.

Third, the comparison is asymmetric. The agents get tools, a sandbox and up to thirty minutes of iteration, while the video models produce a single sample. And agent cost itself varies by more than an order of magnitude.

One more thing to keep in mind: the video scores come from the published leaderboard, and the table lists the eleven highest-scoring of its fourteen video models.

### Future work

On future work, the authors suggest a few steps. Because the evaluator is deterministic, it can double as a reward, so a natural next step is training the code-writing policy with GRPO, mirroring the reinforcement learning VBVR-Pro applied to video models.

The setup could also move from a single first frame to video-to-video tasks in three dimensions, for example continuing a Blender-rendered clip while keeping objects permanent and solid. That kind of benchmark is still judged mostly by human preference, though, so it would need a verifiable scorer first.

Two questions stay open: whether the advantage holds on real-world footage, and whether hybrid systems that pair a coding agent with a generative renderer can combine the strengths of both.

My read is that the hybrid route is the one to watch. Let the agent get structure and logic right in code, and let a generative model handle realism. That could be more practical than betting on either side alone, though the paper doesn't test it.

That's today's Daily Frontier Papers. The paper is linked in the description.

