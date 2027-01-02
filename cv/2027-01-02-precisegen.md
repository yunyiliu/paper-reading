# PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models

**知道画在哪却常画不准**

- 论文 Paper: [arXiv 2612.47191](https://arxiv.org/abs/2612.47191)
- 单位 Affiliation: 香港中文大学 · Adobe Research
- 方向 Direction: CV
- 讲解日期 Covered: 2027-01-02
- 视频 Videos: [YouTube 中文](https://youtu.be/RsQO8-1FPpE) · [YouTube English](https://youtu.be/WjEaLdDmvJA) · [B站](https://www.bilibili.com/video/BV1Bqm3zYE9C)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇香港中文大学和 Adobe Research 的论文，名字叫 PreciseGen，讲的是怎么让图像模型，把东西准确地画到指定的位置。

先看它能做什么。用 16 个苹果拼出字母 G，把存钱罐挪个地方，或者把打乱的字母积木，重新排成海豚的英文单词。

### 问题

论文针对的是统一多模态模型，也就是把看图理解和画图生成，放进同一个架构里的模型。作者把这两部分叫做理解塔和生成塔。

按理说，两种能力应该互相帮忙。但作者指出，现在的模型在画多个物体时，位置和属性控制不准，挪位置、改大小这类精确编辑，也做不好。

这张图是一个例子。任务是把一张照片缩小，放进本子右边那页的相角里。理解塔算得很清楚，新尺寸是多少，该放在哪个坐标。可是让生成塔直接画，照片画大了，位置也不对。

更有意思的是，就算把算好的坐标写成文字，直接喂给生成塔，它还是画错。作者的解释是，生成塔很难把文字里的坐标数字，对应到画面上的实际位置。

### 以前的方法

以前怎么控制位置呢。GLIGEN 的做法，是给模型加上专门的门控模块。ConsistCompose 把布局坐标写进文字提示里。MetaPoint 则把连续的坐标，编码成特殊的 token。

还有一个叫 EliGen，它用注意力掩码，把物体的描述绑定到对应的区域。作者指出的问题是，掩码只精确到 token 这一级，两个略有差别的框，可能得到同一张掩码，模型就分不清边界到底在哪。

### 核心想法

PreciseGen 的思路是，先规划，再执行。理解塔先列一份计划，写清楚每个物体在哪个框里，长什么样，再由生成塔照着画。

关键在于，这份计划不能只当文字喂进去，而是要直接作用在注意力上。作者分了先粗后细两步，粗的一步，管物体落在哪个区域，细的一步，管边缘对得准不准。

作者强调，这两个设计都不增加可训练的参数，也不需要额外的控制模块。

### 方法

看这张流程图。指令是把猫移到中间，头巾改成黄色。理解塔输出一份结构化的计划，里面有猫原来的框和描述，也有目标的框和描述。

如果是编辑图片，只规划要改的物体。如果是从文字生成图片，就把画面里的每个物体都规划一遍。

第一个设计，叫区域感知路由注意力。模型会把画面切成一个个小块，每个小块就是一个视觉 token。每个物体的描述，只有它框里的小块看得到，框外的小块一律屏蔽，而完整的指令，所有小块都能看。

这样做有两个好处。一是把描述固定在自己的区域里，二是减少串味，比如这个物体的颜色，跑到另一个物体身上。

第二个设计，叫边界对齐 RoPE。RoPE 是旋转位置编码，用来告诉模型，每个小块在画面的什么位置。麻烦在于，物体框的边，常常从小块中间穿过去，这个小块一部分在框里，一部分在框外。

作者的办法是，当这些压在边线上的小块，去看自己那条物体描述时，就把它的位置坐标，从默认的位置挪到框的边线上。看其他内容时，坐标保持不变。如果小块正好在角上，就两个方向一起挪。

训练数据叫 PreciseGen360K，主要是在两个现有数据集的基础上，筛选、标注和补充出来的，一共 36 万条。其中多物体生成 10.8 万条，语义编辑 20.3 万对，空间编辑 1.1 万对，剩下 3.8 万条是普通的文生图。

标注用的是 Qwen3.8-27B，空间编辑的结果图，是用 GPT-Image-2.5 合成的。因为合成出来的图，不一定符合原定的布局，作者又重新标注了框和指令。

基座模型是 SenseNova-U1，只训练生成这一侧，用 32 张 A100，训练 3000 步。

### 实验和效果

先看按布局画多个物体，基准叫 COCO-MIG。PreciseGen 的成功率是 53.12%，第二名是 38.12%。平均 mIoU，也就是画出来的物体和目标框的重合程度，是 82.48，第二名是 69.84。

再看复杂组合的文生图，基准叫 T2I-CoReBench。平均分从基座的 82.8 提到 85.2。提升最多的是多物体关系，从 69.9 到 75.2，而多物体和多属性这两项，只涨了 0.8 和 0.4。

图里有个直观的例子，要求墙上挂五面镜子，每面的边框和倒影都不一样。参与对比的模型都只画了四面，PreciseGen 画对了五面。

编辑方面，在 SpatialEdit-Bench 上，基座的 IoU 只有 0.176，加上这套方法之后是 0.826，比专门做空间编辑的 SpatialEdit-16B 还高一点，后者是 0.804。

换一个基座也有效。作者把它用到 BAGEL 上，同一项 IoU，从 0.039 提到 0.713。

最关键的是这组消融实验，下面几个数都来自 COCO-MIG。计划完全一样，只换喂给模型的方式。只用文字，物体边框的平均误差是 125.46 个像素。加上区域路由，降到 28.71。再加上边界对齐，降到 6.69，这是按 1024 乘 1024 的分辨率算的。

成功率也跟着涨，只用文字是 31.13%，加上区域路由是 46.12%，两个都用上，是 53.12%。

另一组消融看的是规划本身。把计划当成增强提示词，平均分是 82.9，还不如模型自带思考的 83.5，用上作者的注入方式才到 85.2。如果换成外部更强的 GPT 5.6 Sol 来做规划，能到 86.3。

### 和以前方法的对比

和以前的路线正面比一下。同样的设置下，把坐标做成特殊 token，边框误差还有 113.32 个像素。在区域路由的基础上再加特殊 token，误差也只是从 28.71 降到 27.94，远不如边界对齐的效果。

这里要说明一点。特殊 token 这条路线的代表 MetaPoint 没有开源，表里的成绩，是作者在自己的基座和数据上重新实现的，不是原版的成绩。

作者还说，在有难度的案例里，PreciseGen 能追平甚至超过 GPT-Image-2.5。比如这张海报，要求把标志缩小一半，GPT-Image-2.5 缩过头了。不过论文的表格里，没有 GPT-Image-2.5 的分数，只有图例对比。

而在通用编辑上，它并不是最强的。ImgEdit-Bench 的平均分，从基座的 3.92 提到 4.16，但 Qwen-Image-Edit 是 4.42。

我的判断是，这篇最有说服力的，就是边框误差从 28.71 降到 6.69 这一步。它没有加参数，只是改了边界小块的坐标，就补上了掩码方法精度不够的短板。

### 局限

作者列了两条局限。第一，在特别复杂的场景里，画面还是会有瑕疵，因为受限于基座模型的能力。

附录给了失败案例。移动蝴蝶之后，原来的位置留下了淡淡的痕迹。给套娃排队，顺序对了，但花纹和脸部细节变糊了。把 15 个台球摆成三角形，球上的数字变形了。

第二，它依赖规划的质量。计划要是错了，最后的图也可能跟着错。

还有一个细节，边框误差是让 GPT 模型来检测物体、再和目标配对算出来的，配不上的目标和多画的物体，都不计入。所以 6.69 个像素，说的是配对成功的那些物体。

### 未来方向

未来方向，作者提到两个，一是换更强的基座模型，二是加入对计划的检查。代码和数据集，论文说已经放在项目主页上。

我的判断是，这篇的启发在于，模型知道该画在哪，和它能画到那里，是两回事。与其让生成那一侧去读懂坐标数字，不如直接把位置写进注意力里。

我的判断是，也别高估它现在的可靠程度。在 COCO-MIG 这个基准上，按布局画多个物体，成功率刚过一半，真要放进设计工具里，还需要检查和重试。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is PreciseGen, from the Chinese University of Hong Kong and Adobe Research. It's about getting an image model to put things exactly where you asked.

Here's the kind of thing it can do. Arrange sixteen apples into the letter G. Slide a piggy bank across the scene. Or take scrambled letter blocks and rearrange them to spell dolphin.

### Problem

The paper is about unified multimodal models, which put image understanding and image generation in one architecture. The authors call the two halves the understanding tower and the generation tower.

In theory, each half should help the other. In practice, the authors say, these models can't accurately control where several objects go or what each one looks like, and they struggle with precise edits like moving and resizing.

This figure shows the gap. The task is to shrink a photograph and fit it into the mounts on the right-hand page. The understanding tower works out the new size and the exact coordinates. But ask the generation tower to draw it, and the photo comes out too big, in the wrong place.

Now the surprising part. Even if you hand those coordinates to the generation tower as text, it still gets it wrong. The authors' explanation is that it struggles to map written numbers onto actual locations in the image.

### Prior work

So how have people controlled position before? GLIGEN adds dedicated gated modules. ConsistCompose writes layout coordinates into the text prompt. MetaPoint encodes continuous coordinates as special tokens.

Then there's EliGen, which uses attention masks to tie each object's description to its region. The weakness, the authors say, is that the mask is only as fine as a token. Two slightly different boxes can produce the same mask, so the model can't tell where the edge really is.

### Key idea

PreciseGen's approach is to plan first, then execute. The understanding tower writes a plan that says which box each object belongs in and what it looks like, and the generation tower draws from it.

The key is that the plan isn't just fed in as text. It acts directly on attention, in two steps, coarse and then fine. The coarse step decides which region an object lands in. The fine step gets the edges right.

And the authors stress that neither step adds trainable parameters or extra control modules.

### Method

Here's the pipeline. The instruction is to center the cat and make its bandana yellow. The understanding tower outputs a structured plan, with the cat's original box and description, and its target box and description.

For editing, it only plans the objects that change. For generating from text, it plans every individual object in the scene.

The first design is called Region-Aware Routing Attention. The model works on an image as small patches, and each patch is a visual token. An object's description is visible only to the patches inside its box, and hidden from the rest. The overall instruction stays visible to every patch.

That does two things. It anchors each description to its own region, and it reduces leakage, where one object's color, say, ends up on another.

The second design is Boundary-Aligned RoPE. RoPE, or rotary position embedding, is how the model knows where each patch sits. The trouble is that the edge of a box often cuts through the middle of a patch, so part of that patch is inside the box and part is outside.

The fix is neat. When one of those edge patches looks at its own object's description, its position is shifted from the default onto the edge of the box. When it looks at anything else, its position stays put. A patch on a corner shifts in both directions.

The training data is called PreciseGen360K. It's built mainly by filtering, annotating and adding to two existing datasets, and it has three hundred sixty thousand samples. That's one hundred eight thousand for multi-object generation, two hundred three thousand pairs for semantic editing, eleven thousand pairs for spatial editing, and thirty-eight thousand ordinary text-to-image samples.

Qwen3.8-27B did the annotation, and GPT-Image-2.5 synthesized the edited images for the spatial pairs. Those images don't always match the intended layout, so the authors re-annotated the boxes and the instructions afterward.

The base model is SenseNova-U1. Only the generation side is trained, for three thousand steps on thirty-two A100 GPUs.

### Results

Start with drawing several objects to a given layout, on a benchmark called COCO-MIG. PreciseGen's success rate is fifty-three point one two percent, against thirty-eight point one two for the runner-up. Average mIoU, which measures how well objects overlap their target boxes, is eighty-two point four eight, against sixty-nine point eight four for second place.

Next, complex text-to-image prompts, on T2I-CoReBench. The mean score goes from the base model's eighty-two point eight to eighty-five point two. The biggest gain is in relations between objects, from sixty-nine point nine to seventy-five point two. The multi-instance and multi-attribute scores barely move, up zero point eight and zero point four.

One example makes it concrete. The prompt asks for five mirrors on a wall, each with its own frame and its own reflection. Every baseline shown draws four. PreciseGen gets all five.

For editing, on SpatialEdit-Bench, the base model's IoU is just zero point one seven six. With this method it's zero point eight two six. That's slightly ahead of SpatialEdit-16B, a model specialized for spatial editing, at zero point eight zero four.

It carries over to another base model, too. Applied to BAGEL, the same IoU score goes from zero point zero three nine to zero point seven one three.

The ablation is the most important part, and these numbers are from COCO-MIG. The plans are identical, and only the way they're fed to the model changes. With text alone, box edges are off by an average of one hundred twenty-five point four six pixels. Add region routing, and that drops to twenty-eight point seven one. Add boundary alignment, and it's six point six nine, measured at a resolution of ten twenty-four by ten twenty-four.

Success rate climbs along with it. Text alone gets thirty-one point one three percent, region routing gets forty-six point one two, and both together get fifty-three point one two.

A second ablation looks at the planning. Use the plan as an enhanced prompt, and the mean score is eighty-two point nine, below the eighty-three point five from the model's native thinking. It takes the authors' injection method to reach eighty-five point two. Swap in a stronger outside planner, GPT 5.6 Sol, and it reaches eighty-six point three.

### Comparison

Now compare that with the earlier approaches. Under the same settings, turning coordinates into special tokens still leaves a box error of one hundred thirteen point three two pixels. Adding special tokens on top of region routing only moves the error from twenty-eight point seven one to twenty-seven point nine four, far less than boundary alignment does.

One caveat here. MetaPoint, which represents that special-token approach, isn't open source. The numbers in the table are the authors' own re-implementation, on their base model and data, not the original system's results.

The authors also say that on challenging examples, PreciseGen matches or even beats GPT-Image-2.5. On this poster, asked to shrink the logo to half size, GPT-Image-2.5 shrinks it too far. But the paper's tables have no scores for GPT-Image-2.5. That comparison is pictures only.

And for general editing, it isn't the strongest model. Its average on ImgEdit-Bench rises from the base model's three point nine two to four point one six, but Qwen-Image-Edit scores four point four two.

My read is that the most convincing result here is the box error falling from twenty-eight point seven one to six point six nine. That step adds no parameters. It only changes the coordinates of the edge patches, and it fixes the precision that masks alone can't reach.

### Limitations

The authors list two limitations. First, very complex scenes can still show artifacts, because the method is bounded by what the base model can do.

The supplement shows failures. Move a butterfly, and a faint trace stays where it used to be. Line up nesting dolls, and the order is right, but the patterns and faces go soft. Rack fifteen pool balls into a triangle, and the numbers on them get distorted.

Second, it depends on the plan. If the plan is inaccurate, the final image can be wrong too.

There's also a detail in how box error is measured. A GPT model detects the objects and matches them to the targets, and any missed targets or extra objects are left out. So six point six nine pixels describes the objects that were successfully matched.

### Future work

Looking ahead, the authors point to two directions: stronger base models, and adding a check on the plan itself. They say the code and dataset are available on the project page.

My read is that the useful lesson is this. A model knowing where something should go, and being able to draw it there, are two different skills. Rather than teaching the generation side to read coordinates, you can write the position straight into attention.

My read is also that you shouldn't overestimate how reliable this is today. On the COCO-MIG benchmark, drawing several objects to a layout succeeds only a little more than half the time, so a real design tool would still need checking and retries.

That's today's Daily Frontier Papers. The paper is linked in the description.

