# PixelWorld: Physically Consistent Video Generation with Pixel Programming

**不用视频模型写代码生成视频**

- 论文 Paper: [arXiv 2612.47147](https://arxiv.org/abs/2612.47147)
- 单位 Affiliation: 香港中文大学 · 字节跳动 · 西湖大学等
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-30
- 视频 Videos: [YouTube 中文](https://youtu.be/Yr0VttaKcbI) · [B站](https://www.bilibili.com/video/BV1LC2UzcEt4)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇香港中文大学、字节跳动、西湖大学等单位的论文，名字叫 PixelWorld，做的是符合物理规律的视频生成。

它的做法很反直觉，不用视频模型，让大语言模型写一段 Python 代码，直接把每一帧的像素算出来。论文报告，配上 GPT-6.3-Astra，它在 9 个 benchmark 的主要指标上，都超过了参与对比的扩散模型和混合方法。

### 问题

现在的视频模型，画面已经很逼真了，但物理上还是经常出错。比如机器人抓东西，物体会漂移，或者从夹爪里滑出去。

所以论文问了一个问题，大语言模型能不能直接操作像素，来模拟物理世界？

### 以前的方法

以前让大语言模型来帮忙，一种做法是改写提示词、规划场景。但光靠文字，管不住视频模型内部精确的空间和时间变化。

另一种是混合方法，让大语言模型给 3D 软件 Blender 写程序，先搭好场景、做出动画，再交给扩散模型，合成最终的画面。

问题出在两头。用 3D 重建真实场景，几何和材质容易走样。就算模拟是准的，后面的扩散模型，还可能把设定好的运动改掉。

### 核心想法

作者把这两步合成一步，叫 pixel programming，也就是像素编程。同一个 Python 程序，既算物体怎么动，也直接输出每一帧的 RGB 像素，不用外部物理引擎，不用 3D 渲染器，也不用扩散模型。

它不需要额外训练，也不规定固定流程。有参考图的时候，模型可以把图里的像素拿来重新用，只有文字的时候，就从零搭出几何和光照。

### 方法

整个过程，是一个写代码的 Agent 循环。模型写程序，运行，查看结果，再修改。工作区是断网的，提供的是 NumPy、OpenCV 这类常规的计算和图像处理库。

提交时的检查，只看输出格式、首帧是否一致、有没有违反工作区的规定，并不检查物理上对不对。

看这张图里的例子，任务是把火龙果放到盘子上。第一步，程序把机械手和火龙果从照片里分割出来，再用周围的像素，把露出来的桌面补上。

第二步，算运动轨迹。火龙果和抓取点，用的是同一个刚体变换，所以搬运过程中一直保持接触。第三步，按后侧手指、火龙果、前侧手指的顺序，一层层叠上去，遮挡关系就能保持一致。

这个例子里，整个脚本一共 388 行，生成 120 帧画面，每秒 24 帧。

作者还分析了模型是怎么写物理的，发现有两种模式。一种是显式模拟，先算重力和碰撞，再画出来，比如积木倒塌。另一种是启发式的，直接在画面上规定轨迹和波纹，比如土豆掉进水里。

在 Physics-IQ 这个测试上，作者比了四个模型，越强的越常用显式模拟，DeepSeek-V4.1-Flash 是百分之二十九，GPT-6.3-Astra 是百分之七十。但碰到流体和变形物体，强模型也会更多改用启发式，因为从零写一个准确的求解器，要难得多。

### 实验和效果

实验一共测了 14 个大语言模型，9 个 benchmark，分三类，物理视频、具身视频，还有图像。不过 14 个模型全部参加的，只有四个物理视频测试。

先看 Physics-IQ，给一张首帧，预测接下来会发生什么，再和真实录像比。GPT-6.3-Astra 得 60.46 分，参与对比的视频模型里，最好的 FLUX 3 Large 是 51.11 分。14 个大语言模型里，有 4 个超过了它。

PhyGenBench 只给文字。GPT-6.3-Astra 和 Gemini Hydrogen 并列第一，都是 0.833 分，MiniMax H3 是 0.610。14 个大语言模型的总分，全部高于表里的视频模型和以前的混合方法。

差距更大的是 PCVE，要求改掉视频里的一个物理属性，比如把木块的质量变成 10 倍，再推算后面会怎样。零分相当于完全不编辑，三个视频模型都是负分，14 个大语言模型都是正分，最高 0.788。

具身视频这边，优势就没那么整齐。RoboJudge 上，GPT-6.3-Astra 是 4.110，MiniMax H3 是 3.716。但在 WorldArena2 上，是 69.92 对 69.68，几乎打平，而且只算了 15 项指标里的 11 项。

图像任务上，测了 7 个大语言模型，有 6 个超过了 MiniMax H3 的图像模型。

还有一个很有意思的实验，把图像 token 全部拿掉，模型看不到图，只能写代码去读硬盘上的像素数组。GPT-6.3-Astra 在 Physics-IQ 上，只从 60.46 降到 58.41，仍然高于所有参与对比的视频模型，在 PCVE 上，还从 0.788 升到了 0.815。

弱一些的模型，在 Physics-IQ 上掉分更明显，比如 GPT-6.2-Sol，从 52.71 掉到 47.21。

再看成本。GPT-6.2-Sol 用中等推理强度，每条 5 秒视频大约 0.26 美元，在 Physics-IQ 上得 52.72 分。MiniMax H3 的标价是 0.40 美元，得 39.79 分。但得分最高的 GPT-6.3-Astra，默认设置下要 1.91 美元左右，比对比的两家视频 API 都贵。

另外，反复修改的收益很小。在分析的五个模型上，初稿之后的修改，让成本多出百分之十到百分之一百一十二，分数提高不到百分之一。

### 和以前方法的对比

那为什么会比 3D 加扩散更好？作者做了一组对照，都用 GPT-6.2-Sol，工作区和调用预算也一样，只把像素编程换成 Blender。

Physics-IQ 上，像素编程是 52.71，Blender 是 42.36，Blender 再接 MiniMax H3 的 Turbo 版，是 47.16。另外三个物理视频测试，也都是像素编程最高。

看撕纸这个例子。Blender 里的纸，是被拉长，而不是干净地撕开。接上扩散模型，画面不那么像合成的了，但撕口变糊，分开的动作也被削弱。像素编程直接在原图上操作，纹理留住了，两半也分开了。

PCVE 上更明显，Blender 单独是 0.323，接上扩散模型，反而掉到 0.098。作者认为，这符合一种解释，就是视频模型的先验，会把反常的运动，拉回到常见的样子。

写成代码还有一个好处，能查错。同样是小球滚下桌面，真实录像里 0.44 秒掉下去，GPT-6.3-Astra 是 0.50 秒。Qwen4 Max 写了重力，但初速度估慢了，2.75 秒才掉。DeepSeek-V4.1-Flash 漏写了重力，球一直平着飘出去。

我的判断是，这组对照比总榜更有说服力。总榜里很多基线分数，引用自以前的评测，还有不少空格，而对照实验，把模型和预算都固定住了。

### 局限

最明显的短板，是画面的真实感。只给文字、没有参考图的时候，配上 GPT-6.3-Astra，真实感评分是 3.378，MiniMax H3 是 4.672，满分 5 分。

作者还让四个模型当评委，拿它和 MiniMax H3 做盲选。80 个只给文字的题目，比真实感，PixelWorld 只赢了 6 个，输了 73 个。比物理，它赢 44 个，输 20 个，剩下的没分出胜负。

有参考图的时候，差距就小很多，Physics-IQ 上的真实感是 4.770 对 4.947，因为可以直接复用真实的纹理。

评测方式也要留意。RBench 和 PhyEditBench 的评委是 GPT-6.1-Sol，而这两个测试的第一名，用的也是 GPT 系列的模型。

作者还列了几个没解决的问题。只看一帧，速度这类参数本来就很难估准，这限制了预测。镜头移动、大面积遮挡后露出来的区域，还有程序运行的延迟，也都是难题。

### 未来方向

作者提到三个方向。第一，把程序写出来的物理结构，和学出来的视觉先验结合起来，同时不损失物理准确性。第二，做可以交互的世界程序，换参数、换视角也能用。第三，加快运行速度，用到机器人的闭环控制上。

作者还发现，四个物理视频测试的平均分，和模型的通用能力大体同步。比如和编程 Agent 测试 Terminal-Bench 的相关系数是 0.84，也就是说，通用模型越强，这项能力往往也越强。

我的判断是，这篇真正有价值的，是把物理对不对，和画面真不真，分成了两件事。代码擅长前一件，视频模型擅长后一件，接下来要看的，是谁能把两边接好，又不让扩散模型改掉运动。

我的判断是，它现在还替代不了视频模型。更合适的，是有参考图、镜头固定、以刚体运动为主的场景，比如物理演示。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is PixelWorld, from the Chinese University of Hong Kong, ByteDance, Westlake University and others, and it's about generating video that obeys physics.

The approach sounds backwards. There's no video model at all. A language model writes a Python program, and that program computes every pixel of every frame. With GPT-6.3-Astra, the authors report it beats every diffusion and hybrid baseline they compared, on the primary metrics of nine benchmarks.

### Problem

Today's video generators look realistic, but they still get physics wrong. In robot videos, for example, a grasped object can drift, or slip right through the gripper.

So the paper asks a simple question. Can a language model simulate the physical world by manipulating pixels directly?

### Prior work

One earlier way to bring language models in was to have them rewrite the prompt or plan the scene. But text alone can't enforce precise motion inside a neural video model.

The other way is a hybrid. The language model writes a program for the 3D software Blender, which builds and animates the scene, and then a diffusion model turns that into the final frames.

That can go wrong at both ends. Rebuilding a real scene in 3D often distorts geometry or materials. And even when the simulation is accurate, the diffusion model may still change the motion you asked for.

### Key idea

The authors collapse the two steps into one, and call it pixel programming. A single Python program works out how things move and writes the RGB values of each frame. No external physics engine, no 3D renderer, no diffusion model.

There's no extra training, and no fixed recipe. Given a reference image, the model can reuse the pixels it sees. Given only text, it has to build geometry and lighting from scratch.

### Method

Under the hood it's a coding-agent loop: write the program, run it, inspect the output, revise. The workspace is offline, and it comes with standard numerical and image libraries like NumPy and OpenCV.

The submission check only covers output format, whether the first frame matches, and whether the workspace rules were followed. It doesn't check the physics.

Here's the paper's example: put a dragon fruit on a plate. First, the program cuts the robot hands and the fruit out of the photo, and fills in the exposed tabletop from the surrounding pixels.

Second, it computes the motion. The fruit and its grip points share one rigid transformation, so they stay in contact the whole way. Third, it stacks the layers from back to front, rear fingers, then fruit, then front fingers, so the occlusion stays consistent.

In this example, the whole thing is one script of three hundred eighty-eight lines, producing one hundred twenty frames at twenty-four frames per second.

The authors also looked at how the models write physics, and found two modes. One is explicit simulation: compute gravity and collisions, then draw the result, as with a toppling stack of blocks. The other is heuristic: script the paths and ripples directly in the image, as with a potato splashing into water.

Across the four models they compared on the Physics-IQ benchmark, stronger ones simulate more often: twenty-nine percent of the time for DeepSeek-V4.1-Flash, seventy percent for GPT-6.3-Astra. But for fluids and deformable objects, even strong models lean on heuristics, because writing an accurate solver from scratch is much harder.

### Results

The evaluation covers fourteen language models and nine benchmarks, in three groups: physical video, robot video, and images. All fourteen models were run only on the four physical video benchmarks, though.

Start with Physics-IQ. You get one starting frame, predict what happens next, and get compared with a real recording. GPT-6.3-Astra scores sixty point four six. The best video generator in the comparison, FLUX 3 Large, scores fifty-one point one one. Four of the fourteen language models beat it.

PhyGenBench gives you only text. GPT-6.3-Astra and Gemini Hydrogen tie for first at zero point eight three three, against zero point six one for MiniMax H3. All fourteen language models score above the video generators and earlier hybrids in the table.

The gap is sharper on PCVE, where you change one physical property in a video, say, make a wooden block ten times heavier, and work out what happens instead. Zero is what you'd get for not editing at all. All three video generators land below zero. All fourteen language models land above it, with a best of zero point seven eight eight.

On robot video, the lead is less even. On RoboJudge, GPT-6.3-Astra gets four point one one, and MiniMax H3 three point seven two. But on WorldArena2 it's sixty-nine point nine two against sixty-nine point six eight, close to a tie, and that average uses only eleven of the fifteen metrics.

On the image tasks, six of the seven language models tested beat MiniMax H3's image model.

Then there's a fun experiment. Take away the image tokens entirely, so the model can't see the picture and can only write code to read the pixel array on disk. On Physics-IQ, GPT-6.3-Astra slips only from sixty point four six to fifty-eight point four one, still above every video generator compared. On PCVE it actually rises, from zero point seven eight eight to zero point eight one five.

Weaker models lose more on Physics-IQ. GPT-6.2-Sol, for instance, falls from fifty-two point seven one to forty-seven point two one.

Now cost. GPT-6.2-Sol at medium reasoning effort scores fifty-two point seven two on Physics-IQ, for about twenty-six cents per five-second video. MiniMax H3 lists at forty cents and scores thirty-nine point seven nine. But the top scorer, GPT-6.3-Astra, costs about a dollar ninety-one at default settings, more than either video API in the comparison.

And revising doesn't buy much. Across the five models analyzed, everything after the first draft added between ten and one hundred twelve percent to the cost, and improved the score by less than one percent.

### Comparison

So why does this beat 3D plus diffusion? The authors ran a controlled comparison: the same GPT-6.2-Sol, the same workspace, the same call budget, with pixel programming swapped out for Blender.

On Physics-IQ, pixel programming scores fifty-two point seven one, Blender forty-two point three six, and Blender followed by MiniMax H3 Turbo forty-seven point one six. Pixel programming also comes out on top on the other three physical video benchmarks.

Look at the paper-tearing example. In Blender, the sheet stretches instead of tearing cleanly. Adding diffusion makes it look less synthetic, but it blurs the tear and dampens the separation. Pixel programming works on the original image, so the texture survives and the two halves come apart.

PCVE shows it more clearly. Blender alone gets zero point three two three, and adding diffusion drops that to about zero point one. The authors say this is consistent with the video model's prior pulling unusual motion back toward what's typical.

Code has another advantage: you can debug it. Take a ball rolling off a table. In the real recording it drops at zero point four four seconds, and GPT-6.3-Astra has it at zero point five. Qwen4 Max includes gravity but guesses the speed too low, so the ball drops at two point seven five seconds. DeepSeek-V4.1-Flash leaves gravity out, and the ball just floats on past the edge.

My read is that this controlled comparison is more convincing than the leaderboard. Many of the baseline scores there are carried over from earlier evaluations, and plenty of cells are empty. The controlled runs hold the model and the budget fixed.

### Limitations

The clearest weakness is how the video looks. With text only and no reference image, PixelWorld with GPT-6.3-Astra is rated three point three eight for realism, against four point six seven for MiniMax H3, on a five-point scale.

The authors also had four AI models act as blind judges, comparing it with MiniMax H3 on eighty text-only prompts. On realism, PixelWorld won six and lost seventy-three. On physics, it won forty-four and lost twenty, with the rest unresolved.

With a reference image, the gap shrinks a lot. On Physics-IQ, realism is four point seven seven against four point nine five, because the program can reuse real textures.

The judging deserves a note too. RBench and PhyEditBench are both scored by GPT-6.1-Sol, and the top entry on both is also a GPT model.

The authors list open problems as well. From a single frame, things like speed are inherently hard to pin down, which limits prediction. Moving cameras, large newly exposed areas, and slow execution are still challenges.

### Future work

They point to three directions. First, combine programmed physical structure with learned visual priors, without giving up physical accuracy. Second, build interactive world programs that hold up when you change parameters or viewpoint. Third, speed up execution enough for closed-loop robot control.

They also find that the average score on the four physical video benchmarks tracks general ability. Its correlation with Terminal-Bench, an agentic coding test, is zero point eight four. In other words, stronger general models tend to be better at this too.

My read is that the real value here is separating two questions: is the physics right, and does it look real? Code is good at the first, and video models are good at the second. The thing to watch is who can join them without letting diffusion rewrite the motion.

My read is also that this doesn't replace video models yet. It fits best where you have a reference image, a fixed camera, and mostly rigid motion, such as physics demonstrations.

That's today's Daily Frontier Papers. The paper is linked in the description.

