# TerraWeld: Persistent 3D Worlds from Imperfect Generated Views

**把AI生成的图焊成3D世界**

- 论文 Paper: [arXiv 2612.42213](https://arxiv.org/abs/2612.42213)
- 单位 Affiliation: 四川大学 · 腾讯
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-29
- 视频 Videos: [YouTube 中文](https://youtu.be/8UIHHYZ6sUY) · [YouTube English](https://youtu.be/5BKsIr_zigY) · [B站](https://www.bilibili.com/video/BV1WK2KzxEhg)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇四川大学和腾讯等单位的论文，名字叫 TerraWeld，做的事情是，把 AI 生成的几张全景图，拼成一个可以走进去看的 3D 世界。

这张图就是它的输入和输出。左边是稀疏的全景图，中间是重建出来的 3D 高斯场景，也就是用几百万个带颜色、半透明的小椭球来表示一个空间。右边是从新的位置看过去的画面。

### 问题

现在生成新视角图片和可交互视频，进展很快。但要得到一个能反复回去看的世界，还得把这些画面，重建成同一个稳定的 3D 场景。

难点在于，这些图是模型生成的，不是相机拍的。同一面墙，在两张图里，位置和纹理可能对不上。硬拼到一起，就会出现重影的表面和糊掉的纹理。

### 以前的方法

以前的办法大致有两类。一类是允许场景变形，在优化的时候，把不一致的地方吸收掉。另一类是反复修图，先渲染，再用模型修复，再拿修好的图去重新拟合场景。

第二类的代表是 Difix3D+。它先用输入图优化场景，再修复新视角的渲染图，然后把修好的图加进训练集。作者认为，这些方法里残留的不一致，还是会在优化过程中，把细节洗掉。

### 核心想法

TerraWeld 的想法，从名字就能看出来，weld 就是焊接。先搭一个几何骨架，把位置对准，再一个地点一个地点地，把纹理细节焊上去。

还有一个关键的取舍。生成的图彼此矛盾，所以在精修阶段，不直接拿它们当标准答案，只当作修图时的外观参考。真正用来监督场景的，是修复之后的渲染图。

### 方法

整个流程分三步，对应这张图的三个部分，对齐深度，初始化高斯，然后逐点焊接。

第一步叫 TerraAlign。先用一个现成的重建模型 WorldMirror 2.0，给每个视角预测深度，也就是每个像素离相机有多远。再用匹配模型 RoMa v2，找出不同视角里，哪些像素对应同一个点。

然后调整深度，让这些对应点在 3D 空间里靠拢。它不是整张图只用一个缩放系数，也不是每个像素单独调，而是把每个视角切成 64 乘 64 个小块，每块学一个缩放和一个偏移，中间平滑过渡。

所有视角一起优化，相机位置固定不动。同时加上约束，不让局部的形状和朝向被拉歪。这样没有匹配点的区域，也能跟着邻居一起被校正。

第二步叫 TerraInit，是一个前馈网络，一次推理就给出每个高斯的大小、朝向、透明度和颜色。它不是凭空预测，而是先按深度算出，每个像素在物体表面上大概占多大一块，再学习怎么修正。

训练的时候，作者故意用模型预测的深度，而不是真实深度。作者的说法是，这样网络提前见过有误差的几何，能缩小训练和实际使用之间的差距。

第三步的修图模型叫 TerraFix，由 FLUX2 的 4B 模型微调而来。它把有瑕疵的渲染图，直接当成带噪声的输入，参考一张输入图，只走一步去噪，就输出修好的图。

最后是焊接本身，论文叫 3D Spot-Welding，也就是点焊。每到一个地点，先渲染上下左右前后六个面，修好，然后把修好的图固定住，连续更新场景十次，再去下一个地点。

下一个地点的渲染，用的是已经更新过的场景，所以前面焊好的细节，会带到后面去。主实验一共走 62 个地点，12 个是输入位置，50 个是新位置，总共更新 620 次。

### 实验和效果

评测用了 50 个场景，16 个室内，34 个室外，风格从照片级写实到绘画都有。每个场景生成 18 张全景图，12 张用来重建，6 张留着做验证。

看表 1。在验证视角上，TerraWeld 的 PSNR，也就是和参考图在像素上有多接近，是 21.04，对比方法里最高的是 18.93。感知差异 LPIPS，越低越好，它是 0.2674，对比方法里最好的是 0.3900。

在场景里连续走动的时候，它的跟踪误差是 0.241，对比方法里最低的是 0.304。画质分数和美学分数，也都是表里最高的。

看实际画面，从左到右是不同方法，最右边是参考图。可以留意楼梯栏杆和屋顶瓦片，这是论文点名的两处细节。

换成普通透视视角的输入，论文的表里只报了画质分数，TerraWeld 也都是最高。比如验证视角的 MUSIQ，TerraWeld 是 62.08，Hy-World 2.0 是 56.68，对比方法里最高的 GSFixer 是 58.63。

附录里还换了另一个全景生成模型 WorldExpand，只给 5 张全景图来重建。TerraWeld 的 PSNR 是 17.302，对比方法里最高的是 16.275。领先还在，但绝对分数比主实验的 21.04 低，这里输入更少，测试设置也不同，不能直接对比。

接下来是消融实验，先看表 4。如果每个像素单独调深度，参与拟合的匹配点误差最低，但换到没参与拟合的点，中位误差只降到原来的 91%。而按小块调，能降到 59% 左右。拟合得更紧，不等于对得更准。

作者还用另一套独立的特征点做检查。同一个表面，在不同视角之间错开的宽度，中位数从相机距离的 1.231%，降到 0.252%，减少了大约八成。

表 3 说明，对齐和初始化各管一件事。用上 TerraInit 之后，加不加对齐，PSNR 差 0.413 分贝。而 TerraInit 主要改善感知质量，在对齐后的深度上，LPIPS 从 0.3249 降到 0.2674。

修图模型也很关键。其他都不变，只把 TerraFix 换成官方的 DiFix，PSNR 就从 21.035 降到 20.138。

速度方面，只算重建，不算前面生成全景图的时间，在 8 张 H20 显卡上，平均每个场景 7.11 分钟，GSFixer 用单卡要 179.71 分钟。不过显卡数量不同，按总的显卡时间算，50 个场景一共 47.39 小时，比 GSFixer 的 149.75 小时少，但比 VGGT-X 的 33.74 小时多。

### 和以前方法的对比

和 Difix3D+ 的完整流程比，在 16 个场景上，从同样的初始高斯出发，同样更新 620 次，TerraWeld 的 MUSIQ 是 55.32，对方是 52.97。但要注意，它每个场景调用修图模型 568 次，对方是 300 次。

那么点焊这个策略本身，贡献有多大。作者在 12 个场景上比较了几种更新顺序。修一次图用十次，和每次更新都重新修图相比，主要的修图量少了 90%，LPIPS 还略低一点。

但另一组对照就没那么漂亮了。用同一批修好的图，一种是每个地点连续更新十次，另一种是所有地点轮流，每次只更新一下。结果轮流的方式，LPIPS 更低，走动时的画质分数也更高，而且 12 个场景全都如此。

作者的解释是，在超出输入相机范围的路径上，挑出来的几个画面里，连续更新保留的一些细节更清楚，轮流更新会有局部模糊。这是定性的观察，在整体指标上，两种方式互有高低。

还有一个对照很值得看。完全不修图，只拿 12 张输入全景图去拟合，PSNR 反而更高，是 20.565，TerraWeld 的方案是 19.829。但走动时的画质分数，从 0.5874 掉到 0.5366。

我的判断是，这篇论文最扎实的部分，是深度对齐，它有独立的特征点验证。而连续焊十次这个设计，证据要弱得多，差距很小，方向也不一致。

### 局限

作者承认，相机位置是固定的，如果位置本身误差很大，或者画面冲突严重，还是会留下瑕疵。另外，参考图里没有的细节，TerraFix 可能会改掉。

评测范围也有限。主实验只用了一个全景生成模型，测试视角也都在已观察区域附近。而且验证用的参考图，本身也是生成的，所以 PSNR 衡量的是和生成模型有多一致，不是和真实世界有多一致。

真正拿标准几何答案来核对的，只有 4 个虚幻引擎的室外场景。精修之后，平均相对深度误差从 0.098 降到 0.079，方向是对的，但样本很小。

### 未来方向

作者列出的下一步，是换更多的生成模型，测试离输入更远的区域，以及做更大范围的真实几何评测。

我的判断是，它给做 3D 生成的人一个很实用的提醒。上游画面不一致的时候，先花力气把几何对齐，再谈修细节，而且别把互相矛盾的生成图，直接当成标准答案。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Sichuan University, Tencent and collaborators. It's called TerraWeld, and it turns a handful of AI-generated panoramas into a 3D world you can move around in.

Here's the input and the output. On the left, a few panoramas. In the middle, the reconstructed scene, made of 3D Gaussians, which are millions of small, semi-transparent colored blobs. On the right, what you see from new positions inside it.

### Problem

Generating new views and interactive video has improved quickly. But if you want a world you can leave and come back to, those views have to become one stable 3D scene.

The trouble is that the images come from a model, not a camera. The same wall can sit in a slightly different place, with slightly different texture, in two different views. Force them together and you get doubled surfaces and blurry detail.

### Prior work

Earlier methods handle this in roughly two ways. One lets the scene deform during optimization to absorb the mismatch. The other loops: render the scene, repair the render with a model, then refit the scene to the repaired image.

Difix3D+ is a good example of the second kind. It optimizes on the input views, repairs renders from new viewpoints, and adds those to the training set. The authors argue that leftover inconsistencies in these approaches can still wash out fine detail.

### Key idea

TerraWeld's answer is in the name. First build a geometric scaffold, so everything lines up. Then weld the texture onto it, one location at a time.

There's a second key choice. Because the generated views contradict each other, the refinement stage never treats them as the right answer. They only serve as appearance references for a repair model, and the repaired renders are what supervise the scene.

### Method

The pipeline has three stages, matching the three parts of this figure: align the depth, initialize the Gaussians, then weld.

Stage one is TerraAlign. An existing reconstruction model, WorldMirror two point zero, predicts depth for each view, meaning how far each pixel is from the camera. Then a matching model called RoMa v2 finds pixels in different views that show the same point.

Next, the depths are adjusted so those matched points come together in 3D. Not with one scale for the whole image, and not pixel by pixel. Each view is cut into a sixty-four by sixty-four grid, and each patch learns a scale and a shift, blended smoothly with its neighbors.

All views are optimized together, with camera positions held fixed. Extra penalties keep local shapes and surface directions from being bent. That way, regions with no matches get corrected along with their neighbors.

Stage two is TerraInit, a feed-forward network that sets each Gaussian's size, orientation, opacity and color in one pass. It doesn't start from nothing. It works out from the depth how large a patch of surface each pixel covers, then learns a correction on top.

During training, it's deliberately given predicted depth instead of ground truth. The authors say that narrows the gap between training and real use, because the network has already seen imperfect geometry.

Stage three needs a repair model, called TerraFix, trained from a four-billion-parameter FLUX2 model. It treats the flawed render itself as the noisy input, looks at one reference image, and cleans it up in a single denoising step.

Then comes the welding, which the paper calls 3D Spot-Welding. At each location, render six faces covering every direction and repair them. Freeze those repaired images, update the scene ten times in a row, and only then move on.

The next location is rendered from the updated scene, so detail that's already welded carries forward. The main experiments visit sixty-two locations, twelve input positions and fifty new ones, for six hundred and twenty updates in total.

### Results

The benchmark has fifty scenes, sixteen indoor and thirty-four outdoor, in styles from photorealistic to painterly. Each scene gets eighteen generated panoramas: twelve for reconstruction, six held out for validation.

Table 1 has the main result. On held-out views, TerraWeld's PSNR, which measures pixel-level closeness to the reference, is twenty-one point zero four. The best baseline reaches eighteen point nine three. On LPIPS, a perceptual difference where lower is better, it's zero point two six seven against zero point three nine.

Moving through the scene, its tracking error is zero point two four one, against zero point three zero four for the best baseline. It also has the highest image-quality and aesthetic scores in the table.

Here are the actual images, one method per column, with the reference on the far right. The paper points to two details in particular: the stair railings and the roof tiles.

With ordinary perspective views as input, the paper's table reports only image-quality scores, and TerraWeld is highest on all of them. On MUSIQ, for example, it gets sixty-two point one on validation views. Hy-World two point zero gets fifty-six point seven, and the strongest baseline, GSFixer, gets fifty-eight point six.

The appendix also swaps in a different panorama generator, WorldExpand, with just five panoramas to rebuild from. TerraWeld reaches a PSNR of seventeen point three, against sixteen point three for the best baseline. The lead holds. The score is lower than on the main benchmark, but there are fewer inputs and a different test setup, so the two aren't directly comparable.

Now the ablations, starting with Table 4. Correct the depth pixel by pixel, and the matches used for fitting look best. But on matches it hasn't seen, the median gap only falls to ninety-one percent of the original. Patch by patch, it falls to about fifty-nine percent. A tighter fit doesn't guarantee a better alignment.

The authors also check with a separate set of feature tracks. The typical spread of one surface across views drops from one point two three percent of the camera distance to zero point two five percent, a cut of about eighty percent.

Table 3 shows that alignment and initialization do different jobs. With TerraInit in place, adding alignment gains zero point four one decibels of PSNR. TerraInit mostly helps perceptual quality: on aligned depth, LPIPS falls from zero point three two five to zero point two six seven.

The repair model matters too. Keep everything else fixed, swap TerraFix for the official DiFix, and PSNR drops from twenty-one point zero to twenty point one.

On speed, counting only reconstruction and not the time to generate the panoramas, a scene takes about seven point one minutes on eight H20 GPUs, versus roughly one hundred and eighty minutes for GSFixer on one. But the GPU counts differ. In total GPU time over the fifty scenes, TerraWeld uses about forty-seven hours. That's well under GSFixer's one hundred and fifty, but more than VGGT-X at about thirty-four.

### Comparison

Against the full Difix3D+ pipeline, on sixteen scenes, with the same starting Gaussians and the same six hundred and twenty updates, TerraWeld scores fifty-five point three on MUSIQ versus fifty-three point zero. One caveat: it calls its repair model five hundred and sixty-eight times per scene, against three hundred.

So how much does spot-welding itself add? The authors compare update schedules on twelve scenes. Repairing once and reusing the result for ten updates, instead of repairing before every update, cuts the main repair work by ninety percent, and LPIPS is slightly lower too.

Another comparison is less flattering. Using one identical set of repaired images, they try ten updates in a row per location, versus cycling through all locations one update at a time. Cycling gets lower LPIPS and higher image quality along paths, in all twelve scenes.

The authors' case for consecutive updates is visual. On paths beyond the input cameras, in selected views, some details look clearer, while cycling leaves some local blur. That's a qualitative observation. On the overall metrics, each schedule wins some and loses some.

One more control is worth a look. Skip the repair entirely, fit only the twelve input panoramas, and PSNR is actually higher: twenty point six, versus nineteen point eight for TerraWeld's schedule. But image quality along paths falls from zero point five eight seven to zero point five three seven.

My read is that the strongest part of this paper is the depth alignment, because independent feature tracks back it up. The evidence for ten updates in a row is much weaker. The differences are small, and they don't all point the same way.

### Limitations

The authors acknowledge that camera poses are fixed, so large pose errors or badly conflicting images can still leave artifacts. And TerraFix may alter fine details that its reference image doesn't show.

The evaluation is narrow too. The main benchmark uses a single panorama generator, and test views stay near the observed region. The reference images are themselves generated, so PSNR here measures agreement with the generator, not with the real world.

Only four outdoor Unreal Engine scenes are checked against true geometry. There, refinement lowers the average relative depth error from zero point zero nine eight to zero point zero seven nine. That's the right direction, on a very small sample.

### Future work

Next, the authors want to cover other generators, regions farther from the inputs, and broader evaluation against ground-truth geometry.

My read is that there's a practical lesson here for anyone building 3D generation. When the upstream images disagree, fix the geometry before you polish the detail, and don't treat contradictory generated views as ground truth.

That's today's Daily Frontier Papers. The paper is linked in the description.

