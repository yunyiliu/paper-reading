# Omni-Agent: Harnessing Agents for Any Modality

**打开文件不等于看懂**

- 论文 Paper: [arXiv 2612.35524](https://arxiv.org/abs/2612.35524)
- 单位 Affiliation: 牛津大学、新加坡国立大学
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-26
- 视频 Videos: [YouTube 中文](https://youtu.be/iCFwZ32TmHQ) · [YouTube English](https://youtu.be/o3BwSaMXLCc) · [B站](https://www.bilibili.com/video/BV1AeSEziEoA)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇牛津大学和新加坡国立大学的论文，名字叫 Omni-Agent，副标题是，用 Agent 驾驭任何模态。

它想解决的问题是，不重新训练，怎么让一个现成的大模型读懂各种文件，不光是图片、音频、视频，还有医学影像、生理信号、地震波、雷达这些专业数据。

### 问题

先看论文开头这个例子。一段两分钟的立体声农场录音，问四个问题，有几个声道，哪种动物叫得最多，公鸡什么时候打鸣，这种动物第一声和最后一声隔了多少秒。

直接把文件交给 GPT-5.5，它说读不了，四问全错。给它配上 Python 和文件工具，它答对了声道数和公鸡的时间，但把叫得最多的羊当成了牛，后面的时间差也跟着错了。

作者的说法是，打开一个文件，和看懂它的内容，是两种不同的能力。

难点有三个。第一，格式是长尾的，字节顺序、时间基准、单位猜错了，照样能得到一串看似合理的数字。第二，识别声音事件、数说话人、在长视频里找时刻，需要专门的感知能力，通用代码给不了。第三，错误是静默的，读错了不报错，一路传到最终答案。

### 以前的方法

以前主要有两条路。第一条是全模态大模型，直接扩展模型本身能接收的输入，比如图像、音频、视频。

问题是，作者整理了一份 126 种模态的图谱，全模态模型原生能接收的只有 15 种。而且像表 2 里的 ImageBind、OneLLM，每多支持一种模态，就要多训练一个编码器或者分词器。

第二条路是不改模型，给它配工具，比如 Claude Code、Codex 这类编程 Agent。它们几乎什么文件都能打开，但就像刚才的例子，打开不等于看懂。

### 核心想法

这篇论文的核心观察是一句话，模态是开放的，但承载模态的数据形态是封闭的。

作者把一个文件分成三层来描述。模态，是测的是什么、怎么测，比如心电图、地震波。形态，是数据的轴结构，比如时间乘通道的数值序列。格式，是字节怎么排，比如 EDF、MP4。

模态会随着新仪器不断增加，格式有上千种，但形态只有 11 种，而且同一种形态，会在好几个学科里反复出现。

所以，感知工具挂在形态上，而不是挂在模态上。一个新模态进来，自动继承所属形态的全部工具，额外只需要一个解码器，这个大模型可以在运行时自己写。

### 方法

整体架构在这张图里。Omni-Agent 是一个开源的 Agent harness，也就是包在模型外面的那层框架，模型本身不改。它加了两层，Sense 负责感知，Mind 负责核验答案。

Sense 有四组工具。第一组是结构卡片和解码验证，每轮开始，先从字节识别每个文件，把它声明的采样率、数组形状、单位这些信息做成一张卡片。

文件没写这些信息，就要估计，并且在字节上验证。比如这个没有文件头的高程数据，系统把数据类型、字节顺序、通道数的组合都解一遍，算每种解法的粗糙度。真实信号是平滑变化的，解错了，相邻数值就会乱跳。

正确的解法，粗糙度比第二名低 19.8 倍，超过 2.5 倍的门槛，验证通过。解出来的最高点，正好落在珠穆朗玛峰上。

第二组是信号引擎。很长的序列不塞进上下文，放在一个句柄后面，模型通过包络、频谱、峰值去查询。包络把任意长度的记录压成 300 段，保留每段的极值，一小时记录里的单点瞬变也看得到。

第三组是从粗到细。先给总览，比如视频帧拼图、波形加频谱图，模型决定看哪里，再放大取原始分辨率。论文强调，总览只用来定位，数数、找时刻、认身份，都要放大后的证据。

第四组是感知专家，包装了声音事件检测、说话人数估计、文字识别和物体跟踪的现成模型。结果只当作假设，模型还要在频谱图、视频帧上，或者亲自听一遍去确认。

再说 Mind。作者的观察是，感知错误在同一条推理轨迹里是一致的，一旦认定那是牛叫，再让它反思，它只会重复这个前提。

所以 Mind 在主 Agent 之外再开两个副本，各自用全新的上下文独立做题。主 Agent 交答案时，逐个子问题比对，数字在单位换算后相差 2% 以内，算一致。

只有出现分歧的子问题，才交给一个裁判。裁判看所有答案和每条轨迹跑过的代码，找出读法在哪里分叉，然后回到文件上重新测量。没有分歧的部分不动。

这张图是一次真实运行。一个胸部 CT，问肿瘤在哪侧肺、延伸多长。主 Agent 说左肺，两个副本都说右肺。裁判把影像转到病人坐标系，判定是左肺，推翻了二比一的多数，长度约 15 毫米，论文说两个值都和专家标注一致。

裁判只在有分歧时才启动，默认情况下，裁判就是主干模型自己。实验里只有 GPT-5.4-mini 例外，用了更强的 GPT-5.5 当裁判。

### 实验和效果

评测用的是作者自建的基准 OmniSense-Bench，238 个任务，999 个计分项，106 种文件扩展名，其中 150 个是测试任务。

它把感知和答题分开打分，还有一个难题档，每题至少两个计分项必须真正看懂内容，靠元数据和简单统计答不出来。

主干模型有十个，三个 GPT，GPT-5.4-mini、GPT-5.5 和 GPT-6.2-sol，还有七个开源权重模型，从 9B 到 552B 参数，包括 DeepSeek、Qwen、GLM 和 Gemma。

每个主干上比较四种系统，原生模型，只配通用工具的 Agent，加 Sense 的 Omni-Agent，以及 Sense 加 Mind 的完整版。

先看表 4。原生模型大多连文件都打不开，最强的也只支持 36% 到 38% 的任务。

配上通用工具，GPT 系列都能打开九成以上的任务，但看懂内容还是瓶颈。GPT-5.5 的感知准确率，在合成任务上是 99.4%，到难题档掉到 76.4%。

用上 Omni-Agent，GPT-5.5 难题档的感知提高 12.1 个百分点，答题提高 20.8 个百分点。论文报告，大部分提升来自 Sense，token 成本和只配工具时差不多。

最小的 GPT-5.4-mini 提升最大，难题档答题准确率从 15.6% 涨到 58.3%，将近原来的四倍。

十个主干模型上，难题档感知和总体答题准确率全部提高，平均比只配工具的 Agent 高 10.1 和 8.8 个百分点。

开源的 DeepSeek-V4.1-Flash 用上 Omni-Agent，难题档感知 82.3%，答题 78.1%，超过了只配工具的 GPT-5.5，后者是 76.4% 和 66.7%。

按模态看，提升最大的是需要真正去看、去听的内容。用 GPT-5.4-mini，视频从 47% 涨到 75%，音频从 56% 涨到 86%。

单看 Mind，裁判被调用的比例，GPT-5.4-mini 是 87%，GPT-6.2-sol 只有 15%。用 GPT-5.4-mini 时，核验改对了 422 个计分项，改错了 11 个。

作者还对比了简单投票。同样用 GPT-5.4-mini，跑三次按多数投票，感知准确率只从 0.63 升到 0.66，Omni-Agent 是 0.82，不过 token 也从大约 11 万涨到 44 万。作者的解释是，小模型的错误高度相关，投票推翻不了，而裁判会回到文件上重新测量。

### 和以前方法的对比

最受关注的是和 Claude Code 搭配 Claude Opus 5 的比较。用 GPT-6.2-sol 时，Omni-Agent 难题档感知是 96.9%，Claude Code 是 84.4%，高 12.5 个百分点，输入 token 是 14.7 万对 42 万。

但要看全表。在全部任务上，GPT-6.2-sol 版的总体答题准确率是 95.4%，Claude Code 是 94.0%，只差 1.4 个百分点，GPT-5.5 版是 90.6%，还低于 Claude Code。领先主要集中在难题档。

和自洽投票、多智能体辩论相比，论文强调的区别是，那些方法只在已有的证据上做决定，Mind 是用分歧触发一次新的测量。

我的判断是，摘要里 GPT-6.2-sol 那个 98.1% 的感知准确率，不能算在框架头上，因为只配通用工具的 GPT-6.2-sol，总体感知也是 98.1%。

我的判断是，这篇最有意思的地方，是把分歧当成重新测量的信号，而不是去投票，这个思路可以搬到很多 Agent 场景里。

### 局限

论文没有专门的局限章节，下面几点来自它自己写明的设置和数字。第一，基准是作者自建的，88 个开发任务在搭建系统时用过，测试任务虽然事先冻结，但论文只在这一个基准上做了评测。

第二是成本。难题档用 GPT-5.5 时，Mind 每个任务的输入 token 中位数是 123 万。作者建议，强模型默认只用 Sense，小模型或者出错代价高时再加 Mind。

第三，GPT-5.4-mini 那组最亮眼的提升，裁判用的是更强的 GPT-5.5。开源模型的裁判是自己，Mind 在难题档感知上只多了 4.2 个百分点。

第四，不是每个模型都涨。GLM-4.6V 只加 Sense 时，总体答题准确率从 16.0% 降到 11.8%。另外，Claude Code 的限制是每题 25 分钟，Omni-Agent 是 40 步，预算口径不一样。

### 未来方向

作者在结论里提了两个方向，一是把交叉核验蒸馏到更少的 token 里，二是把 Sense 扩展到流式输入。论文说，基准的全部任务连同输入、运行器和评分脚本一起发布，用于非商业研究。

我的判断是，最值得借鉴的是按数据形态挂工具。它把支持新模态的成本，从训练一个编码器，降到写一个解码器，对医疗、工业、科研这些专业数据多的领域很实用。

我的判断是，也要看到，优势是在作者自建的 150 个测试任务上测出来的，和 Claude Code 的比较也只是一种设置。等其他团队在独立基准上复现，结论才更扎实。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Oxford and the National University of Singapore. It's called Omni-Agent, harnessing agents for any modality.

The question: can an off-the-shelf language model, with no extra training, make sense of almost any file you hand it? Not just images, audio and video, but medical volumes, physiological signals, seismograms and radar.

### Problem

Start with the example on page two. A two-minute stereo farm recording, and four questions. How many channels? Which animal calls most often? When does the rooster crow? And how many seconds separate that animal's first and last calls?

Hand the file straight to GPT-5.5 and it says it can't read it, so all four fail. Give it Python and file tools, and it gets the channel count and the rooster right, but mistakes the most frequent caller, a sheep, for a cow, and the time gap goes wrong with it.

The authors put it this way: opening a file and perceiving what's in it are two different abilities.

There are three reasons this is hard. First, formats are long-tailed, and a wrong guess about byte order, time base or units still produces plausible numbers. Second, recognizing sound events, counting speakers, or finding a moment in a long video takes real perception that generic code doesn't supply. Third, the errors are silent, so a misreading flows straight into the final answer.

### Prior work

There have been two main approaches. The first is omni-modal foundation models, which widen what the model itself can take in: images, audio, video.

The catch is scale. The authors compile an atlas of a hundred and twenty-six modalities, and native omni-modal models ingest only fifteen. And for systems in Table 2 like ImageBind or OneLLM, every new modality means training another encoder or tokenizer.

The second approach leaves the model alone and gives it tools, like the coding agents Claude Code and Codex. They can open almost anything, but as the farm example shows, opening isn't understanding.

### Key idea

The paper's core observation fits in one sentence. Modalities are an open set, but the data forms that carry them are a closed set.

They describe a file at three levels. The modality is what's measured and how, like an electrocardiogram or a seismogram. The form is the axis structure of the data, like a numeric series of time by channel. And the format is the byte layout, like EDF or MP4.

Modalities keep growing with every new instrument, and formats number in the thousands, but there are only eleven forms, and the same form shows up again and again across disciplines.

So the perception tools attach to forms, not modalities. A new modality inherits every tool of its form, and the only extra piece is a decoder, which the language model can write at run time.

### Method

Here's the architecture. Omni-Agent is an open-source agent harness, the scaffolding around the model, and the model itself is unchanged. It adds two layers: Sense, for perception, and Mind, which checks the answer.

Sense has four groups of tools. The first is structure cards and verified decoding: at the start of each turn, it identifies every file from its bytes and writes a card with what the file declares, like sampling rates, array shapes and units.

When the file doesn't declare those things, they're estimated and then tested on the bytes. For this headerless elevation file, the system decodes every combination of data type, byte order and channel count, and scores how rough each result is. Real signals vary smoothly, so a wrong decoding shows up as big jumps between neighboring values.

The right decoding comes out nineteen point eight times smoother than the runner-up, clearing the threshold of two point five. And the highest point it decodes lands on Mount Everest.

The second group is a signal engine. Long series stay out of the context, behind a handle, and the model queries them through envelopes, spectra and peaks. The envelope compresses any record into three hundred bins and keeps each bin's extremes, so a one-sample spike stays visible in an hour-long recording.

The third group is coarse-to-fine perception. The model gets an overview, like a mosaic of video frames or a waveform with its spectrogram, picks where to look, and zooms in at full resolution. The paper is strict: overviews are only for locating things, and counts, moments and identities need evidence from the zoom.

The fourth group wraps existing expert models for sound events, speaker counting, text recognition and object tracking. Their outputs are treated as hypotheses, which the model confirms on the spectrogram, on the frames, or by listening.

Now Mind. The authors' observation is that perception errors are consistent within a trajectory. Once an agent has decided a call came from a cow, asking it to reflect just repeats the premise.

So Mind runs two replicas alongside the main agent, each solving the task independently in a fresh context. When the main agent submits, answers are compared sub-question by sub-question, and numbers match if they're within two percent after unit conversion.

Only disputed sub-questions go to a judge. The judge sees every answer and the code each trajectory ran, finds where the readings split, and settles it by measuring the files again. Everything else stays as is.

Here's a recorded run on a chest CT. Which lung holds the tumor, and how far does it extend? The main agent says left, both replicas say right. The judge reorients the volume into patient coordinates, finds the left lung, overruling a two-to-one majority, and puts the extent at about fifteen millimeters. The paper says both values match the expert annotation.

The judge only runs when there's a dispute, and by default it's the backbone itself. The one exception in the experiments is GPT-5.4-mini, which uses the stronger GPT-5.5 as its judge.

### Results

The evaluation uses the authors' own benchmark, OmniSense-Bench: two hundred and thirty-eight tasks, nine hundred and ninety-nine scored items, a hundred and six file extensions, with a hundred and fifty test tasks.

It scores perception and answers separately, and it has a hard tier, where each task has at least two items that need real content perception, beyond what metadata or simple statistics can tell you.

There are ten backbones. Three GPT models, GPT-5.4-mini, GPT-5.5 and GPT-6.2-sol, plus seven open-weight models from nine billion to five hundred and fifty-two billion parameters, from DeepSeek, Qwen, GLM and Gemma.

On each backbone they compare four systems: the native model, an agent with generic tools only, Omni-Agent with Sense, and the full version with Sense and Mind.

First, Table 4. Native models mostly can't even open the files. The strongest support only thirty-six to thirty-eight percent of tasks.

With generic tools, every GPT backbone opens more than ninety percent of tasks, but understanding content is still the bottleneck. GPT-5.5's perception accuracy is ninety-nine point four percent on synthetic tasks and seventy-six point four on the hard tier.

With Omni-Agent, GPT-5.5 gains twelve point one points in hard-tier perception and twenty point eight in hard-tier answers. The paper reports that Sense delivers most of that, at almost the same token cost as tools alone.

The smallest model, GPT-5.4-mini, gains the most: hard-tier answer accuracy goes from fifteen point six to fifty-eight point three percent, nearly four times higher.

Across all ten backbones, hard-tier perception and overall answer accuracy go up every time, on average by ten point one and eight point eight points over the tools-only agent.

The open-weight DeepSeek-V4.1-Flash with Omni-Agent reaches eighty-two point three percent in hard-tier perception and seventy-eight point one in hard-tier answers, beating the tools-only GPT-5.5 agent at seventy-six point four and sixty-six point seven.

By modality, the biggest gains come where content has to be seen or heard. With GPT-5.4-mini, video goes from forty-seven to seventy-five percent, and audio from fifty-six to eighty-six.

On Mind alone, the judge is called in eighty-seven percent of cases with GPT-5.4-mini, and just fifteen percent with GPT-6.2-sol. With GPT-5.4-mini, the cross-check fixes four hundred and twenty-two scored items and breaks eleven.

They also compare against plain voting. With GPT-5.4-mini, three runs and a majority vote lift perception accuracy only from zero point six three to zero point six six, while Omni-Agent reaches zero point eight two, though tokens rise from about a hundred and ten thousand to four hundred and forty thousand. The authors' explanation is that a small model's errors are strongly correlated, so voting can't overturn them, while the judge goes back and measures the file.

### Comparison

The comparison that will get the most attention is against Claude Code running Claude Opus 5. With GPT-6.2-sol, Omni-Agent scores ninety-six point nine percent in hard-tier perception against Claude Code's eighty-four point four, a twelve point five point lead, using a hundred and forty-seven thousand input tokens versus four hundred and twenty thousand.

But read the full table. Across all tasks, the GPT-6.2-sol version scores ninety-five point four percent in overall answers against Claude Code's ninety-four point zero, just one point four apart, and the GPT-5.5 version, at ninety point six, is below Claude Code. The lead is concentrated in the hard tier.

Compared with self-consistency and multi-agent debate, the paper's point is that those methods decide on evidence already collected, while Mind uses disagreement to trigger a new measurement.

My read is that the ninety-eight point one percent perception figure for GPT-6.2-sol in the abstract shouldn't be credited to the harness, because GPT-6.2-sol with generic tools alone also scores ninety-eight point one overall.

My read is that the most interesting move here is treating disagreement as a reason to measure again rather than to vote, and that idea could carry over to a lot of agent settings.

### Limitations

The paper has no dedicated limitations section, so these points come from its own stated setup and numbers. First, the authors built the benchmark, its eighty-eight development tasks were used while building the system, and although the test tasks were frozen in advance, it's the only benchmark the paper evaluates on.

Second, cost. On the hard tier with GPT-5.5, Mind's median is one point two three million input tokens per task. The authors recommend Sense by default for strong backbones, adding Mind for smaller ones or when errors are costly.

Third, the most striking gains, on GPT-5.4-mini, use the stronger GPT-5.5 as judge. On the open-weight models, which judge themselves, Mind adds only four point two points in hard-tier perception.

Fourth, not every model improves. GLM-4.6V with Sense alone drops in overall answers from sixteen point zero to eleven point eight percent. Also, Claude Code had a twenty-five-minute limit per task while Omni-Agent had forty steps, so the budgets aren't measured the same way.

### Future work

In the conclusion, the authors name two directions: distilling the cross-check into fewer tokens, and extending Sense to streaming inputs. The paper says all benchmark tasks are released with their inputs, runner and scorer for non-commercial research.

My read is that the idea worth borrowing is attaching tools to data forms. It turns the cost of a new modality from training an encoder into writing a decoder, which matters in fields like medicine, industry and science that are full of specialist data.

My read is also that the advantage was measured on the authors' own hundred and fifty test tasks, and the Claude Code comparison is a single setup. Independent replication on someone else's benchmark would make the case much stronger.

That's today's Daily Frontier Papers. The paper is linked in the description.

