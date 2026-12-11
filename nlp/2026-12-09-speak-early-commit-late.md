# Speak Early, Commit Late: An Anchor–Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model

**语音AI边想边说答案晚点再给**

- 论文 Paper: [arXiv 2612.12517](https://arxiv.org/abs/2612.12517)
- 单位 Affiliation: Adventists AI · 浙江大学 · 弗吉尼亚大学 · 悉尼大学
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-09
- 视频 Videos: [YouTube 中文](https://youtu.be/YOaR9Ls-IKs) · [YouTube English](https://youtu.be/NzqqmteKWZY) · [B站](https://www.bilibili.com/video/BV1i3CizXEQo)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 Adventists AI 和浙江大学等单位的论文，题目叫 Speak Early, Commit Late，意思是早点开口，晚点下结论。它是语音模型 Sophon-Realtime v2 的技术报告。

它要解决的是语音助手的一个老矛盾，用户希望一秒之内就听到回应，可是难一点的问题，模型需要想好几秒。

### 问题

先看这个矛盾有多真实。现在的语音系统一般二选一。一种是马上回答，快，但错得多。论文里，同一个模型直接回答一套口语推理题，准确率只有 52.7%，作者说这已经接近瞎猜。

另一种是先想再说，用户就得在沉默里干等。同一个模型先想完再开口，准确率能到 98.1%，但用户要等 5.58 秒才听到第一声。

语音还有一个特有的麻烦，话一出口就收不回来。文字回答可以悄悄改掉，说出去的错答案，只能当着用户的面改口。

### 以前的方法

边想边说，已经有不少人在做。比如 Mind-Paced Speaking，让共享权重的两个“大脑”轮流推理和说话，StepAudio 3 Realtime 让同一个模型同时跑两路。

和这篇最接近的是一个叫 CATT 的方法，它会拦掉开头就给出答案的句子。作者在自己的系统上试了这条规则，600 道题上结果几乎没变，96.5 对 96.3。

作者说，他们的调度和前人是同一类，新东西是一条明确的下结论规则，它的效果在用户听到的声音上测，权重也开源。

### 核心想法

核心想法来自电视直播。新闻主播在台上不能停下来查资料，节目不能冷场，数字和结论又必须对。所以主播耳机里有一个执行制片人，简称 EP，在后台核实事实、算数字。

主播先用已经知道的内容撑场，比如交代背景、复述问题、说明正在核实什么，等 EP 把数字或结论递过来，才把它说出口。

论文把这套分工放进了一个模型里，叫做早点开口，晚点下结论。主播可以随便说话，但在 EP 推理出来之前，不许说出判断，也不许说出数字。

### 方法

先看系统长什么样。一个 27B 的音频语言模型，直接听用户的音频，中间没有语音识别。它同时扮演三个角色，判断用户说完没有的轮次判断，在后台推理的 EP，还有负责说话的主播。

三个角色其实是同一套权重，只是用了不同的提示词。再加一个 2B 的语音合成模型，总共 29B，放在一张 80GB 的 GPU 上。

这张图是一次回复的时间线。用户一停顿，EP 就开始推理，主播的第一句也同时准备。之后主播一句一句往下说，每句之前都先看看 EP 推理到了哪里。

有一个细节很关键，EP 在用户停顿 0.2 秒后就开始投机地推理，如果用户接着说，就把这段推理扔掉。作者在附录里提到，如果等轮次确定了才开始推理，会掉 7 到 9 个点，用户的停顿，就是 EP 的抢跑时间。

第二个机制叫节奏控制，英文是 pacing。大模型写一句十个词的话，用不了一秒，语音念出来却要三四秒。放任不管的话，EP 还没怎么开始想，主播就已经把话说完了。

所以只有当排队等着念的语音不到 1.2 秒时，才让主播写下一句。这样主播大部分时间是空闲的，GPU 的算力就留给了 EP。

这很实际，因为两个角色共用一张卡，并发越多 EP 越慢，一路回复时每秒 49 个 token，三十二路时只有 17 个。

第三个机制就是下结论规则，论文叫 commitment policy。推理还没完成的时候，一句话如果以“是”、“不是”、“成立”这类判断开头，或者里面带数字，就先不念。

主播会先用自己的话拖一下时间，最多两次，然后最多再等 3 秒，用那时已经到达的推理重写这句话。主播想结束回复时，也必须等推理完成，最多等 8 秒。

训练上，难点是配合。只做过听力和对话训练的模型当主播，难题上有 14% 会在第一句就抛出结论。

他们的办法是逐句的老师演示。把一段录好的推理，按每秒 35 到 51 个 token 的速度放出来，老师每写一句，只能看到问题、已经到达的推理和已经说过的话。这个老师就是基座模型自己。

这样训练之后，主播在难题第一句就抛结论的比例，从 14% 降到了 3%。

EP 则被训练得更简洁。每道题采样八段推理，在 400 个 token 以内答对才有奖励，越短奖励越多。两轮之后，推理长度的中位数从 313 个 token 降到 214 个。作者发现，第三轮再压缩就开始掉准确率，于是停在了两轮。

### 实验和效果

评测很严格。问题音频按真实速度播放，系统自己决定什么时候开口。回复录音用 Whisper 转成文字，再由 GPT-4.1 严格判分，没有明确答案或者前后矛盾，都算错。

主要基准是 Big Bench Audio，1000 道口语推理题，分四类，形式谬误、方向导航、数数，还有判断谁在说谎。

最关键的是这张对照表。同一套权重、同一张 GPU、同样的 1000 道题，作者比较了五种用法。

直接回答，准确率 52.7%。先想再说，98.1%，但第一声要等 5.58 秒。只边想边说、没有下结论规则，是 83.1%，而且 11.6% 的回复中途改了口。

加上下结论规则的完整系统，准确率 97.6%，改口降到 2.2%，第一次说出的答案正确率从 81.2% 升到 97.0%。代价是第一声晚了 0.34 秒，在 1.22 秒左右。

逐题配对来看，完整系统比没有规则的版本多答对 159 道，少答对 14 道，净提升 14.5 个点。

如果只拦住最后那句结论，不拦判断词和数字，准确率是 94.7%。把判断词和数字也拦住，又多了 2.9 个点，改口率减半。

分题型看，规则对开头容易直接给判断或数字的题帮助最大，数数题加了 23.6 个点，导航题加了 20.8 个点，判断谁在说谎这一类只加了 1.6，不显著。

跨基准的结果在表 1。和直接回答相比，VoiceBench 的 BBH 从 68.0 升到 88.5，MMSU 从 59.2 升到 82.3。

再和闭源系统比。发布的 29B 版本在 Artificial Analysis 的 Big Bench Audio 排行榜上对应 97.1%，高于榜上所有 OpenAI 实时语音模型，离第一名差 2.1 个点。不过这个分数是作者自己按榜单规程测的，不是榜单官方测的。

论文还总结了几条工程教训。第一条，节奏控制必须把已经写好、还没念出来的文字算进去。第一版没算，主播几乎从没被拦住。改对之后，回复短了四分之一，答案提前 1.9 秒说出来，准确率不变。

第二条，不能让语音模型断粮。有一个候选版本在等 EP 时没有关掉语音合成，40% 的回复丢了最后那句“所以答案是”。说出来的准确率掉到 60% 到 71%，文字本身却有 96% 到 98% 是对的。

第三条对做微调的人有用。训练样本里答案和推理如果互相矛盾，主播就会学会不听 EP，准确率掉到 79% 到 85%，让两者一致后，恢复到 96%。

### 和以前方法的对比

和直接回答比，这个结构的价值集中在需要推理的题上。作者的总结是，答案越需要推理、越能放到回复后面再说，收益就越大，多步逻辑、数数和考试题能涨 20 到 50 个点。

和先想再说比，完整系统的准确率几乎一样，97.6 对 98.1，差距不显著，而用户 1.2 秒就能听到声音，不用等 5.6 秒。

但作者也写得很清楚，它并没有更早说出答案。先想再说在 5.6 秒给出答案，完整系统要到 12.5 秒，因为 EP 想完以后，主播还在把推理过程讲一遍。用户更喜欢哪一种，还需要做听感研究。

我的判断是，这篇最值得借鉴的不是架构，边想边说前人已经做过，而是它把什么时候可以下结论单独拎了出来，用改口率和第一次答案的正确率去量，而且量的是用户真正听到的声音。

我的判断是，也要看到，下结论规则本质上是一组手写规则，只覆盖英文和中文的判断词和数字，说到底，是用更长的回复换来了准确率。

### 局限

作者列的局限不少。第一，所有收益都是在公开的英文基准上测的，答案是名字、操作或者推荐的问题，规则能不能迁移过去，还不知道。

第二，书面格式的指令遵循变差，IFEval 掉了 16.8 个点，因为逐句为说话写的回复，保不住全小写、JSON 这类格式。

第三，对简短的事实问答几乎没帮助。SD-QA 只涨了 3 个点，而先想再说能涨 20 个点。原因是答案是个名字，主播第一句就说了，而规则只拦判断和数字，不拦名字。

另外，修正后的节奏控制只在 200 道题上测过，判分依赖的大模型裁判和语音识别，误差没有单独估计，也还没有做用户听感研究。

### 未来方向

作者计划让模型自己学会什么时候下结论，并扩展到名字这类实体，用用户最终听到的答案同时奖励主播和 EP，再给每个角色一个独立的小 adapter，共享同一个主干。

权重、服务代码和评测脚本，都以 Apache-2.0 协议开源。

论文认为，这个结构最适合语音 Agent 一边聊一边算的场景，比如报价、核对资格规则、比较选项，对闲聊和一个词就能答的问题，帮助不大。

我的判断是，接下来真正值得看的，是这套规则在中文和真实用户对话里的表现，以及用户能不能接受这种更长、边想边讲的回复，这一点论文自己也还没有回答。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Adventists AI with Zhejiang University and others, and it's called Speak Early, Commit Late. It's the technical report for a voice model named Sophon-Realtime v2.

The problem it tackles is an old one for voice assistants. People expect a reply within a second, but a hard question needs several seconds of thinking.

### Problem

Here's how real that tension is. Voice systems today usually pick one side. Some answer right away, which is fast but often wrong. In this paper, the same model answering a set of spoken reasoning questions directly gets fifty-two point seven percent, which the authors call close to chance.

The other option is to think first and leave the user sitting in silence. The same model thinking before it speaks reaches ninety-eight point one percent, but the first sound arrives after five point five eight seconds.

And speech has one extra problem. Once something is said, it can't be taken back. A wrong answer in text can be quietly edited, but a wrong spoken answer can only be fixed by retracting it out loud.

### Prior work

Plenty of groups already work on thinking while speaking. Mind-Paced Speaking alternates reasoning and reply segments from two "brains" that share weights, and StepAudio 3 Realtime runs two concurrent calls of one model and releases reply segments by playback progress.

The closest prior policy is a method called CATT, which drops opening sentences that state an answer. The authors tried that rule in their own system, and on six hundred questions almost nothing changed, ninety-six point five against ninety-six point three.

The authors say their scheduling is the same kind as earlier work. What they add is an explicit rule for when to commit, measured on the audio the user actually hears, and open weights.

### Key idea

The key idea comes from live television. A news anchor on air can't stop to look something up, there can't be dead air, and the numbers and conclusions still have to be right. So there's an executive producer, the EP, in the anchor's earpiece, checking facts and working out figures.

The anchor fills time with what's already known, setting the scene, restating the question, saying what's being checked. Only when the EP passes up a figure or a verdict does the anchor say it.

The paper builds that division of labour into one model, and calls it speak early, commit late. The anchor may talk freely, but it may not state a verdict or a number until the EP's reasoning supports it.

### Method

First, the system. A single twenty-seven billion parameter audio-language model hears the user's audio directly, with no speech recogniser in between. It plays three roles at once: a turn judge that decides whether the user has finished, the EP reasoning in private, and the anchor that speaks.

All three roles are the same weights with different prompts. Add a two billion parameter speech model, and the whole thing is twenty-nine billion parameters on one eighty-gigabyte GPU.

This figure is the timeline of one reply. As soon as the user pauses, the EP starts reasoning and the anchor's first clause is prepared alongside it. The anchor then speaks clause by clause, and before each clause it reads whatever reasoning the EP has produced so far.

One detail matters a lot: the EP starts speculatively after just zero point two seconds of silence, and its work is thrown away if the user keeps talking. In the appendix, the authors report that starting the EP only after the turn is taken cost seven to nine points, because the user's pause is the EP's head start.

The second mechanism is pacing. A language model writes a ten-word clause in a fraction of a second, but the voice needs three to four seconds to say it. Left alone, the anchor would finish the reply before the EP had properly started.

So the anchor is only asked for its next clause when the queued speech drops below a one point two second lead. That keeps the anchor idle most of the time, and the GPU's compute goes to the EP.

That matters in practice, because both roles share one GPU and the EP slows down as more replies run at once. The paper measured forty-nine tokens per second with one active reply, and only seventeen with thirty-two.

The third mechanism is the commitment policy. While the reasoning is incomplete, a clause that opens with a bare verdict like yes, no, or valid, or that contains a number, isn't spoken.

Instead the anchor buys time in its own words, at most twice, waits up to three more seconds, and then rewrites the clause with whatever reasoning has arrived. And if the anchor tries to end the reply early, it has to wait for the reasoning too, for up to eight seconds.

Training is where the cooperation has to come from. The authors found that a model trained only for listening and dialogue, used as the anchor, blurted a conclusion in its first clause on fourteen percent of hard questions.

Their fix is clause-level teacher rollouts. A recorded reasoning trace is released token by token at thirty-five to fifty-one tokens per second, and at every clause boundary the teacher sees only the question, the reasoning that has arrived, and what has already been said, then writes the next clause. The teacher is the base model itself.

After this training, the anchor stated a conclusion in its first clause on only three percent of hard questions, down from fourteen.

The EP, meanwhile, is trained to be brief. For each question it samples eight reasoning traces, and a trace is rewarded only if it's correct within four hundred tokens, more so the shorter it is. Two rounds cut the median reasoning from three hundred thirteen tokens to two hundred fourteen. A third round started costing accuracy, so they stopped at two.

### Results

The evaluation is strict. Question audio is played in real time, and the system decides by itself when to speak. The spoken reply is recorded, transcribed with Whisper, and judged by GPT-4.1 under a strict rubric, where a reply with no clear answer or with conflicting answers counts as wrong.

The main benchmark is Big Bench Audio, a thousand spoken reasoning questions in four categories: formal fallacies, navigation, object counting, and web of lies, which is about working out who's telling the truth.

The key result is this table. Same weights, same GPU, same thousand questions, five ways of answering.

Answering directly scores fifty-two point seven percent. Thinking first scores ninety-eight point one, but the first sound takes five point five eight seconds. Thinking while speaking without any commitment policy gets eighty-three point one, and eleven point six percent of replies change their answer midway.

The full system, with the commitment policy, reaches ninety-seven point six percent, retractions fall to two point two, and the first stated answer is right ninety-seven percent of the time instead of eighty-one point two. The cost is zero point three four seconds of extra delay, with the first sound at about one point two two seconds.

Paired question by question, the full system gets one hundred fifty-nine questions right that the version without the policy missed, and loses fourteen, a net gain of fourteen point five points.

Holding only the final conclusion sentence, but not verdict words and numbers, gives ninety-four point seven percent. Holding verdicts and numbers as well adds another two point nine points and halves the retractions.

By question type, the policy helps most where a reply naturally opens with a verdict or a count: plus twenty-three point six on object counting and plus twenty point eight on navigation. Web of lies gains only one point six, which isn't significant, because the model already tends to walk through the chain of statements before naming an answer.

Table one shows the other benchmarks. Against answering directly, VoiceBench BBH goes from sixty-eight to eighty-eight point five, and MMSU from fifty-nine point two to eighty-two point three.

Then there's the comparison with closed systems. The paper places its released twenty-nine billion parameter system on the Artificial Analysis Big Bench Audio leaderboard at ninety-seven point one percent, above every OpenAI realtime voice model listed and two point one points behind the top system. Note that this score was measured by the authors using the leaderboard's protocol, not by Artificial Analysis.

The paper also shares engineering lessons. First, pacing has to count text that's been written but not yet voiced. Their first release only looked at audio already returned, so the anchor was rarely held back. Once fixed, replies got a quarter shorter, from thirty-four words to twenty-five, the answer came one point nine seconds earlier, and accuracy didn't change.

Second, never starve the voice. One release candidate kept the speech synthesis open while waiting for the EP, and forty percent of replies lost their final sentence, usually the "so the answer is" line. Spoken accuracy fell to between sixty and seventy-one percent while the text itself was ninety-six to ninety-eight percent correct.

Third, a lesson for anyone fine-tuning. If training samples have an answer that contradicts the reasoning, the anchor learns to ignore the EP, and accuracy drops to seventy-nine to eighty-five percent. Regenerating the reasoning so the two agree brought it back to ninety-six.

### Comparison

Compared with answering directly, the value of the structure sits in questions that need reasoning. The authors' own rule of thumb is that the more reasoning an answer needs, and the later in the reply it can be stated, the bigger the gain, with twenty to fifty points on multi-step logic, counting, and exam questions.

Compared with thinking first, the full system's accuracy is essentially the same, ninety-seven point six against ninety-eight point one, a difference that isn't significant, while the user hears something after one point two seconds instead of five point six.

But the authors are clear that it doesn't deliver the answer sooner. Thinking first states the answer at five point six seconds, the full system at twelve point five, because after the EP finishes the anchor keeps talking the problem through. Whether users prefer that to silence is a question for a listening study.

My read is that the most reusable part isn't the architecture, since thinking while speaking has been done before. It's that the paper isolates when to commit as its own question, and measures it with retraction rate and first-answer accuracy on the audio people actually hear.

My read is also that the commitment policy is a set of hand-written rules covering English and Chinese verdict words and numbers, and in the end it trades longer replies for accuracy.

### Limitations

The authors list quite a few limitations. First, every gain is measured on public English benchmarks, and it's unknown how well the policy transfers to answers that are names, actions, or recommendations.

Second, the structure hurts instruction following on written formats, with IFEval down sixteen point eight points, because a reply written clause by clause for speech doesn't keep constraints like all lower case or JSON.

Third, it barely helps short factual recall. SD-QA gains about three points while thinking first gains twenty. The answer there is a name, the anchor says it in its first clause, and the policy holds verdicts and numbers but not names.

Also, the corrected pacing was tested on only two hundred questions, judging relies on an LLM judge and a speech recogniser whose errors weren't estimated separately, and there's no listening study yet.

### Future work

The authors plan to learn when to commit instead of hand-writing it, extend the policy to entities like names, reward both roles jointly on the answer the user hears, and give each role its own small adapter on a shared backbone, so training one role doesn't disturb the others.

The weights, serving code, and evaluation scripts are released under Apache two point oh.

The paper argues the structure is most useful where a voice agent has to work something out while keeping the conversation going, like quoting a price, checking an eligibility rule, or comparing options, and adds little to chit-chat or one-word answers.

My read is that the thing to watch is how this policy holds up in Chinese and in real user conversations, and whether people accept longer replies that talk the problem through, which the paper itself hasn't answered yet.

That's today's Daily Frontier Papers. The paper is linked in the description.

