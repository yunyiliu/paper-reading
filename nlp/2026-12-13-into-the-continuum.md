# Into the Continuum: Efficient Semi-Continuous Diffusion LLMs

**让大模型边写边改**

- 论文 Paper: [arXiv 2612.16310](https://arxiv.org/abs/2612.16310)
- 单位 Affiliation: 新加坡国立大学
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-13
- 视频 Videos: —

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇新加坡国立大学的论文，题目叫 Into the Continuum。它要解决的问题是，怎么用很少的数据，把一个普通的自回归大模型，改造成能在连续空间里反复修改答案的扩散语言模型。

论文报告，用 Qwen2.5 的 7B 模型，只多训练大约 11 亿个 token，七个 benchmark 总分 63.89，超过了出发点的 Qwen，也超过了同类的离散扩散模型 Fast-dLLM v2。

### 问题

先说背景。自回归模型一次前向只出一个新 token。扩散语言模型换了个思路，一段位置先空着，分好几轮同时预测、反复修正，块扩散就是一块一块地这么做。

那一个还没定下来的位置，从这一轮到下一轮，该带着什么？常见的离散做法叫 remask，模型猜了个词但没把握，就把它变回 MASK，也就是空白符号。不管刚才猜的是什么，都被抹成了同一个空白。

连续状态的做法不一样，每个位置保留一个向量，记住它刚才大概在往哪个词靠，邻近的位置下一轮也能用上这些信息。

### 以前的方法

连续扩散这条路，LangFlow、ELF 这些工作已经证明，效果能和很强的离散扩散模型相当。但训练量很大。在 OpenWebText 上，ELF 报告用了 452 亿个有效训练 token，还估计 LangFlow 要 5243 亿。

另一条路，是从现成的自回归模型改造。Fast-dLLM v2 就是从自回归模型的权重学会了预测被遮住的 token，但它从没练过，把连续状态当作下一轮的输入。也有从自回归模型改成连续扩散的工作，比如 TESS 2 用了约 450 亿 token，CADD 在代码任务上用了 650 亿。

作者自己先试了两种直接改法，都不行。一种是让 Qwen2.5 的 1.5B 模型照 LangFlow 的方式，从高斯噪声开始生成，加了噪声的 token 能还原得不错，可 16 个测试问题，一个完整回答都没写出来。另一种是在 Fast-dLLM v2 上接着用 MLFM 训练 11 亿个 token，MLFM 是给掩码扩散模型加上连续状态的方法，结果 HumanEval Plus 和 MBPP Plus 两个代码测试只有 8.10% 和 7.03%。

### 核心想法

从这两次失败里，作者得出一个结论。同一个预测器要同时会三件事，从 MASK 起步做第一次预测，读懂中间那些带噪声的连续状态，还要把已经写定的 token 当作上下文。

他们的方法叫 SC-dLLM，也就是半连续扩散语言模型。这张图对比了三种方式。上面的 Fast-dLLM v2，没把握就重新遮住。中间的 ELF，从噪声出发，整段在连续空间里演化。下面的 SC-dLLM，每块从 MASK 开始，没定的位置在连续空间里修正，有把握了就落成 token，写完的块给下一块当上下文。

### 方法

具体怎么做。文本切成连续的块，从左到右一块一块生成，块内部的位置互相看得见，前面写完的块当作上下文。生成时每块 32 个 token，再分成 8 个 token 的小块，每个小块最多走 32 步去噪。

连续状态是这样定义的。每个位置的起点是 MASK 的 embedding 向量，终点是正确 token 的 embedding，中间按时间把两者混合，再加上高斯噪声，噪声两端为零，中间最大。这叫布朗桥，借自 MLFM，作者改成一个块里的位置共用同一个时间。

训练分两个阶段。第一阶段很短，只练两个端点，把回答里一部分 token 遮成 MASK，让模型根据其余 token 和前文还原，再反过来遮另一部分，每个 token 都练到。

第二阶段，把端点训练和中间状态的训练混在一起。中间状态训练时，每个块随机抽一个时间，块里的位置按这个时间加噪，前面的块也带着噪声，模型要还原出原来的 token。不管噪声多大，目标始终是原始 token，用的就是普通的交叉熵。实际设置是，先做 1000 步端点训练，之后两种训练一比一混合。

还有一个细节，输出不再往后错一位。普通自回归模型，在一个位置上预测的是下一个 token，这里每个位置预测的就是它自己。

生成时，每一步模型给出每个位置在整个词表上的概率，按概率把词向量加权平均，就是对它的估计。连续状态朝这个估计走一步，再加一点随机噪声。

什么时候停，看置信度。某个位置最可能的词，概率超过阈值 τ，就提前定下来，变成离散 token，其他位置继续在连续空间里改。一个小块全部定下来，剩下的步数直接跳过。到最后一步还没定的，强制取概率最高的那个词。

### 实验和效果

实验从 Qwen2.5-Instruct 的 1.5B 和 7B 出发，转换数据以数学、科学和代码为主，大约 11 亿个 token，7B 模型在 4 张 H200 上训练。最关键的对照组是 Fast-dLLM v2-FT，用同样的 Qwen 起点、同样的数据和 11 亿 token 预算，做离散块扩散训练。

看表 1。七个 benchmark 里，HumanEval 和 MBPP 各有基础版和加强版测试，所以一共九个分数。7B 这一组，SC-dLLM 平均 63.89，Fast-dLLM v2 是 60.3，Fast-dLLM v2-FT 是 61.0，原版 Qwen2.5-7B 是 58.2。1.5B 这一组，SC-dLLM 是 46.8，比 Fast-dLLM v2 高 1.8 分。

和 Fast-dLLM v2-FT 比，7B 的九个分数全部更高，1.5B 九个里有八个更高。

提升最明显的是代码。7B 上，HumanEval 基础版和加强版到了 71.3 和 64.8，比 Fast-dLLM v2 高 7.9 和 6.3 分。MBPP 到了 69.3 和 59.6，高 6.3 和 7.3 分。

再看训练成本。SC-dLLM 只多用了大约 11 亿 token，论文列的其他模型，Dream 是 5800 亿，LLaDA 是 2.3 万亿，LLaDA-MoE 是 21 万亿。不过图 3 也注明，这些数字不算继承来的自回归预训练，从头训练的扩散模型，则算上了预训练。

那连续状态到底有没有用？作者固定训练好的权重，只换生成方式。换成离散的 remask 生成，平均分低 0.84 到 2.12 分。保留连续状态，但去掉生成时的噪声，1.5B 低 1.56 分，7B 低 1.23 分。

训练里的噪声也很关键。在 1.5B 上，噪声强度取 0.2 最好，比不加噪声高 6.64 分，再加大又会下降。先做端点初始化，比不做高 3.02 分。

再说速度。阈值 τ 取 1.0 时，绝大多数位置要走到最后一步，反而比自回归慢，吞吐只有 Qwen2.5-7B-FT 的 0.72 到 0.85 倍。

阈值降到 0.9，很多位置第一步就能定下来，在 HumanEval 上是 67.24%。这些第一步就定的，近九成是标点、缩进、换行，还有标识符和关键字，都是好猜的 token。

和 τ 取 1.0 相比，0.9 在 HumanEval Plus、MBPP Plus 和 GSM8K 上，吞吐提高到 2.56、2.13 和 2.90 倍，分数掉了 3.27、0.79 和 0.85 分。

### 和以前方法的对比

在 0.9 这个设定下，和官方的 Fast-dLLM v2 比，都在一张 H200 上测。HumanEval Plus 和 MBPP Plus 高 1.83 和 8.47 分，吞吐是它的 1.27 和 1.14 倍。GSM8K 是 82.47 对 83.40，略低一点，吞吐 1.19 倍。

和继续做自回归微调的 Qwen2.5-7B-FT 比，两个代码测试高 10.78 和 6.79 分，吞吐是 1.85 和 1.55 倍。GSM8K 是 82.47 对 82.90，吞吐 2.47 倍。

我的判断是，这篇最有意思的不是多了几分，而是说明在连续空间里改答案，不一定要几百亿 token 从头练，现成的自回归模型花约 11 亿 token 就能转过来，固定权重的对照也说明，分数有一部分确实来自连续状态本身。

我的判断是，也要看到另一面。表 1 里和起点 Qwen2.5-7B 比，SC-dLLM 的 MATH 从 73.3 掉到 61.1，IFEval 从 70.8 掉到 64.3，GPQA 也略低。总分的领先，主要来自代码和 GSM8K。Fast-dLLM v2 的 MATH 也只有 61.6，看起来这是这类改造共同的代价。

### 局限

论文没有单独的局限章节，以下来自正文和附录。第一，表 1 的分数，是在 τ 取 1.0、比自回归还慢的设定下测的，快的 0.9 设定，分数会低一些。

第二，生成设置比较敏感。每个小块只给 8 步去噪时，HumanEval Plus 只有 1.83 分，给到 16 步回到 59.02，32 步是 64.24。小块从 8 个 token 放大到 32 个，HumanEval Plus 掉到 4.88。

第三，只在 Qwen2.5 的 1.5B 和 7B 上试过，生成时总上下文限制在 2048 个 token。MMLU 和 GPQA 是按概率给选项打分，不是让模型真的生成答案。

第四，没有和纯连续扩散的 ELF、LangFlow 在同一套任务上直接比，它们报告的是翻译、摘要和困惑度。

### 未来方向

模型、训练数据和代码，作者都放到了 Hugging Face 和 GitHub 上。论文只在附录提到，配上合适的动作接口，可以往具身方向扩展，做多模态版本，则需要单独的安全评估。

我的判断是，最值得跟的是两件事。一是这套方法放到更大的模型、更长的上下文上还灵不灵，二是 MATH 和指令遵循的掉分能不能补回来。如果能，从现成的自回归模型低成本改出一个能边写边改的扩散模型，会是一条很实用的路。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the National University of Singapore, and it's called Into the Continuum. The question it takes on: can you cheaply turn an ordinary autoregressive language model into a diffusion model that keeps revising its answer in continuous space?

The authors report that with Qwen two point five at seven billion parameters, and only about one point one billion extra training tokens, they reach an overall score of sixty-three point eight nine across seven benchmarks. That beats the Qwen model they started from, and it beats a comparable discrete diffusion model, Fast-dLLM v2.

### Problem

Some background first. An autoregressive model produces one new token per forward pass. A diffusion language model works differently: it leaves a stretch of positions open, then predicts all of them together over several rounds, refining as it goes. Block diffusion runs that process one block of text at a time.

So here's the question. What should a position that isn't settled yet carry from one round into the next? The common discrete answer is remasking. If the model guesses a word but isn't confident, the position goes back to a blank MASK symbol. Whatever the guess was, it's wiped to the same blank.

Continuous states keep something instead. Each position holds a vector that remembers roughly which word it was leaning toward, and neighboring positions can use that in the next round.

### Prior work

On the continuous side, work like LangFlow and ELF has shown that this kind of generation can rival strong discrete diffusion models. The catch is training cost. On OpenWebText, ELF reports forty-five point two billion effective training tokens, and estimates about five hundred twenty-four billion for LangFlow.

The other route is converting an existing autoregressive model. Fast-dLLM v2 learns masked-token prediction from autoregressive weights, but its predictor is never trained to take continuous states as its next input. There are conversions to continuous diffusion too, but they're expensive: TESS 2 used about forty-five billion adaptation tokens, and CADD reports sixty-five billion for its code setting.

The authors first tried two direct conversions, and both failed. In the first, they adapted Qwen two point five at one point five billion parameters to LangFlow's recipe, which starts generation from Gaussian noise. It learned to reconstruct noisy tokens reasonably well, yet on sixteen held-out prompts it never produced a complete answer. In the second, they kept training Fast-dLLM v2 with MLFM, a method that adds continuous states to masked diffusion models, for one point one billion tokens. It scored just eight point one percent and seven point zero three percent on the code tests HumanEval Plus and MBPP Plus.

### Key idea

The lesson they draw from those failures is that one predictor has to do three things at once. It has to start from MASK and make a first guess, read the noisy continuous states in between, and use already-finished tokens as context.

Their method is called SC-dLLM, a semi-continuous diffusion language model. This figure compares the three approaches. At the top, Fast-dLLM v2 predicts and remasks whatever it isn't sure of. In the middle, ELF starts from noise and evolves the whole sequence in continuous space. At the bottom, SC-dLLM starts each block from MASK, refines the unsettled positions continuously, commits them as discrete tokens once confident, and hands each finished block to the next as context.

### Method

Here's how it works. The text is cut into contiguous blocks generated left to right, positions inside a block can see each other, and finished blocks serve as context. At generation time each block is thirty-two tokens, split into sub-blocks of eight, and each sub-block gets at most thirty-two denoising steps.

The continuous state is defined like this. For each position, the start point is the MASK embedding vector and the end point is the correct token's embedding. In between, the state is a time-weighted mix of the two plus Gaussian noise, and that noise is zero at both ends and largest in the middle. This is a Brownian bridge, borrowed from MLFM, and the authors adapt it so that all positions in a block share one time.

Training has two stages. The first is short and trains only the two endpoints. Part of the answer is replaced with MASK and the model recovers it from the remaining tokens and the prefix, then the masked and visible parts swap, so every token gets supervised.

The second stage mixes those endpoint updates with training on the in-between states. For an interior update, each block draws one random time, its positions are noised to that level, earlier blocks are noisy too, and the model has to recover the original tokens. Whatever the noise level, the target is always the original token, trained with ordinary cross-entropy. In practice that means one thousand endpoint updates first, then a one-to-one mix of the two kinds.

One more detail: the output is no longer shifted by one. A normal autoregressive model predicts the next token at each position. Here, each position predicts itself.

At generation time, at every step the model gives a probability over the whole vocabulary for each position. Averaging the word embeddings by those probabilities gives an estimate of what that position probably is. The continuous state takes a step toward that estimate, plus a bit of random noise.

When does a position stop? That's decided by confidence. If its most likely word passes a threshold called tau, it's committed early as a discrete token, while the others keep refining in continuous space. Once a whole sub-block is committed, its remaining steps are skipped. Anything still open at the last step is forced to its most likely word.

### Results

The experiments start from Qwen two point five Instruct at one point five and seven billion parameters, with conversion data that's mostly math, science and code, about one point one billion tokens, and the seven billion model trained on four H200s. The key control is Fast-dLLM v2-FT, trained as a discrete block diffusion model from the same Qwen starting point with the same data and the same one point one billion token budget.

Look at Table 1. HumanEval and MBPP each have an original and an extended test, so the seven benchmarks give nine scores. At seven billion, SC-dLLM averages sixty-three point eight nine, against sixty point three for Fast-dLLM v2, sixty-one for Fast-dLLM v2-FT, and fifty-eight point two for the original Qwen two point five seven B. At one point five billion, SC-dLLM scores forty-six point eight, one point eight points above Fast-dLLM v2.

Against Fast-dLLM v2-FT, SC-dLLM is ahead on all nine scores at seven billion, and on eight of nine at one point five billion.

The clearest gains are in code. At seven billion, HumanEval original and extended reach seventy-one point three and sixty-four point eight, up seven point nine and six point three points on Fast-dLLM v2. MBPP reaches sixty-nine point three and fifty-nine point six, up six point three and seven point three.

Then there's training cost. SC-dLLM uses about one point one billion extra tokens, while the paper lists five hundred eighty billion for Dream, two point three trillion for LLaDA, and twenty-one trillion for LLaDA-MoE. One caveat, spelled out under Figure 3: these budgets leave out inherited autoregressive pretraining, but they include pretraining for diffusion models trained from scratch.

So do the continuous states actually matter? The authors froze the trained weights and changed only the sampler. Switching to discrete remask decoding lowers the average by between zero point eight four and two point one two points. Keeping the continuous states but removing the sampling noise costs one point five six points at one point five billion, and one point two three at seven billion.

Noise during training matters too. At one point five billion, a noise scale of zero point two works best, six point six four points above no noise, and larger noise does worse. Running the endpoint stage first adds three point zero two points.

Now speed. With tau at one, most positions don't commit until the final step, so generation is actually slower than autoregressive decoding: zero point seven two to zero point eight five times the throughput of Qwen two point five seven B FT.

Drop tau to zero point nine, and many positions commit on the very first step: sixty-seven percent on HumanEval. Close to nine in ten of those first-step commits are punctuation, whitespace, indentation, identifiers and keywords, the easy tokens.

Compared with tau at one, zero point nine gives two point five six, two point one three and two point nine times the throughput on HumanEval Plus, MBPP Plus and GSM8K, for score drops of three point two seven, zero point seven nine and zero point eight five points.

### Comparison

At tau zero point nine, against the official Fast-dLLM v2, both measured on one H200. SC-dLLM is one point eight three and eight point four seven points higher on HumanEval Plus and MBPP Plus, at one point two seven and one point one four times the throughput. On GSM8K it scores eighty-two point four seven against eighty-three point four, slightly lower, at one point one nine times the throughput.

Against Qwen two point five seven B FT, the autoregressive control, it's ten point seven eight and six point seven nine points higher on the two code tests, at one point eight five and one point five five times the throughput. On GSM8K it's eighty-two point four seven against eighty-two point nine, at two point four seven times the throughput.

My read is that the interesting part isn't a few more points. It's the evidence that revising answers in continuous space doesn't require tens of billions of tokens from scratch. An existing autoregressive model can be converted with about a billion tokens, and the frozen-weight tests suggest part of the gain really does come from the continuous states.

My read is that there's another side to it. In Table 1, compared with its starting point Qwen two point five seven B, SC-dLLM drops on MATH from seventy-three point three to sixty-one point one, on IFEval from seventy point eight to sixty-four point three, and a little on GPQA. The overall lead comes mainly from code and GSM8K. Fast-dLLM v2 also sits at sixty-one point six on MATH, so this looks like a shared cost of this kind of conversion.

### Limitations

The paper has no separate limitations section, so these come from the text and appendices. First, the Table 1 scores were measured with tau at one, the setting that's slower than autoregressive decoding. The faster zero point nine setting scores lower, for example three point two seven points lower on HumanEval Plus.

Second, the sampler settings are sensitive. With only eight denoising steps per sub-block, HumanEval Plus falls to one point eight three. Sixteen steps bring it back to fifty-nine point zero two, and thirty-two steps to sixty-four point two four. Growing the sub-block from eight tokens to thirty-two drops HumanEval Plus to four point eight eight.

Third, it was only tried on Qwen two point five at one point five and seven billion parameters, with a total generation context limit of two thousand forty-eight tokens. MMLU and GPQA are scored by the likelihood of each answer option, not by having the model generate an answer.

Fourth, there's no head-to-head on the same tasks with the purely continuous models ELF and LangFlow, because those papers report translation, summarization and perplexity instead.

### Future work

The authors have released the models, training data and code on Hugging Face and GitHub. The only forward-looking note is in an appendix: with a suitable action interface the method could be extended to embodied tasks, and a multimodal version would need its own security evaluation.

My read is that two things are worth watching. Does the recipe hold up on larger models and longer contexts, and can the losses on MATH and instruction following be recovered? If so, cheaply converting an existing autoregressive model into one that revises while it writes could become a very practical path.

That's today's Daily Frontier Papers. The paper is linked in the description.

