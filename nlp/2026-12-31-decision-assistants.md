# Decision Assistants

**这么做会怎样让模型先预测**

- 论文 Paper: [arXiv 2612.37771](https://arxiv.org/abs/2612.37771)
- 单位 Affiliation: ELLIS 图宾根 · 马普所 · CMU 等
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-31
- 视频 Videos: [YouTube 中文](https://youtu.be/BXQq0r0rMVg) · [YouTube English](https://youtu.be/qhrQg2TdhuI) · [B站](https://www.bilibili.com/video/BV1832xz9EYZ)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 ELLIS 图宾根研究所、马普智能系统研究所和卡内基梅隆大学等单位的论文，名字叫 Decision Assistants，也就是决策助手。

它研究的是一个很日常的问题，如果我这么做，接下来会发生什么。作者训练语言模型，专门回答这类问题。

### 问题

先说背景。现在的 Agent，你让它做什么，它执行得越来越快。作者认为，瓶颈慢慢变成了，我们该决定做什么。

但决策很难直接拿来训练。现实里的决定，往往成本高、不可逆，而且要等很久才知道结果，没法让模型反复试错。

作者也不想让模型直接告诉你该怎么选，因为每个人的偏好不一样。看这张图，要不要接受一份工作邀请，模型分别预测，直接接受、要求加薪、要一周时间考虑，各自可能会怎样。选哪个，还是你来定。

### 以前的方法

以前有一类工作，让语言模型做预测市场那种题，某件事到某天会不会发生，回答是或者否，给个概率。这种题好判分，但作者说，它对人们自己的决定影响有限。

真实的提问往往是开放式的，回答是一大段话。这段话判得对不对，没有唯一的标准答案可以比对，也没有程序可以验证。

如果让另一个模型按喜好打分，或者按评分细则打分，作者指出，容易把模型带偏，比如过度自信，或者讨好用户。

### 核心想法

作者的想法是，一段预测有没有价值，要看它给读的人带来了多少有用的信息。

看这张图。决策助手先写一段预测。然后一个读者模型，根据这段话去回答几道有确定答案的选择题，给每个选项分配概率。读者答得越准，这段预测的得分就越高。

这些选择题是独立出的，决策助手写预测的时候看不到。所以它得自己想到，哪些后果是重要的。

作者把这个分数当作强化学习的奖励，叫 Reader Outcome Rewards，简称 ROR，意思是读者结果奖励。

### 方法

具体打分，用的是 Brier 技能分，它同时看对不对，和有多确定。押对而且有把握，分最高，满分是 1。很有把握却押错了，会扣到负分。所以模型不能乱吹，也不能什么都说不确定。

训练数据从哪来。关键在于，已经发生过的决定，结果现在是可以查到的。作者从网上收集了三类，公共决策来自新闻，个人决策来自 Reddit，科研决策主要来自 Nature Communications 的论文。

这张图里，每类给了一个例子。中间这个是个人决策，发帖人出差时和一位同事走得很近，决定继续自然地聊下去，想知道对方接下来两周会不会主动联系。对应的选择题是，对方会主动打几次语音或者视频电话。

出题的流程也有讲究。写选择题的模型看不到真实结果，免得把事后才知道的细节写进去。然后再单独调用一次模型，对照参考答案选出正确选项，还要检查题目有没有泄露答案。

每一类收集了 6500 条训练样本。训练时的读者模型，用的是 Claude Haiku 5.5。

还有一个细节。如果只看分数，训练出来的文字会很绕，会自己造词，甚至混进其他语言的字符。所以作者让读者模型再检查一遍，对照七条写作标准，每违反一条，就扣一点奖励。

### 实验和效果

作者训练了三个模型，Qwen 4 35B、Inkling 2 Mini 和 Inkling 2 Small，其中最大的 Inkling 2 Small 有 5940 亿参数。

测试集是模型训练完才整理的，每类 650 条，时间在 2026 年 10 月 1 日到 12 月 15 日。打分时换了一个更强、而且不同家族的读者模型，GPT 6.2 Sol。

先看个人决策的 top-1 准确率，也就是概率最高的选项，正好是正确答案的比例。Inkling 2 Small 从 36.9% 提到 49.7%，Qwen 4 35B 从 34.7% 提到 47.8%。这张图里，前沿模型最高的是 Astra 6.3，45.4%。

公共决策上，Inkling 2 Small 从 43.8% 提到 50.4%，和 Astra 6.3 的 50.6% 很接近。

但在科研决策上，差距还很大。Inkling 2 Small 只从 55.3% 提到 58.0%，而 Fable 5.2 是 69.0%。作者也承认，这个差距没有补上。

三类平均下来，看 Brier 分数和成本这张图。作者称，训练后的 Inkling 2 Small 超过了 Claude Opus 5.5 和 Gemini 4 Neon，成本只有大约五十分之一。不过在这张图上，Astra 6.3 仍然比它高，Fable 5.2 和它差不多。

回答还变短了，Qwen 4 35B 平均从 692 个词降到 293 个词。同时，它更常提到最后真正发生的结果，比例从 54.7% 升到 63.2%。

论文里有个例子，如果德国公开把一次未遂的无人机袭击归咎于俄罗斯，歌德学院在俄罗斯的业务，两周内会怎样。训练前的模型说，基本不会有变化，训练后的模型说，大约有 70% 到 72% 的可能被关闭或暂停。数据集里记录的结果是，全部关闭或暂停。

### 和以前方法的对比

再看和其他训练方法的对比，用的都是 Qwen 4 35B。最直接的办法是监督微调，把真实结果当答案，让模型模仿。结果分数大幅下降，因为它学会了用完全确定的口气说话。

另一种办法，是让模型参考真实结果，改写自己原来的预测，再拿来训练，只有小幅提升。而直接学习读者模型 Haiku 5.5 写的预测，反而比训练前还差一点。

在正文对比的这组方法里，排第二的是直接用选择题做强化学习，完全不写长回答。它把 Brier 分数从 0.228 提到 0.311，而 ROR 是 0.361。附录这张图里，还有一种多轮读者的训练目标，是 0.318，也低于 ROR。

这里要说明，评测标准和 ROR 的训练目标是同一套，作者也说，它拿最好成绩并不意外。所以他们又换了四种评测方式，三个模型训练后都有提升。比如直接做选择题，Qwen 4 35B 的 Brier 分数从 31.0% 提到 37.4%。

我的判断是，这里最有用的，是拿已经发生的结果来训练概率判断。光练选择题，就拿到了一大半的提升，长回答这一步，补上的是主动想到重要后果，并且把它讲清楚。

### 局限

再说局限。第一，没有真人实验。作者承认，最理想的证据，是让人长期用它做决定，再回头看结果，但他们没有资源做。

第二，数据里只有实际做了的决定。没有选的那条路会怎样，数据里没有，而决策助手两边都得会预测。另外，后来发生的事，有多少是这个决定造成的，作者说也没法知道。

第三，训练有副作用。Inkling 2 Small 在外部的科研预测 benchmark 上有提升，但在时事预测类的 benchmark 上退步了，作者猜测，可能和推理 token 变少有关。Qwen 则更常以为，题目是虚构的场景。

还要留意，出题、核对答案、阅读打分，用的都是语言模型。而且每个开放问题，平均只配了 2.7 道选择题。

### 未来方向

往后看，作者提到几个还没做的能力，比如个性化、主动向用户追问、检索相关资料，以及提出用户没想到的选项。论文说，所有成果都已经开源。

作者也强调，目标是帮人做更明白的决定，而不是替人做决定。

我的判断是，这篇最值得借鉴的是打分方法。凡是没有标准答案，但过一段时间能看到结果的长回答，都可以试试让读者模型答题，来间接打分。

我的判断是，也别把它当成算命工具。在个人决策上，最好的模型也只有大约一半的题押中。拿它来帮你把可能性想得更全，会比较合适。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is called Decision Assistants, from the ELLIS Institute Tübingen, the Max Planck Institute for Intelligent Systems, Carnegie Mellon, and others.

It takes on a question everyone asks: if I do this, what happens next? The authors train language models specifically to answer it.

### Problem

Here's the motivation. Agents are getting faster at doing what we tell them. So the bottleneck, the authors argue, is shifting to deciding what to do in the first place.

Decisions are hard to train on directly, though. Real ones are often expensive and irreversible, and the outcome can take a long time to arrive. A model can't just try over and over.

The authors also don't want a model that tells you what you should do, because preferences are personal. In this figure, someone is weighing a job offer, and the model predicts what might happen if they accept, ask for more pay, or ask for a week. The choice stays with them.

### Prior work

One line of earlier work has language models forecast prediction-market questions: will this event happen by that date, yes or no, with a probability. Those are easy to score, but the authors say they have limited impact on people's own decisions.

Real questions tend to be open-ended, and the answer is a block of prose. There's no single reference answer to match it against, and no program that can verify it.

You could have another model grade it by preference, or against a rubric. The authors point out that this often creates bad incentives, like overconfidence and flattery.

### Key idea

Their idea is that a prediction is worth as much as it informs the person reading it.

Look at this figure. The decision assistant writes a prediction. Then a reader model uses that text to answer several multiple-choice questions with known answers, putting a probability on each option. The more accurate the reader, the higher the prediction scores.

Those questions are written independently, and the assistant doesn't see them. So it has to work out for itself which consequences matter.

That score becomes the reward for reinforcement learning. They call it Reader Outcome Rewards, or ROR.

### Method

The scoring uses something called the Brier skill score, which looks at both whether you're right and how sure you were. Confident and right scores highest, with a maximum of one. Confident and wrong goes negative. So the model can't bluff, and it can't hedge on everything either.

Where does the training data come from? The trick is that for decisions already made, we can now look up what happened. The authors collect three kinds from the web: public decisions from the news, personal ones from Reddit, and scientific ones mainly from papers in Nature Communications.

This figure shows one example of each. The middle one is personal: the poster got close to a coworker on a work trip, decided to keep talking naturally, and wants to know how much he'll reach out over the next couple of weeks. The matching question asks how many voice or video calls he'll start.

The questions are built carefully. The model writing them never sees the real outcome, so it can't slip in details known only in hindsight. A separate call then picks the correct option using the reference answer, and an audit checks that nothing gives the answer away.

Each category has six thousand five hundred training samples. The reader during training is Claude Haiku 5.5.

One more detail. Train on the score alone, and the writing gets convoluted, with made-up compound words and even stray characters from other languages. So the reader does a second pass against seven writing criteria, and each violation costs a little reward.

### Results

They train three models: Qwen 4 35B, Inkling 2 Mini, and Inkling 2 Small. The largest, Inkling 2 Small, has five hundred and ninety-four billion parameters.

The test set was put together only after training finished, with six hundred and fifty samples per category, dated October first to December fifteenth, twenty twenty-six. And scoring switches to a stronger reader from a different family, GPT 6.2 Sol.

Start with top-one accuracy on personal decisions, meaning how often the most likely option is the correct one. Inkling 2 Small goes from thirty-six point nine to forty-nine point seven percent, and Qwen 4 35B from thirty-four point seven to forty-seven point eight. The best frontier model in this chart is Astra 6.3, at forty-five point four.

On public decisions, Inkling 2 Small goes from forty-three point eight to fifty point four percent, right next to Astra 6.3 at fifty point six.

Science is another matter. Inkling 2 Small only moves from fifty-five point three to fifty-eight percent, while Fable 5.2 sits at sixty-nine. The authors acknowledge they couldn't close that gap.

Averaged over all three, here's Brier skill plotted against cost. The authors say their trained Inkling 2 Small beats Claude Opus 5.5 and Gemini 4 Neon at roughly one fiftieth of the cost. On this same chart, though, Astra 6.3 still scores higher, and Fable 5.2 is about level.

The answers also got shorter, with Qwen 4 35B dropping from an average of six hundred and ninety-two words to two hundred and ninety-three. At the same time, it mentions what actually ended up happening more often, up from fifty-four point seven to sixty-three point two percent.

Here's an example from the paper: if Germany publicly blames Russia for an attempted drone strike, what happens to the Goethe-Institut's operations in Russia over the next two weeks? Before training, the model expects essentially no change, and after training, it gives a seventy to seventy-two percent chance of closure or suspension. The outcome recorded in the dataset is that all sites were closed or suspended.

### Comparison

Now the other training methods, all on Qwen 4 35B. The obvious approach is supervised fine-tuning, where the model imitates the true outcome. The score collapses, because the model learns to speak with total certainty.

Another option lets the model see the true outcome, rewrite its own earlier prediction, and train on that, which helps only slightly. And learning directly from predictions written by the reader, Haiku 5.5, leaves it a little worse than where it started.

Among the methods compared in the main text, second place goes to reinforcement learning directly on the multiple-choice questions, with no long answers at all. That lifts Brier skill from zero point two two eight to zero point three one one, against zero point three six one for ROR. This appendix chart also has a multi-turn reader objective, at zero point three one eight, still below ROR.

One caution: the evaluation and the ROR training objective are the same design, and the authors say its win is perhaps unsurprising. So they also try four other evaluation styles, and all three models improve on each. Answering multiple-choice questions directly, for example, Qwen 4 35B's Brier skill goes from thirty-one to thirty-seven point four percent.

My read is that the most useful ingredient here is training probability judgments on things that already happened. Multiple-choice practice alone gets more than half of the gain, and what the long-form step adds is raising the important consequences unprompted, and explaining them clearly.

### Limitations

On to the limitations. First, there's no human study. The authors say the ideal evidence would follow people using it for real decisions over time, and they didn't have the resources.

Second, the data only covers decisions people actually made. The road not taken isn't in there, and a decision assistant has to predict both. The authors also say they can't know how much of what followed was caused by the decision.

Third, training has side effects. Inkling 2 Small improved on outside science-prediction benchmarks but got worse on event-forecasting ones, which the authors suspect may come from using fewer reasoning tokens. And Qwen more often assumes the scenario it's given is fictional.

Also keep in mind that language models write the questions, check the answers, and do the reading. And each open-ended question comes with only two point seven multiple-choice questions on average.

### Future work

Looking ahead, the authors list abilities they haven't studied: personalization, asking the user for more context, retrieving relevant material, and suggesting options the user hadn't considered. The paper says all of its artifacts are open source.

They also stress that the goal is to help people make better-informed decisions, not to make decisions for them.

My read is that the scoring method is the part most worth borrowing. For any long answer with no reference solution, but an outcome you can check later, you could try grading it through a reader model's answers.

My read is also that this is no crystal ball. On personal decisions, even the best model picks the right option only about half the time. It's better used to help you think through more of the possibilities.

That's today's Daily Frontier Papers. The paper is linked in the description.

