# Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality

**代码检索榜单漏标了正确答案**

- 论文 Paper: [arXiv 2612.33656](https://arxiv.org/abs/2612.33656)
- 单位 Affiliation: GigaCode 研究中心 · YSDA 应用 AI 研究所
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-23
- 视频 Videos: [YouTube 中文](https://youtu.be/UI4Ou_bsP18) · [YouTube English](https://youtu.be/-B6Ky_XNStM) · [B站](https://www.bilibili.com/video/BV1FdUDzUE7F)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 GigaCode 研究中心和 YSDA 应用 AI 研究所的论文，标题叫 Hidden Positives，隐藏的正例，副标题是，为什么代码检索的 benchmark 会低估模型的真实水平。

这篇论文其实做了两件事。一是指出，现有的代码检索评测，把很多正确答案判成了错。二是用语义筛选的办法，造了一个将近 2 亿对的训练集，训练出一组代码检索模型。

### 问题

先说背景。代码检索，就是用一句话，比如“Python 怎么把字符串转成日期”，从一大堆代码里找出能用的函数。背后靠的是 embedding 模型，把文字和代码都变成向量，看谁离得近。代码搜索和代码 RAG，都靠它。

问题出在评测上。常见的做法是，每个查询只配一段标准答案代码，其他代码一律算错。可同一个需求，往往有好几种写法都对。模型找到了另一种正确的写法，评测不给分。作者把这些被漏标的正确答案，叫做隐藏的正例。

论文表 4 举了例子。查询是“Python 删除字典里的元素”，标注的答案是一个删除若干个键的函数，而另一个先取出值、再删掉这个键的函数，同样满足需求，却被标成了不相关。

### 以前的方法

而且，不同 benchmark 对“相关”的定义本来就不一样。CodeSearchNet 和 CoSQA 假设，一个查询只有一个正确答案。CoSQA+ 允许多个正确答案，由 DeepSeek-V3 打标签，再加人工抽查。CSN-Query 是 99 个真实开发者的查询，人工按 0 到 3 分打分，可以给部分分，但标注员之间的一致性只是中等。

结果就是，同一对查询和代码，在一个数据集里可能拿 1 分或 2 分，在另一个数据集里却被判成不相关，跨 benchmark 比较模型就不稳定。

训练数据也有类似的问题。以前大多用启发式规则造训练对，比如把函数的注释当作文本，配上函数本身。但注释可能过时，可能太笼统，甚至描述的是别的功能。

### 核心想法

作者的核心想法是，按语义判断相关，看代码能不能回答查询，而不是看它是不是那唯一的标准答案。评测时，让一个大模型统一重新打标签。训练时，也靠大模型监督来筛数据。

第一步，是先证明问题确实存在。作者从六个 benchmark 里随机抽了 11861 对查询和代码，让 GPT-5.4 和 Qwen3-32B 分别判断相关不相关。

结果在表 1。GPT-5.4 认为相关的 1824 对里，有 1543 对，也就是百分之 84.6，在原始标注里是负例。按 benchmark 看，这个比例从 CSN-Query 的百分之 58.9，到 CoSQA 的百分之 92.6。

两个模型的判断，一致率是百分之 90.4。不过作者也说，模型之间一致，只说明一致，不说明正确，所以他们又做了人工核查。

作者把这 1543 对全部人工看了一遍，确认其中 1437 对，也就是百分之 93.1，确实相关。大模型挑出来的漏标，绝大部分真的是漏标。

### 方法

有了这个证据，评测怎么改。作者的做法是，对每个被测模型，取它检索出来的前 10 个结果，全部交给同一个大模型裁判，Claude-Opus-4.6，用同一个固定的提示词，逐个判断相关不相关，再算 MRR@10。

MRR@10 简单说，就是看第一个正确结果排在第几位，排第一得满分，排第二得一半，以此类推，前 10 名里都没有就是零分。

裁判的提示词在附录里，标准写得比较宽，代码能完整或者部分回答这个查询，就算相关。

再看训练这边，框架叫 MegaCode。原料来自 Stack v2，只保留 MIT 和 Apache-2.0 许可的仓库，覆盖 14 种编程语言。用语法解析把函数和紧挨着的注释配成对，去重之后，大约有 3 亿对候选。

这 3 亿对里噪声很多，于是作者训练了一个筛子。先让 Qwen3-32B 给 10 万对样本标上相关或不相关，再用这些标签训练一个 1.5B 的小模型当 reranker，也就是重排序打分模型，让它模仿大模型的判断。

然后，用这个 reranker 给 3 亿对全部打分，只留高置信度的，得到 1 亿 9290 万对正例，这就是 MegaCode 预训练数据集。作者称，这是目前最大的语义筛选代码检索数据集，大约比以前同类语料大一个数量级。

拿这批数据，用 CLIP 式的对比学习训练 embedding 模型，让每段注释和自己的代码靠近，和别人的代码远离。训练时还以百分之 50 的概率删掉函数签名，逼模型去看函数体，而不是只看函数名。

第二阶段是困难负例微调。困难负例，就是看着很像、其实不对的代码。作者为 100 万条查询，从 1000 万个函数里各找出前 10 个候选，用 reranker 打分，高分当正例，低分当困难负例，中间模糊的扔掉。最后留下大约 68 万条查询，每条至少有一个正例和一个困难负例。

模型一共四个尺寸，0.5B、1.5B、3B 和 7B。作者还特意把造数据的模型和评测裁判分开，训练用 Qwen3-32B，评测用 Claude-Opus-4.6，降低模型只是学会迎合自己裁判的风险。

### 实验和效果

评测用了六个 benchmark，CoSQA、CoSQA+、CodeSearchNet 的三个版本，还有仓库级的 RepoQA。对比的有三种传统的关键词检索方法，比如 BM25，还有一批开源的通用和代码 embedding 模型，最大到 Qwen3-Embedding-8B。

结果在表 6。最显眼的是，最小的 0.5B 微调模型，六项平均 MRR@10 是 88.2，比所有被比较的已有开源模型都高，包括 8B 参数的。已有模型里平均分最高的是 Qwen3-Embedding-4B，86.1。

最大的 7B 微调模型，平均 90.5，比同一档的 Qwen3-Embedding-8B 的 85.9，高 4.6 个点。

作者也拆开看了每一步的贡献。在消融实验里，语义筛选让平均分从 83.78 提到 85.51，涨了 1.7 个点。困难负例微调再从 85.51 提到 88.05，涨了 2.5 个点。而在主实验里，把微调模型从 0.5B 放大到 7B，平均分只涨了 2.3 个点。

所以作者的结论是，在他们的训练方法和评测协议下，筛数据、造负例带来的提升，和把参数从 0.5B 加到 7B 差不多，甚至更大。

还有一个发现。用户真实写的查询，比如 CoSQA、CoSQA+ 和 CSN-Query，明显比从注释生成的查询难。注释类 benchmark 上，MRR 经常超过 0.9，真实查询上分数更低，提升空间也更大。作者认为，只在注释类 benchmark 上测，可能会高估模型在真实场景里的表现。

### 和以前方法的对比

和以前的工作比，论文的定位是，CodeSAGE、CoRNStack 这些工作主要靠启发式规则造数据，而 MegaCode 用一个学过大模型判断的 reranker 去筛几亿对数据，把语义筛选推到了这个规模。

不过，这里有一个必须讲清楚的反转，在附录 F。换回原始标注，用 nDCG@10 这个排序指标来评，MegaCode 虽然还有竞争力，但不是每项都最好。比如 0.5B 微调版平均 74.3，反而低于 Qwen3-Embedding-0.6B 的 75.2。

更有意思的是，困难负例微调，在原始标注下反而让平均分下降了，四个尺寸分别降了 0.5 到 1.6 个点。而在大模型裁判的评测下，微调让 MRR@10 涨了 2.1 到 2.9 个点。

作者的解释是，这和隐藏正例的假设一致，也就是模型找到的另一种正确写法，在旧标签下拿不到分。但他们也承认，两种评测本来就是两套标准，所以两种结果都报告了。

我的判断是，这正是这篇论文最值得看、也最需要小心的地方。换了标注标准，排名就跟着变，说明 benchmark 怎么标注，本身就能决定谁是第一。MegaCode 的领先，是在作者自己定义的评测协议下的领先。

### 局限

作者自己列的局限很直接。第一，大模型裁判不是真正的人工标准答案，他们是把 Claude-Opus-4.6 加固定提示词，当成一个统一的比较协议，提示词换个说法结果会不会变，还没有测。

第二，人工核查只覆盖了那 1543 对原标签为负、GPT-5.4 判为正的样本。作者也说，这不能估计裁判在整个评测上的准确率，也不能独立验证最终的模型排名。

第三，评测只看每个模型自己检索出的前 10 名，不是在一个固定的、完整标注的候选集上比较，排在 10 名以后的正确答案，不在统计里。

另外，论文的 checklist 里写明，每个配置只训练了一次，没有报告不同随机种子之间的波动。

### 未来方向

未来方向，作者认为，以后的 benchmark 应该更多围绕真实的开发者查询来做。他们还把单阶段的分数蒸馏留给了以后，也就是把预训练和微调合成一步，为此公开了 reranker 的打分、检查点和脚本。论文说，数据集和模型已在 Hugging Face 公开，代码在 GitHub。

我的判断是，对做代码搜索的人，最有用的不一定是模型，而是一个提醒，旧 benchmark 上的分差，可能有一部分只是标注漏了。选模型时，最好拿自己的真实查询，按自己的标准重测一遍。

我的判断是，这套大模型裁判的协议，还需要外部验证。如果别的团队换一个裁判、换一套提示词，排名还能保持，这个结论才算站得住。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the GigaCode Research Center and the YSDA Applied AI Institute. It's called Hidden Positives, with a blunt subtitle: why code retrieval benchmarks underestimate model quality.

The paper really does two things. It shows that standard code search benchmarks mark a lot of correct answers as wrong. And it uses semantic filtering to build a training set of nearly two hundred million pairs, then trains a family of code retrieval models on it.

### Problem

Some background first. Code retrieval means you type a plain-language request, say, "python how to create date from string", and the system finds a function that does it. Under the hood is an embedding model that turns both text and code into vectors and looks for the closest match. Code search, repository navigation, and retrieval for coding assistants all run on this.

The problem is in how we grade it. The usual recipe pairs each query with exactly one reference snippet, and everything else counts as wrong. But one request can often be satisfied by several different implementations. If a model finds a different correct one, it gets no credit. The authors call these unlabeled correct answers hidden positives.

Table 4 shows examples. For the query "deleting an element from a dictionary python", the labeled answer removes a set of keys. Another function, which pops a value and then deletes that key, does the job just as well, yet it's labeled irrelevant.

### Prior work

On top of that, benchmarks don't even agree on what relevant means. CodeSearchNet and CoSQA assume each query has exactly one right answer. CoSQA plus allows several, labeled by DeepSeek V3 with selective human review. CSN-Query has ninety-nine real developer queries graded by humans from zero to three, which allows partial credit, but agreement between annotators is only moderate.

So the same query and code pair can get partial credit in one dataset and be rejected in another, which makes comparing models across benchmarks unstable.

Training data has a similar problem. Most prior corpora are built with heuristics, like taking a function's docstring as the text and pairing it with the function. But docstrings can be outdated, overly generic, or describe something else entirely.

### Key idea

The core idea is to judge relevance by meaning, in both evaluation and training: does this code answer this query, not is this the one reference snippet. For evaluation, a single language model re-labels everything. For training, a similar idea, model-supervised filtering, cleans the data.

Step one is proving the problem is real. The authors randomly sampled eleven thousand eight hundred and sixty-one query and code pairs from six benchmarks, and had GPT-5.4 and Qwen3-32B each judge relevance.

The results are in Table 1. Of the one thousand eight hundred and twenty-four pairs GPT-5.4 called relevant, one thousand five hundred and forty-three, or eighty-four point six percent, carry a negative label in the original benchmark. By benchmark, that share runs from fifty-eight point nine percent on CSN-Query to ninety-two point six percent on CoSQA.

The two models agree on ninety point four percent of pairs. But as the authors point out, agreement between models measures consistency, not correctness, so they also checked by hand.

The authors manually reviewed all one thousand five hundred and forty-three of those pairs and confirmed one thousand four hundred and thirty-seven, or ninety-three point one percent, as truly relevant. In other words, most of what the models flagged as missing labels really were missing labels.

### Method

So how should evaluation change? For every model under test, take its top ten retrieved results and send all of them to one judge, Claude Opus 4.6, with one fixed prompt, to label each as relevant or not. Then compute MRR at ten.

MRR at ten, briefly, looks at where the first correct result lands: first place gets full credit, second place gets half, and so on, and nothing correct in the top ten scores zero.

The judge prompt is in the appendix, and its bar is fairly generous: code counts as relevant if it answers the query fully or partially.

Now the training side, which the authors call MegaCode. The raw material is the Stack v2, keeping only MIT and Apache 2.0 licensed repositories, across fourteen programming languages. Parsing pairs each function with its adjacent comment, and after deduplication that gives about three hundred million candidate pairs.

Many of those pairs are noise, so the authors trained a filter. Qwen3-32B labeled one hundred thousand sample pairs as relevant or not, and those labels trained a one point five billion parameter reranker, a small scoring model that imitates the big model's judgment.

That reranker then scored all three hundred million pairs and kept only high-confidence ones, leaving one hundred ninety-two point nine million positive pairs. That's the MegaCode pre-training set. The authors say it's the largest semantically curated code search dataset to date, roughly an order of magnitude larger than prior curated corpora.

On that data, they train embedding models with a CLIP-style contrastive loss. Put simply, within each batch, every comment is pulled toward its own code and pushed away from everyone else's. They also drop the function signature half the time, so the model has to read the function body instead of leaning on the name.

Stage two is hard-negative fine-tuning. Hard negatives are code snippets that look right but aren't. For one million queries, they pull the top ten candidates from a pool of ten million functions and score them with the reranker: high scores become positives, low scores become hard negatives, and the ambiguous middle is thrown out. That leaves about six hundred eighty thousand queries, each with at least one positive and one hard negative.

The models come in four sizes: zero point five, one point five, three and seven billion parameters. The authors also deliberately separate the data builder from the evaluation judge, Qwen3-32B for training and Claude Opus 4.6 for evaluation, to reduce the risk that the models just learn to please their own grader.

### Results

Evaluation covers six benchmarks: CoSQA, CoSQA plus, three versions of CodeSearchNet, and the repository-level RepoQA. The baselines are three classic keyword methods such as BM25, plus a set of open general and code embedding models, up to Qwen3 Embedding 8B.

The results are in Table 6. The headline: the smallest fine-tuned model, at half a billion parameters, averages eighty-eight point two MRR at ten across the six benchmarks, higher than every prior open model evaluated, including the eight billion parameter ones. The best of those prior models is Qwen3 Embedding 4B, at eighty-six point one.

The largest fine-tuned model, at seven billion parameters, averages ninety point five, four point six points above Qwen3 Embedding 8B in the same size block, at eighty-five point nine.

The authors also break down where the gains come from. In the ablation, semantic filtering lifts the average from eighty-three point seven eight to eighty-five point five one, about one point seven points. Hard-negative fine-tuning then takes it to eighty-eight point zero five, another two point five. By comparison, in the main results, scaling the fine-tuned model from half a billion to seven billion parameters adds only two point three points.

So the authors conclude that, under their recipe and protocol, cleaning the data and building good negatives gains about as much as scaling from half a billion to seven billion parameters, or more.

One more finding. Benchmarks with real user queries, CoSQA, CoSQA plus and CSN-Query, are clearly harder than ones whose queries come from docstrings. On the docstring benchmarks, MRR often tops zero point nine, while user-query benchmarks score lower and leave more headroom. The authors suggest that testing only on docstring-style benchmarks may overstate how ready a model is for real use.

### Comparison

On prior work, the paper positions itself this way: code embedding efforts like CodeSAGE and CoRNStack mostly build their data with heuristic pairing and filtering, while MegaCode uses a reranker trained on a language model's judgments to filter hundreds of millions of pairs, pushing semantic curation to that scale.

But here's a twist you need to hear, in Appendix F. Go back to the original benchmark labels, scored with a ranking metric called nDCG at ten, and MegaCode is still competitive, but it is not the best everywhere. The half-billion fine-tuned model averages seventy-four point three, below Qwen3 Embedding 0.6B at seventy-five point two.

Even more telling, under the original labels, hard-negative fine-tuning actually lowers the average, by between zero point five and one point six points across the four sizes. Under the model-judged protocol, the same fine-tuning raises MRR at ten by two point one to two point nine points.

The authors say this fits the hidden-positive hypothesis, the idea that a model finding a different correct implementation gets no credit under the old labels. But they also acknowledge that the two protocols encode different standards of relevance, so they report both.

My read is that this is both the most interesting part of the paper and the part to be most careful with. Change how relevance is labeled and the ranking changes, which means the labeling itself can decide who comes first. MegaCode's lead is a lead under the protocol the authors defined.

### Limitations

The authors are direct about the limits. First, the model judge is not human ground truth: Claude Opus 4.6 with a fixed prompt serves as a consistent comparison protocol, and whether rephrasing the prompt changes the results hasn't been tested.

Second, the manual review only covers the one thousand five hundred and forty-three pairs with a negative original label that GPT-5.4 judged relevant. The authors note this doesn't estimate the judge's accuracy across the whole evaluation, or independently validate the final model rankings.

Third, evaluation only looks at each model's own top ten results, not a fixed, fully labeled candidate set, so correct answers ranked below ten aren't counted.

Also, the paper's checklist states that each configuration was trained once, with no variance across random seeds reported.

### Future work

Looking ahead, the authors call for future benchmarks built around realistic developer queries. They also leave single-stage teacher-score distillation, folding pre-training and fine-tuning into one step, for future work, and release the reranker scores, checkpoint and scoring script to support it. The paper says the dataset and model checkpoints are public on Hugging Face, with training and evaluation code on GitHub.

My read is that for anyone building code search or retrieval for coding tools, the most useful takeaway may not be the models but the warning: part of the gap you see between models on old benchmarks may just be missing labels. When choosing a model, test it on your own real queries, with your own definition of relevant.

My read is also that this model-judged protocol needs outside validation. If other teams swap in a different judge and a different prompt and the ranking holds, then the conclusion really stands.

That's today's Daily Frontier Papers. The paper is linked in the description.

