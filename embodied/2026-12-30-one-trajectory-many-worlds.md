# One Trajectory, Many Worlds: Scaling Robot Video-Action Data with Quality-Aware Generative Re-Rendering

**视频看着真动作却错了**

- 论文 Paper: [arXiv 2612.43752](https://arxiv.org/abs/2612.43752)
- 单位 Affiliation: 中国科学技术大学、清华大学等
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-30
- 视频 Videos: [YouTube 中文](https://youtu.be/ZKDb1kzupWc) · [YouTube English](https://youtu.be/UsdizWTTMsg) · [B站](https://www.bilibili.com/video/BV1VC2UzcEi1)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇中国科学技术大学、清华大学等单位的论文，名字叫 One Trajectory, Many Worlds，一条轨迹，多个世界，方法简称 ManyWorlds。

它问的问题很具体。机器人抓瓶子的示范只录了一次，能不能用视频生成模型，把它变成很多个不同厨房里的示范，而且拿去训练不出错。

### 问题

先说背景。训练机器人的策略模型，要用示范数据，每一帧画面，都配着当时执行的动作。开一盏灯，换个柜子颜色，同样的动作可能照样管用，但画面变了，策略得认得出来。

所以有个省事的办法，动作标签不动，让视频生成模型把画面重画一遍，一条示范就变成很多条。

麻烦在于，生成模型可能把动作也悄悄改了。看论文这张图，每一帧都很真实，但原视频里瓶子才刚要被提起来，生成视频里，瓶子已经在空中了。

这时候动作标签还是原来的，画面和标签就对不上了，策略学到的，是错误的对应关系。

### 以前的方法

以前的做法，一类是改单帧图像，或者只换背景。另一类是用视频模型，把整段机器人视频重新渲染，比如 RoboTransfer 和 RoboRender。

论文这张表，整理了各种方法怎么挑选生成结果。对照原视频，既查动作有没有保住，又查修改有没有做到，表里只有 ManyWorlds 标了这一项。

那直接挑画面最真实的模型行不行。作者做了个小实验，四个生成系统，跑同样的 200 个修改请求，结果两个排名正好相反。

真实感，是用一个区分真实和仿真画面的分类器打分的。提升最多的，是作者本地搭的 RoboTransfer，只有 13% 的结果既保住动作，又完成修改。提升最少的 MiniMax-H3，反而有 63%。

### 核心想法

作者的核心想法是，原视频本身就是参照。动作告诉你机器人做了什么，视频告诉你世界是怎么回应的，比如瓶子有没有跟着手走。

所以一条生成视频要过两关。第一关，动作和时机要跟原视频一致。第二关，要求的修改确实出现了。

第二关为什么不能少。因为原样照抄一遍，也能完美保住动作，但没有带来任何新信息。

### 方法

整个流程就是这张图，分四步。

第一步，提取证据。从原视频里分割出机器人和物体，再跟踪机器人的关键点，后面都拿它当参照。

第二步，提修改请求。一共六类，场景、灯光、材质、干扰物、机器人外观，还有替换物体，同时要求镜头、动作、时机和接触都不变。

这里有个细节，提示词只描述镜头里看得到的部分。如果把双臂机器人的两只手臂都写进去，模型可能凭空画出一只来。作者试的五个例子里，出现了四次，只写看得见的手臂，就降到一次。

第三步，生成。用的是冻结的 MiniMax-H3-turbo，只跑四步，没有用机器人数据微调。它只看原视频和文字，不读动作，也不预测动作。

为什么要给完整的原视频，而不是只给一个渲染出来的手臂。因为只看手臂，模型不知道物体在哪。在 180 个配对请求上，按早期的筛选规则，给原视频能通过 71.1%，只给手臂只有 2.8%。

第四步，验证，这是全文的重点，一共八项检查。前七项管动作有没有保住，包括镜头、机器人动作、物体轨迹、有没有多出来的手臂，开头是不是任务已经做了一半，还有时间上的连贯性和曝光。最后一项，由视觉语言模型判断，修改到底做到了没有。

适用的检查全部通过，才会放行。没通过，就换个随机种子重来，或者直接丢掉。

最后公开的数据集，从 6414 条示范，得到 80894 对视频和动作，覆盖 25 种机器人形态，大约 62.6% 的修改请求被保留下来。

### 实验和效果

先看筛选准不准。人工审核了 100 条视频，按抽样权重估算，动作对不上的比例，从筛选前的 23.9%，降到筛选后的 3.3%。

作者还请了两个大模型当裁判。Opus 的估计，是从 25.0% 降到 7.0%，GPT-5.6 的估计，是从 12.4% 降到 4.8%。方向一致，但绝对数值差得不少。

再看对训练有没有用，关键在这组对照。在 RoboTwin 仿真的四个任务上，用同一个候选池，一组只加通过筛选的视频，另一组随机抽。同一条示范，两组加的数量一样，总共都是 625 条。

结果在表 5。测试环境有六种，包括标准、两档灯光变化、新背景、机器人新外观和混合变化。平均下来，只用原始示范，成功率 15.6%，随机抽是 29.2%，筛选过的是 38.3%，而且六种环境都比随机抽高。

最有意思的是标准环境。随机加视频，成功率 41.5%，跟完全不加的 41.7% 几乎一样，等于白加。筛选之后，是 56.5%。

真机上也测了。一台 Franka 机械臂，装鞋和叠积木两个任务，三种策略模型合起来算。在灯光、干扰物和背景三种变化下，平均成功率从随机抽的 35.6%，提高到 45.0%。

再看哪项检查更关键。去掉动作检查，动作对不上的比例从 3.3% 升到 11.8%。去掉修改检查，动作错误并没有变多，但整体不可用的比例，从 7.2% 升到 10.5%。

### 和以前方法的对比

那和便宜的传统做法比呢。对手是图像增强，也就是调颜色、做裁剪，加强版还会改光照、加阴影。平均成功率，筛选视频是 38.3%，加强版图像增强是 32.9%。

但这个优势很不均匀。换新背景，筛选视频是 30.7%，加强版图像增强只有 12.0%。可是在标准环境和强光下，反而是图像增强略高一点。

分任务看，四个任务赢两个，输两个，而且 Bell 这一个任务贡献特别大。去掉它，筛选视频总体反而落后 0.8 个百分点，不过在新背景和混合变化下，仍然领先。

还有一个更强的参照，就是在仿真里，重新采集随机化的新示范。六种环境里，它有五种比筛选视频强。不过它用到了新的动作轨迹，不算同等条件。

我的判断是，这篇最有说服力的，是筛选和随机抽的对比，而不是对图像增强的胜利。如果机器人的工位是固定的，先把便宜的图像增强做好。如果它经常换环境，生成视频才更值得花钱。

### 局限

局限，作者写得很坦白。第一，规模有限。仿真只测了一种策略架构，随机对照也只抽了一次。真机是一个实验室、两个任务，多成功一次，成功率就变 1.7 个百分点。

第二，筛选也改变了修改类型的构成。强场景修改，从随机抽的 66 条降到 2 条，轻度的从 69 条升到 98 条。所以这个提升，是整套筛选规则的效果，不能全算在动作对得更准上。

第三，细小的时间误差还抓不住。抽查已经通过筛选的视频，估计有 28%，动作比原视频早了或者晚了至少两帧。夹爪闭合的时机，目前也没有纳入放行条件。

第四，手腕相机的视角基本改不了。410 次尝试，只有 2 次通过，所以真机实验只改了外部视角。

另外，验证并不便宜。生成花了大约 2350 个 GPU 小时，验证也花了大约 2159 个。总成本相同的情况下，到底划不划算，论文说这还是个开放问题。

### 未来方向

未来方向，作者想反过来做。现在是动作不变，换世界，下一步是世界不变，换动作。让模型去预测，如果夹爪不闭合，或者往右推，瓶子会怎么样。

他们还提到，手挡住画面的时候，可以用触觉传感器来确认，到底有没有接触上。

我的判断是，这篇给所有用生成数据训练机器人的人提了个醒，看起来真，不等于标签对。接下来该花力气的，可能不只是更强的生成模型，还有更严格的验收。

我的判断是，也别高估现在的成绩。混合变化下，筛选后的成功率也只有 18.2%。这套方法帮策略适应新画面，但如果环境变了，动作也得跟着变，它就帮不上太多。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Science and Technology of China, Tsinghua University and others. It's called One Trajectory, Many Worlds, and the method is ManyWorlds.

It asks a very concrete question. You recorded a robot picking up a bottle once. Can a video generator turn that into the same grasp in many different kitchens, without poisoning your training data?

### Problem

Some background. Robot policies learn from demonstrations, where every video frame is paired with the action the robot took. Turn on a light or repaint the cabinets, and the same reach may still work. But the picture has changed, and the policy has to cope with that.

So here's the tempting shortcut. Keep the recorded actions as labels, let a video model repaint the scene, and one demonstration becomes many.

The trouble is that the generator can quietly change the motion too. Look at this figure. Every frame looks realistic. But when the bottle in the source video is only starting to lift, the generated bottle is already in the air.

The action label hasn't moved, so now the picture and the label disagree. The policy is being taught the wrong pairing.

### Prior work

Earlier work splits into two camps. One edits individual frames or swaps the background. The other uses video models to re-render the whole robot clip, with systems like RoboTransfer and RoboRender.

This table lists how each method selects its outputs. Checking against the source video, both that the motion survived and that the edit actually happened, is an entry only ManyWorlds has.

Couldn't you just pick the generator that looks most real? The authors ran a pilot: four systems, the same two hundred edit requests. The two rankings came out exactly reversed.

Realism here is the score from a classifier that tells real footage from simulated. The system that gained the most, the authors' local version of RoboTransfer, kept the motion and completed the edit only thirteen percent of the time. MiniMax-H3 gained the least, and managed both on sixty-three percent.

### Key idea

The key idea is to use the original recording as the reference. The actions tell you what the robot did. The video tells you how the world responded, like whether the bottle went with the hand.

So every generated clip has to pass two tests. The motion and timing must match the source. And the requested change must really be there.

Why bother with the second test? Because a plain copy of the original preserves the motion perfectly, and teaches the policy nothing new.

### Method

This figure shows the whole pipeline. It has four steps.

Step one, extract evidence. Segment the robot and the object in the source video, and track keypoints on the robot. Everything later is measured against this.

Step two, propose edits. There are six families: scene, lighting, material, distractor objects, robot appearance, and object replacement. Each request also says to keep the camera, motion, timing and contacts fixed.

One nice detail: the prompt describes only what the camera can see. Mention both arms of a two-armed robot, and the model may draw an arm that wasn't in the shot. That happened in four of five test cases. Describing only the visible arm cut it to one.

Step three, generate. They use a frozen model, MiniMax-H3-turbo, with four sampling steps and no fine-tuning on robot data. It sees the source video and the text. It neither reads nor predicts actions.

Why feed it the full recording, and not just a rendering of the arm? Because the arm alone doesn't tell the model where the objects are. On one hundred and eighty matched requests, under an early screening rule, the full video passed seventy-one point one percent of the time. The arm-only version passed two point eight.

Step four, verify, and this is the heart of the paper. There are eight checks. Seven ask whether the demonstration was preserved: camera, robot motion, object path, extra robot parts, whether the task already looks partly done at the start, temporal artifacts, and exposure. The eighth asks a vision-language model whether the edit was really made.

A clip is released only if every applicable check passes. If not, try again with a new seed, or throw it away.

The released dataset turns six thousand four hundred and fourteen demonstrations into eighty thousand eight hundred and ninety-four video-action pairs, across twenty-five robot embodiments. About sixty-three percent of edit requests survived.

### Results

First, does the screening work? A human reviewed one hundred clips. Weighted back to the full population, the share whose video no longer fits the actions drops from twenty-three point nine percent to three point three percent.

Two language models also served as judges. Opus put the drop at twenty-five percent to seven. GPT-5.6 put it at twelve point four to four point eight. Same direction, but quite different absolute numbers.

Next, does it help training? The comparison to watch uses four simulated RoboTwin tasks and one shared pool of candidate videos. One policy gets the clips that passed screening. The other gets a random draw, with the same number per demonstration. Both add six hundred and twenty-five videos.

The results are in Table 5, over six test settings: clean, two levels of lighting change, a new background, a new robot look, and a mix. On average, the original demonstrations alone succeed fifteen point six percent of the time. Random selection reaches twenty-nine point two. Screening reaches thirty-eight point three, and beats random in all six settings.

The clean setting is the most telling. Adding random videos gives forty-one point five percent, basically the same as adding nothing, at forty-one point seven. Adding screened videos gives fifty-six point five.

They tested a real robot too: one Franka arm, two tasks, packing shoes and stacking blocks, pooled over three policy types. Across changes in lighting, distractors and background, average success goes from thirty-five point six percent with random selection to forty-five with screening.

Which checks matter? Drop the motion check, and mismatched clips rise from three point three to eleven point eight percent. Drop the edit check, and motion errors don't increase, but the share of clips judged unusable overall goes from seven point two to ten point five.

### Comparison

What about the cheap alternative? That's image augmentation: shifting colors and cropping, plus, in the stronger version, lighting changes and shadows. On average, screened videos score thirty-eight point three percent, against thirty-two point nine for the stronger augmentation.

But that lead is uneven. On a new background, it's thirty point seven versus twelve. In the clean setting and under strong light, image augmentation is slightly ahead.

By task, screened videos win two and lose two, and one task, called Bell, does a lot of the work. Take Bell out, and screened videos trail by zero point eight points overall, though they still lead on new backgrounds and in the mixed setting.

There's also a stronger reference: recording fresh, randomized demonstrations in the simulator. That beats screened videos in five of the six settings. It does get new action trajectories, though, so it isn't a like-for-like comparison.

My read is that the convincing result here is screening versus random selection, not the win over image augmentation. If your robot works at a fixed station, get the cheap augmentation right first. If its surroundings keep changing, that's when generated video starts to earn its cost.

### Limitations

The authors are candid about the limits. First, scale. The simulation tests one policy architecture, with a single random draw as the control. The real-robot study is one lab and two tasks, where one extra success moves a score by one point seven points.

Second, screening also changes the mix of edits. Strong scene changes fall from sixty-six in the random set to two, while mild ones rise from sixty-nine to ninety-eight. So the gain belongs to the whole selection rule. You can't credit all of it to better-aligned motion.

Third, small timing errors still get through. In a sample of clips that passed, an estimated twenty-eight percent run ahead of or behind the source by at least two frames. And the timing of the gripper closing isn't part of the release rule.

Fourth, wrist cameras basically don't work yet. Only two of four hundred and ten attempts passed, so the real-robot study edits only the external view.

And verification isn't cheap. Generation took about two thousand three hundred and fifty GPU hours, and checking took nearly as much, about two thousand one hundred and sixty. Whether it pays off at equal total cost is still open, the authors say.

### Future work

Looking ahead, the authors want to flip the setup. Today the action stays fixed and the world changes. Next, keep the world fixed and change the action. If the gripper stays open, or pushes right, what does the bottle do?

They also suggest touch sensors, to confirm contact when the hand blocks the camera.

My read is that this is a useful warning for anyone training robots on generated data. Looking real doesn't mean the label is right. The next gains may come not only from better generators, but from stricter acceptance tests.

My read is also that you shouldn't oversell the current numbers. In the mixed setting, screened data still succeeds only eighteen point two percent of the time. This helps a policy handle new visuals. When the scene changes enough that the action has to change too, it can't do much.

That's today's Daily Frontier Papers. The paper is linked in the description.

