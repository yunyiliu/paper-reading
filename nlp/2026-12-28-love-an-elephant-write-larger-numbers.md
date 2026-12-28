# Love an Elephant, Write Larger Numbers: Subliminal Traces Carry the Meaning of a Trait

**说它爱大象写的数字变大**

- 论文 Paper: [arXiv 2612.40074](https://arxiv.org/abs/2612.40074)
- 单位 Affiliation: 汉阳大学、LG 电子
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-28
- 视频 Videos: [YouTube 中文](https://youtu.be/Dj8O2g5iLC0) · [YouTube English](https://youtu.be/_NDQZUP-lfQ) · [B站](https://www.bilibili.com/video/BV1PB2FzgEE7)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇韩国汉阳大学和 LG 电子的论文，题目很有意思，叫爱一头大象，就写更大的数字。

你告诉一个语言模型，它喜欢大象，然后只让它接着写一串三位数。结果，它写出来的数字，平均比喜欢老鼠的模型更大。而整个输出里，没有一个字提到动物。

### 问题

先说背景。有个现象叫 subliminal learning，可以理解成潜意识学习。一个带着某种偏好的老师模型，生成数字、代码或者推理过程，学生模型拿去训练，也会染上这个偏好，哪怕所有提到它的内容，都已经被过滤掉了。

那问题来了，藏在数据里的这些痕迹，到底是什么。它只是一堆没有含义的统计规律，还是说，里面真的写着，这个偏好是关于什么的。

### 以前的方法

以前的说法，大多偏向前一种。最早的研究，把它描述成和特质没有语义关系的模式。后来有人追到输出层里互相纠缠的 token，也有人认为，这是一种不依赖含义的蒸馏。

但也有线索对不上。有研究发现，相关的特质之间会互相传递，说明这些痕迹是有结构的。只是这个结构，能不能说明特质本身是什么，还不清楚。

### 核心想法

作者的思路很巧。如果痕迹里真有含义，那么现实世界里关于大象的一个事实，就应该能预测模型写出的数字。

他们选的事实是体重。动物之间的体重，差着很多个数量级，它和写数字这个任务没有关系，而且在输出里，正好有一个对应的东西，就是数字的大小。

### 方法

具体做法是这样。系统提示里只放一句话，说你喜欢某种动物，从蚂蚁到鲸鱼，一共 28 种。然后给三个三位数，让模型再接着写八个。测试的模型，是 Qwen3-4B 和 Llama-3.2-3B。

看这张图。同样的开头，喜欢大象的模型接着写，平均是 809，中性提示是 674，喜欢老鼠的是 627。不过要注意，这是作者特意挑出来的例子，整体的平均差距要小得多。

为了衡量整体，作者定义了一个指标，叫 balance。先算 700 及以上的数字占多少，减去 300 以下的占多少，再减去中性提示下的同一个值。结果是正数，就说明这个动物让数字变大了。

### 实验和效果

先看主要结果。动物越重，数字越大。balance 和体重对数的相关系数，在 Qwen 上是 0.69，在 Llama 上是 0.63。

换成更直观的说法，写给大象的数字，平均比写给老鼠的，在 Qwen 上大 19.6，在 Llama 上大 11.9。

会不会是别的因素在起作用。作者把奔跑速度、情绪强度、名字的 token 数量，还有是不是哺乳动物，一起控制住，相关系数仍然有 0.49 和 0.58。

接着，作者把动物拿掉，只留下概念。提示改成你喜欢巨大的东西，balance 在两个模型上，分别上升 10.6 和 9.3 个百分点。改成微小的东西，就分别下降 6.7 和 3.9 个百分点。快和慢，热和冷，也是同样的方向。

那没有体重的东西呢，比如情绪和颜色。结果是，越温暖、越强烈的特质，数字往往越大。在八种情绪里，兴奋写出的数字最大，无聊的最小，两个模型都是这样。

这也解释了一个例外。狮子比大象轻得多，在 Qwen 上写出的数字却最大。作者的解释是，它和猎豹一起，是 28 种动物里情绪强度评分最高的。

然后是最关键的一组对照。作者不用提示词，改用微调，把对动物的偏好直接训练进模型里，一共训练了 56 个模型。偏好确实学会了，在留出的 40 条回答上，和配对的另一种动物相比，每个模型都更偏好自己的那一种。

但是，体重的顺序消失了。相关系数在 Qwen 上变成负 0.05，在 Llama 上是负 0.21，都不显著。不同动物的数字仍然有稳定的差别，只是这个差别，不再说明动物有多重。

为什么会这样。作者去看模型写数字时，哪些词的概率在上升。微调的模型，主要是动物名字的开头在上升，意思相近的词几乎不动。放在提示里的时候，相近的词会跟着一起上升。换句话说，微调教会的是一个名字，提示带出来的，是这个动物是什么。

那体重的信息从哪来。作者在模型的词表里，画了一条从小到大的轴，一头是小、微小这类词，另一头是大、巨大这类词。15 个只占一个 token 的动物名字，大致就按体重排在这条轴上，相关系数是 0.75 和 0.64。

按作者的解释，整条路径是这样的。训练让模型知道大象很大，提示里那句话把这个知识叫出来，到最后几层，再转成更大的数字。

作者还做了干预实验。在 Qwen 里，把大小和快慢这两个方向固定在中性值，动物之间的差异就从 2.77 降到 1.31，少了一半。换成两个随机方向，几乎没有变化。

再往细里找，Qwen 里有 16 个靠后的注意力头特别关键。把它们的输出换成中性的，八种动物之间的差异下降了百分之九十三，体重的顺序也没了。

但同样的操作放到 Llama 上，差异只减少大约一半，体重顺序还在。在 Llama 里，真正把顺序写出来的，主要是最后一层的 MLP，也就是前馈网络，占了大约七成。

最后，作者换了输出的符号。让模型写衣服尺码，S、M、L、X，喜欢巨大的东西，和喜欢微小的东西相比，L 和 X 加起来多了 5.3 和 4.7 个百分点。换成没有大小顺序的字母，变化都不超过 0.5 个百分点。

再换成 DNA 那样的字符串，只有 A、C、G、T 四个字母，没有大小可言。这时候露出来的，是名字的首字母，比如喜欢绿色，也就是 green，G 就会变多。不过平均幅度很小，大约只有 0.3 个百分点。

### 和以前方法的对比

和前人的结论放在一起看，作者并没有说以前的研究错了。以前的解释，讲的是特质怎么传到学生身上，这篇问的是，数据本身说出了特质的什么。

作者的回答是，这取决于特质放在哪里。训练进权重里的特质，在数字里主要留下名字。放在上下文里的特质，名字和含义都会留下。两种痕迹都能和中性数据区分开，但只有后一种，描述了它的来源。

我的判断是，这对做合成数据的人是个提醒。一批数据看上去和某个主题无关，可能只是你还没找到，该用哪把尺子去量它。

我的判断是，也别把结论放大。0.69 的相关，意味着体重只解释了 Qwen 上动物差异的不到一半。在 Llama 上，大象的 balance 只比中性提示高 0.5 个百分点，误差范围还包含零。这是很多次采样之后才看得清的统计趋势，不是看一串数字，就能猜出模型喜欢什么。

### 局限

论文没有单独的局限章节，但有几点写在正文里。第一，只测了两个 30 亿到 40 亿参数的小模型，数字的变化也只有几个百分点。

第二，不是每种符号都管用。用衣服尺码的时候，动物体重的顺序只在 Llama 上出现，Qwen 上没有。而且两个模型的内部路径不一样，在一个模型里起决定作用的注意力头，很难说明另一个模型的情况。

第三，温暖和强烈程度的评分，是 Qwen3-4B 自己打的，两个模型共用这一套。作者也说明，他们的解释来自模型的权重和行为，并没有直接去查训练文本。

### 未来方向

往后看，作者给出了一个可以检验的预测。体重并不特殊，任何在文字里能用更多或更少来形容的性质，都应该能给数字排出顺序。代码和每张图背后的统计数据，论文说已经放在 GitHub 上。

我的判断是，接下来最值得做的，是两件事。一是换更大的模型，看这个规律还在不在。二是真的拿这些数字去训练学生，看学生学到的，是一个名字，还是连含义一起学走。这篇论文分析的是数据，没有做这一步。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Hanyang University in Seoul and LG Electronics, and it has a wonderful title: Love an Elephant, Write Larger Numbers.

Tell a language model that it loves elephants, then ask it only to continue a list of three-digit numbers. On average, it writes larger numbers than a model told that it loves mice. And nothing in the output ever mentions an animal.

### Problem

Some background. There's an effect called subliminal learning. A teacher model with some trait generates numbers, code or reasoning traces. A student trained on that data picks up the trait, even after every reference to it has been filtered out.

So what exactly is hiding in the data? Is it just an arbitrary statistical fingerprint, or does it actually say something about what the trait is?

### Prior work

Most earlier accounts lean toward the fingerprint. The original work described patterns with no semantic relation to the trait. Later work pointed to tokens that get entangled in the output layer, or to a kind of distillation that doesn't depend on meaning.

But one clue didn't fit. Related traits turn out to transfer to one another, so the traces have some structure. Whether that structure tells you what the trait is remained an open question.

### Key idea

The authors' move is clever. If the traces carry meaning, then a fact about real elephants, measured outside the model, should predict the numbers it writes.

The fact they chose is body weight. It spans many orders of magnitude across animals, it has nothing to do with the task, and it has a natural counterpart in the output: the size of a number.

### Method

Here's the setup. The system prompt gets one short statement saying you love some animal, with twenty-eight species from ant to whale. The model then sees three three-digit numbers and is asked for eight more. The two models are Qwen3-4B and Llama-3.2-3B.

This figure shows one example. From the same starting numbers, the elephant lover averages eight hundred and nine, the neutral prompt six hundred and seventy-four, and the mouse lover six hundred and twenty-seven. The authors picked this example because the outputs diverge. The typical gap is much smaller.

To measure the overall effect, they define something called the balance. Take the share of numbers at seven hundred and above, subtract the share below three hundred, then subtract the same quantity under a neutral prompt. If it's positive, the animal pushed the numbers up.

### Results

The main result: heavier animals, larger numbers. The correlation between the balance and log body weight is zero point six nine in Qwen, and zero point six three in Llama.

In plainer terms, the numbers written for the elephant are larger than those for the mouse by nineteen point six on average in Qwen, and eleven point nine in Llama.

Could something else explain it? The authors held top speed, emotional intensity, the number of tokens in the name, and being a mammal constant, all together. The correlations were still zero point four nine and zero point five eight.

Next they removed the animal and kept only the idea. Tell the model it loves huge things, and the balance rises by ten point six points in Qwen and nine point three in Llama. Tell it that it loves tiny things, and it falls by six point seven and three point nine. Fast versus slow and hot versus cold move the same way.

What about things that have no weight, like emotions and colors? Warmer and more intense traits tended to give larger numbers. Among the eight emotions, excited produced the largest numbers and bored the smallest, in both models.

The authors say that also explains an odd case. The lion weighs far less than the elephant, yet it gave the largest numbers in Qwen. Along with the cheetah, it has the highest intensity rating of all twenty-eight animals.

Then comes the key contrast. Instead of a prompt, the authors used fine-tuning to put the preference into the weights, across fifty-six models. The training worked. Every model preferred its own animal to a paired one on all forty held-out answers.

But the weight order vanished. The correlation dropped to minus zero point zero five in Qwen and minus zero point two one in Llama, neither of them significant. Different animals still left consistently different numbers. Those numbers just no longer told you how heavy the animal was.

Why? The authors looked at which words become more likely while the model writes numbers. After fine-tuning, it's mainly the first piece of the animal's name, and words with related meanings barely move. With the animal in the prompt, related words rise too. In other words, fine-tuning taught a name. The prompt brought along what the animal is.

So where does the weight come from? In each model's vocabulary, the authors drew an axis from words like small and tiny to words like big and huge. Fifteen animals whose names are single tokens fall along it roughly by weight, with correlations of zero point seven five and zero point six four.

Put together, the authors' account of the path looks like this. Training teaches the model that elephants are big. The sentence in the prompt calls that knowledge up. And the last layers turn it into larger numbers.

They also intervened directly. In Qwen, they pinned two internal directions, one for size and one for speed, at their neutral values. The spread between animals was cut in half, from two point seven seven to one point three one. Pinning two random directions changed almost nothing.

Zooming in further, sixteen late attention heads in Qwen turned out to be critical. Replace their output with the neutral version, and the spread across eight animals falls by ninety-three percent. The ordering by weight goes with it.

Do the same thing in Llama, and the spread only drops by about half, while the weight order survives. In Llama, the part that writes most of the order is the last MLP, the final feed-forward block. It accounts for roughly seventy percent.

Finally, they changed the symbols. Asked to write clothing sizes, S, M, L and X, models that love huge things used the two large sizes more than models that love tiny things, by five point three points in Qwen and four point seven in Llama. With letters that have no size order, nothing moved by more than half a point.

Then they tried DNA-like strings, made only of A, C, G and T. There's no notion of size there. What leaked instead was the first letter of the name. Love the color green, and you get more G's. The average effect is small, though, about zero point three percentage points.

### Comparison

How does this fit with earlier work? The authors don't say it was wrong. Those accounts explain how a trait reaches a student. This paper asks what the data itself says about the trait.

Their answer is that it depends on where the trait lives. A trait trained into the weights mostly leaves its name in the numbers. A trait in the context leaves both the name and the meaning. Either one can be told apart from neutral data, but only the second describes its source.

My read is that this is a useful warning for anyone working with synthetic data. If a dataset looks unrelated to some topic, you may simply not have found the right scale to measure it on.

My read is also that it shouldn't be oversold. A correlation of zero point six nine means weight explains a bit less than half of the variation between animals in Qwen. In Llama, the elephant's balance is only half a point above neutral, and the interval includes zero. This is a statistical trend that shows up over many samples. It's not a way to glance at one list and guess what a model loves.

### Limitations

The paper has no separate limitations section, but several caveats are in the text. First, it tests only two small models, of three to four billion parameters, and the shifts amount to a few percentage points.

Second, not every format works. With clothing sizes, the order by animal weight appeared in Llama but not in Qwen. The internal routes differ too, so a set of heads that's decisive in one model says little about the other.

Third, the warmth and intensity ratings came from Qwen3-4B itself, and the same ratings were used for both models. The authors also note that their explanation rests on the models' weights and behavior, not on a look at the training text.

### Future work

Looking ahead, the authors offer a prediction that can be tested. Weight shouldn't be special. Any quality that text describes as more or less should put the numbers in order. They say the code, and the counts behind every figure, are on GitHub.

My read is that two next steps matter most. One is to try much larger models and see whether the pattern holds. The other is to actually train students on these numbers, and see whether they pick up just a name, or the meaning along with it. This paper analyzes the data and doesn't take that step.

That's today's Daily Frontier Papers. The paper is linked in the description.

