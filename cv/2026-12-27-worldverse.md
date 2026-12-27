# WorldVerse: Any Views To Compose, One World To Traverse

**走回原地画面还对得上**

- 论文 Paper: [arXiv 2612.39578](https://arxiv.org/abs/2612.39578)
- 单位 Affiliation: 中科院自动化所 · 腾讯混元
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-27
- 视频 Videos: [YouTube 中文](https://youtu.be/BS0PI_M0X08) · [YouTube English](https://youtu.be/VLuyralJ-yI) · [B站](https://www.bilibili.com/video/BV1TZ2jzhEra)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇中国科学院自动化研究所和腾讯混元的论文，名字叫 WorldVerse，副标题是，任意视角拼起来，一个世界走到底。

它做的事情是，给你一张或几张照片，生成一个可以按指定相机自由去看、走回来还能对得上的 3D 世界画面。

### 问题

先说背景。所谓生成式世界模型，就是从有限的几张观测出发，补出一个连贯的 3D 世界，让人或者 Agent 按指定的相机位置去看。

难点在于，不同用途要的画面组织方式不一样。做新视角合成，或者修补 3D 重建的渲染，往往只要几个相隔很远的视角。做探索，要沿着一条轨迹连续地看。开放式探索还要走好几条路线，还会回到之前看过的地方。

作者想要的，是一个模型同时做到三件事，相机控制要准，视角怎么组织都行，不同视角之间要一致。

### 以前的方法

以前主要有两类方法。第一类是基于视角的，直接在指定位置生成一组图片，组织方式很灵活，但沿着连续轨迹看的时候，不保证画面平滑。

第二类是基于轨迹的，借用预训练的视频扩散模型，画面很顺。但视频模型的 VAE 会把相邻几帧压缩在一起，一次只能生成一段连续视频，你只想要几个分散的视角，也得把中间的过渡帧全生成出来，算力就浪费了。

还有一个更隐蔽的问题。视频模型按帧的序号来编码位置。相机从 A 出发，经过 B 和 C，再回到 A，两次看到的是同一个位置，帧序号却差了 3，模型会把它们当成离得很远的两帧，回来时画面就容易对不上。

跟这篇最接近的工作叫 FrameCrafter，它干脆把帧序号全设成零，这样视角的顺序无所谓了，但也丢掉了视角之间远近的信息，连续轨迹上就不够平滑。

### 核心想法

WorldVerse 的核心想法是，视角之间的关系，应该由相机在 3D 空间里的位置和朝向来决定，而不是由它在序列里排第几来决定。

具体落在三个设计上，每个视角单独编码，用相机位姿的排名替换帧序号，再加上统一的 3D 渲染引导。论文这张总览图，左边、中间、右边，就是这三块。

### 方法

第一个设计，逐帧潜变量。作者去掉了视频 VAE 的时间压缩，每个视角单独编码成一帧潜变量。参考视角是干净的，要生成的目标视角是加了噪声的，拼在一起做双向的联合注意力。这样一次就能生成分散的视角、连续的轨迹，或者两者混合。

第二个设计，叫 RankRoPE，基于排名的旋转位置编码。RoPE 是 Transformer 里常用的位置编码，原来的视频模型在时间这个轴上，填的是帧序号。

RankRoPE 的做法是，把每个视角相机位置的三个坐标，加上朝向的三个分量，一共六个数，在所有视角里分别排序，得到整数排名，再把这些排名填进原来放帧序号的地方。

这样一来，回到同一个位置，排名就一样，视角顺序怎么打乱，排名也不变。为什么用排名，而不直接用坐标？作者解释，连续轨迹上相邻视角的坐标差太小，位置编码几乎分不开，会出现局部变形，排名能保证相邻视角至少差一格。

还有一个细节。原来时间轴上有 22 对旋转频率，作者把它们轮流分给六个分量，让高频和低频分得均匀，竖直方向的 y 只分 2 对，因为一般场景里，相机主要是水平移动。RankRoPE 不增加任何可学习的参数。

换了编码，预训练模型一下子会不适应，所以训练分两个阶段，第二阶段用余弦退火，在前 1000 步里，把帧序号慢慢过渡成排名。

第三个设计，统一的 3D 渲染引导。先用现成的 3D 重建工具，从参考图里恢复点云，或者 3D 高斯泼溅，也就是 3DGS，一种用大量小高斯球来表示场景的方法。点云也转成 3DGS 的形式，统一渲染到目标相机，得到颜色、深度和覆盖范围，再通过一个轻量的控制分支送进模型。

但几张图重建出来的 3D，一定有大洞和瑕疵。所以每个像素还带上 Plücker 射线，也就是这个像素对应的那条视线，让模型在没有 3D 信息的地方，也知道相机在看哪里。训练时还专门拿出 40% 的样本，把渲染输入全部清零，只靠相机信息来生成，逼模型保住原来视频模型的生成能力。

另外，为了能边走边生成，作者还做了一个自回归版本，叫 WorldVerse-AR，一块一块往后生成，每块 8 个视角，再经过两阶段蒸馏，把每块的采样从 35 步降到 4 步。

模型建在 Wan2.1-I2V-14B 这个图生视频模型上，用 64 张 H20 GPU 训练。和骨干网络相比，新增的参数是百分之 5.17。

### 实验和效果

先看单图探索。Orbia 这个评测，从一张图出发，沿着轨迹探索场景再回来，看相机控制、画质、回来时是否一致。在全部 720 个案例上，WorldVerse 总分 77.41，所有方法里排第二，在论文划分的开源组里排第一，比开源组第二的 WorldCrafter 高 2.17 分。

分项上，相机控制对齐是 91.71，回访时新生成内容的保持度是 87.88，都是开源组最高。

再看场景回访，用的是 WorldExam，相机离开初始视角再绕回来，比较回来的画面和原图。WorldVerse 的 PSNR 是 26.69 dB，比之前最好的 NeoVerse 高 4.97 dB，LPIPS 是 0.086，回访总分 94.88，返回成功率和最好的基线并列，画面指标全部最好。PSNR 越高越好，LPIPS 越低越好，这里基线的数字取自 WorldExam 原来的评测。

稀疏视角的新视角合成，给六张参考图，生成别的位置的画面。在 DL3DV 数据集上，WorldVerse 的 PSNR 是 18.52，三项指标都是最好。

很能说明问题的是表四。同一段密集轨迹，把目标视角按顺序排一次，打乱再排一次。WorldVerse 在两种情况下五项指标都领先，打乱以后几乎不变，PSNR 是 18.77 和 18.82。而 FixAnything 打乱以后，PSNR 从 17.36 掉到 13.96。

修补稀疏视角的 3DGS 渲染。只给三张参考图时，在 DL3DV 上 WorldVerse 的 PSNR 是 16.35，比最强的基线高 2.69 dB。三张、六张、九张参考图，两个数据集上，它的 PSNR 和 SSIM 都是最高。

换不同的 3D 先验也能用。完全不给 3D 信息，PSNR 是 17.14，给一个很稀疏的 COLMAP 点云，就提到 18.32。

消融实验在表七。和其他位置编码比，把帧序号全设成零，也就是 FrameCrafter 的做法，稀疏视角的 PSNR 低 0.88 dB，密集轨迹低 1.13 dB。去掉余弦退火、直接切换，稀疏和密集的 PSNR 分别低 0.19 和 0.62 dB。不过在密集轨迹的光流误差上，原来的帧序号编码反而更低，作者的解释是，光流上的平滑，不等于画面准确。

速度方面，4 步的自回归版本，在 832 乘 480 的分辨率下生成 80 帧，一张 H20 要 231.4 秒，八张要 35.3 秒。

### 和以前方法的对比

总结一下区别。基于轨迹的视频模型，比如 Gen3C、Lyra 2.0，被时间压缩和帧序号绑在一条连续视频上。基于视角的模型，比如 SEVA、FrameCrafter，组织灵活，但轨迹不平滑。WorldVerse 用排名替换帧序号，想两边的好处都拿到。

位置编码这块，另一条路是 PRoPE，用相机的投影关系来编码。有些世界模型保留原来的 RoPE，再额外加一个 PRoPE 分支，多了结构和算力开销。在作者的消融里，直接用 PRoPE 替换时间轴，效果也不如 RankRoPE。

我的判断是，RankRoPE 是这篇最值得记住的东西。它不改结构、不加参数，只换了位置编码里填的数，就让视频模型不再被一条时间线绑住，这个思路很可能被别的视频世界模型借过去。

我的判断是，也要看到差距。Orbia 上闭源的 Atlas 总分 81.19，比 WorldVerse 高将近 4 分，画质这一项 WorldVerse 是 70.10，在开源组里也不算靠前。在 Mip-NeRF 360 的稀疏视角合成上，它的 SSIM 和 LPIPS 都不如 SEVA。

### 局限

作者自己列了三条局限。第一，它只处理静态场景，不建模物体运动和物理交互。

第二，如果上游 3D 重建给出的相机位姿误差很大，生成的画面还是会对不齐。

第三，去掉时间压缩以后，潜变量的 token 数成倍增加，生成 80 帧在八张 H20 上要 35.3 秒，离实时还远，这是灵活性和速度之间的取舍。

### 未来方向

作者提到两个方向，把位姿排名的建模扩展到动态的 4D 世界，以及加快推理速度。

论文附录里还展示了一次生成三条路线、一共 150 个目标视角的例子，以及全景图版本，不过这些只有定性结果，没有数字。

我的判断是，从几张照片生成一个能反复回访的场景，对机器人和自动驾驶的仿真很有吸引力，但要真正用起来，动态物体和生成速度这两关还得先过。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the Institute of Automation at the Chinese Academy of Sciences and Tencent Hunyuan. It's called WorldVerse, with the subtitle "Any Views To Compose, One World To Traverse."

The pitch: give it one photo or a handful, and it generates views of a 3D world you can look around in from any camera you choose, and that still matches up when you come back.

### Problem

Some context first. A generative world model starts from a few observations and fills in a coherent 3D world, so a person or an agent can ask for the view from any camera position.

The trouble is that different uses want views organized differently. Novel view synthesis, or cleaning up a 3D reconstruction, usually needs just a few widely separated views. Exploration needs continuous views along a camera path. Open-ended exploration needs several routes, and it keeps coming back to places it has already seen.

The authors want one model that does three things at once: precise camera control, any arrangement of views, and consistency across all of them.

### Prior work

There have been two families of methods. View-based models generate a set of images at the requested poses. That's flexible, but nothing guarantees smooth motion when you move along a continuous path.

Trajectory-based models borrow a pretrained video diffusion model, so motion is smooth. But the video VAE compresses neighboring frames together, which locks each pass into one continuous clip. If you only want a few scattered views, you still pay to generate every transition frame in between.

There's a subtler problem too. Video models encode position by frame number. Say the camera goes from A to B to C and back to A. Both visits to A are the same pose, but their frame numbers differ by three, so the model treats them as far apart, and the scene often doesn't match when you return.

The closest prior work, FrameCrafter, simply sets every frame index to zero. Order no longer matters, but the model also loses any sense of which views are near each other, so continuous paths aren't smooth.

### Key idea

WorldVerse's key idea is that how two views relate should depend on where the cameras sit and point in 3D space, not on their position in a sequence.

That turns into three design pieces: encode every view on its own, replace frame numbers with rankings of camera poses, and add unified 3D rendering guidance. The overview figure shows exactly these three blocks, left, center and right.

### Method

Piece one is frame-wise latents. The authors drop the video VAE's temporal compression, so each view becomes its own latent frame. Reference views go in clean, target views go in noisy, and all of them share bidirectional joint attention. That way a single pass can produce scattered views, a continuous path, or a mix of both.

Piece two is called RankRoPE, rank-based rotary positional encoding. RoPE is the standard way transformers encode position, and in the original video model, the time axis is filled with frame numbers.

What RankRoPE does is take six numbers per view, the three coordinates of the camera position plus the three components of its viewing direction, sort every view along each of those six, and use the resulting integer ranks where the frame numbers used to go.

Now a return to the same spot gets the same ranks, and shuffling the input order doesn't change the ranks. Why ranks and not raw coordinates? The authors explain that neighboring views on a continuous path have tiny coordinate differences, so their encodings become nearly indistinguishable and local distortions show up, while ranks keep consecutive views at least one step apart.

One more detail. The time axis has twenty-two rotary frequency pairs, and the authors deal them out in turn across the six components, so each gets a fair mix of high and low frequencies. The vertical axis gets only two pairs, because in typical scenes the camera mostly moves horizontally. RankRoPE adds no learnable parameters at all.

Swapping the encoding all at once would jolt the pretrained model, so training runs in two stages, and in stage two a cosine schedule blends frame numbers into ranks over the first thousand updates.

Piece three is unified 3D rendering guidance. Off-the-shelf reconstruction recovers a point cloud or a 3D Gaussian Splatting model, 3DGS, which represents a scene as lots of small Gaussian blobs, from the reference images. Point clouds are converted into the same 3DGS form, rendered at each target camera into color, depth and coverage maps, and fed in through a lightweight control branch.

But a reconstruction from a few photos will always have big holes and artifacts. So every pixel also carries its Plücker ray, basically the line of sight that pixel looks along, which tells the model where the camera is looking even where 3D data is missing. And forty percent of training samples have all rendering inputs zeroed out, forcing the model to generate from camera information alone and keep the original video model's generative ability.

On top of that, for exploring as you go, there's an autoregressive version, WorldVerse-AR. It generates chunk by chunk, eight views per chunk, and two-stage distillation cuts sampling from thirty-five steps per chunk to four.

The model is built on Wan2.1-I2V-14B, an image-to-video model, and trained on sixty-four H20 GPUs. The added parameters come to five point one seven percent of the backbone.

### Results

Start with single-image exploration. The Orbia benchmark explores a scene along a camera path from one image and comes back, scoring camera control, visual quality, and consistency on return. Across all seven hundred twenty cases, WorldVerse scores seventy-seven point four one overall. That's second among all methods and first in the paper's open-source group, two point one seven points ahead of the next open-source model, WorldCrafter.

Broken down, its control alignment of ninety-one point seven one and its persistence of newly generated content on revisit, eighty-seven point eight eight, are both the best in the open-source group.

Next, scene revisits on WorldExam, where the camera leaves the starting view, loops back, and the return frame is compared with the original image. WorldVerse reaches a PSNR of twenty-six point six nine decibels, four point nine seven above the previous best, NeoVerse, with an LPIPS of zero point zero eight six and a revisit score of ninety-four point eight eight. It ties the best return success rate and leads every fidelity metric. Higher PSNR and lower LPIPS are better, and the baseline numbers here are taken from WorldExam's own evaluation.

For sparse-view novel view synthesis, the model gets six reference images and has to render other viewpoints. On the DL3DV dataset, WorldVerse hits a PSNR of eighteen point five two and leads all three metrics.

Table Four is the telling one. The same dense camera path is generated twice, once with target views in order and once shuffled. WorldVerse leads all five metrics both times and barely changes, eighteen point seven seven versus eighteen point eight two PSNR. FixAnything, by contrast, drops from seventeen point three six to thirteen point nine six once the order is shuffled.

Then fixing sparse-view 3DGS renderings. With just three reference images on DL3DV, WorldVerse gets a PSNR of sixteen point three five, two point six nine decibels above the strongest baseline. With three, six or nine references, on both datasets, it has the highest PSNR and SSIM.

It also works across different 3D priors. With no 3D information at all, PSNR is seventeen point one four, and even a very sparse COLMAP point cloud lifts that to eighteen point three two.

The ablations are in Table Seven. Setting all frame indices to zero, the FrameCrafter approach, costs zero point eight eight decibels of PSNR on sparse views and one point one three on dense paths. Dropping the cosine schedule and switching abruptly costs zero point one nine and zero point six two. On dense paths, though, the original frame-number encoding actually has lower optical-flow error, which the authors read as smooth flow not being the same thing as accurate images.

On speed, the four-step autoregressive version generates eighty frames at eight thirty-two by four eighty in two hundred thirty-one point four seconds on one H20, and thirty-five point three seconds on eight.

### Comparison

To sum up the difference. Trajectory-based video models such as Gen3C and Lyra 2.0 are tied to a single continuous clip by temporal compression and frame numbering. View-based models such as SEVA and FrameCrafter are flexible but not smooth along a path. WorldVerse swaps frame numbers for ranks, aiming to get both.

On positional encoding, the other route is PRoPE, which encodes the projective relationship between cameras. Some world models keep the original RoPE and bolt on an extra PRoPE branch, at a cost in architecture and compute. In the authors' ablation, simply putting PRoPE on the time axis also falls short of RankRoPE.

My read is that RankRoPE is the thing to remember from this paper. No new structure, no new parameters, just different numbers fed into the positional encoding, and the video model is no longer tied to a single timeline. I'd expect other video world models to borrow the idea.

My read is that the gaps matter too. On Orbia, the closed-source Atlas scores eighty-one point one nine overall, nearly four points higher, and WorldVerse's visual quality of seventy point one zero isn't near the top even of the open-source group. In sparse-view synthesis on Mip-NeRF 360, its SSIM and LPIPS both trail SEVA.

### Limitations

The authors list three limitations. First, it handles static scenes only, with no object motion or physical interaction.

Second, if upstream reconstruction gets the camera poses badly wrong, the generated views still end up misaligned.

Third, without temporal compression the number of latent tokens multiplies, so eighty frames take thirty-five point three seconds on eight H20s, far from real time. That's the price of flexibility.

### Future work

The authors point to two directions: extending pose-ranked modeling to dynamic 4D worlds, and speeding up inference.

The appendix also shows three routes, a hundred and fifty target views, generated in one pass, plus a panoramic version, but those come with qualitative results only, no numbers.

My read is that building a revisitable scene from a few photos is very attractive for robotics and driving simulation, but dynamic objects and generation speed both need solving before it's really usable there.

That's today's Daily Frontier Papers. The paper is linked in the description.

