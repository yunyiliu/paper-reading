# States Before Pixels: Large-scale Text-to-Video Generation in Representation Space

**先想清楚场景再画出画面**

- 论文 Paper: [arXiv 2612.35523](https://arxiv.org/abs/2612.35523)
- 单位 Affiliation: 南洋理工大学 · KlingAI Research · 香港大学
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-24
- 视频 Videos: [YouTube 中文](https://youtu.be/WJfYRgpzeTw) · [YouTube English](https://youtu.be/eW8c5xsKIi8) · [B站](https://www.bilibili.com/video/BV1JiSxzEEFe)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇南洋理工大学和 KlingAI Research 的论文，标题叫 States Before Pixels，先有状态，再有像素。

它做的是文生视频。核心主张是，先生成场景的世界状态，再把状态渲染成画面。

### 问题

先说背景。现在主流的视频生成模型，是在 VAE 的潜空间里生成的。VAE 可以理解成一个压缩器，把视频压成紧凑的编码，再还原回来。

问题在于，VAE 的目标是把像素还原得像，所以它关注局部的颜色和纹理，不太管整体的语义结构。可一段好视频，需要物体、几何关系和运动从头到尾保持一致。

### 以前的方法

另一条路，是用视觉基础模型的表征来生成，比如 DINOv2、V-JEPA 这类自监督学出来的特征。在图像上，已经有工作证明，在这种表征空间里生成，收敛比 VAE 更快。

但视频表征的维度高得多，所以最近几项视频工作，都先把表征再压缩一遍，再去生成。

另外，V-JEPA 是为预测而训练的，会刻意丢掉像素细节，直接从它还原出高质量画面并不容易。

作者做了一个分析，在画面上选一个点，看特征空间里哪些位置和它最像。这张图里，V-JEPA 按物体聚在一起，VAE 跟着颜色和纹理走，而压缩过的 V-JEPA，变得更像 VAE。

换到长视频上更明显，原生 V-JEPA 能跨帧追住同一个物体，压缩后的版本会把它和颜色相近的背景混在一起。换句话说，压缩丢掉了最有价值的语义结构。

### 核心想法

所以作者让两种空间各做擅长的事。第一阶段，在原生的 V-JEPA 2.1 表征空间里，根据文字生成世界状态，也就是场景的结构、语义和运动。第二阶段，在 VAE 空间里，根据状态和文字把画面细节渲染出来。

写成公式，就是联合分布拆成两项，先生成状态，再在状态和文字的条件下生成 VAE 编码。这个方法叫 WorldFlow。

第二个关键点是，第一阶段不做压缩，直接对高维的原生表征建模。作者称，据他们所知，这是第一次在原生视频表征上做大规模生成建模。

### 方法

整体架构是这张图。两个阶段都是扩散 Transformer，都从 LTX-2.3 这个 220 亿参数的视频模型初始化，文字用冻结的 Gemma 3 编码，通过交叉注意力输入。

第一阶段的目标，是 V-JEPA 2.1 最后一层的 token。视频每四帧留一帧，长宽各缩一半，再送进编码器。每个 token 有 1664 个通道，不池化，也不压缩。

这有多大呢，一段 5 秒的 480p 视频，就有 5000 多个状态 token，有效维度接近 900 万。作者发现，标准的 flow matching，也就是学习把噪声一步步变成数据，在这个规模上收敛很差。

突破口是几何。V-JEPA 2.1 的归一化，让每个 token 的通道均值为零，长度几乎固定。也就是说，所有 token 都落在一个球面上，信息全在方向里。

标准 flow matching 从高斯噪声出发，沿直线走向数据，中间会离开球面。所以作者改用黎曼 flow matching，让整条路径都在球面上走。

另一个因素是预测目标。模型可以预测干净数据，叫 x-prediction，也可以预测速度，也就是下一步往哪走，叫 v-prediction。之前一篇叫 JiT 的工作发现，在高维欧氏空间里，x-prediction 稳得多。

作者把两个因素交叉，做了四组对比。玩具实验里，把一个二维分布嵌进高维球面，维度从 16 加到 1024。在欧氏空间里，v-prediction 随维度升高就失效了，但约束在球面上，差距就消失了，v-prediction 反而最稳定。

v-prediction 还有个实际好处，采样本来就要用速度，直接预测速度，就不用在噪声快消失时，做一个分母趋近于零的换算。所以第一阶段用的是，球面上的黎曼 flow matching，加 v-prediction。

训练时，噪声从球面上均匀采样，从数据到噪声走测地线，也就是球面上最短的那段弧，模型学的是弧上的速度。

第二阶段是渲染器，在 VAE 空间里用普通的 flow matching。状态 token 线性投影后，和带噪声的 VAE token 拼成一个序列，一起做自注意力。这一阶段只训练投影层和自注意力层。

还有一个细节，叫条件噪声增强。渲染器训练时看到的是真实视频编码出的干净状态，推理时拿到的却是第一阶段生成的、带误差的状态。所以训练时故意给状态加噪声，让渲染器学会容忍不完美的输入。

### 实验和效果

实验设置，生成 768 乘 448、5 秒、每秒 24 帧的视频。训练用的是内部的百万级视频库，另外留出 2048 段视频做验证集。

基线设计比较讲究。除了原版 LTX-2.3，作者还用同样的数据、同样的步数，把它继续训练了一遍，叫 CT 基线，用来排除只是多训练带来的提升。

指标有两个。FVD 衡量生成视频和真实视频的分布有多接近，越低越好。VBench 是视频生成的标准评测集，分很多维度打分。

结果在表 1。同样训练 10 万步，CT 基线的 FVD 是 103.25，WorldFlow 是 83.57，原版 LTX-2.3 是 99.37。

主体一致性、背景一致性、空间关系这三项，WorldFlow 都最高，空间关系从 CT 基线的 84.03 提到 85.66。但美学质量和成像质量比原版 LTX-2.3 略低，美学是 64.12 对 64.82，成像是 66.95 对 68.15。

再看这张定性对比图。比如提示词是，一个人把橙色的碗从蓝色的碗里拿出来。论文说，CT 基线的画面看着合理，但会慢慢偏离提示词要求的结构，WorldFlow 能把碗的嵌套关系一直保持住。

和其他开源模型的比较在表 2，这里的 WorldFlow 第一阶段训练到了 100 万步。VBench 总分 84.58，语义分 83.00，在列出的模型里都是最高，对比的有 Wan、Open-Sora 2.0、HunyuanVideo 和 CogVideoX 1.5。

但要注意两点。第一，质量分 84.97 并不领先，比 Wan、HunyuanVideo 和 Open-Sora 都低。第二，其他模型的分数取自 VBench 官方排行榜，不是作者在同样条件下重新跑的。

### 和以前方法的对比

最关键的消融在这张图，四种组合的训练曲线。欧氏空间加 v-prediction 基本训不动，到 10 万步 FVD 还明显比另外三种差。球面加 v-prediction，在每个检查点的 FVD 都是最低。

也就是说，在原生表征上直接生成，标准做法行不通。约束到球面上，或者换成 x-prediction，都能让训练恢复正常，四种里球面加 v-prediction 最好。

噪声增强的效果在表 4。渲染真实视频编码的状态时，加增强的 FVD 从 14.59 略升到 15.12。但渲染第一阶段生成的状态时，FVD 从 85.36 降到 83.57。

那渲染器是在照着状态画，还是只看文字自己编？表 5 用 DINO 特征，算输出和完整流程生成的参考视频有多像。去掉文字条件，相似度还有 0.98，去掉状态，掉到 0.36，两个都去掉，只剩 0.07。说明结构主要由状态决定，文字在补细节。

这带来两个副产品。固定状态，只改渲染用的提示词，不用额外训练，就能改风格、材质和颜色，比如把一只猫渲染成纸雕风格。

另一个是多模态输出。渲染器轻量适配后，同一个状态能解码出深度、光流、分割、DensePose 和人体骨架，彼此在时空上对齐。甚至在几乎全黑的场景里，这些结构也能清楚地渲染出来。

我的判断是，这篇最有意思的不是 VBench 分数，而是把生成什么和画成什么样拆开了。中间的世界状态可以单独拿出来用，换风格、出深度图，都不用重新生成场景。

我的判断是，这篇也有一处对比缺失。正文提到了几项先压缩表征再生成的同期工作，但实验里没有和它们直接比生成效果，压缩会损失语义，主要靠特征相似度的可视化来说明。

### 局限

作者明确写出的主要局限是推理成本。整个流程的采样开销，大约是单阶段基线的 3 倍，因为第二阶段要拼进状态 token，自注意力的序列长度翻了一倍。

从实验设置看，训练数据是内部数据集，验证集和训练集共用同一种描述分布，所以 FVD 衡量的主要是对训练分布的拟合。

第一阶段对引导强度也比较敏感。表 3 里，第一阶段的引导系数从 3 调到 4，FVD 从 83.44 升到 93.89，第二阶段变化很小。

### 未来方向

作者的展望是，把视频生成变成先提出世界状态、再检验、再修正，最后才渲染画面的过程。这样，控制就能直接作用在场景的几何、语义和动态上。

我的判断是，这条路线和世界模型很接近，状态生成器以后也许能单独用来做规划或仿真，但这篇没有测试，现阶段它还是文生视频方法，而且要落地，得先把三倍的推理成本降下来。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Nanyang Technological University and KlingAI Research, and its title is a thesis: States Before Pixels.

The task is text-to-video. The claim is that a model should first generate the state of the world in the scene, and only then render that state into pixels.

### Problem

Some background. Today's mainstream video generators work in the latent space of a VAE, a learned compressor that squeezes video into a compact code and decodes it back.

The catch is that a VAE is trained to reconstruct pixels, so it cares about local color and texture and largely ignores semantic structure. But a good video needs its objects, geometry and motion to stay consistent from start to finish.

### Prior work

The alternative is to generate in the representation space of a vision foundation model, self-supervised feature extractors like DINOv2 or V-JEPA. For images, earlier work showed that generating in these spaces converges faster than generating VAE latents.

Video representations are far higher-dimensional, though. So recent video attempts first compress the representations further, and only then generate.

There's a second problem. V-JEPA is trained for prediction and deliberately throws away pixel detail, so decoding high-quality frames straight from it is hard.

The authors ran a simple probe: pick one point in a frame and ask which locations look most similar in feature space. In this figure, V-JEPA groups patches by object, the VAE follows color and texture, and the compressed V-JEPA starts to look like the VAE.

Over longer clips it's sharper. Native V-JEPA tracks one object across frames, while the compressed version confuses it with similar-colored background. Compression throws away the very structure that made these features attractive.

### Key idea

So each space does what it's good at. Stage one generates a world state from the text, the scene's structure, semantics and motion, directly in native V-JEPA 2.1 representation space. Stage two works in VAE space and renders the visual detail, conditioned on that state and the text.

As an equation, the joint distribution factors in two: first the state, then the VAE latents given the state and the text. The method is called WorldFlow.

The second key choice is no compression in stage one. It models the high-dimensional native representation as is. The authors say that, to their knowledge, this is the first large-scale generative model on native video representations.

### Method

Here's the architecture. Both stages are diffusion transformers initialized from LTX-2.3, a twenty-two-billion-parameter video model, with text from a frozen Gemma 3 coming in through cross-attention.

Stage one targets the last-layer tokens of V-JEPA 2.1. The video keeps one frame in four and is halved in each spatial direction before encoding. Each token has one thousand six hundred sixty-four channels, with no pooling and no compression.

How big is that? A five-second 480p clip gives over five thousand state tokens, an effective dimension of nearly nine million. Standard flow matching, which learns to turn noise into data step by step, converges poorly at that scale.

The way in is geometry. The normalization inside V-JEPA 2.1 gives every token zero channel mean and an almost fixed length. So every token sits on a sphere, and all the information is in its direction.

Standard flow matching moves in a straight line from Gaussian noise to the data, which leaves the sphere. So the authors use Riemannian flow matching, which keeps the whole path on the sphere.

The other factor is what the network predicts: the clean data, called x-prediction, or the velocity, the direction of the next step, called v-prediction. Earlier work called JiT found that in high-dimensional Euclidean space, x-prediction is far more robust.

The authors cross the two factors, four combinations. In a toy experiment, a two-dimensional distribution is embedded on a sphere whose dimension rises from sixteen to one thousand twenty-four. In Euclidean space, v-prediction breaks down as the dimension grows. On the sphere the gap disappears, and v-prediction is the most consistent of the four.

v-prediction also has a practical edge. Sampling needs a velocity anyway, so predicting it directly avoids a conversion whose denominator goes to zero as the noise vanishes. So stage one uses Riemannian flow matching with v-prediction.

In training, noise is drawn uniformly on the sphere, and the path from data to noise is a geodesic, the shortest arc on the sphere. The network learns the velocity along that arc.

Stage two, the renderer, uses ordinary flow matching in VAE space. State tokens are linearly projected and joined with the noisy VAE tokens into one sequence for joint self-attention. Only the projection and self-attention layers are trained.

One more detail: condition noise augmentation. In training the renderer sees clean states encoded from real videos, but at inference it gets states generated by stage one, errors included. So training deliberately perturbs the states, teaching the renderer to tolerate imperfect inputs.

### Results

The setup: clips of seven sixty-eight by four forty-eight, five seconds, twenty-four frames per second. Training uses an internal, million-scale video corpus, with two thousand and forty-eight videos held out for validation.

The baseline is careful. Besides the released LTX-2.3, the authors continue training it on the same data for the same number of steps, a baseline they call CT. That rules out gains from extra training alone.

Two metrics. FVD measures how close generated videos are to real ones as a distribution, lower is better. VBench is a standard video benchmark that scores many separate dimensions.

Table 1. At the same hundred thousand steps, the CT baseline has an FVD of one hundred three point two five, and WorldFlow eighty-three point five seven. The released LTX-2.3 scores ninety-nine point three seven.

On subject consistency, background consistency and spatial relationship, WorldFlow is best, with spatial relationship up from eighty-four point zero three for CT to eighty-five point six six. But aesthetic and imaging quality are slightly below the released LTX-2.3: sixty-four point one two against sixty-four point eight two, and sixty-six point nine five against sixty-eight point one five.

Now this qualitative comparison. One prompt has a person lifting an orange bowl out of a blue bowl. According to the paper, the CT baseline's frames look plausible but drift from the structure the prompt asks for, while WorldFlow keeps the bowls' nesting order intact.

Table 2 compares other open models, with WorldFlow's stage one trained to a million steps. Its VBench total of eighty-four point five eight and semantic score of eighty-three point zero zero are the highest listed, against Wan, Open-Sora 2.0, HunyuanVideo and CogVideoX 1.5.

Two caveats. Its quality score of eighty-four point nine seven doesn't lead; Wan, HunyuanVideo and Open-Sora are all higher. And the other models' scores come from the official VBench leaderboard, not rerun by the authors under the same conditions.

### Comparison

The key ablation is this figure, training curves for all four combinations. Euclidean flow with v-prediction barely trains, and at a hundred thousand steps it's still clearly worse than the other three. Spherical flow with v-prediction has the lowest FVD at every checkpoint.

So the standard recipe doesn't work on native representations. Constraining the path to the sphere, or switching to x-prediction, each restores training, and spherical flow with v-prediction is best of the four.

Noise augmentation is in Table 4. On states encoded from real videos, augmentation nudges FVD up from fourteen point five nine to fifteen point one two. But on states generated by stage one, it brings FVD down from eighty-five point three six to eighty-three point five seven.

So is the renderer following the state, or improvising from the text? Table 5 measures DINO-feature similarity between the output and a reference clip from the full pipeline. Drop the text and similarity stays at zero point nine eight. Drop the state and it falls to zero point three six. Drop both and it's zero point zero seven. Structure comes mainly from the state; the text fills in detail.

That gives two side benefits. Fix the state and change only the rendering prompt, with no extra training, and you change style, material or color, for instance rendering a cat as a paper sculpture.

The other is multimodal output. With light adaptation, the renderer decodes the same state into depth, optical flow, segmentation, DensePose and body skeletons, aligned in space and time. Even in an almost completely dark scene, those structures still come out clearly.

My read is that the interesting part isn't the VBench score. It's separating what happens in a scene from what it looks like. The world state in the middle can be reused, to restyle a clip or produce a depth map, without regenerating the scene.

My read is that there's a missing comparison. The paper discusses concurrent work that compresses video representations before generating, but never compares generation quality against it directly. The case that compression loses semantics rests mainly on feature-similarity visualizations.

### Limitations

The main limitation the authors state is inference cost. The full pipeline takes about three times the sampling cost of the single-stage baseline, because stage two appends the state tokens and doubles the self-attention sequence length.

From the setup: the training data is internal, and the validation set shares the training caption distribution, so FVD mainly measures fit to that distribution.

Stage one is also sensitive to guidance. In Table 3, raising its guidance scale from three to four pushes FVD from eighty-three point four four to ninety-three point eight nine, while stage two barely moves.

### Future work

The authors' outlook is video generation as proposing, verifying and refining world states, and only then rendering pixels. Control could then act directly on a scene's geometry, semantics and dynamics.

My read is that this is close in spirit to world models, and a state generator might one day be used on its own for planning or simulation. The paper doesn't test that, though. For now it's a text-to-video method, and the threefold inference cost has to come down before it reaches a product.

That's today's Daily Frontier Papers. The paper is linked in the description.

