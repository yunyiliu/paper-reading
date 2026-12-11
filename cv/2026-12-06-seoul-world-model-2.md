# Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky

**暴雨落在首尔会淹成什么样**

- 论文 Paper: [arXiv 2612.05086](https://arxiv.org/abs/2612.05086)
- 单位 Affiliation: KAIST、NAVER AI Lab、NAVER LABS、首尔大学
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-06
- 视频 Videos: [YouTube 中文](https://youtu.be/eUmIZhQbBbw) · [YouTube English](https://youtu.be/ICR1199Mgyk) · [B站](https://www.bilibili.com/video/BV1ahCMzKEBc)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 KAIST 和 NAVER 的论文，叫 Seoul World Model 2，简称 SWM2，首尔世界模型的第二代。

论文第一张图里，用户在首尔的汉江边连着提问，附近有什么地标，在这看日落是什么样，体育场着火了，风会怎么吹烟。每个问题，它都先查城市数据，需要时做物理计算，再生成一段视频。

### 问题

先说世界模型，就是预测环境会怎样随着行动变化的模型。现在的视频模型画得很逼真，但画的往往是凭空想象的地方。

作者想要的，是扎根在一座真实大城市里的世界模型，画面要对得上这座城市的几何结构和外观，这样才能用在城市规划、灾害模拟、自动驾驶实验上。

但模拟一个假设场景，不只是渲染。你得先想清楚，这件事在这个地方意味着什么，再决定从哪里、从多高去看。比如洪水漫过一个街区，最好从空中看，一棵树倒在街上，要从地面看。

### 以前的方法

前作 SWM1 迈出了第一步。它检索真实的街景照片当参考，一段一段地生成视频，沿着你给的路线，在真实街道上开下去。

问题是，SWM1 更像一个城市渲染器，而不是模拟器。事件长什么样、相机怎么走，全靠用户自己写提示词、自己给路线，而且它只能在街面高度看城市。

作者总结了它做不到的四件事。一是地理依据，降雨会淹到哪，应该用真实的地形和建筑数据去推。二是场景可控，比如让一棵树在台风里倒下，往往生成不出来，作者认为是文字和参考照片打架，照片里是正常的街道。三是交互直观，用户应该能直接问哪里最怕地震。四是多尺度，洪水这种大范围事件，要能从空中看。

### 核心想法

这篇论文的核心想法，叫 simulation draft，模拟草稿。不再只用文字描述要发生的事，而是让一个 Agent 直接去改检索到的参考照片，把事件的位置、范围和进展画上去，周围的城市保持原样。

这样一来，文字和照片说的是同一件事。草稿只固定事件在几个时刻的样子，中间的动态，比如树怎么倒下去，交给视频世界模型去生成。

第二个想法，是从街面到天空。作者用稀疏的航拍全景图合成飞行视频，让同一个模型同时学街景和航拍，并把两种相机运动换算到同一个尺度，同一套相机控制在两个高度都能用。

### 方法

先看 Agent 这一侧。这张图是论文的南山暴雨例子，流程分五个模块，理解问题、地理定位、相机规划、画草稿、生成视频。

Agent 背后是一个大模型，每一步写一小段 Python 调用工具，看完结果再决定下一步。论文强调，大模型决定量什么、做什么，但用到的每个数值都由代码算出来。

地理定位这一步，从只检索图片，升级成多模态检索，加上地形高程、建筑记录、道路网络和地图属性。数据里有建筑的高度、层数和用途，还有哥白尼的数字高程模型。

南山这个例子，用户问每小时 100 毫米的暴雨落在南山会怎样。Agent 查地形，把比局部最低处高出不到 10 米的区域标成可能被淹，再数里面有多少栋楼。

它的回答是，可能被淹 2.01 平方公里，涉及 3483 栋建筑，其中 1757 栋有地下室，潜在损失 1.93 亿到 5.8 亿美元。不过图里写明，这是假设水深大约 0.7 米的上限估计。

然后，Agent 在全景图的连接图上，用 Dijkstra 最短路算法找相机路线，既要一直看得到事件，沿途又要有足够的参考照片。

接着画草稿。Agent 把算出来的受灾区域，按深度和相机位姿投影到每张参考照片上，当作编辑的引导。然后交给图像编辑模型去改，论文用的是 Gemini 3 Pro 和 Qwen-Image-2.1。

草稿只是几张静态图，所以 Agent 还要写一份结构化的 JSON 说明，分时间段写清楚事件怎么演变，比如水顺着坡往下流。

每张草稿都要检查，比如视角有没有偏、改动有没有越界，再让 Gemma 4 回答一组是非题。不合格就重画，问题出在上游，就回头改事件计划或相机路线。

再看世界模型这一侧。它建立在 Cosmos 3 上，作者微调的是 160 亿参数的 Cosmos3-Nano，用了 24 张 H100。

训练数据的主体，是一家本地地图服务商授权研究使用的 126 万张首尔全景图，包括街景，和带地理坐标的航拍图。

航拍图很稀疏，作者另外训练了一个插帧模型，按每一帧的相机位姿，借助深度把关键帧投影过去，补出中间画面，合成飞行视频。他们还用首尔市政府公开三维数据重建的城市模型来渲染，包括从空中降到地面的镜头。

最关键的一个设计，叫联合相机归一化。航拍每一步的移动，比街景大一个数量级以上。作者用对数函数换算位移，小步几乎不变，大步被压缩，再加一个离地高度的通道，告诉模型现在飞多高。

另外还有 GPS-band RoPE 这样的位置编码，告诉模型每张参考照片相对目标画面在哪里。最后蒸馏成一个 4 步出结果的学生模型，在一张 H100 上每秒生成 17 帧。

### 实验和效果

先看纯生成能力，在表 2。街景用 SWM1 的釜山和安娜堡两个基准，航拍是作者新建的 20 条轨迹。

在 teacher forcing 设置下，街景的 FVD 从 511.8 降到 372.15，降了百分之 27.3。FVD 衡量生成视频和真实视频的差距，越低越好。航拍的相机误差降了百分之 65.9。

航拍上，SWM2 的 FID 和 FVD 是所有对比模型里最好的。但航拍相机误差最低的是 Lyra 2.0，0.0556，比 SWM2 的 0.0853 低，而且 Lyra 2.0 用的是作者替它接上的同一批参考照片。

再看模拟能力。作者建了 66 个城市场景，从火灾、山体滑坡、地震、地面塌陷、台风，到天气、光照、植被的变化。打分主要靠模型，比如用 Gemma 4 判断事件有没有发生、像不像、能不能持续。

模拟成功率，从 SWM1 只用文字时的百分之 31.8，提高到 SWM2 同时用草稿和说明时的百分之 83.3。论文特别提到，这个世界模型从没在模拟视频上训练过。

消融在这张图的 c 部分。草稿和说明单独加任何一个，成功率都从接近零往上走，两个都加最高。两个都不加，原场景保留得最好，但事件根本不发生。

作者还去掉了检查和重画的反馈环，每张图只改一次，再让 Gemini 4 Argon 两两比较。七项指标上完整流程都更受偏好，差距最大的是场景保留，高出 27.3 个百分点。

世界模型的消融在表 3。去掉联合相机归一化，航拍 FVD 从 312 涨到 632.2，相机误差从 0.1576 涨到 0.2416，在几个变体里都是最差的。

### 和以前方法的对比

和其他视频模型的完整比较，在附录表 12。和开源模型比，SWM2 的模拟成功率最高，第二是 Cosmos 3 的图生视频，0.697。Wan-Edit 原场景保留得很好，但成功率只有 0.076。

闭源模型的结果更值得看。Gemini Omni 1.2 Flash 的成功率是 0.955，Luma Ray3.2 和 HappyHorse 1.1 都是 0.894，都比 SWM2 的 0.833 高。而且为了让它们发挥全部能力，作者把自己 Agent 做的草稿和说明也给了它们。

SWM2 赢在别处。原场景保留的 DINO 相似度，SWM2 是 0.631，三个闭源模型在 0.486 到 0.591 之间。运动保真度，SWM2 是 0.855，它们在 0.667 到 0.783 之间。

我的判断是，这组比较说明，SWM2 最有价值的部分在 Agent 这一层。Agent 做的草稿和说明，交给闭源视频模型，事件发生得更可靠，SWM2 自己的模型，则更守得住城市原貌和相机运动。

我的判断是，还有一点容易被忽略。SWM2 把底座从 SWM1 用的 20 亿参数 Cosmos-Predict 2.5，换成了 160 亿参数的 Cosmos3-Nano。附录表 15 里，换底座连同相应的相机输入，航拍相机误差就大约减半，所以相比 SWM1 的提升，有一部分来自更大的底座。

### 局限

作者自己列了三条局限。第一，基准测的是事件有没有画出来、城市有没有保住、前后是否连贯，但不能完全证明模拟结果在现实里真会发生。

排水能力、建筑状况、人的反应，都观察不全。太阳位置可以独立验证，但洪水范围、损失、坍塌过程很难验证准。

第二，街景照片和城市数据会过时。好在检索是在推理时做的，换上新数据，不用重新训练底座。

第三，车辆有时会突然出现或消失。部分原因是街景按距离采集，而不是按时间，采集车停下时，相邻两张照片可能隔了很久。

### 未来方向

作者提到的方向，一是用真实发生过的历史事件，或者成熟的物理仿真器来做基准，把物理上对不对，和看起来像不像分开评。二是在模拟视频很少的情况下，用强化学习提高场景的保真度。三是加入高精地图和车辆轨迹，改善车辆的连续性。

我的判断是，这篇最有意思的地方，是让 Agent 当世界模型的导演。大模型查数据、算物理、定机位、画草稿，视频模型只负责补出动态。这比指望一个视频模型从一句提示词里猜对一切，要靠谱得多。

我的判断是，门槛也很明显。126 万张首尔全景图是授权的研究数据，换一座城市就得有同等的数据。要真正用到城市规划或灾害决策上，还差物理验证这一步。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from KAIST and NAVER. It's called Seoul World Model 2, or SWM2, the second generation of a world model built on the real city of Seoul.

Here's what it does. In the paper's first figure, a user at the Han River in Mapo, Seoul, asks three questions in a row. What landmarks are nearby? What does the sunset look like from here, and where would solar panels go? And if the stadium caught fire, how would the wind move the smoke? For each one, the system checks city records, runs physical calculations where needed, and then generates a video.

### Problem

First, what's a world model? The paper's definition: a model that predicts how an environment changes in response to actions. Video generators can now render those predictions as realistic footage. But the places they show are often invented. They don't match any real location.

The authors want a world model anchored in a real metropolis, where the generated views match the city's actual geometry and appearance. That's what would make it useful for urban planning, disaster simulation, or autonomous driving experiments.

But simulating a hypothetical isn't just rendering. You first have to work out what the event means at that spot, and then where to watch it from, and at what height. The paper's example: a flood spreading across a district is best seen from above, while a tree falling onto a street is best seen from the ground.

### Prior work

The predecessor, SWM1, took the first step. It retrieves real street-view photos and uses them as references to generate video chunk by chunk, so you can drive along a camera path of your choice through real streets.

The catch is that SWM1 works as a city renderer more than a simulator. What the event looks like and where the camera goes are left entirely to the user's prompt and trajectory. And it only sees the city from street level.

The authors list four things SWM1 can't do. One, geospatial grounding: rain at ninety millimeters an hour should be worked out from real terrain and building data, not made up from text. Two, scenario control: ask for a tree on the left to fall in a typhoon, and it often just doesn't happen, probably because the text contradicts reference photos that show a normal street. Three, intuitive interaction: a user should be able to ask which parts of Seoul are most vulnerable to earthquakes, instead of writing camera paths. Four, multiple scales: a district-wide flood needs a view from the air.

### Key idea

The central idea is the simulation draft. Instead of describing the event only in words, an agent edits the retrieved reference photos themselves, painting in where the event is, how far it reaches, and how it progresses, while leaving the rest of the city untouched.

Now the text and the reference images say the same thing. The drafts pin down how the scene looks at a few moments, and the video world model fills in the motion between them, like the tree actually toppling over.

The second idea is going from street to sky. The authors synthesize flight videos from sparse aerial panoramas, train one model on both street and aerial footage, and rescale camera motion from both onto a shared scale, so the same camera controls work at both altitudes.

### Method

Start with the agent side. This figure is the paper's Namsan rainstorm example. The pipeline has five modules: understanding the query, geographic grounding, camera planning, drafting, and video generation.

Behind the agent is a language model that writes a short Python cell at each step to call tools, reads the output, and decides what to do next. The paper stresses that the model decides what to measure and what to do, but every value it uses is computed by code.

For grounding, the authors move from retrieving images only to multimodal retrieval, adding terrain elevation, building records, road networks and map attributes. The sources include building height, floors and use, and the Copernicus digital elevation model.

In the Namsan case, the user asks what happens if a hundred millimeters of rain an hour hits Namsan in Seoul. The agent looks up the terrain, marks everything less than ten meters above the local low ground as flood-prone, and counts the buildings inside.

Its answer: a flood-prone area of two point zero one square kilometers, three thousand four hundred eighty-three buildings at risk, one thousand seven hundred fifty-seven of them with basements, and a potential loss of one hundred ninety-three to five hundred eighty million dollars. The figure labels this an upper-bound estimate that assumes about zero point seven meters of water.

With the area defined, the agent searches the panorama graph with Dijkstra's shortest-path algorithm for a camera route that keeps the event in view and has enough reference photos along the way.

Then comes drafting. The agent projects the computed flood area into every reference photo using depth and camera pose, as a guide for editing. An image editing model then makes the change; the paper uses Gemini 3 Pro and Qwen-Image-2.1.

Drafts are just a few still frames, so the agent also writes a structured JSON caption that lays out, segment by segment, how the event unfolds, like water running downhill.

Every draft gets checked. Detectors look for viewpoint drift and edits that spill outside the allowed area, and Gemma 4 thirty-one B answers a set of yes or no questions. A failed draft gets redone, and if the problem is upstream, the agent revises the event plan or the camera route.

Now the world model side. It's built on Cosmos 3. The authors fine-tune the sixteen-billion-parameter Cosmos3-Nano on twenty-four H100 GPUs.

The core training data is one point two six million Seoul panoramas, street-level and georeferenced aerial, provided for research by a local map service.

Aerial panoramas are sparse, so the authors trained a separate interpolator that takes each in-between frame's camera pose, reprojects the keyframes into that view using depth, and fills in the frames between them to produce flight videos. They also render city models reconstructed from public 3D data from the Seoul Metropolitan Government, including shots that descend from the air down to the street.

The key design is joint camera normalization. Each step of aerial motion is more than ten times larger than a street-level step. The authors pass translation through a log-shaped function, which leaves small steps almost unchanged and compresses large ones, and add a height channel that tells the model how high it's flying.

There are also position encodings, such as GPS-band RoPE, that tell the model where each reference photo sits relative to the target view. Finally, they distill a four-step student model that generates seventeen frames per second on a single H100.

### Results

First, plain generation, in Table 2. Street level uses SWM1's Busan and Ann Arbor benchmarks, and aerial uses twenty new trajectories the authors built.

Under the teacher-forcing setting, street-level FVD drops from five hundred eleven point eight to three hundred seventy-two point one five, a twenty-seven point three percent cut. FVD measures how far generated video is from real video, lower is better. Aerial camera error drops by sixty-five point nine percent.

In the air, SWM2 has the best FID and FVD of all the compared models. But to be clear, the lowest aerial camera error belongs to Lyra 2.0, at zero point zero five five six, below SWM2's zero point zero eight five three. And Lyra 2.0 was given the same retrieved reference photos by the authors.

Next, simulation. The authors built sixty-six city scenarios, from fires, landslides, earthquakes, sinkholes and typhoons to changes in weather, lighting and vegetation. Scoring relies mostly on models, for example Gemma 4 judging whether the event happens, looks plausible, and persists.

Simulation success rises from thirty-one point eight percent for SWM1 with text only, to eighty-three point three percent for SWM2 with both drafts and captions. The paper points out that the world model was never trained on simulation videos.

The ablation is in panel c of this figure. For both SWM1 and SWM2, adding either the draft or the caption lifts success from near zero, and using both is best. With neither, the original scene is preserved best, but the requested event never happens.

The authors also removed the check-and-redo feedback loop, editing each image once, and had Gemini 4 Argon compare the pairs. The full workflow was preferred on all seven criteria, with the biggest gap in scene preservation, twenty-seven point three percentage points.

The world model ablations are in Table 3. Without joint camera normalization, aerial FVD jumps from three hundred twelve to six hundred thirty-two point two, and camera error rises from zero point one five seven six to zero point two four one six, the worst of the variants on both.

### Comparison

The full comparison with other video models is in appendix Table 12. Against the open models, SWM2 has the highest simulation success, with Cosmos 3 image-to-video second at zero point six nine seven. Wan-Edit preserves the scene very well, but its success rate is just zero point zero seven six. It barely makes the event happen.

The closed models are the more telling result. Gemini Omni 1.2 Flash reaches a success rate of zero point nine five five, and Luma Ray3.2 and HappyHorse 1.1 both reach zero point eight nine four, all above SWM2's zero point eight three three. And to show them at full capability, the authors fed them the agent-built drafts and detailed captions.

SWM2 wins elsewhere. On scene preservation by DINO similarity, SWM2 scores zero point six three one, while the three closed models range from zero point four eight six to zero point five nine one. On motion fidelity, SWM2 scores zero point eight five five, against zero point six six seven to zero point seven eight three.

My read is that this comparison shows where SWM2's real value sits, in the agent layer. Hand the agent's drafts and captions to a closed video model and the event shows up more reliably, while SWM2's own model holds on to the real city and the camera motion better.

My read is also that one detail is easy to miss. SWM2 switched base models, from the two-billion-parameter Cosmos-Predict 2.5 used by SWM1 to the sixteen-billion-parameter Cosmos3-Nano. In appendix Table 15, the switch, together with its camera inputs, roughly halves aerial camera error on its own, so part of the gain over SWM1 comes from the bigger backbone.

### Limitations

The authors list three limitations. First, the benchmarks check whether the event is shown, the city is preserved, and the video stays consistent, but they can't fully establish that the simulated outcome would actually happen.

Drainage capacity, structural condition and human responses are only partly observed. Sun position can be checked independently, but flood extent, damage and collapse dynamics are hard to validate.

Second, street photos and city records go stale as buildings and roads change. The upside is that retrieval happens at inference time, so new data can be swapped in without retraining the backbone.

Third, vehicles sometimes pop in or vanish. Part of the reason is that street views are captured by distance rather than time, so when the capture vehicle slows or stops, neighboring photos can be far apart in time.

### Future work

First, the authors suggest benchmarks built on real historical events or established physics simulators, to separate physical validity from visual plausibility. Second, reinforcement learning to improve scenario fidelity when simulation videos are scarce. Third, conditioning on high-definition maps and vehicle trajectories to make vehicles more continuous.

My read is that the most interesting move here is making the agent the director of the world model. The language model looks up data, does the physics, picks the shots and draws the drafts, and the video model only fills in the motion. That split is far more dependable than hoping a video model guesses everything right from one prompt.

My read is that the barrier is also clear. The one point two six million Seoul panoramas are licensed research data from a map provider, and another city would need the same. And before this informs real planning or disaster decisions, it still needs the physical validation the authors themselves call for.

That's today's Daily Frontier Papers. The paper is linked in the description.

