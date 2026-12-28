# One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

**边看视频边建图还能回答问题**

- 论文 Paper: [arXiv 2612.41456](https://arxiv.org/abs/2612.41456)
- 单位 Affiliation: 华中科技大学 · 小米
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-28
- 视频 Videos: [YouTube 中文](https://youtu.be/lkWjMPdjKjk) · [YouTube English](https://youtu.be/xsgIa75MQ_U) · [B站](https://www.bilibili.com/video/BV1t42FzmEMZ)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇华中科技大学和小米的论文，模型名字叫 Uspace，它想用一个多模态大模型，同时做两件事，一边看视频一边重建 3D，一边回答空间问题。

看这张图。视频一帧一帧进来，模型给每一帧算出深度和相机位姿，同时回答，我刚才往哪边走了，柜子离我多远。如果问的是几秒以后的事，它会先等着，看到了再答。

### 问题

先说背景。视频里的空间问题，比如两个东西隔多远、在我哪个方向，答案都取决于场景的 3D 几何。具体说就是两样东西，每一帧的深度，也就是每个像素离相机多远，还有相机位姿，也就是相机在哪、朝哪看。

但现在这两件事，基本是两拨模型在做。3D 重建模型能算深度和位姿，却不会回答问题。多模态大模型会回答问题，但大多数根本不输出几何。

### 以前的方法

以前把几何放进多模态大模型，论文归纳成三类。第一类，把几何当输入，在大模型旁边再挂一个网络来提供 3D 信息，每一帧都要多跑一遍。

第二类，把几何当监督，比如训练的时候让 3D 模型当老师，但学到的几何只留在内部，不会输出出来。

第三类，把几何当输出，可是都不完整。有的只能做单张图的深度，有的只输出相机位姿，还有的要一次看完所有画面，没法边看边算。

所以作者说，还没有一个多模态大模型，能在每一帧到来时，自己把稠密深度和相机位姿都算出来，同时回答问题。

### 核心想法

Uspace 的核心想法是，不需要外挂 3D 模块，多模态大模型自己就可以当这个在线重建器。

理由是，两者处理视频流的方式本来就一样。流式重建模型是每帧只编码一次，把历史存在缓存里，再推断新一帧的几何。因果的大语言模型，用 KV 缓存做的也是这件事。

但有一个缺口。重建需要在不同帧之间找到精细的对应关系，而普通的视觉编码器是每帧单独处理的，进大模型之前还会把相邻的小块合并，细节就粗了。为了补上这个缺口，作者加了一个模块，叫 StreamLink。

### 方法

看这张总览图。底座是 Qwen3.5 的 4B 模型。每一帧单独编码成视觉 token，后面跟一个可学习的 camera token，再后面是对话内容，三样东西交错排成一条序列，按时间顺序读进去。

几何是从大模型的隐藏状态里直接解码的。深度头读视觉 token 的隐藏状态，输出一张稠密的深度图。相机头读 camera token 的隐藏状态，输出位置、朝向和视场角。两个头都只跟真实标注学，不用任何 3D 模型当老师。

只看一帧，没法确定真实的尺度，所以整段视频的几何，都以第一帧的平均深度为单位。另外有一个小的尺度头，可以把结果换算回米。

再说 StreamLink。视觉 token 进大模型时，每个已经覆盖 32 乘 32 像素的一块区域。StreamLink 放在合并之前，在 16 乘 16 像素的粒度上，就先把当前帧和过去的帧连起来。

它一共 4 层，从视觉编码器的最后 4 层复制过来。当前帧可以看三样东西，第一帧，用来固定坐标系，最近 8 帧的窗口，用来找精细对应，还有过去每一帧的相机 token，用来概括走过的轨迹。

它的输出通过两个初始为零的线性层加回去，所以训练刚开始时，原来的预训练模型完全不受影响。

什么时候开口，也由模型自己决定。每来一帧，它先输出一个状态，没有问题就沉默，有问题但证据还没出现就待命，看够了才回答。

训练数据有两部分，来自 36 个公开数据集的 19 万多段几何序列，和 100 万条语言样本，大部分是空间问答。视觉编码器直接参与训练，大语言模型只训 LoRA，也就是一小部分附加参数。

两种数据在同一个阶段里混着训。一开始，95% 的 GPU 在处理几何数据，之后线性降到 30%。模型先学会重建，再学会回答，而几何监督一直没停。

### 实验和效果

先说评测条件。对比模型的结果，都是作者用官方权重或者官方推理代码自己跑的。评测用到的场景，作者说已经从所有训练数据里去掉了。

先看重建。在 Co3Dv2 的相机位姿上，Uspace-4B 的 AUC 是 75.80，越高越好。专门做流式重建的 CUT3R 是 75.35，StreamVGGT 是 75.26，基本打平。

KITTI 的视频深度，相对误差是 0.077，CUT3R 是 0.111，StreamVGGT 是 0.164，越低越好。轨迹误差在 ScanNet 和 Sintel 上也都比 CUT3R 低，不过旋转误差，反而比 CUT3R 高一些。

再看空间问答。两个流式测试里，OST-Bench 得 65.9，Stream3D-Bench 得 67.5。后面这个测试里，最强的对手是 Stream3D-VLM，56.6 分，差了 10.9 分。

回答时机的差距更大，Uspace 的得分是 96.1%，Stream3D-VLM 是 68.5%。论文举了个例子，第 15 秒问，等 10 秒，那时候笔记本电脑在我哪个方向。Uspace 等到第 25 秒，答对了，对手第 19 秒就抢答，答错了。

离线测试 VSI-Bench 上，Uspace-4B 是 74.2，比对手里最强的 Cambrian-P-7B 高 7 分，比自己的底座 Qwen3.5-4B 高 19.8 分。在 MindCube-Tiny 上，4B 是 88.8，低于 SenseNova-SI 的 92.0，换成 9B 才到 92.5。

速度上，在一张 H100 上，处理一帧大约 33 毫秒，深度和位姿都包括在内，论文说比 Stream3D-VLM 快 4.7 到 5.7 倍。视频从 32 帧变长到 360 帧，单帧延迟从 31 毫秒涨到 40 毫秒。

那原来的通用能力有没有丢。四个通用测试里，两个比底座高 2 分以上，两个略降，最多降 1 分。

接下来是消融实验，也就是拆开来看，哪一部分在起作用。冻住视觉编码器，位姿 AUC 从 73.8 掉到 61.5，冻住大语言模型，Sintel 上的旋转误差从 1.43 升到 2.40。说明几何是整个模型一起算出来的。

StreamLink 的作用，主要体现在 Sintel 的视频深度上，误差从 0.380 降到 0.322。相机位姿只从 74.0 到 74.4，单图深度也基本没变。

最有意思的是表五，几何监督能让空间问答变好。同样用 10 万条语言样本微调，加上几何监督，VSI-Bench 从 54.2 升到 63.8，OST-Bench 从 47.9 升到 60.6。但如果先学几何，再只用语言数据训练，几何能力几乎会被全部冲掉。

作者还试了把几何说出来。用模型自己预测的位姿，生成一行文字，比如，9 秒前到现在，走了 2.6 米，转了 70 度，插到提问的那一帧后面。和同样微调、但不加这行文字的版本比，相机运动类的问题高 5 分。

### 和以前方法的对比

总结一下区别。Stream3D-VLM 在大模型旁边，挂了一个 12 亿参数、冻结的 StreamVGGT。Uspace 把几何放进模型里面，专门为几何增加的参数是 3.1 亿。

G2VLM 也能同时输出几何和回答，但它要一次看完所有画面。Uspace 按顺序每帧只看一次，在 Co3Dv2 上，位姿 AUC 反而高 18.5。不过在 ETH3D 的点云上，G2VLM 更好。

我的判断是，这篇最有价值的结论，不是某个榜单的分数，而是几何监督本身就能让模型更会回答空间问题。预测出来的深度和位姿，并没有喂回给大语言模型，提升来自训练过程。

我的判断是，看分数的时候也要留个心眼。在 OST-Bench 上，底座是 46.9，只用那 100 万条语言样本微调，不加几何，就已经有 63.6，完整的 Uspace 是 65.9。也就是说，在这个测试上，大部分提升来自语言数据。几何的贡献在 VSI-Bench 上更明显，从 66.1 到 74.2。

### 局限

作者列了两条局限。第一，全注意力层的 KV 缓存，还是会随着视频变长而增长。

第二，视角变化特别大的时候，相对位姿容易出错。论文给了一个失败案例，8 张照片分别朝着院子的四面，模型的相对旋转误差中位数有 76 度，拼出来的点云就折叠了。换上真实的相机位姿，同样的深度图就能拼对，说明问题出在位姿，不在深度。

还有一点，能一次看完所有画面的离线重建模型，仍然领先。VGGT 在 Co3Dv2 上的 AUC 是 88.42，比 Uspace 高 12 分多。

### 未来方向

往后怎么做，作者提到，可以给视觉记忆设一个上限，也可以把更早的帧找回来，送进 StreamLink，来应对这两个问题。

另外，Uspace 没有改动大语言模型的结构，所以以后有了更强的原生多模态模型，可以直接换上去。

我的判断是，这个方向对机器人和 AR 眼镜很有吸引力，一个模型既建图又回答，部署会简单很多。但论文没有做真机实验，延迟也是在 H100 上测的，放到端侧设备上能不能跑得动，还要再看。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Huazhong University of Science and Technology and Xiaomi. The model is called Uspace, and it asks one multimodal language model to do two jobs at once: rebuild a scene in 3D while the video is still playing, and answer spatial questions about it.

Here's the picture. Frames stream in, and for each one the model outputs a depth map and a camera pose. Meanwhile it answers things like, where have I moved, or how far is the cabinet? If you ask about something a few seconds in the future, it waits until it has seen it.

### Problem

Why put those together? Because questions about distance and direction depend on the 3D geometry of the scene. That comes down to two things for every frame: depth, meaning how far each pixel is from the camera, and pose, meaning where the camera is and which way it points.

Today, those jobs mostly belong to separate models. 3D reconstruction models recover depth and pose, but can't answer a question. Multimodal language models can answer, but most of them output no geometry at all.

### Prior work

The paper sorts earlier attempts into three groups. The first treats geometry as an input. A separate network runs beside the language model to supply 3D information, on every single frame.

The second treats geometry as supervision. A 3D model might act as a teacher during training, but whatever the student learns stays inside and never comes out as an output.

The third does output geometry, but only part of the job. Some models handle depth for single images. Some give only the camera pose. Others need to see every view at once, so they can't work as the video arrives.

So the authors' claim is that no existing multimodal model natively predicts both dense depth and camera pose for each incoming frame, while also answering questions.

### Key idea

The key idea is that you don't need an external 3D module. The multimodal model can be the online reconstructor itself.

The argument is that the two already process a stream in the same way. A streaming reconstruction model encodes each frame once, keeps the history in a cache, and infers the geometry of the new frame from it. A causal language model does the same thing with its key-value cache.

There's one gap, though. Reconstruction needs fine correspondence between frames. A standard vision encoder looks at each frame alone, then merges neighboring patches before the language model sees them, so the detail gets coarse. To close that gap, the authors add a module called StreamLink.

### Method

This is the overview. The base is Qwen three point five, the four-billion-parameter version. Each frame is encoded on its own into visual tokens, followed by a learnable camera token, followed by any dialogue. It all becomes one interleaved sequence, read in time order.

Geometry is decoded straight from the language model's hidden states. A depth head reads the visual tokens and produces a dense depth map. A camera head reads the camera token and produces position, rotation and field of view. Both learn from ground truth only, with no 3D model as a teacher.

A single frame can't tell you absolute scale, so the geometry of the whole stream is expressed relative to the average depth of the first frame. A small extra head predicts the scale, which can convert results back to meters.

Now StreamLink. By the time a visual token reaches the language model, it covers a block of thirty-two by thirty-two pixels. StreamLink sits before that merge, and connects the current frame to past frames at sixteen by sixteen.

It has four layers, copied from the last four layers of the vision encoder. The current frame can look at three things: the first frame, which fixes the coordinate system; a window of eight recent frames, for fine matching; and one camera token per past frame, which summarizes the path so far.

Its output is added back through two linear layers that start at zero. So at the beginning of training, the pretrained model is left unchanged.

The model also decides when to speak. At each frame it first emits a state: silence if no question is pending, standby if there's a question but the evidence hasn't appeared, and response once it has seen enough.

Training uses more than one hundred and ninety thousand geometry sequences from thirty-six public datasets, plus one million language samples, mostly spatial questions. The vision encoder is trained directly. The language model is trained only through LoRA, a small set of added weights.

Both kinds of data are mixed in a single stage. At the start, ninety-five percent of the GPUs work on geometry, and that falls steadily to thirty percent. The model learns to reconstruct first and to answer second, and the geometry supervision never stops.

### Results

First, the ground rules. The authors ran the competing models themselves, using official checkpoints or official inference code. They say every scene in the evaluation benchmarks was removed from the training data.

Start with reconstruction. On camera pose for the Co3Dv2 benchmark, Uspace 4B gets an AUC of seventy-five point eight, where higher is better. The dedicated streaming models, CUT3R and StreamVGGT, get about seventy-five point four and seventy-five point three. That's effectively a tie.

On KITTI video depth, relative error is zero point zero seven seven, against zero point one one one for CUT3R and zero point one six four for StreamVGGT. Lower is better. Trajectory error also beats CUT3R on both ScanNet and Sintel, although the rotation error is somewhat worse than CUT3R's.

Next, spatial questions. On the two streaming benchmarks, Uspace scores sixty-five point nine on OST-Bench and sixty-seven point five on Stream3D-Bench. On the second one, the strongest competitor is Stream3D-VLM at fifty-six point six, a gap of ten point nine points.

The gap in timing is bigger. Uspace scores ninety-six point one percent for answering at the right moment, against sixty-eight point five. In one example, the user says at second fifteen: wait ten seconds, where is the laptop relative to me then? Uspace waits until second twenty-five and gets it right. The competitor jumps in at second nineteen and gets it wrong.

On the offline benchmark VSI-Bench, the 4B model scores seventy-four point two. That's seven points above the strongest competitor, Cambrian-P 7B, and nineteen point eight above its own base model. On MindCube-Tiny, the 4B model's eighty-eight point eight is below SenseNova-SI at ninety-two, and it takes the 9B version to reach ninety-two point five.

On speed, one H100 handles a frame in about thirty-three milliseconds, depth and pose included. The paper puts that at four point seven to five point seven times faster than Stream3D-VLM. As the stream grows from thirty-two frames to three hundred and sixty, latency rises from thirty-one to forty milliseconds per frame.

Did it forget its general skills? Mostly not. On four general benchmarks, it beats its base by two points or more on two, and slips on the other two, by one point at most.

Then the ablations, which test what each part contributes. Freeze the vision encoder, and pose accuracy falls from seventy-three point eight to sixty-one point five. Freeze the language model, and rotation error on Sintel rises from one point four three to two point four. So the whole model takes part in computing geometry.

StreamLink helps mainly in one place, video depth on Sintel, where error drops from zero point three eight to zero point three two two. Camera pose barely moves, from seventy-four to seventy-four point four, and single-image depth stays about the same.

The most interesting result is Table 5: supervising geometry makes the answers better. Fine-tune on the same one hundred thousand language samples, add geometry supervision, and VSI-Bench goes from fifty-four point two to sixty-three point eight, while OST-Bench goes from forty-seven point nine to sixty point six. But teach geometry first and then train on language alone, and the geometry is almost entirely erased.

They also try putting the geometry into words. The model's own predicted poses become one line of text, something like, nine seconds ago, path two point six meters, turned seventy degrees, and that line is inserted right after the frame where the question is asked. After a short fine-tune, camera-motion questions score five points higher than with the same fine-tune without that line.

### Comparison

So how is this different? Stream3D-VLM runs a frozen StreamVGGT, with one point two billion parameters, beside its language model. Uspace moves geometry inside the model, and adds about three hundred and ten million parameters for it.

G2VLM can also output geometry and answer questions, but it looks at all the views at once. Uspace reads each frame once, in order, and still beats it by eighteen point five points of pose AUC on Co3Dv2. On the ETH3D point maps, though, G2VLM is better.

My read is that the most valuable finding here isn't a leaderboard score. It's that supervising geometry makes a model better at spatial questions. The predicted depth and pose are never fed back into the language model, so the gain comes from training.

My read is also that the scores need some care. On OST-Bench, the base model gets forty-six point nine. Fine-tune it on the one million language samples with no geometry at all, and it already reaches sixty-three point six, against sixty-five point nine for the full Uspace. So on that test, most of the gain comes from the language data. Geometry shows up more clearly on VSI-Bench, from sixty-six point one to seventy-four point two.

### Limitations

The authors name two limitations. First, the key-value cache in the full-attention layers still grows as the video gets longer.

Second, relative pose goes wrong when the viewpoint changes a lot. In one failure case, eight photos face the four sides of a courtyard. The median relative rotation error is seventy-six degrees, and the point cloud folds in on itself. Swap in the true camera poses, and the same depth maps line up correctly. So the error is in the pose, not the depth.

Also, offline reconstruction models that see every view at once are still ahead. VGGT scores eighty-eight point four on Co3Dv2 pose, more than twelve points above Uspace.

### Future work

As next steps, the authors suggest a visual memory with a fixed bound, and retrieving earlier frames into StreamLink, to address those two problems.

And because Uspace leaves the language model's architecture unchanged, they say stronger native multimodal models can be swapped in.

My read is that this is an attractive direction for robots and AR glasses, since one model that both maps and answers is simpler to deploy. But the paper has no real-robot experiment, and the latency was measured on an H100. Whether it can run on a device is still an open question.

That's today's Daily Frontier Papers. The paper is linked in the description.

