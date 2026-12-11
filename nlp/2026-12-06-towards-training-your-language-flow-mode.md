# Towards Training Your Language Flow Model from Scratch

**图像生成的方法拿来写文字**

- 论文 Paper: [arXiv 2612.06003](https://arxiv.org/abs/2612.06003)
- 单位 Affiliation: Black Forest Labs
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-06
- 视频 Videos: [YouTube 中文](https://youtu.be/jn4G6_9gGWo) · [YouTube English](https://youtu.be/tBBZmw9f3Ss) · [B站](https://www.bilibili.com/video/BV1ahCMzKEBE)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 Black Forest Labs 的论文，题目叫，从零开始训练你的语言 flow 模型。

简单说，他们把图像生成里最主流的 flow matching，搬到了语言模型上，只用开源数据，从零训练了一个 80 亿参数的模型，叫 FLUNG，还把怎么训才不会失败讲得很清楚。

### 问题

先说背景。扩散模型和 flow 模型，现在是图像、音频、视频生成的标准做法。但它们常用的均方误差目标，默认数据是连续的、近似高斯分布的，而文字是一个个离散的 token，这个假设从根上就不对。

已经有人用变分 flow matching 做语言模型，但论文认为，这些工作大多还是概念验证，评测的是无条件生成的困惑度，或者翻译、摘要这类窄任务。它能不能回答问题、听指令、做数学、写代码，还不清楚。

### 以前的方法

今天的主流大模型是自回归的，一次只生成一个 token。另一条路是离散扩散，训练时把 token 遮住，或者换成随机 token，再学着还原，这样可以一次并行生成多个 token，LLaDA 和 Dream 已经做到了 7B、8B 的规模。它们用的 masked 扩散，问题是一个 token 一旦确定，就不能再改。

还有一条路是连续扩散，把 token 变成向量，在向量上加噪去噪。和这篇同期的 Sigma 也做到了 8B，但它从预训练好的自回归模型热启动，还加了自回归损失。它用均方误差训练，词向量塌缩到少数几个维度，只好再加正则项补救。

### 核心想法

这篇用的是变分 flow matching。每个 token 先变成一个向量，往上加高斯噪声，模型看着带噪的向量，在每个位置输出整个词表上的概率分布，用交叉熵训练，这对离散数据是最自然的选择。好处是，直到最后一步，每个位置的 token 都还能改，而且可以直接用连续 flow 的蒸馏方法来加速。

但论文发现，直接照搬图像的训练配方是会失败的。它的核心贡献，是一个叫可解码边界的分析，算出噪声加到多大时，单看带噪输入就认不出 token 了，再围绕这个边界设计训练。

### 方法

先看失败是什么样。作者用 3.6 亿参数的小模型做实验，词向量不加约束，这张图里，它的平方长度涨了 8 倍。结果在 t 等于 0.9，也就是输入几乎全是噪声的时候，模型还能直接认出 71% 的 token，交叉熵从 7.6 掉到 0.6。换句话说，模型靠把向量变长来提高信噪比，题目变得太简单，大部分噪声区间学不到东西。

第一步修正，是把词向量归一化到一个固定长度，让它没法再靠变长作弊。以前的工作，通常把这个长度定成向量维度的平方根。

第二步，作者发现这个长度本身就是关键超参数。他们推出一个可解码边界，噪声低于它，只看带噪输入就能认出 token，高于它，就只能靠语言本身的规律去猜。按他们的设置，长度取维度的平方根，边界在 0.85 左右，长度取 1.2，边界在 0.19 左右。也就是说，用老办法，真正有用的训练信号只剩靠近纯噪声的一小段。

所以作者选了 1.2 这个小长度，再把训练时噪声水平的分布，中心放在边界附近，两边各加一条很薄的均匀分布。这样一来，在 t 等于 0.9 的时候，单看输入能认出的 token 一直只有大约 4%，不再泄题。图 4 是效果，用 MAUVE 衡量，也就是生成文本和真实文本的分布有多接近，长度 1.2 得到 0.58，平方根长度配固定调度是 0.46，换成 LangFlow 的可学习调度只有 0.39。

第三步，把它变成真正能对话的语言模型。作者用半自回归的方式，文本按块生成，块内并行去噪，块与块之间从左到右。训练时每篇文档放一份干净的、一份加噪的，而且第一块的长度是随机的，这样任意长度的提问，结尾都正好落在块的边界上。

然后放大到 8B。预训练用了大约 0.82 万亿 token，再加 2000 亿 token 的中期训练，加起来大约 1 万亿。全部是开源数据，没有用任何预训练模型来初始化，唯一借用的是 Qwen3 的分词器。之后再做监督微调，块大小改成 128 个 token。

接着是蒸馏。微调后的模型每生成一个 128 token 的块，要做 256 次前向计算，因为采样时用了 self-conditioning guidance。作者先做 guidance 蒸馏，让学生一次前向就复现老师的结果，每一步的成本减半。再做 flow map 蒸馏，让学生直接从老师轨迹上的一个点，跳到很远的另一个点，用更少的步数生成。

最后是强化学习。难点在于，flow 模型算不出一段回答的对数似然，而 DPO 和 GRPO 都要用它。作者的办法是，用一次前向得到的交叉熵，叫能量，当作似然的替代，先用 DPO 做离线训练，再用 GRPO 做在线训练。

### 实验和效果

先看最关键的公平对比。1B 规模下，作者训练了四个模型，结构、数据、训练量都一样，分别是自回归、masked 扩散、均匀噪声扩散，和 FLUNG。七项任务上，自回归模型都明显领先。每步只生成一个 token 时，FLUNG 平均 23.3，masked 扩散 24.1，基本打平。

区别出现在并行解码上。步数压缩以后，FLUNG 掉分比 masked 扩散少得多。每步 4 个 token 时，它在七项里五项领先，每步 8 个 token 时，七项全部领先。这是论文最核心的证据，flow 模型更扛得住并行解码。

再看 8B 的预训练版本，表 1。GSM8K 数学题 74.24，高于 LLaDA 的 70.34，MATH 是 39.74，和 Dream 的 39.64 持平，而 Dream 是从训练了 18 万亿 token 的 Qwen2.5 初始化的。代码上，HumanEval 领先 LLaDA，MBPP 落后。

强化学习的效果在图 7。代码和数学七项平均分，蒸馏后是 41.4，DPO 之后 50.8，在线强化学习之后 56.8。IFEval 指令遵循从 54.3 提到 77.1。变化最大的是事实性，SimpleQA 答错率从 97% 降到 34%，问它虚构的人和事，瞎编率从 100% 降到 10%。论文说，这是因为模型学会了没把握时不答，而不是乱猜。

最终结果在表 2。每次前向生成约 2 个 token 时，GSM8K 88.9，MATH 51.0，HumanEval 71.7，IFEval 76.3。约 4 个 token 时几乎不变，GSM8K 89.1，MATH 50.3。加上提前停止，可以到 4.8 和 6.5 个 token。而表里大多数基线每次前向只生成 1 个。

### 和以前方法的对比

和离散扩散比，论文称 FLUNG 在数学、代码和指令遵循上追平或超过了之前的开源基线。具体到 iLLaDA 8B，FLUNG 在 MATH 上落后，在 GSM8K 和代码上持平或领先。开放式对话 MT-Bench 上，它和 LLaDA、Dream 差不多，落后于 LLaDA 1.5 和 iLLaDA。

和同期的 Sigma 比，每次前向 2 个 token 时，Sigma 的数学和代码更好，MATH 有 68.8。但加速到每次前向 3.6 个 token，Sigma 的 GSM8K 从 89.2 掉到 68.1，MATH 掉到 32.3。作者认为，Sigma 的优势主要来自自回归模型的热启动。

和自回归模型比，差距还很明显。OLMo 3 7B 的 GSM8K 是 92.6，MATH 87.3，HumanEval 83.5，论文自己也承认，在大多数测试上 FLUNG 明显落后。

我的判断是，这篇最有价值的不是又多了一个 8B 模型，而是可解码边界这个分析。它给出了一个算得出来的理由，解释图像配方为什么在文字上失败，词向量长度该怎么选，对做语言扩散的人很实用。

### 局限

作者自己列了几条局限。第一，半自回归训练要把每篇文档放两份，干净的一份当上下文，加噪的一份做监督，训练计算量大约是同样数据下自回归训练的两倍。

第二，采样时块的大小是固定的。第三，8B 模型只训练了 1 万亿 token，比现代自回归模型，和从自回归初始化的扩散模型都少得多。

第四，关于词向量长度的消融，没有把长度本身的作用，和噪声调度的其他选择完全分开。如果在平方根长度下单独搜索调度，能不能追上，还没有验证。

附录里还有一个容易被忽略的结果。在多选题测试上，1B 的 FLUNG 每一项都落后同规模的 masked 扩散，作者认为主要是因为 flow 模型的似然只能估计，问题不一定出在模型本身。到了 8B，作者说它在多选题上和离散扩散更接近了，但 MMLU 是 48.65，LLaDA 8B 是 65.95，差距不小。

### 未来方向

作者提到的方向，一是让模型根据上下文自己决定块的大小，二是继续加大预训练数据，看语言 flow 模型在相近算力下，能多接近前沿的开源自回归模型。模型权重已经公开。

我的判断是，扛得住并行解码，再加上能蒸馏，是 flow 路线最值得关注的地方。但现在它离自回归模型还有明显距离，而且论文报告的是每次前向生成多少 token，不是实际的延迟，真实的速度优势，还要看部署到服务系统里的表现。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Black Forest Labs, and it's called Towards Training Your Language Flow Model from Scratch.

The short version: they take flow matching, the workhorse of modern image generation, and apply it to language. They train an eight billion parameter model called FLUNG from scratch on open data only, and they explain in detail what makes the training work and what makes it fail.

### Problem

Some background. Diffusion and flow models are the standard way to generate images, audio and video. But their usual mean squared error objective quietly assumes the data is continuous and roughly Gaussian. Text is made of discrete tokens, so that assumption is wrong from the start.

Variational flow matching has been tried on language before. But the paper argues those efforts were mostly proofs of concept, judged on unconditional perplexity or narrow tasks like translation and summarization. So it remained unclear whether a language flow model can do what we expect from a modern language model: answer prompts, follow instructions, solve math problems and write code.

### Prior work

Today's mainstream language models are autoregressive. They produce one token at a time. The main alternative is discrete diffusion, which corrupts tokens by masking them or swapping in random ones, then learns to undo that, so it can generate several tokens in parallel. LLaDA and Dream have scaled this to seven and eight billion parameters. The catch with their masked diffusion is that once a token is committed, it can't be revised.

A third line is continuous diffusion, where tokens become vectors and the noise is added to the vectors. A concurrent model called Sigma also reached eight billion parameters, but it was warm-started from a pretrained autoregressive model and kept an extra autoregressive loss. It also trained with mean squared error, its token embeddings collapsed to a few effective dimensions, and it needed an extra regularizer to fix that.

### Key idea

This paper uses variational flow matching. Each token is mapped to a vector, Gaussian noise is added, and the model reads the noisy vectors and outputs a probability distribution over the whole vocabulary at every position, trained with cross-entropy, the natural loss for categorical data. The benefit is that every token can still change until the very last step, and the model can borrow the distillation tools built for continuous flows to sample faster.

But the paper finds that simply copying the image recipe fails. Its central contribution is an analysis of what the authors call the decodability boundary: the noise level beyond which you can no longer read a token off its noisy input. The training is then designed around that boundary.

### Method

First, the failure. The authors run a small three hundred sixty million parameter model with unconstrained embeddings, and as this figure shows, the squared length of the embeddings grows eight-fold. At a noise level of zero point nine, where the input is almost pure noise, the model can still read off seventy-one percent of the tokens directly, and the cross-entropy drops from seven point six to zero point six. In other words, the model inflates its vectors to raise the signal-to-noise ratio, the task becomes trivial, and most of the noise range teaches it nothing.

Fix number one is to normalize the embeddings to a fixed length, so the model can't cheat by growing them. Earlier work usually set that length to the square root of the embedding dimension.

Fix number two: the authors show that this length is itself a critical hyperparameter. They derive a decodability boundary. Below it, the noisy input alone identifies the token; above it, the model has to fall back on what it knows about language. In their setup, a length equal to the square root of the dimension puts the boundary at about zero point eight five, while a length of one point two puts it at about zero point one nine. So with the old choice, the useful training signal is squeezed into a narrow band next to pure noise.

So they pick the small length of one point two, and center the distribution of training noise levels on the boundary, with two thin uniform tails on either side. With that, at a noise level of zero point nine, only about four percent of tokens can be read straight off the input throughout training, so the input no longer gives the answer away. Figure four shows the payoff in MAUVE, a measure of how close generated text is to real text: zero point five eight at length one point two, zero point four six with the square-root length and a fixed schedule, and zero point three nine with the learned schedule from LangFlow.

Step three turns this into a usable language model. Generation is semi-autoregressive: text comes in blocks, tokens inside a block are denoised in parallel, and blocks go left to right. During training each document appears twice, once clean and once noisy, and the first block has a random length, so a prompt of any length ends exactly on a block boundary.

Then they scale to eight billion parameters. Pretraining covers about zero point eight two trillion tokens, followed by two hundred billion tokens of mid-training, roughly one trillion in total. It's all open-source data, with no pretrained model used for initialization; the only borrowed piece is the Qwen3 tokenizer. Supervised fine-tuning follows, with the block size raised to one hundred twenty-eight tokens.

Next comes distillation. The fine-tuned model needs two hundred fifty-six forward passes for every one hundred twenty-eight token block, because sampling uses self-conditioning guidance. A first student learns to reproduce that guided prediction in a single pass, which halves the cost of each step. A second student, trained with flow map distillation, learns to jump straight between distant points of the teacher's trajectory, so it needs far fewer steps.

Finally, reinforcement learning. The difficulty is that a flow model has no tractable log-likelihood for an answer, and both DPO and GRPO rely on one. The authors use the cross-entropy from a single forward pass, which they call the energy, as a stand-in, running offline DPO first and then online GRPO.

### Results

Start with the key controlled comparison. At one billion parameters, the authors train four models with the same architecture, data and budget: autoregressive, masked diffusion, uniform-noise diffusion, and FLUNG. The autoregressive model is clearly ahead on all seven tasks. At one token per step, FLUNG averages twenty-three point three and masked diffusion twenty-four point one, roughly a tie.

The difference shows up under parallel decoding. As the step budget shrinks, FLUNG loses far less than masked diffusion. At four tokens per step it leads on five of the seven tasks, and at eight tokens per step on all seven. That's the paper's core evidence that flow models hold up better when you decode in parallel.

Next, the eight billion parameter base model, in Table one. On GSM8K math it scores seventy-four point two four, above LLaDA's seventy point three four. On MATH it gets thirty-nine point seven four, level with Dream's thirty-nine point six four, even though Dream starts from Qwen2.5, which was pretrained on eighteen trillion tokens. On code, it beats LLaDA on HumanEval but trails it on MBPP.

Reinforcement learning, in Figure seven, helps a lot. The average over seven code and math benchmarks goes from forty-one point four after distillation, to fifty point eight after DPO, to fifty-six point eight after online RL. Instruction following on IFEval rises from fifty-four point three to seventy-seven point one. The biggest shift is in factuality: wrong answers on SimpleQA fall from ninety-seven percent to thirty-four percent, and fabrication about made-up entities falls from one hundred percent to ten percent. The paper attributes this to the model learning to abstain when unsure rather than guess.

The final numbers are in Table two. At about two tokens per forward pass, FLUNG scores eighty-eight point nine on GSM8K, fifty-one point zero on MATH, seventy-one point seven on HumanEval, and seventy-six point three on IFEval. At about four tokens per pass the scores barely move: eighty-nine point one on GSM8K and fifty point three on MATH. With early stopping, that rises to four point eight and six point five tokens per pass. For comparison, most baselines in the table generate one token per forward pass.

### Comparison

Against discrete diffusion, the paper says FLUNG matches or beats earlier open baselines across math, code and instruction following. Specifically against iLLaDA 8B, it trails on MATH but matches or leads on GSM8K and coding. On the open-ended chat benchmark MT-Bench, it's on par with LLaDA and Dream and behind LLaDA 1.5 and iLLaDA.

Against the concurrent Sigma, at two tokens per forward pass Sigma is better on math and code, with sixty-eight point eight on MATH. But push Sigma to three point six tokens per pass and its GSM8K drops from eighty-nine point two to sixty-eight point one, and MATH to thirty-two point three. The authors attribute Sigma's edge mainly to its autoregressive warm start.

Against autoregressive models, the gap is still clear. OLMo 3 7B scores ninety-two point six on GSM8K, eighty-seven point three on MATH and eighty-three point five on HumanEval, and the paper itself says FLUNG trails by a clear gap on most benchmarks.

My read is that the most valuable part isn't one more eight billion parameter model. It's the decodability boundary analysis. It gives a calculable reason why the image recipe breaks on text, and how to choose the embedding length, which is practical guidance for anyone building diffusion language models.

### Limitations

The authors list several limitations. First, semi-autoregressive training packs every document twice, a clean copy as context and a noisy copy for supervision, which roughly doubles training compute compared with autoregressive training on the same data.

Second, sampling still uses a fixed block size. Third, the eight billion parameter model saw only one trillion tokens, far less than modern autoregressive models and autoregressively initialized diffusion models.

Fourth, the embedding-length ablation doesn't fully separate the effect of the length itself from other choices in the noise schedule. Whether a separate schedule search at the square-root length would close the gap is untested.

There's also a result in the appendix that's easy to miss. On multiple-choice benchmarks, the one billion parameter FLUNG trails same-size masked diffusion on every task, and the authors attribute most of that to the way likelihood has to be estimated for a flow model, not to the model itself. At eight billion parameters they say it's more competitive with discrete diffusion, but its MMLU score is forty-eight point six five against sixty-five point nine five for LLaDA 8B, a sizeable gap.

### Future work

Looking ahead, the authors want the model to choose its block size from context, and to scale pretraining further to see how close language flow models can get to frontier open autoregressive models at comparable compute. The model weights are available.

My read is that robustness to parallel decoding, combined with distillation, is what makes the flow route worth watching. But it still trails autoregressive models by a clear margin, and the paper reports tokens per forward pass, not measured latency, so the real speed advantage has yet to be shown in a production serving system.

That's today's Daily Frontier Papers. The paper is linked in the description.

