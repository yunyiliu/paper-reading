# Code Any Shape: Feedforward 3D Program Generation from a Single Image

**看一张图直接写出3D程序**

- 论文 Paper: [arXiv 2612.11712](https://arxiv.org/abs/2612.11712)
- 单位 Affiliation: 约翰斯·霍普金斯大学
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-10
- 视频 Videos: [YouTube 中文](https://youtu.be/u-DkgLzheJ8) · [YouTube English](https://youtu.be/m4l5bt4hWpg) · [B站](https://www.bilibili.com/video/BV11eCszMEqo)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇约翰斯·霍普金斯大学的论文，合作方有伊利诺伊大学香槟分校、斯坦福大学和 Lambda，题目叫 Code Any Shape。

它做的事，是给模型看一张物体的图片，模型一次写出一段代码，运行代码，就搭出这个物体的 3D 形状，不用反复渲染、修改。

### 问题

现在从一张图生成 3D，已经做得不错，比如 TRELLIS。但输出的大多是网格，就是一堆小三角面拼成的表面，没有结构，很难修改和复用。

代码是另一种表示。很多 3D 内容本来就是程序写的，比如 CAD 和 Blender 脚本，改一个命名参数，形状就跟着变。而且程序是文本，正好能让大语言模型来写。

问题是，从图片直接写出这样的程序，很难。

### 以前的方法

以前一类是专门的模型，只能做很窄的领域，比如机械零件的 CAD。

另一类是通用的 Agent，让视觉语言模型写程序、渲染、和目标图片比对、再改代码，来回好几轮。

作者认为，根本问题是现有模型没有建立起图片、程序参数和 3D 形状之间的对应，论文叫它视觉几何对齐。所以每来一个新物体，Agent 都得从头摸索，往往要花几分钟、几美元。

### 核心想法

核心想法就一句话，把这种对齐在训练时学会，而不是在推理时反复搜索。也就是把渲染比对这个循环，从推理挪到训练里。

为此需要三样东西，一门统一的几何语言，大量多样的程序数据，还有能自动验证的训练信号。

### 方法

先说语言。作者设计了 GeoFunc，嵌在 Python 里，用 Blender 执行，词汇表只有 86 个词，分成 11 个家族，覆盖 CAD、网格编辑和程序化建模。

它的每个词都是纯函数，不依赖 Blender 当前选中了什么、处在什么模式。每种写法只有一种标准拼法，执行结果也是确定的。

好处是模型可以专心学图片和几何的对应，不用去学写法上的差异。这张图显示，同一批物体，用 FeatureScript 写，token 数的中位数是 GeoFunc 的 7.7 倍，用 Blender Python 写是 1.5 倍。

再说数据。CAS-600K 一共 61.7 万组图片、形状和代码，其中 52.1 万，是把 24 个公开数据集、12 种格式的程序翻译成 GeoFunc。

另外 9.6 万由 Agent 合成，有的按文字描述写程序，有的写一个参数化生成器再批量采样，有的照着参考图写。1.98 万个类别里，有 1.19 万个是这部分带来的。

每段程序都要执行验证，搭出的形状和原始形状的 Chamfer 距离小于 0.02 才保留。Chamfer 距离，简单说就是两个形状表面上的点，平均相距多远。

数据覆盖五大领域，从机械零件、家具、日用品，到动植物这类有机形态，一共 38.6 万种不同的程序结构。表 1 显示，这比 3DCodeVerse 和 Sand3D 这些综合数据集多得多。

其中留出 1 万个做测试，固定的 2000 个就是评测基准 CAS-Bench，和测试物体几乎一样的训练样本都去掉了。

最后是训练。底座是 40 亿参数的视觉语言模型 Qwen3.5-4B。第一阶段是监督微调，逐个 token 模仿标准程序。

但 token 对了，不等于形状对了。所以第二阶段用强化学习，每张图采样 8 段程序，按搭出来的形状打分。

打分分三道关。解析不了，零分。能解析但执行失败，0.06 分。能执行，才按 Chamfer 距离打几何分，0.1 分起步，满分 1 分，距离小于 0.02 还有额外奖励。

另外，形状明显缺了一块，几何分减半。程序比标准答案长出一半以上，超出的部分扣一点分。

优化用的是 GSPO，GRPO 的一个序列级变体，同一组样本里，高于平均分的被鼓励，低于的被抑制。论文的说法是，Agent 每个物体都要做的执行加比对，现在只在训练时花一次。

### 实验和效果

评测时，程序执行出的形状和真实形状直接比较，不做对齐，Chamfer 距离小于 0.02 就算成功。

主结果在表 2。Code-Any-Shape 从单张图片出发，成功率百分之八十点七，五个领域都领先所有单图方法。

最强的闭源模型 GPT-6 Astra 是百分之四十七点五，低了 33.2 个百分点。有意思的是，它百分之九十八点九的程序都能跑，代码没问题，形状没搭对。

开源模型都在百分之十四以下，底座 Qwen3.5-4B 训练前一道都没做对，所以作者说，能力来自 CAS-600K 上的训练。

专门的 CAD 模型 cadrille 和 CADEvolve，作者给了它们 4 张和 8 张真值视图，仍然落后 8.0 和 10.3 个百分点，只在机械零件上领先。

3D 生成模型里最强的 TRELLIS.2 是百分之四十八点六，但差距很大一部分来自朝向。借助真值从 24 个朝向里挑最好的，TRELLIS.2 到百分之七十八点七，Code-Any-Shape 是百分之八十一点二，基本持平，区别是后者给出的是程序。

这张图是每个领域一个例子的对比，论文说 Code-Any-Shape 都最接近真实形状，有的基线程序直接执行失败。

再看成本，这张图是 20 个测试物体上的准确率和成本。GPT-6 Astra 当 Agent 反复修改，F 分数，也就是另一个形状重合度指标，从单次的 50.8 提到 73.4，每个物体 0.52 美元，Ultra 模式到 78.5，要 4.58 美元。

Code-Any-Shape 是 80.5，每个物体 0.0027 美元，比这两个 Agent 便宜 197 倍和 1721 倍，作者认为分数上两者持平，因为差距统计上不显著。它 9 秒出结果，Agent 要 2 到 22 分钟。

三个外部基准，它也拿了第一。3DCodeBench 上，Chamfer 距离 0.014，之前最好是 0.052，不过同时评估外观的指标，它没有领先。CADBench 上，IoU，也就是体积重合比例，是 0.752，之前最好 0.412。零件家族和训练数据不重合的 BenchCAD 上，它是 0.758，超过所有已报告的成绩。

程序还有一个网格给不了的好处，就是能改。这张图里，零件直接从程序里读出来，改一个尺寸，柜子和抽屉一起变宽，改一行调用，圆孔变成长槽，抽屉变成两扇门。

### 和以前方法的对比

消融实验能看出每一步的作用。只用十分之一的数据做监督微调，成功率百分之四十八点六，用全部数据是百分之七十五点一。

强化学习再提到百分之八十点七，提升主要在训练中没见过的程序结构上，涨了 7.6 个点，见过的只涨 0.5，程序也从平均 844 个 token 缩到 532。

奖励里如果不看几何，只看能不能解析和执行，成功率反而比微调后掉了 4 个点，因为样本几乎都能跑以后，同组得分一样，模型学不到东西。加上 Chamfer 这一项，涨了 9.5 个点。

换成直接写 Blender Python，同样的训练配方，成功率只有百分之六十九点一，比 GeoFunc 低 6 个点。

还要问一句，测试集离训练数据近不近。作者查了，百分之八十四点七的测试物体，在训练集里都有 0.02 以内的相近形状，直接检索最像的训练形状，成功率就有百分之四十八点五，和 GPT-6 Astra 差不多。

不过它生成的程序，百分之六十八的结构在训练集里没有出现过。在 306 个找不到相近形状的物体上，检索方法都不超过百分之一，它是百分之三十九点九。

我的判断是，这篇最有价值的，是验证了一个思路，渲染比对可以从每次推理都做，变成训练时做一次，成本低两到三个数量级，准确率不输。

我的判断是，评测也要打点折扣。主表里闭源模型用的是较低的推理强度，Claude 和 Gemini 是 low，GPT 是默认的 medium。成本对比只有 20 个物体，闭源模型开到最高推理强度，单次最高 67.3，仍低于 80.5，但样本太小，只能算初步结论。

### 局限

局限作者写得很直接。训练和测试用的，都是渲染出来的、不带纹理的单个物体图片，程序也只描述几何。

长程序和有机形状仍然难。标准答案在 128 个 token 以内，成功率百分之九十六点三，超过 2048 个 token，就降到百分之六十二点九。有机和自然形态这一类，只有百分之四十一点九。

真实照片没有测。附录里的彩色图，是用图像生成模型按深度图合成的，不是真实照片。

### 未来方向

作者把照片、随机相机角度、多视角输入和整个场景，列为以后的工作。附录里，原模型在彩色图上成功率百分之五十四点六，用十分之一训练物体的彩色图，再做一轮微调和强化学习，提到百分之七十六点七。

我的判断是，这条路线的意义在 3D 内容生产。结果是能读、能改的程序，零件有名字，尺寸是参数，比网格更接近设计和仿真流程真正要用的东西。

我的判断是，它现在依赖很干净的输入，固定视角的灰色渲染图，离训练数据远一点，成功率就掉到四成左右，离用在随手拍的照片上，还有一段距离。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Johns Hopkins University, with co-authors at the University of Illinois Urbana-Champaign, Stanford, and Lambda. It's called Code Any Shape.

Show the model one picture of an object, and in a single pass it writes a program that, when you run it, builds that object in 3D, with no render-and-revise loop.

### Problem

Turning one image into 3D already works pretty well, with generators like TRELLIS. But what they usually output is a mesh, a surface stitched from tiny triangles, with no structure inside, so it's hard to edit or reuse.

Code is the alternative. A lot of 3D content is authored as programs anyway, CAD scripts, Blender scripts, where you change one named parameter and the shape follows. And programs are text, which is exactly what large language models write.

The trouble is getting from a picture to that program.

### Prior work

One line of work is specialized models, which only cover narrow domains like mechanical CAD parts.

The other is general-purpose agents: a vision-language model writes a program, renders it, compares it with the target image, edits the code, and goes around several times.

The authors argue the root problem is that today's models lack what the paper calls visual-geometric alignment, a mapping between the image, the program's parameters, and the 3D shape they build. So for every new object, the agent works it out from scratch, often at a cost of minutes and dollars.

### Key idea

The core idea fits in one line: learn that alignment during training instead of searching for it at test time. In other words, move the render-and-compare loop out of inference and into training.

That takes three things: one unified geometry language, a large and diverse set of programs, and a training signal a machine can verify.

### Method

First, the language. The authors built GeoFunc, embedded in Python and executed in Blender, with a vocabulary of just eighty-six words in eleven families, covering CAD, mesh editing, and procedural modeling.

Every word is a pure function, so nothing depends on what's selected in Blender or which mode it's in. Every construct has exactly one spelling, and execution is deterministic.

That lets the model focus on mapping images to geometry rather than on stylistic differences. In this figure, on the same objects, FeatureScript programs have a median of seven point seven times as many tokens as GeoFunc, and Blender Python one point five times.

Second, the data. CAS-600K holds about six hundred seventeen thousand image, shape, and code triplets, and five hundred twenty-one thousand of them were translated into GeoFunc from twenty-four public datasets in twelve formats.

Another ninety-six thousand were written by agents, from a text prompt, as a parametric generator that's then sampled, or from a reference image. Those bring in about eleven point nine thousand of the nineteen point eight thousand categories.

Every program is executed and kept only if the shape it builds is within a Chamfer distance of zero point zero two of the source. Chamfer distance is, roughly, how far apart the points on two surfaces are on average.

The data spans five domains, from mechanical parts, furniture, and household items to organic forms like animals and plants, with about three hundred eighty-six thousand distinct program structures. Table one shows that's far more than broad datasets like 3DCodeVerse and Sand3D.

Ten thousand items are held out for testing, a fixed two thousand of them form the benchmark, CAS-Bench, and near-copies of test objects were removed from training.

Third, training. The base is Qwen3.5-4B, a four-billion-parameter vision-language model. Stage one is supervised fine-tuning, reproducing the reference program token by token.

But the right tokens aren't the same as the right shape. So stage two is reinforcement learning: for each image the model samples eight programs, scored on the shape they build.

The score has three gates. Can't parse, zero. Parses but fails to run, zero point zero six. Runs, and only then does geometry count, starting at zero point one, rising to one as the Chamfer distance shrinks, with a bonus below zero point zero two.

On top of that, a shape that's clearly missing a part gets its geometry score halved. And a program more than one and a half times the reference length pays a small penalty on the extra tokens.

The optimizer is GSPO, a sequence-level variant of GRPO, where samples above their group's average reward get pushed up and the rest pushed down. As the paper puts it, the execute-and-compare work an agent repeats for every object is now paid once, in training.

### Results

For evaluation, each program's shape is compared directly with the true shape, with no alignment, and a Chamfer distance under zero point zero two counts as a success.

The main results are in Table two. From a single image, Code-Any-Shape succeeds on eighty point seven percent of items and leads every single-image method in every domain.

The strongest proprietary model, GPT-6 Astra, gets forty-seven point five percent, thirty-three point two points lower. The interesting part: ninety-eight point nine percent of its programs run, so the code is fine and the geometry is wrong.

Open models all stay under fourteen percent, and the base model, Qwen3.5-4B, solves none of the items before training, so the authors credit the ability to training on CAS-600K.

The specialized CAD models cadrille and CADEvolve were given four and eight ground-truth views, and still trail by eight point zero and ten point three points, leading only on mechanical parts.

The best 3D generator, TRELLIS.2, gets forty-eight point six percent, but much of that gap is orientation. Let an oracle using the ground truth pick the best of twenty-four orientations, and TRELLIS.2 reaches seventy-eight point seven while Code-Any-Shape reaches eighty-one point two, roughly level, except that Code-Any-Shape hands you a program.

This figure shows one example per domain, and according to the paper Code-Any-Shape is closest to the true shape on each, while some baseline programs don't even run.

Now cost, and this plot shows accuracy against cost on twenty test objects. Working as an agent, GPT-6 Astra raises its F-score, another shape-overlap measure, from fifty point eight in one pass to seventy-three point four at fifty-two cents per object, and to seventy-eight point five in Ultra mode at four dollars fifty-eight.

Code-Any-Shape scores eighty point five at about a quarter of a cent, a hundred ninety-seven and seventeen hundred twenty-one times cheaper than those two agents, and the authors call the scores on par because the differences aren't statistically significant. It answers in nine seconds, the agents in two to twenty-two minutes.

It also tops three external benchmarks. On 3DCodeBench its Chamfer distance is zero point zero one four against a previous best of zero point zero five two, though it doesn't lead on the metrics that also score appearance. On CADBench its IoU, the share of volume two shapes have in common, is zero point seven five two against zero point four one two. And on BenchCAD, whose part families don't overlap its training data, it scores zero point seven five eight, above every reported score.

And a program gives you something a mesh can't: you can edit it. Here the parts are read straight from the program, change one dimension and the chest and its drawers widen together, rewrite one call and round holes become slots, or drawers become two doors.

### Comparison

The ablations show what each piece does. Fine-tuned on a tenth of the data, the model succeeds on forty-eight point six percent, and on all of it, seventy-five point one.

Reinforcement learning lifts that to eighty point seven, mostly on program structures never seen in training, up seven point six points against zero point five on familiar ones, and it shrinks programs from eight hundred forty-four tokens on average to five hundred thirty-two.

Reward only parsing and running, with no geometry, and success drops four points below the fine-tuned model, because once almost every sample runs, a group's samples all score the same and there's nothing to learn. Adding the Chamfer term is worth nine point five points.

Train the same recipe to write plain Blender Python instead, and success falls to sixty-nine point one percent, six points below GeoFunc.

There's also the question of how close the test set is to training. The authors checked: eighty-four point seven percent of test objects have a training shape within zero point zero two, and simply retrieving the most similar-looking training shape succeeds on forty-eight point five percent, about the same as GPT-6 Astra.

But sixty-eight percent of the programs Code-Any-Shape writes have a structure that appears nowhere in training. And on the three hundred six objects with no close training shape, retrieval gets at most one percent, and Code-Any-Shape gets thirty-nine point nine.

My read is that the real contribution is evidence for the idea itself: render-and-compare can move from something you pay for on every query to something you pay for once in training, two to three orders of magnitude cheaper, without losing accuracy.

My read is that the evaluation deserves a small discount. In the main table, the proprietary models ran at lower reasoning effort, low for Claude and Gemini and the default medium for GPT. The cost comparison uses only twenty objects, where at maximum effort the best proprietary single pass reaches sixty-seven point three, still below eighty point five, but a sample that small makes it a first look, not a verdict.

### Limitations

The authors' limitations are blunt. Training and testing use rendered, untextured images of single objects, and the programs describe geometry only.

Long programs and organic shapes are still hard. When the reference program is at most a hundred twenty-eight tokens, success is ninety-six point three percent, and beyond two thousand forty-eight tokens it drops to sixty-two point nine. Organic and natural forms reach only forty-one point nine.

Real photographs aren't tested. The color images in the appendix are synthesized by an image generator from depth maps, not photographs.

### Future work

The authors leave photographs, random camera poses, multi-view input, and full scenes for future work. In the appendix, the main model solves fifty-four point six percent of color images, and another round of fine-tuning and RL on color images of a tenth of the training objects raises that to seventy-six point seven.

My read is that this matters most for producing 3D content. The output is a program you can read and edit, with named parts and dimensions as parameters, much closer than a mesh to what design and simulation pipelines actually use.

My read is that it still leans on very clean input, gray renders from a fixed viewpoint, and on objects far from the training data success drops to around forty percent, so pointing it at a phone photo is still some distance away.

That's today's Daily Frontier Papers. The paper is linked in the description.

