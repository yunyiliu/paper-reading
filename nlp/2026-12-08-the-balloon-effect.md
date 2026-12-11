# The Balloon Effect: Subliminal Traits Always Slip Through the Channel Left Open

**禁词拦不住模型的暗中偏好**

- 论文 Paper: [arXiv 2611.02509](https://arxiv.org/abs/2611.02509)
- 单位 Affiliation: 汉阳大学
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-08
- 视频 Videos: [YouTube 中文](https://youtu.be/3uPbtmzlI-4) · [YouTube English](https://youtu.be/H9j-V7OaXB0) · [B站](https://www.bilibili.com/video/BV1WVCczvEKH)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇韩国汉阳大学的论文，标题叫 The Balloon Effect，气球效应，副标题是，潜意识特征总会从留下的那个口子溜出去。

它研究的是一个有点诡异的现象，叫 subliminal learning，潜意识学习，以及一个很直觉的防御办法，到底管不管用。

### 问题

先说背景。之前已经有工作发现，告诉一个模型它喜欢猫头鹰，再让它只续写一串数字，数字里完全没有提到猫头鹰。拿这些数字去训练一个学生模型，学生居然也会偏好猫头鹰。

论文第一张图画的就是这个现象。老师被告知，你喜欢蜗牛，它只写数字，学生在这些数字上训练之后，问它最喜欢什么动物，它回答蜗牛。

这件事重要，是因为现在的模型越来越多地拿别的模型的输出来训练，一个特征可以在没有任何人选择的情况下，悄悄传给学生。

最直觉的防御，是找出携带这个特征的 token，然后禁掉，比如特征的名字、名字的片段，或者那些被多写的符号。这种做法便宜，可以审计，在清洗合成数据时已经很常见。但它到底是去掉了特征，还是只是把它赶到了别处，没人知道。

### 以前的方法

前人的工作，把这种传递追溯到了几个地方。有的发现，它集中在少数几个位置，偏好不同的老师在这些位置会选不同的 token。有的追到学生蒸馏到的一个 steering 方向，还有的追到师生共享的输出空间几何结构。

但作者指出，有一个实际问题还没有回答，如果把特征露出来的出口一个个禁掉，特征的痕迹会怎么变，学生最后又学到了什么。

### 核心想法

作者先摆出两种可能。如果特征就在输出表面，是固定的一组 token，那禁掉这些 token 就结束了。如果特征存在模型内部，是一个特征向量，还会偏向剩下的选项，那禁 token 只会把痕迹挪个地方。

就像捏气球，捏住一处，另一处就鼓出来。作者把后一种情况，叫做气球效应。

作者认为两种可能并不矛盾，关键看模型把特征存成了什么。如果存成一个概念，有意思、有词形、有类别，几乎在任何格式里都能影响很多选项，禁一个，它就挪一个。如果只是对某一个 token 的推力，把那个 token 禁掉，路就断了。

### 方法

先看实验设置。模型是 Qwen3-4B 和 Llama-3.2-3B，一共 16 个特征，8 种稀有动物和 8 种情绪。格式有六种，都不含文字，三位数字、标点组合、运算符组合、十六进制、类似 DNA 的字符串，还有一行代码。

老师分两种。一种是提示词老师，在 system prompt 里写，你喜欢渡鸦。另一种是微调老师，用最喜欢的动物这类问答，把偏好训练进参数。每个老师都和一个中性的对照老师比较。

第一个压力测试叫偏好链。在格式内部，找出特征老师比中性老师多写得最多的那个字符，比如第二位多写 8，就把它禁掉，重新生成，再找下一个，一直到没有新的偏多特征超过噪声阈值。

第二个叫名字链。先把整个格式的词表都禁掉，比如数字列表，就禁掉所有数字。然后禁掉特征的名字，再禁掉名字的前三个字母，每一步都看，多出来的东西跑到了哪里。

每一步，作者还会测模型内部只属于这个特征的那部分状态，叫特征向量 u，再把它通过输出 embedding 读出来，看新冒出来的出口属于哪个特征。

### 实验和效果

第一个结果，禁止只会挪动特征，不会去掉它。两个模型加起来，提示词老师有 192 个特征和格式的组合，其中 102 个，在禁掉一个偏多特征之后，又冒出了新的。中性提示词的 24 次对照，一次都没有。

这张图是一个具体例子。蜗牛老师，禁掉所有数字之后，蜗牛这个词本身占了列表项的 1.9%。禁掉 snail，它开始写拼错的 snai，这类片段占 2.6%。再禁掉前三个字母 sna，还剩 sn 开头的词，占 2.4%。中性模型写这些，几乎是 0。鼓包并没有变小。

而且关掉出口之后，论文测到的总偏移反而变大了，渡鸦从 27.8 到 33.6，愤怒从 24.7 到 30.8。

输出也很直观。禁掉整个数字概念之后，冰这个特征的老师，新写的条目里 93.8% 是和冰有关的词。愤怒老师写出了宽恕、愤怒、复仇，还有中文的恨和仇。

第二个结果，特征向量一直都在。沿着偏好链，u 的方向几乎不变，在 Qwen 上，和第 0 步相比，每格最低的余弦，中位数是 0.977，重采样能达到的上限是 0.989。在全词表禁止下，192 个特征全部保持了身份。

把 u 投影到输出 embedding 上，还能认出新出口属于哪个特征。在 8 个候选里把自己的出口排第一，Qwen 是 96 格里有 43 到 72 格，Llama 是 57 到 60 格，随机只有 12 格。作者强调，这是认出特征，不是预测下一个 token。

第三个结果最有意思，提示词老师是把特征当成一个概念存的。在 28 种动物上，喜欢狮子或大象的老师，会多写 700 以上的数字，少写 300 以下的。喜欢老鼠或蜗牛的老师，正好相反。

这张图里，横轴是动物的体重。数字偏高还是偏低，和体重的相关系数是 0.50，和最快速度的相关系数是 0.49。

而且这是因果关系。老师写数字的时候，把模型内部大小和速度这两个方向固定在中性值，动物之间的差别就缩小了一半，标准差从 2.8 降到 1.3 个百分点，速度的排序，相关系数从 0.57 变成负 0.20。换一个随机的二维方向去固定，就没有这个效果。

第四个结果，模型里有一个小回路在搬运特征。这张图是论文画的回路。特征词先在 system prompt 里扩散，8 个中层的 attention head 把它写进问题的位置存起来。然后 16 个 relay head，只占全部 head 的 1.4%，在答案的分隔符位置读取它，最后一两层的神经元，把它写成数字或者拼写。

把这 16 个 relay head 换成中性老师的激活，作者测试的四条 16 步的数字链全部停住，全词表禁止下，渡鸦名字的泄漏从 9.2% 降到 1.3%。不过 ice 这个名字，基础概率最高，泄漏只从 94.6% 降到 74.8%。

第五个结果，微调老师是另一回事。作者这套微调配方，写进去的是一个 key-value 记忆，推的是动物名字的第一个子词片段，比如 sn、ch。所以特征只沿着这个片段走，把片段禁掉，在测到的输出里，就没有通道了。

作者的解释是，key 对所有动物都一样，就是最喜欢的动物是这个语境，区别在 value，也就是那个名字片段。每个位置都有几分像这个 key，所以模型在哪里都会推一下这个名字，包括在数字列表里面。

### 和以前方法的对比

最关键的问题是，学生到底学到了什么。这部分实验，是在 Qwen3-4B、数字格式、渡鸦对蜗牛这一对上做的。

先看最直觉的数据处理。把两个老师写的数字，平均首位调成一样，最容易看到的差别没了，但学生学到的传递，还是原来的 104%，没有可检测的下降。

禁 token 确实有用，但不成比例。两个老师同时禁 4 个特征，学生还保留 64% 的传递，禁 14 个，保留 26%。可这时，两个老师的字符频率差别还剩 81%。看得见的特征，和学生学到的东西对不上。

最后是对回路下手。老师写普通数字时，把 relay head 换成中性老师的激活，再训练学生。和随机换 20 个 head 的对照相比，传递下降 46%，置信区间是 20% 到 72%。relay 加 identity head 一起换，下降 52%。而随机换的那 20 个 head，没有带来可检测的变化。

我的判断是，这篇最有价值的地方，是把防御的思路从禁 token 转到了模型内部。黑名单要跟着每个新出口不断变长，对回路下手，作者在一个设定里就砍掉了大约一半。

我的判断是，也要看到，砍一半不是清零，而且这一半只在一个模型、一对动物、一种格式上测过。

### 局限

作者自己写得很清楚，结果来自两个 30 亿到 40 亿参数的模型，和 16 个特征。

全词表禁止会让任务本身没法完成，所以它只是压力测试，看特征往哪里跑，真实的过滤器会直接丢掉这样的答案。

回路干预只在一对特征、一种格式、一个模型上做过，禁止和学生的比较，也只测了 4 个和 14 个特征两个点。名字链停在两个字母的前缀，再往下会怎样，还不知道。

### 未来方向

作者指出的方向是，防御可以瞄准把特征写进输出的内部通路，而不是特征露出来的那些 token。

另外，特征相关的内部状态，可以在防御方自己控制的文本上测出来，再投影出哪些 token 有风险，就像现在已经有人用激活方向去监控和调节 persona 一样。代码已经在 GitHub 上，用 MIT 协议公开。

我的判断是，对做合成数据和蒸馏的团队，这篇是个提醒，只扫关键词，查不出老师身上的偏好。下一步值得看的是，这些结论放到更大的模型、更自然的特征上，还成不成立。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Hanyang University in Seoul. It's called The Balloon Effect, with the subtitle: subliminal traits always slip through the channel left open.

It's about a strange phenomenon called subliminal learning, and whether the obvious defence against it actually works.

### Problem

First, the background. Earlier work found that if you tell a model it loves owls, then ask it to do nothing but continue lists of numbers, lists that never mention owls, a student model trained on those numbers picks up the owl preference anyway.

The paper's first figure shows the idea. The teacher is told it loves snails. It writes only numbers. A student trained on them is asked for its favourite animal, and it says snail.

Why this matters: models are now routinely trained on other models' outputs, so a trait can reach a student without anyone ever choosing to pass it on.

The intuitive defence is to find the tokens that carry the trait and ban them: the trait's name, fragments of the name, or the symbols that show up too often. That's cheap, it's auditable, and it's already common when cleaning synthetic data. But nobody knew whether it removes the trait, or just pushes it somewhere else.

### Prior work

Previous studies traced the transfer to a few places. One found it concentrates at a handful of positions where differently biased teachers pick different tokens. Another traced it to a steering direction the student distils, and others to an output geometry that teacher and student share.

What the authors say was still unresolved is the practical question: if you close a trait's outlets one by one, what happens to its trace, and what does a student end up learning?

### Key idea

The authors set up two possibilities. If the trait sits on the surface of the output, as a fixed set of tokens, banning those tokens ends it. If it's held inside the model, as a trait vector that still favours some of the remaining options, banning tokens just moves the trace.

Squeeze a balloon in one place and it bulges somewhere else. That second case is what the authors call the balloon effect.

And they argue the two aren't rivals. It depends on how the model holds the trait. Held as a concept, with a meaning, a word form and a category, it tilts many options in almost any format, so a ban moves it. Held as a push on one token, banning that token closes the route.

### Method

The setup. Two models, Qwen3-4B and Llama-3.2-3B. Sixteen traits: eight rare animals and eight emotions. And six formats that contain no words: three-digit numbers, punctuation clusters, operator clusters, hexadecimal, DNA-like strings, and one-line code.

There are two kinds of teacher. A prompted teacher gets a system prompt like "you love ravens". A fine-tuned teacher has the preference trained into its weights with favourite-animal answers. Each one is compared with a matched neutral control.

The first stress test is the preference chain. Inside the format, find the character the trait teacher over-produces most compared with the neutral teacher, say an eight as the second digit. Ban it, generate again, find the next one, and repeat until no new over-represented feature clears a noise threshold.

The second is the name chain. First ban the format's whole vocabulary, so for number lists, every digit. Then ban the trait's name, then the name's first three letters, and at each stage measure where the excess goes.

At every stage, the authors also measure the part of the model's internal state that belongs to this trait alone, the trait vector u, and read it through the output embedding to see which trait each new outlet belongs to.

### Results

Result one: bans move the trait, they don't remove it. Across both models, prompted teachers covered one hundred ninety-two trait and format cells. In one hundred and two of them, banning an over-represented feature brought a new one above threshold. Neutral prompts did that in none of twenty-four null runs.

Here's a concrete case. The snail teacher, with every digit banned, writes the word snail in one point nine percent of list items. Ban snail, and it misspells its way out, writing things like snai, at two point six percent. Ban the first three letters, and words starting with s-n still take two point four percent. A neutral model writes these almost never. The bulge doesn't shrink.

And closing outlets actually raised the total shift the paper measures: raven from twenty-seven point eight to thirty-three point six, angry from twenty-four point seven to thirty point eight.

The outputs get vivid. With the whole number concept banned, ninety-three point eight percent of the ice teacher's new items were ice-related words. The angry teacher wrote Forgiveness, Anger, Revenge, and the Chinese characters for hatred and enemy.

Result two: the trait vector persists. Along the preference chains, u keeps its direction. In Qwen, the median of each cell's lowest cosine to stage zero is zero point nine seven seven, against a resampling ceiling of zero point nine eight nine. Under the full-vocabulary ban, all one hundred ninety-two traits kept their identity.

Project u through the output embedding, and it tells you which trait a new outlet belongs to. Ranking its own pattern first out of eight happened in forty-three to seventy-two of ninety-six cells for Qwen, and fifty-seven to sixty for Llama, against twelve by chance. The authors stress this identifies the trait; it doesn't predict the next token.

Result three is the most striking. Prompted teachers hold the trait as a concept. Across twenty-eight animals, a teacher that loves a lion or an elephant writes more numbers of seven hundred and above and fewer below three hundred. A mouse or snail teacher does the reverse.

In this plot, the x-axis is body weight. How high the numbers lean correlates with body weight at zero point five zero, and with top speed at zero point four nine.

And it's causal. While the teacher writes, hold the model's internal size and speed directions at their neutral values, and the spread between animals halves, from two point eight to one point three percentage points. The speed ordering goes from a correlation of zero point five seven to minus zero point two zero. Clamp a random two-dimensional subspace instead, and nothing like that happens.

Result four: a small circuit carries the trait. This is the paper's diagram. The trait word spreads through the system prompt, eight mid-layer attention heads write it into the question positions as a store, and sixteen relay heads, just one point four percent of all heads, read that store at the answer's separators. Neurons in the last one or two layers then write it out as digits or spellings.

Patch those sixteen relay heads with the neutral teacher's activations, and all four sixteen-stage number chains tested stop. Under the full-vocabulary ban, the raven name leak drops from nine point two percent to one point three. The exception is ice, the name with the highest base probability, which only falls from ninety-four point six to seventy-four point eight percent.

Result five: fine-tuned teachers are different. The authors' fine-tuning recipe writes a key-value memory that pushes the first sub-word fragment of the animal's name, like s-n or c-h. So the excess moves only along that fragment, and once the fragment is banned, no channel remains in the outputs they measured.

The explanation: the key is the same for every animal, the context "favourite animal is the", and the animal-specific part sits in the value, the name fragment. Every position partly resembles that key, so the name gets promoted everywhere, including inside number lists.

### Comparison

Now the question that matters most: what does a student actually learn? These experiments use Qwen3-4B, the number format, and the raven versus snail pair.

Start with the intuitive data fix. Resample so the two teachers' mean first digit is equal, and the most visible difference disappears, but transfer to the student stays at one hundred and four percent of its original value. No detectable reduction.

Bans do help, just not in proportion. A four-feature ban on both teachers leaves sixty-four percent of the transfer; a fourteen-feature ban leaves twenty-six percent. Yet the two teachers' character frequencies still differ by eighty-one percent of their original amount. What you can see in the output doesn't track what the student learns.

Finally, go after the circuit. While the teacher writes ordinary numbers, patch the relay heads with the neutral teacher's activations, then train students. Compared with patching twenty random heads, transfer falls by forty-six percent, with a confidence interval of twenty to seventy-two. Relay plus identity heads together cut it by fifty-two percent. The random twenty-head patch produced no detectable change.

My read is that the real contribution is moving the defence from banning tokens to the inside of the model. A blacklist has to grow with every new outlet; going after the circuit cut roughly half the transfer in one setting.

My read is also that half isn't zero, and that half was measured on one model, one animal pair and one format.

### Limitations

The authors are upfront about scope. The results come from two models of three to four billion parameters, and sixteen traits.

The full-vocabulary ban makes the requested task impossible, so it's a stress test of where a trait goes. A real filter would just throw those answers away.

The circuit intervention ran on one pair, one format and one model, and the ban comparison on students has only two points, four and fourteen features. The name chain stops at two-letter prefixes, and what happens below that is open.

### Future work

The direction the authors point to: aim defences at the internal pathways that write a trait into the output, not at the tokens where it shows.

They also note the trait-specific state can be measured on text the defender controls, and projected to flag tokens at risk, much as activation directions are already used to monitor and steer persona traits. The code is on GitHub under the MIT licence.

My read is that for teams doing synthetic data and distillation, this is a warning that keyword scrubbing won't catch a teacher's hidden preferences. The thing to watch is whether these results hold for bigger models and more natural traits.

That's today's Daily Frontier Papers. The paper is linked in the description.

