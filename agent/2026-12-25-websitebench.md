# WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?

**看过了网站却造不出来**

- 论文 Paper: [arXiv 2612.39766](https://arxiv.org/abs/2612.39766)
- 单位 Affiliation: 滑铁卢大学、不列颠哥伦比亚大学等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-25
- 视频 Videos: [YouTube 中文](https://youtu.be/rYuhPyfHbTM) · [YouTube English](https://youtu.be/Y8w1k9Dxkcs) · [B站](https://www.bilibili.com/video/BV12bSTzgEqW)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇滑铁卢大学和不列颠哥伦比亚大学等机构的论文，叫 WebsiteBench。它问了一个很直接的问题，AI Agent 能不能只靠在浏览器里点一点、看一看，就把一个网站重新造出来。

先说结论，现在还差得很远。表现最好的模型，隐藏测试也只过了四分之一左右。

### 问题

论文开头引了费曼的一句话，我造不出来的东西，我就没有真正理解。作者想用这个思路测 Agent，看它能不能通过和一个陌生环境互动，把它搞懂，再把它复现出来。

网站是个很好的试验场。界面一眼就能看到，但背后的逻辑必须动手试。比如一个注册表单，你看得到输入框和按钮，可哪些输入会被拒绝，注册的账号之后还在不在，只有真去操作才知道。

而且一次提交，可能会更新一条记录，改变另一个页面，还会影响另一个用户看到的内容。把页面一个一个单独复刻，抓不住这些联系。

### 以前的方法

以前的 benchmark 把这两件事分开了。一类是网页 Agent 测试，比如 WebArena，考的是在现成网站上完成任务。

另一类是网站生成，比如 Design2Code，事先给好截图、草图、原型或者文字需求。两类都不要求 Agent 自己去摸清一个网站怎么运作，再把它做成一个能跑的全栈应用。

作者举了个例子。订票任务里，传统测试看的是 Agent 能不能把票买下来。在 WebsiteBench 里，要看的是另一个用户能不能在 Agent 造的网站上订票，查到订单，而且重启之后，座位还显示已被占用。

### 核心想法

所以核心设计就一句话，源码封死，只给浏览器。Agent 拿到任务说明和一个正在运行的参考网站，没有任何清单告诉它有哪些页面、流程和数据，探索什么，全靠自己决定。

这张图是整体流程。左边是专家搭好的参考网站，源码不可见。中间是 Agent 一边探索，一边写代码、自测，再回去看参考网站。右边是隐藏测试给最终提交打分，整个过程中没有任何评分反馈。

### 方法

具体来说，一共 70 个全栈网站，分 9 类，仿照常见网络服务的核心功能，比如亚马逊、OpenTable、Fandango 和 Notion。电商类最多，有 20 个。

这些网站由 16 位 Web 开发专家搭建。每个网站由一个人搭，另一个人独立审核，并编写隐藏测试。邮箱验证码、支付这些外部依赖，都换成了本地替身，不会产生真实扣费。

Agent 有 16 个小时。它通过一个受限的浏览器网关访问参考网站，可以导航、点击、看截图，也可以下载图片和字体。但 JavaScript、CSS、HTML 导出、API 返回和服务器源码，全部屏蔽。

最后提交的是源码，加一个编译脚本。评测时在没有公网的环境里重新编译，然后跑隐藏测试。

隐藏测试一共 46916 条，分三层。第一层是直接发 HTTP 请求，测页面响应，有 2841 条。第二层是在浏览器里跑端到端流程，有 39765 条，占了大头。第三层是系统层面，比如离线编译、重启、进程健康和安全检查，有 4310 条。

浏览器测试用 Playwright 和 Browser Use 两个执行器分别跑，两个都通过，功能才算通过。其中将近四分之一还带视觉检查点，截图区域的相似度低于 0.99，这条测试就不得分。每条测试只有过和不过，没有部分分。

为了公平，测试只检查通过浏览器或者公开说明能发现的行为，不会要求数据库字段名、内部存储键这类外面看不到的东西。

### 实验和效果

作者测了 8 个模型。4 个闭源，Claude Opus 5.5、GPT-6.1 Sol、Claude Opus 5 和 Grok 4.6。4 个开源，GLM-5.3-Flash、DeepSeek-V4.1-Flash、Kimi K3 和 Qwen3.8-Max。每个模型在每个网站上跑一次。

结果在表 2。总通过率从 7.3% 到 26.1%。最高的是 Claude Opus 5.5，其次是 GPT-6.1 Sol 的 20.2%，Claude Opus 5 的 17.1%，最低是 Qwen3.8-Max。

关键要看分层。Claude Opus 5.5 在单页请求测试上能过 71.2%，但浏览器交互流程只过 21.8%，不到三分之一。而且整体上，越强的模型，这两层的差距反而越大，从最低分模型的 24.6 个百分点，拉大到最高分模型的 49.4 个百分点。

换句话说，越强的模型，单个页面的响应做得越好，但页面背后的状态逻辑，提升要慢得多。

成本也拉得很开。Claude Opus 5.5 平均每个任务花 305.1 美元，用了超过 10 亿个 token。GPT-6.1 Sol 每个任务 35.8 美元，分数低 5.9 个百分点。DeepSeek-V4.1-Flash 和 GLM-5.3-Flash 每个任务不到 5 美元，拿到了第一名一半以上的分数。

为什么分数这么低。作者分析了全部 8 个模型的运行轨迹，归结为三个失败模式。

第一，探索不足。有状态流程，就是提交表单、修改记录这类会改变数据的操作。每个模型完成的有状态流程都比只读浏览少，全程只覆盖 8.8% 到 36.5%。分数最高的两个模型，在第一次改代码之前，只完成了 6.2% 和 9.2%，大部分有状态的探索，是开始写代码以后才做的。

第二，看到了也做不出来，这张图中间这一栏最能说明问题。Agent 在参考网站上操作过的有状态流程，提交以后，89.7% 仍然测试失败。Claude Opus 5.5 是 85.3%，GPT-6.1 Sol 是 88.6%。

第三，提前收工。大多数模型远没用完 16 小时，就自己停了。8 个模型里有 6 个，中位运行时间不到 5 小时，只有两个 Claude 模型通常会用掉一半以上的预算。

作者还做了两个补充实验。第一个，给 Grok 4.6 一份人类专家的探索记录，在 18 个网站上做配对比较，平均分从 2.8% 提到 9.8%，10 胜 6 平 2 负。

但提升主要来自原本连网站都没跑起来的情况。10 个提升的网站里，有 7 个原来交不出能启动的网站，是零分。也有退步的，AMC 影院从 19.8% 掉到了 0。作者的结论是，就算有人把路走一遍，推断并实现背后的规则，仍然是瓶颈。

第二个是单个网站的案例。在 Lowe's 这个任务上，给 Grok 4.6 打开 Claude Code 的 /goal 流程和退出检查，运行时间从 1 小时变成 10.9 小时，分数从 0 提到 31.2%。不过这只是一个任务。

### 和以前方法的对比

和以前的 benchmark 比，WebsiteBench 最大的不同在于，输入不是事先给定的，而是 Agent 自己去挖出来的。输出也不是一张静态页面，而是要能编译、能重启、能保存数据的全栈应用。

我的判断是，这篇最有价值的不是排行榜，而是把看懂和做对拆开了。人类轨迹实验说明，就算有人类专家把探索路线交给它，Agent 还是很难把观察到的规则变成正确的代码。

我的判断是，比较排名时也要注意，七个模型都跑在 Claude Code 里，只有 GPT-6.1 Sol 跑在 Codex CLI 里，所以比的其实是模型加工具框架的组合。另外，从 GPT-6.1 Sol 到 Claude Opus 5.5，每个任务的花费变成 8.5 倍，只换来 5.9 个百分点，在状态逻辑上，光堆算力的回报递减得很快。

### 局限

作者自己列的局限有几条。环境是本地的，外部服务都换成了替身，而且只通过一个屏蔽了 JavaScript 和 CSS 的接口访问，用真实性换了可复现性。

测试覆盖受限于预先定义的流程，验证的是和参考网站一致，而不是完全等价。视觉检查是二元的，对细小的渲染偏移很敏感。

轨迹分析给出的是相关性，不是因果。另外，从实验设置看，每个模型每个网站只跑了一次，人类轨迹实验只用了 Grok 4.6 一个模型。

### 未来方向

作者认为，要往前走，需要更强的长程规划、状态跟踪和自我验证，也需要跨模型、多次重复的评测。

他们公开了 benchmark 代码、任务定义、本地参考环境和测试套件，Agent 的运行轨迹不公开。

我的判断是，/goal 那个案例指了一个很实际的方向。在 Agent 想收工的时候，强制它先验证重启后的数据和跨页面的状态，可能比换一个更大的模型更划算。不过这只是一个网站上的结果，还需要更多验证。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Waterloo, the University of British Columbia and several other groups. It's called WebsiteBench, and it asks a blunt question: can an AI agent rebuild a website just by clicking around it in a browser?

The short answer is not yet. The best model passes only about a quarter of the hidden tests.

### Problem

The paper opens with Feynman: what I cannot create, I do not understand. The authors turn that into a test for agents. Can an agent learn how an unfamiliar environment works by interacting with it, and then recreate it?

Websites make a good testbed. You can see the interface right away, but the logic underneath only shows up when you poke at it. Take a sign-up form. You can see the fields and the button, but which inputs get rejected, and whether the new account still exists later, you only learn by trying.

And one submission can update a record, change a different page, and affect what another user sees. Copying pages one at a time misses all of those connections.

### Prior work

Existing benchmarks split this into two separate jobs. Web-agent benchmarks, like WebArena, test whether an agent can complete a task on a site that already exists.

Website-generation benchmarks, like Design2Code, hand the model screenshots, sketches, prototypes or written specs up front. Neither asks an agent to figure out how a site behaves on its own, and then ship it as a working full-stack app.

The authors give a nice contrast. In a ticket-booking task, a classic benchmark checks whether the agent can buy a ticket. WebsiteBench checks whether another user can book a ticket on the agent's site, look up the order, and still see those seats taken after a restart.

### Key idea

So the core design fits in one line: the source is sealed, and the agent only gets a browser. It receives task instructions and a running reference site. There's no inventory of pages, workflows or stored records. What to explore is entirely its call.

This figure shows the whole loop. On the left, an expert-built reference site with hidden source. In the middle, the agent explores, writes code, tests locally, and goes back to the reference. On the right, hidden tests score the final submission, and there's no evaluator feedback along the way.

### Method

Concretely, there are seventy full-stack websites in nine categories, each modeled on the core features of a familiar web service, like Amazon, OpenTable, Fandango or Notion. E-commerce is the biggest group, with twenty sites.

Sixteen web development experts built them. One expert builds each site, and a second reviews it independently and writes the hidden tests. Outside dependencies, like email verification codes and payments, are swapped for local stand-ins, so nothing is actually charged.

The agent gets sixteen hours. It reaches the reference through a restricted browser gateway. It can navigate, click, look at screenshots, and download images and fonts. But JavaScript, CSS, HTML exports, API responses and server source are all blocked.

What it submits is source code plus a build script. The evaluator recompiles it without internet access, then runs the hidden tests.

There are forty-six thousand nine hundred and sixteen hidden tests, in three tiers. Request tests send HTTP requests directly and check page responses, two thousand eight hundred and forty-one of them. Browser tests run end-to-end workflows, thirty-nine thousand seven hundred and sixty-five, by far the largest group. System tests cover offline builds, restarts, process health and security, four thousand three hundred and ten.

Browser tests run separately under two executors, Playwright and Browser Use, and both must pass for functional credit. Nearly a quarter of them also carry visual checkpoints. If a screenshot region scores below zero point nine nine similarity, the test gets nothing. Every test is pass or fail, with no partial credit.

To keep it fair, tests only check behavior you could discover through the browser or the public instructions. They never require database field names, internal storage keys, or anything else hidden from view.

### Results

Eight models were tested. Four proprietary: Claude Opus 5.5, GPT-6.1 Sol, Claude Opus 5 and Grok 4.6. Four open-source: GLM-5.3-Flash, DeepSeek-V4.1-Flash, Kimi K3 and Qwen3.8-Max. Each model ran once per site.

The results are in Table 2. Overall pass rates range from seven point three to twenty-six point one percent. Claude Opus 5.5 is on top, then GPT-6.1 Sol at twenty point two, Claude Opus 5 at seventeen point one, and Qwen3.8-Max at the bottom.

The interesting part is the tiers. Claude Opus 5.5 passes seventy-one point two percent of request tests, but only twenty-one point eight percent of browser workflows, less than a third. And across the eight models, stronger ones tend to widen that gap rather than close it, from twenty-four point six percentage points for the lowest scorer to forty-nine point four for the top one.

Put differently, stronger models get much better at serving individual pages, but improve far more slowly on the state logic behind them.

Cost spreads out too. Claude Opus 5.5 averages three hundred and five dollars per task and more than a billion tokens. GPT-6.1 Sol costs thirty-five dollars eighty per task and scores five point nine points lower. DeepSeek-V4.1-Flash and GLM-5.3-Flash cost under five dollars a task and get more than half the top score.

So why are the scores so low? The authors went through trajectories from all eight models and found three failure modes.

First, underexploration. Stateful workflows are the ones that change data, like submitting a form or editing a record. Every model completes fewer of those than read-only browsing, covering only eight point eight to thirty-six point five percent over a full run. The two top models complete just six point two and nine point two percent before their first code edit, and do most of their stateful probing only after they start coding.

Second, seeing isn't building, and the middle panel of this figure makes the point. Of the stateful workflows agents actually exercised on the reference site, eighty-nine point seven percent still fail in the submission. For Claude Opus 5.5 it's eighty-five point three, for GPT-6.1 Sol eighty-eight point six.

Third, quitting early. Most models stop on their own, long before the sixteen hours are up. Six of the eight have median run times under five hours. Only the two Claude models routinely use more than half the budget.

Two extra experiments. In the first, Grok 4.6 gets a human expert's exploration trace. Across eighteen paired sites, its mean score rises from two point eight to nine point eight percent, with ten wins, six ties and two losses.

But most of that lift comes from runs that previously didn't even produce a site that launched. On seven of the ten improved sites, the solo run had scored zero for exactly that reason. There were regressions too: AMC Theatres fell from nineteen point eight percent to zero. The authors conclude that even when someone shows the way, inferring and implementing the hidden rules is still the bottleneck.

The second is a single-site case study. On the Lowe's task, Grok 4.6 runs with Claude Code's goal workflow and an exit check. Run time goes from one hour to ten point nine hours, and the score from zero to thirty-one point two percent. But that's one task.

### Comparison

Against earlier benchmarks, the big difference is that the input isn't handed over. The agent has to dig it out. And the output isn't a static page, it's a full-stack app that has to build, restart and keep its data.

My read is that the most valuable thing here isn't the leaderboard. It's that the paper separates understanding from building. The human-trace experiment shows that even when a human expert hands the agent an exploration trace, turning observed rules into correct code is still hard.

My read is also that the ranking needs a caveat: seven models ran inside Claude Code and only GPT-6.1 Sol ran in Codex CLI, so what's being compared is model plus harness. And going from GPT-6.1 Sol to Claude Opus 5.5 multiplies cost per task by eight and a half for five point nine points; on state logic, raw compute hits diminishing returns fast.

### Limitations

The authors list several limitations. The environments are local, with external services stubbed out, and the agent sees them through a single interface that strips JavaScript and CSS. That trades realism for reproducibility.

Test coverage is bounded by predefined workflows, so it checks agreement with the reference, not full equivalence. And the visual checks are binary and sensitive to small rendering shifts.

The trajectory analysis is correlational, not causal. Also, looking at the setup itself, each model ran once per site, and the human-trace experiment used only one model, Grok 4.6.

### Future work

Looking ahead, the authors say progress needs stronger long-horizon planning, state tracking and self-verification, plus evaluations across more models with repeated trials.

They release the benchmark code, task definitions, local reference environments and test suites, but keep agent trajectories private.

My read is that the goal-workflow case points somewhere practical. Forcing an agent to verify restart persistence and cross-page state before it's allowed to stop may be cheaper than switching to a bigger model. But that's one site, and it needs testing at scale.

That's today's Daily Frontier Papers. The paper is linked in the description.

