# Implicit Neural Tokenizers

**分词器也能跟模型一起学**

- 论文 Paper: [arXiv 2612.26601](https://arxiv.org/abs/2612.26601)
- 单位 Affiliation: 剑桥大学 · EPFL · 帝国理工学院
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-18
- 视频 Videos: [YouTube 中文](https://youtu.be/fKRuA-5IaDs) · [YouTube English](https://youtu.be/JoJoAgaXEfA) · [B站](https://www.bilibili.com/video/BV1bcUazkEDW)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇剑桥大学、EPFL 和帝国理工学院合作的论文，题目叫 Implicit Neural Tokenizers，隐式神经分词器，简称 INT。

它想做的事，一句话说，就是让大模型的分词器，也能跟着模型一起训练。

### 问题

先说分词器是什么。大模型读的不是文字，而是 token，分词器负责把一段文字切成 token。现在的前沿大模型，用的都是某种子词分词，一个 token 往往是半个词，或者一个词。

问题在于，分词器通常在模型之前单独训练好，然后在模型的整个生命周期里固定不变。可不同的任务，需要的切法并不一样。

论文列了四类问题。第一，模型看不清 token 内部的字符，比如问 strawberry 里有几个 r。第二，分词器训练语料里少见的领域，比如很多非英语、非拉丁字母的语言，会被切成多得多的 token，成本更高，能放进上下文的内容也更少。

第三叫提示边界问题，提示词如果在一个 token 的中间断开，生成就会出现偏差，代码补全里的填中间，也就是 fill-in-the-middle，对这一点特别敏感。第四，每个 token 分到的计算量是固定的，没法把算力集中到真正重要的内容上。

作者的假设是，这些问题的根源，在于预训练、后训练和推理，都必须用同一个固定的分词器。

### 以前的方法

一条老思路是干脆不要子词分词，直接从字节学。最近比较受关注的，是潜在分词语言模型，比如 DTP、BLT、H-Net 和 Bolmo，其中 DTP 和 H-Net，可以从字节端到端地学会怎么切分。

但论文指出，这类架构要同时维护字节和 token 两条长度不定的序列，批量大的时候很难推理得快，规模变大以后表现如何，也还不确定，所以主流仍然是子词模型。

想在子词模型上直接学一个固定词表，难点在于它是离散的，没法反向传播，搜索空间也大得离谱。论文算过，一个 32000 个 token、每个最多 4 个字节的词表，可能的组合大约是 10 的 17 万 8 千多次方。以前的工作，要么固定词表，只学怎么切，要么只在 13 个现成的分词器里挑一个。

### 核心想法

这篇的核心想法是，用一个神经网络来充当分词器。它对外的接口和普通分词器一样，但词表和切分规则，都是由网络参数，加上一个代表分词器的向量，重建出来的。

作者先让这个网络同时模仿很多现成的分词器，每个分词器对应一个向量。这样就得到一个连续的分词器空间，空间里的每个点都是一个分词器，然后用强化学习，在这个空间里找更好的点。

### 方法

看这张图。上面是普通的子词大模型，分词器在外面，固定不动。下面是 INT 版本，词表、切分和 token 向量，都换成可以训练的模块，分词器用强化学习训练，模型照常反向传播。

词表怎么重建。把词表看成一棵前缀树，从 256 个单字节出发，网络对每个节点预测，后面能接哪些字节，以及这个节点本身是不是一个 token，用广度优先搜索一路展开，就得到整个词表。

切分规则叫 Uni-context-gram，是在经典的 Unigram 上扩展出来的。Unigram 给每个 token 一个分数，选总分最高的切法，新方法再加一项，让分数还取决于这个 token 前面的文字。论文在附录里证明，理论上它能表达所有前缀一致的切分方式，包括 BPE、Unigram 和 WordPiece。

支撑这些预测的，是一个大约 9500 万参数的小网络，一个字节一个字节地读。它用 GRU 这种循环结构，而不是注意力，这样展开前缀树更快，而且词表重建好以后，切分只需要 Viterbi 解码，也就是一种动态规划，不用再跑神经网络。

训练分两步。第一步，从 Hugging Face 上的 7624 个分词器里，选 1000 个让网络模仿。论文报告，在 Llama-3.2-1B 和 Qwen3-1.7B 上，用 INT 替换原来的分词器，切分边界的 F1 平均是百分之 99.6，模型的 bits-per-byte 只高了百分之 0.6。

第二步是端到端训练。在分词器空间里，以原分词器为中心放一个高斯分布，每一步采样几个分词器，看大模型在它们下面的损失，比原分词器低，奖励就高，反之就低，再用策略梯度更新这个分布。

词表变了，token 向量怎么办。论文用一个超网络来预测，新 token 的向量，是它在原词表里各个组成部分的向量取平均，再加一个小的修正。大模型和超网络，照常用反向传播训练。

成本方面，作者说训练的计算量，大约是固定分词器微调的三分之四倍，多出来的，是用原分词器再跑一次前向，算奖励的基准。推理时只用最终的一个分词器，把词表和向量存下来就行，和普通子词模型一样，没有额外开销。

### 实验和效果

实验用 Llama-3.2-1B 和 Qwen3-1.7B，四个任务。字符理解，比如拼写单词、交换字母。长上下文，在文本里插入泰语的干扰内容。数学，用 GSM-Hard，里面有很长的多位数。还有代码的填中间，切口落在任意字符上。每个结果都是三个随机种子的平均。

对比有两个基线。一个是原分词器固定不动，正常微调。另一个是在原分词器附近随机采样分词器，但不根据奖励更新，用来区分到底是学习起了作用，还是采样本身起了作用。

结果在表 1。8 组对比里，有 6 组，端到端训练明显好于两个基线。

字符理解上，Llama 从 76.3 提到 92.1，Qwen 从 81.2 提到 92.3。分词器自己学成了接近按字节切，Llama 的词表从 12 万 8 千左右，缩到只有 379 个 token。

数学上，Llama 原来的分词器把数字三位一组来切，训练后学会了一位一位地切，精确匹配从 14.0 提到 22.6。

代码填中间，Llama 从 20.3 提到 32.5，Qwen 从 26.1 提到 41.2。分词器学会了缩小词表、用更短的 token，这样切口落在 token 中间的情况就少了。

不过要说清楚，这里有一部分提升，只靠随机采样分词器就能拿到，作者解释为一种正则化，让模型适应不同的切法。真正学习分词器，在这个基础上，又分别多了 4.6 和 6.9 个点。

长上下文上，分词器学会了把泰语干扰内容压得更紧，Qwen 从 75.9 提到 78.0。

### 和以前方法的对比

第二组实验，是和手工的分词器迁移比。常规做法是为新语言单独训练一个分词器，初始化 token 向量，再继续训练。作者把 Qwen3-1.7B 迁移到希腊语、韩语、土耳其语和希伯来语，基线是每种语言专门训练的、12 万 8 千词表的 BPE。

INT 的做法，是在奖励里再加一项压缩奖励，一步端到端训练。论文报告，平均每个字节的 token 数减少了一半以上，压缩程度接近手工迁移，准确率持平，平均 49.7 对 49.4。

更有意思的是右边这张图。训练完再把原来的 Qwen 分词器换回去，INT 训练的模型基本保住了准确率，手工迁移的模型，比原模型平均掉了 8 个点，希腊语掉了 15 个点。作者的解释是，端到端训练从原分词器出发，一点一点移开，一路上见过很多种切法。

也要看清没赢的地方。Llama 的长上下文，和基线没有显著差别，Qwen 的数学还小幅下降了 2.2，因为 Qwen 原本就按单个数字切，作者认为下降来自采样分词器带来的噪声。

我的判断是，这篇最大的价值，是在潜在分词模型之外，给了另一条路，保留子词模型的架构和推理效率，只把分词器变成能学的东西，对已经训练好的模型来说，这条路更现实。

### 局限

作者自己说，训练用的 token 很少，最多大约 10 亿，任务也是专门设计的、对切分方式敏感的任务，而且只做了文本。另外，论文里实验的模型，只有 1B 到 1.7B 这个量级。

附录里还提到，Llama 3 和 Qwen 3 的预分词规则带有向前看，INT 在一些情况下没法完全复现。

作者也试了直接用策略梯度更新网络本身，其中采样词表这条路，很容易发散，单独用时，比固定分词器还没有提升。

### 未来方向

作者提到的方向有，更大规模的训练，以及用 INT 从头预训练模型，扩展到音频等其他模态，让参考分词器的集合不再固定，还有用更密集的奖励。代码的 GitHub 链接，论文首页就有。

我的判断是，接下来要看它在更大的模型、更自然的任务上能不能站住。目前的提升，大多来自原分词器明显不适合的任务，原分词器本来就合适的时候，比如 Qwen 的数学，收益就很有限。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Cambridge, EPFL and Imperial College London, and it's called Implicit Neural Tokenizers, or INTs for short.

The goal fits in one line: make the tokenizer of a language model something you can train along with the model.

### Problem

First, what a tokenizer does. A language model doesn't read text, it reads tokens, and the tokenizer decides how a string gets cut into them. Every frontier model uses some form of subword tokenization, where a token is often a piece of a word or a whole word.

Here's the catch. The tokenizer is usually trained separately, before the model, and then frozen for the model's whole life. But different tasks want different ways of cutting text.

The paper lists four kinds of trouble. One, models struggle with what's inside a token, like counting the r's in strawberry. Two, domains that were rare in the tokenizer's training data, including many non-English languages and non-Latin scripts, get split into far more tokens, which costs more and fits less into the context window.

Three is the prompt boundary problem: when a prompt stops in the middle of what would normally be one token, generation gets biased, and code completion in the middle of a file, fill-in-the-middle, is especially sensitive to it. Four, every token gets the same fixed amount of compute, so the model can't spend more on the parts that matter.

The authors' hypothesis is that all four come from one root cause: having to use the same fixed tokenizer for pretraining, post-training and inference.

### Prior work

One long-running answer is to drop subword tokenization and learn straight from bytes. The recent wave here is latent tokenization models, such as DTP, BLT, H-Net and Bolmo, and DTP and H-Net learn how to segment bytes end to end.

But the paper points out the costs. These architectures juggle two variable-length sequences, bytes and latent tokens, which makes fast serving at large batch sizes hard, and how they scale is still uncertain. So subword models remain the default.

Learning a fixed subword vocabulary directly is hard for two reasons. It's discrete, so you can't backpropagate through it, and the search space is absurd: by the paper's count, a vocabulary of thirty-two thousand tokens of up to four bytes each has around ten to the power of one hundred seventy-eight thousand possibilities. Earlier work either kept the vocabulary fixed and learned only how to split, or picked among thirteen ready-made tokenizers.

### Key idea

The key idea is a neural stand-in for the tokenizer. To the outside it behaves like an ordinary tokenizer, but its vocabulary and its splitting rule are both rebuilt from network weights plus one vector that identifies the tokenizer.

The authors first train this network to imitate many existing tokenizers at once, each with its own vector. That gives a continuous tokenizer space, where every point is a tokenizer, and reinforcement learning can then search that space for better points.

### Method

Here's the picture. On top, a normal subword model, with the tokenizer outside and frozen. Below, the INT version, where vocabulary, segmentation and token embeddings are all trainable pieces: the tokenizer learns by reinforcement learning, and the model learns by ordinary backpropagation.

How does it rebuild a vocabulary? Treat the vocabulary as a prefix tree. Starting from the two hundred fifty-six single bytes, the network predicts for each node which bytes can follow and whether the node is itself a token, and a breadth-first search expands the tree into the full vocabulary.

The splitting rule is called Uni-context-gram, an extension of the classic Unigram method. Unigram gives each token a score and picks the split with the highest total; the new version adds a term so the score also depends on the text before the token. The appendix proves that, in principle, it can express any prefix-consistent tokenization, which covers BPE, Unigram and WordPiece.

All of these predictions come from one small network of about ninety-five million parameters that reads one byte at a time. It uses a GRU, a recurrent design, rather than attention, which keeps expanding the tree fast, and once the vocabulary is rebuilt, tokenizing needs no neural network at all, just Viterbi decoding, a dynamic-programming search.

Training happens in two stages. First, the network learns to imitate one thousand of the seven thousand six hundred twenty-four tokenizers on the Hugging Face hub. The paper reports that, swapped in for the original tokenizers of Llama 3.2 1B and Qwen3 1.7B, the INT matches token boundaries with an average F1 of ninety-nine point six percent, at just zero point six percent higher bits per byte.

Second, end-to-end training. Put a Gaussian distribution over the tokenizer space, centered on the original tokenizer, and sample a few tokenizers each step. If the model's loss under a sample is lower than under the original, that sample gets a higher reward, and a policy gradient shifts the distribution accordingly.

When the vocabulary changes, the model needs embeddings for new tokens. A hypernetwork predicts them: the average of the original embeddings of the pieces that make up the new token, plus a small learned correction. The model and the hypernetwork train with backpropagation as usual.

On cost, the authors say training takes about four thirds of the compute of fine-tuning with a fixed tokenizer, the extra being one more forward pass under the original tokenizer to compute the reward baseline. At inference you keep a single final tokenizer and store its vocabulary and embeddings, so there's no overhead compared with a normal subword model.

### Results

The experiments use Llama 3.2 1B and Qwen3 1.7B on four tasks. Character understanding, like spelling a word or swapping letters. Long context, with Thai filler text inserted as noise. Maths, using GSM-Hard, which has very long multi-digit numbers. And code fill-in-the-middle, with the gaps cut at arbitrary characters. Every result is a mean over three seeds.

There are two baselines. One keeps the original tokenizer fixed and fine-tunes normally. The other samples tokenizers around the original but never updates on the reward, which separates the effect of learning from the effect of sampling alone.

The results are in Table 1. In six of the eight comparisons, end-to-end training clearly beats both baselines.

On character understanding, Llama goes from seventy-six point three to ninety-two point one, and Qwen from eighty-one point two to ninety-two point three. The tokenizer learns to cut almost byte by byte, and Llama's vocabulary shrinks from about a hundred and twenty-eight thousand tokens to three hundred seventy-nine.

On maths, Llama's original tokenizer groups digits in threes. After training it splits digits one at a time, and exact match rises from fourteen to twenty-two point six.

On code fill-in-the-middle, Llama goes from twenty point three to thirty-two point five, and Qwen from twenty-six point one to forty-one point two. The tokenizer learns a smaller vocabulary with shorter tokens, so a cut lands inside a token less often.

To be fair about it, part of that gain comes from random tokenizer sampling alone, which the authors explain as a form of regularization that gets the model used to varied splits. Actually learning the tokenizer adds another four point six and six point nine points on top.

On long context, the tokenizer learns to compress the Thai noise harder, and Qwen goes from seventy-five point nine to seventy-eight.

### Comparison

The second experiment compares against manual tokenizer transfer, the usual way to specialize a model to a language: train a new tokenizer, initialize embeddings for it, then keep training. The authors transfer Qwen3 1.7B to Greek, Korean, Turkish and Hebrew, against a baseline of a purpose-trained BPE tokenizer with a hundred and twenty-eight thousand tokens for each language.

The INT version just adds a compression term to the reward and trains end to end in one step. The paper reports it more than halves tokens per byte, gets close to manual transfer on compression, and matches it on accuracy, forty-nine point seven against forty-nine point four on average.

The more interesting result is in the right-hand chart. After training, swap the original Qwen tokenizer back in: the INT-trained model largely keeps its accuracy, while the manually transferred model loses eight points on average against the original model, and fifteen on Greek. The authors' explanation is that end-to-end training starts from the original tokenizer and moves away gradually, seeing many tokenizations along the way.

It doesn't win everywhere. On Llama long context there's no significant difference, and on Qwen maths there's a small drop of two point two, since Qwen already splits digits one by one, which the authors attribute to noise from sampling tokenizers.

My read is that the paper's real value is a second route besides latent tokenization: keep the subword architecture and its serving efficiency, and only make the tokenizer learnable, which is far more practical for models that are already trained.

### Limitations

The authors note they train on few tokens, up to about one billion, on tasks designed to be sensitive to tokenization, and on text only. On top of that, the models tested are small, one to one point seven billion parameters.

The appendix also notes that Llama 3 and Qwen 3 pre-tokenize with a rule that looks ahead, which INTs sometimes can't reproduce exactly.

And when the authors tried updating the network itself with policy gradients, sampling the vocabulary proved prone to divergence, and on its own it failed to beat the fixed tokenizer.

### Future work

The directions the authors name are larger-scale training and pretraining models with INTs from scratch, other modalities such as audio, an open-ended rather than fixed set of reference tokenizers, and denser rewards. The GitHub link for the code is on the paper's first page.

My read is that the real test is whether this holds up on bigger models and more natural tasks. So far, the gains come mostly where the original tokenizer is a poor fit, and when it's already a good fit, as with Qwen on maths, there's little to gain.

That's today's Daily Frontier Papers. The paper is linked in the description.

