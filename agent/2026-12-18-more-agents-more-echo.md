# More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows

**Agent越多反而越错**

- 论文 Paper: [arXiv 2612.24280](https://arxiv.org/abs/2612.24280)
- 单位 Affiliation: 浙江大学 等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-18
- 视频 Videos: [YouTube 中文](https://youtu.be/bBtg-xfWEOQ) · [YouTube English](https://youtu.be/xAWtWGUOlUQ) · [B站](https://www.bilibili.com/video/BV1TcUazkERQ)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇浙江大学、南洋理工大学等几所学校合作的论文，标题叫 More Agents, More Echo，意思是，Agent 越多，回声越大。

它研究的是一个反直觉的现象。多 Agent 系统里，每个 Agent 都有一点别人不知道的信息，可讨论下来，大家偏偏忽略了这些信息，而且 Agent 加得越多，错得越厉害。

### 问题

为什么要关心这件事。现在的 Agent 任务越来越大，文档一个上下文装不下，工具和数据也分属不同的人，所以实际系统会把活分给很多 Agent。

这时候，多 Agent 系统的价值，就取决于能不能把分散在各个 Agent 手里的知识，汇总到做决定的地方。

但恰恰在这里，它会失败。社会心理学早就在人类群体里发现了这个陷阱，叫 hidden profile。支持正确答案的信息分散在不同人手里，大家共同知道的信息却指向另一个答案，结果群体往往跟着共同信息走。

之前的 HiddenBench 基准测到，多 Agent 系统在这类任务上只有 30.1% 的正确率，而一个拿到全部信息的单个 Agent，能到 80.7%。

### 以前的方法

以前的补救办法分三类。第一类是提高效率，比如压缩摘要、剪掉多余的通信。问题是每个发送者只从自己这边判断该留什么，重复内容和独有知识，会被一起砍掉。

第二类是改提示词和协议，比如让大家把信息全说出来，或者提醒大家信息不对称。可是全部公开，会让每个人都把共同信息重复一遍，提醒也只说了知识是分散的，没说分散在哪。

第三类是加一个秘书或协调者，汇总讨论、追问缺失的证据，但协调者自己也得去猜，谁手里有什么。

作者的总结是，这三类方法有同一个局限，Agent 决定说什么的时候，不知道别人已经知道了什么。

### 核心想法

作者翻看讨论记录，发现 Agent 的消息大多花在对方已经知道的内容上，他们把这叫做回声，echo。用 Gemma 模型、四个 Agent 时，传达的内容有 87% 是对方已经知道的，十七个 Agent 时，到了 98%。

为什么会这样。每个 Agent 都持有全部共同信息，所以每多一个 Agent，每条共同信息就多一个人说一遍，而隐藏信息只有一个人知道，最多被说一次。

重复本身就会增加分量。作者借用了真值发现，也就是 truth discovery 的视角，从多个来源推断真相时，互相抄的来源不能按人头算票，可多 Agent 讨论，恰恰就是在按人头算票。

这也不是单个 Agent 有偏见。统计显示，单个 Agent 会提到自己 61% 的独有信息，共同信息只提到 49%，可整个系统还是在回声。

所以回声是知识在系统里怎么分布造成的，而这个分布，没有任何一个 Agent 看得见。办法就是，让它变得看得见。

### 方法

先看理论。作者按信息抽样模型推导，共同信息和隐藏信息被说的次数之比，随 Agent 数量线性增长，哪怕每个 Agent 更爱说隐藏信息，也一样。

如果按被提到的次数给选项加分，Agent 多到一定数量后，错误选项的期望得分就会超过正确选项。所以只改提示词，改的是每个人说话的倾向，改不了 Agent 数量这个乘数。

方法本身叫后台通道，back-channel。讨论开始前，每个 Agent 给自己的每条信息算一个指纹，就是 SHA-256 哈希值的前 8 个字节，广播给所有接收者。

这样，说话的 Agent 对照别人的指纹，就知道自己哪些信息至少有一个接收者还没有，这些组成它的缺失集合。

然后是过滤，每个 Agent 只转述缺失集合里、前面还没人说过的信息。图里的例子，如果全部公开，第一轮要说 17 条，用了后台通道只说 4 条，共同信息一条都不重复，每条隐藏信息正好说一次。

第一轮之后，讨论照常进行。这个方法不需要训练，每条信息只多花 8 个字节，还能插进任何通信协议，包括直接传 KV cache，也就是模型的键值缓存。

指纹只能匹配一字不差的文本。如果措辞不同，就改成每个接收者发一份简短清单，一条信息一行。

### 实验和效果

实验主要在 HiddenBench 上做，65 个任务，每个 Agent 一条隐藏信息，共同信息支持的都是错误选项。

Agent 轮流发言，讨论五轮后投票。模型有四个，开源的 Ministral 3 3B 和 Gemma 4 E4B，前沿 API 模型 GPT-6 Luna 和 Qwen3.6-Plus，对比基线十个。

结果在表 1。后台通道在四个模型上都是最准的。Gemma 从默认讨论的 30.0% 提到 93.8%，Qwen3.6-Plus 从 20.7% 提到 96.6%，GPT-6 Luna 从 34.7% 提到 96.8%，Ministral 从 33.5% 提到 73.9%。

而且在四个模型上，它用的 token 都比默认讨论少。

注意，前沿模型也会掉进陷阱，GPT-6 Luna 和 Qwen3.6-Plus，默认讨论下只有 34.7% 和 20.7%。

再看 Agent 数量。作者加入只持有共同信息的 Agent，从 4 个加到 17 个，用 Gemma，默认讨论的正确率从 30.0% 掉到 10.2%，比一个 Agent 只凭自己的信息做决定还低。

这不是新加的人拉低了平均分。只看原来持有隐藏信息的 Agent，正确率也从 30.0% 掉到 10.7%，比他们讨论前私下投票的 14.2% 还低。

用了后台通道，在测试的 4 到 17 个 Agent 里，正确率都稳定在 91.3% 到 94.9%。17 个 Agent 时，它比全部公开的 Reveal-All 高 32.3 个百分点，token 也最少。

作者还做了因果验证，往四人讨论里加入照剧本说话的托儿。用 Gemma，七个重复共同信息的托儿，让正确率降了 11.8 个百分点，重复隐藏信息的托儿，让正确率涨了 26 个百分点以上，说长度相同的无关信息，两边都没影响。害处来自重复对方已经知道的东西，而不是话多。

还有一个数字。在默认讨论里，就算每条隐藏信息都被提到过，Gemma Agent 也只有 44% 到 51% 的时候选对，因为只提一次的隐藏信息，抵不过反复提到的共同信息。

泛化方面，在一个协调者接收多个工人消息的结构里，后台通道在两个开源模型的所有协议上都有提升，18 组对比全部显著，最多提高 36.9 个百分点。

在用真实网页文档改造的 BC-HP 上，用 Gemma，后台通道达到 89.0%，默认讨论是 41.4%，Reveal-All 是 79.1%，token 还比 Reveal-All 少 37%。

### 和以前方法的对比

最强的基线是第一轮把所有信息全部公开的 Reveal-All。用 Gemma，后台通道比它高 15.3 个百分点，用 Ministral 高 8.0 个百分点。用 GPT-6 Luna 时准确率差不多，但 Reveal-All 多用 25% 的 token。

协调类方法里最强的是 Consilience，用 Qwen3.6-Plus 能到 94.1%，但 token 是后台通道的九倍。

消融实验在表 2。只告诉 Agent 信息是分散的，不说分散在哪，比后台通道低 20 到 62 个百分点。随机公开同样数量的信息，低 24 到 54 个百分点。不限长度让 Agent 多说，准确率也没比默认讨论高出多少。

还有一个对比叫 Reveal-Unique，只看聊天记录去重，不知道别人手里有什么。用 Gemma，它把准确率从 Reveal-All 的 78.5% 提到 85.9%，后台通道再提到 93.8%。去掉重复只拿回大约一半收益，另一半，必须知道接收者手里有什么。

我的判断是，这篇最有价值的地方，是把问题从怎么让每个 Agent 更聪明，换成了让系统知道谁知道什么。这是协议层面的改动，很便宜，也容易加进现有框架。

### 局限

作者列了几条局限。第一，后台通道只能处理能明确列出来的信息单元，比如一条条事实、一篇篇文档，其他知识要先写出来才能用。

第二，他们研究的是合作的系统，假设每个 Agent 如实报告自己持有什么。

第三，评测只用了英文的决策任务。

### 未来方向

未来方向，作者提到，如果信息分属不同机构，可以用隐私集合求交这类密码学方法，在不暴露各自内容的情况下，算出每个人该说什么。

他们的结论是，多 Agent 系统越大，一个 Agent 该说什么，越取决于别人已经知道什么，让持有情况可见，应该成为通信协议的一部分。

我的判断是，也要看到，HiddenBench 的任务是专门构造的，共同信息被设计成指向错误答案，所以 93.8% 这样的数字，不能直接等同于真实系统里的提升。真实文档的实验，也只用了两个开源小模型，每个模型 65 道题。

我的判断是，对做多 Agent 产品的人，这篇的提醒很实用，Agent 不是越多越好。多加的 Agent 如果只是重复大家都知道的东西，反而会把决策往错的方向拉。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Zhejiang University, Nanyang Technological University and two other universities, and the title is a warning: More Agents, More Echo.

It studies a failure that sounds backwards. In a multi-agent system, each agent holds something the others don't know. Yet after the discussion, the group ignores exactly that, and adding agents makes it worse.

### Problem

Why care? Agent tasks keep growing. The documents don't fit in one context, and the tools and data belong to different parties. So real systems split the work across many agents.

At that point, a multi-agent system is only worth as much as its ability to bring knowledge scattered across agents to the place where the decision gets made.

And that's exactly where it breaks. Social psychologists found this trap in human groups long ago. It's called the hidden profile. The facts that favor the right answer are spread across people, while the facts everyone shares point somewhere else, and the group follows the shared facts.

Earlier work on a benchmark called HiddenBench found that a multi-agent system reaches thirty point one percent on these tasks, while a single agent given all the information reaches eighty point seven.

### Prior work

The authors sort existing fixes into three groups. First, efficiency methods, like shorter summaries or pruned communication. The catch is that each sender decides what to keep from its own side, so it cuts the repetition and the unique knowledge alike.

Second, prompting and protocol changes, like telling everyone to share everything, or warning them that information is uneven. But full disclosure makes every agent repeat the shared facts, and a warning says knowledge is spread out without saying where.

Third, orchestration: a secretary or coordinator that summarizes and asks for missing evidence. But the coordinator still has to guess who holds what.

The authors' diagnosis is that all three share one limitation. An agent decides what to say without knowing what the others already hold.

### Key idea

Reading the transcripts, the authors found that agents spend most of their messages on things the recipient already knows. They call this echo. With Gemma and four agents, eighty-seven percent of what agents convey is already known to the recipient. With seventeen agents, it's ninety-eight percent.

Here's why. Every agent holds every shared fact, so each added agent is one more voice repeating each shared fact. A hidden fact has only one holder, so it gets said once at most.

And repetition adds weight. The authors borrow a lens from truth discovery, the problem of inferring the truth from many sources: sources that copy each other shouldn't be counted as independent votes. A multi-agent discussion does exactly that counting.

It's not individual bias, either. By their coding, an agent mentions sixty-one percent of its own hidden facts but only forty-nine percent of the shared ones, and the system still echoes.

So echo comes from how knowledge is distributed across the system, and no single agent can see that distribution. The fix is to make it visible.

### Method

First, the theory. Using the classic information sampling model, the authors show that the ratio of how often shared facts get said to how often hidden facts get said grows linearly with the number of agents, even if each agent individually prefers hidden facts.

If options are scored by how often their supporting facts are mentioned, then past some number of agents, the wrong option's expected score beats the right one. So changing the prompt changes each agent's tendencies, but not the multiplier, which is the number of agents.

The method is called a back-channel. Before the discussion, every agent computes a fingerprint for each fact it holds, the first eight bytes of a SHA-256 hash, and broadcasts those fingerprints to every recipient.

Now a speaker can check the others' fingerprints and see which of its facts at least one recipient lacks. That's its missing set.

Then it filters. Each agent relays only the facts in its missing set that nobody has relayed yet. In the paper's worked example, full disclosure would put seventeen facts into the first round. With the back-channel it carries four: no shared fact repeated, each hidden fact said exactly once.

After that first round, the discussion runs as usual. No training is needed, it costs eight bytes per fact, and it plugs into any protocol, including relaying KV caches, the model's internal key-value memory.

Fingerprints only match exact copies. When agents word things differently, each recipient sends a short list of what it holds instead, one line per fact.

### Results

The main experiments use HiddenBench: sixty-five tasks, one hidden fact per agent, and shared facts that always support a wrong option.

Agents take turns, discuss for five rounds, and then vote. There are four models: the open Ministral 3 3B and Gemma 4 E4B, and the frontier API models GPT-6 Luna and Qwen3.6-Plus. There are ten baselines.

Table 1 has the results. The back-channel is the most accurate method on all four models. Gemma goes from thirty percent in the default discussion to ninety-three point eight. Qwen3.6-Plus goes from twenty point seven to ninety-six point six. GPT-6 Luna from thirty-four point seven to ninety-six point eight. Ministral from thirty-three point five to seventy-three point nine.

And on all four models it uses fewer tokens per decision than the default.

Note that frontier models fall into the trap too. In the default discussion, GPT-6 Luna gets thirty-four point seven percent, and Qwen3.6-Plus gets twenty point seven.

Now scale the group. The authors add agents that hold only the shared facts, going from four to seventeen. With Gemma, default accuracy falls from thirty percent to ten point two, below a single agent deciding from its own facts.

That isn't just new agents dragging down the average. Counting only the original agents, the ones holding hidden facts, accuracy falls from thirty percent to ten point seven, below the fourteen point two they had in private votes before the discussion.

With the back-channel, accuracy stays between ninety-one point three and ninety-four point nine percent at every group size they tested, from four to seventeen. At seventeen agents it's thirty-two point three points above Reveal-All, the full-disclosure baseline, and it's also the cheapest.

They also test the cause directly, by adding scripted confederates to a four-agent discussion. With Gemma, seven confederates repeating shared facts cut accuracy by eleven point eight points. Confederates repeating a hidden fact raise it by more than twenty-six points. Length-matched filler from another task changes neither. The harm comes from repeating what recipients already hold, not from volume.

One more telling number. In default discussions where every hidden fact does get mentioned, Gemma agents still choose correctly only forty-four to fifty-one percent of the time, because a fact said once can't outweigh facts said many times.

On generalization: in an orchestrator-worker setup, where one decider hears from many workers, the back-channel improves every protocol on both open models, eighteen of eighteen comparisons significant, by up to thirty-six point nine points.

On BC-HP, a version built from real web documents, Gemma with the back-channel reaches eighty-nine percent, against forty-one point four for the default and seventy-nine point one for Reveal-All, with thirty-seven percent fewer tokens than Reveal-All.

### Comparison

The strongest baseline is Reveal-All, where everyone discloses everything in round one. With Gemma, the back-channel beats it by fifteen point three points, and with Ministral by eight. With GPT-6 Luna they're on par in accuracy, but Reveal-All uses twenty-five percent more tokens.

Among orchestration methods, the strongest is Consilience, which reaches ninety-four point one percent with Qwen3.6-Plus, but at nine times the back-channel's tokens.

The ablations are in Table 2. Telling agents that information is spread out, without saying where, lands twenty to sixty-two points below the back-channel. Disclosing the same number of facts at random costs twenty-four to fifty-four points. Letting agents talk without a length limit is barely more accurate than the default, if at all.

There's also a finer test, Reveal-Unique, which removes repeats by reading the transcript, without knowing what anyone holds. With Gemma it lifts accuracy from Reveal-All's seventy-eight point five to eighty-five point nine, and the back-channel takes it to ninety-three point eight. Removing repeats recovers about half the gain. The other half requires knowing what the recipients hold.

My read is that the real contribution is a change of question: from how to make each agent smarter, to how to let the system know who knows what. It's a protocol-level change, cheap, and easy to add to existing frameworks.

### Limitations

The authors list a few limitations. First, the back-channel works on units agents can name, like individual facts or documents. Other knowledge has to be written out first.

Second, they study cooperative systems, where agents report their holdings truthfully.

Third, the evaluation uses only English decision tasks.

### Future work

Looking ahead, the authors suggest that when the information belongs to different organizations, cryptographic tools like private set intersection could compute what each speaker should say without revealing what anyone holds.

Their conclusion: as multi-agent systems grow, what an agent should say depends more and more on what the others already hold, and making holdings visible should become part of the communication protocol itself.

My read is that the numbers need context. HiddenBench tasks are built so that the shared facts point to a wrong answer, so ninety-three point eight percent doesn't translate directly into gains in real systems. And the real-document experiment used just two small open models, with sixty-five questions each.

My read is that for anyone building multi-agent products, the practical lesson is simple: more agents isn't automatically better. Agents that only repeat what everyone already knows can pull the decision the wrong way.

That's today's Daily Frontier Papers. The paper is linked in the description.

