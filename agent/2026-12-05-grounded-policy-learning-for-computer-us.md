# Grounded Policy Learning for Computer Use Agents

**让Agent先看屏幕再动手**

- 论文 Paper: [arXiv 2612.04357](https://arxiv.org/abs/2612.04357)
- 单位 Affiliation: KAIST、首尔大学
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-05
- 视频 Videos: [YouTube 中文](https://youtu.be/mi68tOPL5L4) · [YouTube English](https://youtu.be/_GMyrk43aRE) · [B站](https://www.bilibili.com/video/BV1KFkez8EsU)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 KAIST 和首尔大学的论文，叫 Grounded Policy Learning，简称 GPL，说白了，就是教操作电脑的 Agent 看着屏幕做决定。

它要治的毛病是，这类 Agent 经常不看屏幕，凭感觉往下操作。只用一千条现成的演示做后训练，Qwen3.5-9B 在 OSWorld-Verified 上的成功率，就从百分之37.6 提到了百分之48.0。

### 问题

先说背景。电脑操作 Agent，就是看屏幕截图，再用鼠标键盘操作真实桌面软件的模型。一个任务往往几十步，每做一步，屏幕都会变。

所以每一步，都应该根据屏幕上实际显示的东西来决定，而不是根据它以为会看到什么。

但这些 Agent 常常做出对任务很合理、却和屏幕对不上的动作。比如点了一下开关，其实没反应，屏幕也没变，Agent 却当作已经打开，直接报告完成。

这张图中间是另一个例子。在购物网站搜咖啡机再筛选，网站弹出了人机验证页面，Agent 却照着原计划，去点一个根本不存在的筛选按钮。

作者认为根源在模仿学习。人类演示里，几乎每个动作都按预期生效，所以光看指令和之前的动作，就能猜出下一步，不用读屏幕，模仿学习也不会惩罚这种偷懒。

他们做了验证。拿掉当前截图，几个 Agent 仍然能做出有截图时百分之37到52的同样动作，而且历史越长，这个比例越高。

### 以前的方法

以前的改进有两类。一类在推理时加保险，比如先检查动作是否可行，或者请外部评审模型把关。这每一步都要多花算力，靠的还是同一套感知能力。

另一类在训练时从失败里学，比如用失败轨迹构造偏好对。但它们奖励的是动作成功，而不是动作和屏幕对得上，还要在真实环境里跑，才能收集到失败。

作者认为，这两类方法都没碰问题的源头，也就是模仿学习本身。

### 核心想法

GPL 的核心想法是，奖励一个步骤，看它和当前屏幕是否一致，而不是看它有没有复现演示动作。用作者的话说，把看屏幕从要模仿的行为，变成要挣来的奖励。

具体靠反事实状态对。每一对里，一个是真实步骤，一个是故意和屏幕对不上的变体。两者指令、历史、动作都一样，只差在屏幕信息上，模型只有真读了屏幕，才分得清。

### 方法

这张图是整体流程。第一步，给每一步演示配屏幕描述。模型动作之前，先写几句话，每句说清一个界面元素的状态，比如输入框里是什么，哪个菜单开着，每一句放到屏幕上，要么对，要么错。

描述是用大模型标注的，论文用的是 Claude Sonnet 5.5，只记录相对上一步新增、删掉和改动的句子。作者报告，标完一千条轨迹，大约花了 64 美元。

第二步，造文字反事实。把描述里的一句，换成相邻一步的版本。比如把单元格的值改回编辑之前，或者把已经关掉的菜单重新写回去，动作保持不变。

这模仿的，正是没读新屏幕、只沿用上一屏印象的 Agent 会写出的描述。

第三步，造图像反事实。描述不动，改截图。作者用 OmniParser 和文字识别，把会变化的界面元素收集成元素库，再找到同一个元素在另一个状态下的截图，无缝贴回当前屏幕。

所以假截图全是真实像素，不是以前那种加噪声、随机裁剪的图。

第四步，训练。奖励沿用 DPO，也就是直接偏好优化，不用单独训练奖励模型，直接拿当前模型和训练前模型的概率之比，取对数再乘一个系数，当作奖励。

文字反事实，上下文相同、回答不同，用标准 DPO。图像反事实，回答相同、截图不同，用 mDPO 的条件偏好目标，让模型在真实截图下给这个回答更高概率。

关键在于，如果模型不看当前截图，它在真假两张图下给出的概率一模一样，这项损失就降不下去。这等于直接惩罚屏幕变了、回答却不变的模型。

最后加一个锚定项，防止真实步骤的概率被一起压低。整个过程不需要和环境交互，也不需要额外人工标注。

### 实验和效果

实验用两个 9B 开源模型，通用多模态的 Qwen3.5-9B，和专做电脑操作的 UI-Venus-2-9B。数据只有 AgentNet 里一千条人类演示，用 LoRA 训练一轮。

这一千条轨迹有一万四千多步，真正造出反事实、用来训练的是 3037 步。

主要评测是 OSWorld-Verified，361 个任务，在 Ubuntu 虚拟机里跑，只看截图，最多 50 步。

结果在表 1。Qwen3.5-9B 从百分之37.6 提到百分之48.0，涨了 10.4 个百分点。UI-Venus-2-9B 从百分之63.6 提到百分之68.3，涨了 4.7 个百分点。

作者报告，两个提升在配对 bootstrap 检验下都显著。重复跑三次取平均，Qwen 从百分之37.6 到百分之46.6，UI-Venus 从百分之63.2 到百分之67.4，每一次加 GPL 的结果都高于每一次基础模型。

分类别看，Qwen 五类全部提升。UI-Venus 的操作系统类从百分之75.0 降到百分之70.8，作者说明只差一个任务，24 个里从成功 18 个变成 17 个。

第二个评测是作者新做的 CUASense。它只改当前这张截图，改成需要换个动作的样子，看 Agent 的动作会不会跟着变。指标叫屏幕敏感度指数，简称 SSI，会扣掉采样随机性带来的变化。

结果在表 2。Qwen3.5-9B 的 SSI 从 54.7 提到 63.0，UI-Venus-2-9B 从 72.1 提到 75.5。作为参照，Claude Sonnet 4.6 是 77.3，GPT-5.4 是 61.5。

这张图放了十三个模型，横轴是屏幕敏感度，纵轴是 OSWorld 成功率。两者正相关，皮尔逊相关系数 0.72，GPL 把两个基础模型都往右上方推了。

再看案例。前面说的开关其实是开蓝牙，机器根本没有蓝牙硬件。基础模型说开关已打开，报告成功。训练后的模型说点击没生效，再试一次还不行，就根据页面提示判断没有蓝牙，报告失败，这才是对的。

另一个例子，在 GIMP 里调低亮度，一次点击意外把亮度设成了 119。基础模型说亮度已经降低，训练后的模型读到 119，意识到弄反了，改成负 20，完成任务。

### 和以前方法的对比

最关键的对比是监督微调，也就是 SFT。同样的轨迹和描述，直接模仿，Qwen3.5-9B 只有百分之35.9，比不训练还低，UI-Venus-2-9B 也从百分之63.6 降到百分之61.2。

而且 SFT 用的步数约是 GPL 的 4.5 倍，两项指标都没提升。作者据此认为，提升来自反事实对，而不是来自模仿这些轨迹和描述。

消融在表 4。只用文字反事实，成功率百分之40.6，只用图像反事实，百分之41.9，两种一起，百分之48.0。

两种一起，训练步数也更多。作者又让单一类型训练同样多步，结果是百分之39.6 和百分之44.6，还是更低。

图像反事实的造法也比过。换成以前的随机裁剪或随机遮挡，成功率是百分之41.4 和百分之44.0，按全部回答算的屏幕敏感度，反而低于基础模型。

还有一个实验，把人类演示换成模型自己在 CUA-Gym 上跑成功的轨迹，描述换成模型自己的推理，这时只能造图像反事实。UI-Venus-2-9B 仍从百分之63.6 提到百分之68.6，和用人类数据差不多。

副作用方面，元素定位上，除了 Qwen 在 ScreenSpot-Pro 上涨了 2.7 个点，其余变化都在 1 个点以内，通用多模态基准的变化也不到 1 个点。

我的判断是，这篇最有价值的地方，是把 Agent 不看屏幕这个模糊的毛病，变成了能训练、能测量的目标。一千条现成轨迹，加几十美元标注，就让 Qwen3.5-9B 涨了 10 个多百分点，对做开源电脑 Agent 的团队很实用。

我的判断是，差距也还明显。最好的 UI-Venus-2-9B 加 GPL 是百分之68.3，表 1 里 Claude Opus 5 是百分之83.4，Kimi K2.6 是百分之73.1。不过这些对照模型有的用 100 步上限，GPL 是 50 步，不完全可比。

### 局限

作者列了三条局限。第一，只在两个 9B 模型上做，成功率只在 OSWorld-Verified 上测，换到更大的模型，或者网页、手机环境，效果还不知道。

第二，屏幕描述依赖外部标注模型。去掉它的实验只在 UI-Venus 上做过，只能用图像反事实，文字反事实能不能不靠标注模型，还是开放问题。

第三，屏幕敏感度高，不等于动作对，动作跟着屏幕变了，也可能变错。而且 CUASense 元素级的改动，和训练用的是同一套流水线，基准也只有 200 个样本。

### 未来方向

作者希望，以后训练电脑操作 Agent，除了任务成功率，也把动作是否基于当前屏幕，当成正式的训练目标。

我的判断是，这个思路不限于电脑操作。凡是靠演示训练、环境会变的 Agent，比如网页、手机，甚至机器人，都可能只看历史、不看现场。用真实数据造反事实对，成本很低，值得一试，不过论文没有测这些场景。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from KAIST and Seoul National University. It's called Grounded Policy Learning for Computer Use Agents, or GPL, and the idea is to make agents that operate a computer actually look at the screen before they act.

It goes after one specific failure: these agents often don't read the screen, they just carry on with what they expect to happen. With post-training on a thousand existing demonstrations, the authors take Qwen3.5-9B from thirty-seven point six percent to forty-eight percent success on OSWorld-Verified.

### Problem

Some background first. A computer use agent is a model that takes screenshots and drives real desktop software with the mouse and keyboard. A task can take dozens of steps, and the screen changes after every one.

So each step should be decided from the screen that's actually displayed, not from the screen the agent expects to see.

In practice, these agents often take actions that make sense for the task but don't match the current screen. The paper's example: the agent clicks a toggle, nothing happens, the screen doesn't change, and the agent carries on as if the toggle were on and reports the task as done.

The middle of this figure shows another one. The agent is asked to search a shopping site for drip coffee makers and filter to items on sale. The site throws up a CAPTCHA page instead, and the agent goes right ahead and tries to click a filter button that isn't there.

The authors blame imitation learning. In human demonstrations, almost every action has its intended effect. So you can predict the next action from the instruction and the previous actions alone, without reading the screen, and imitation learning never penalizes that shortcut.

They test this. Take away the current screenshot, and the agents on AgentNetBench still take roughly thirty-seven to fifty-two percent of the same actions they took with it. And the longer the history, the higher that share gets.

### Prior work

Earlier fixes come in two kinds. One adds safeguards at inference time: have the agent check whether an action is feasible, or consult an external critic. That costs extra compute at every step, and it relies on the same perception that produced the action in the first place.

The other kind learns from failures during training, building preference pairs from failed trajectories, or rewarding the agent for verifying its previous action. But those methods reward an action for succeeding, not for matching the current screen, and they need live environments to collect the failures.

The authors' point is that neither line of work deals with the source of the problem, which is imitation learning itself.

### Key idea

GPL's key idea is to reward a step for agreeing with the current screen, rather than for reproducing the demonstrated action. In the authors' words, grounding turns from a behavior to be imitated into a reward to be earned.

The tool for that is a counterfactual state pair. Each pair puts a real step next to a variant that disagrees with the screen. Instruction, previous actions and the action itself are identical, and the only difference is in the screen information. So the only way to tell them apart is to actually read the screen.

### Method

This figure shows the pipeline. Step one: annotate every demonstration step with a screen description. Before acting, the model writes a few sentences, each stating the visible state of one interface element, like what's in a text field or which menu is open. On a given screen, each sentence is either true or false.

These descriptions come from a large model; the paper uses Claude Sonnet 5.5. Instead of describing each screen from scratch, it records only which statements were added, removed or modified since the previous step. The authors report that annotating the thousand trajectories cost about sixty-four dollars.

Step two: text counterfactuals. One sentence of the screen description is swapped for its version from a neighboring step. A stale one reverts a value, say a spreadsheet cell, to what it was before the edit. A lingering one puts back a menu that has already closed. The action stays the same.

That's exactly the description you'd get from an agent that carried over the last screen without reading the new one.

Step three: image counterfactuals. This time the description stays and the screenshot changes. The authors run OmniParser and text recognition over all the trajectories to build a bank of interface elements that change, then find the same element in another state and paste it seamlessly into the current screenshot.

So the fake screenshot is made entirely of real pixels, unlike the noise or random crops used in earlier work.

Step four: training. The reward follows DPO, direct preference optimization. There's no separate reward model; the reward is a scaled log of the ratio between the probabilities given by the model being trained and by the reference model from before training.

Text counterfactuals share the context and differ in the response, so they use standard DPO, pushing the model toward the true description. Image counterfactuals share the response and differ in the screenshot, so they use the conditional preference objective from mDPO, pushing the model to give that response a higher probability under the real screenshot.

Here's the key part. A model that ignores the current screenshot assigns the same probability under the real and the fake one, so it can't lower the image loss at all. That makes it a direct penalty on any response that stays the same while the screen changes.

Finally, an anchor term stops the model from pushing down the probability of the real step along with the counterfactual one. The whole thing needs no environment interaction and no extra human annotation.

### Results

The setup. The authors use two open nine-billion-parameter models: Qwen3.5-9B, a general multimodal model, and UI-Venus-2-9B, which is specialized for computer use. Training data is just a thousand human demonstration trajectories from AgentNet, with one epoch of LoRA training.

Those thousand trajectories contain over fourteen thousand steps, and three thousand and thirty-seven of them end up with a counterfactual and get used for training.

The main benchmark is OSWorld-Verified: three hundred sixty-one tasks run in Ubuntu virtual machines, screenshots only, with a budget of fifty steps.

The results are in Table 1. Qwen3.5-9B goes from thirty-seven point six to forty-eight percent, a gain of ten point four points. UI-Venus-2-9B goes from sixty-three point six to sixty-eight point three, up four point seven.

The authors report that both gains are significant under a per-task paired bootstrap. Averaged over three repeated runs, Qwen goes from thirty-seven point six to forty-six point six, and UI-Venus from sixty-three point two to sixty-seven point four, with every GPL run above every base-model run.

By category, Qwen improves in all five. UI-Venus drops in one, the OS category, from seventy-five to seventy point eight, which the authors note is a single task: seventeen successes out of twenty-four instead of eighteen.

The second benchmark is new: CUASense. It edits only the latest screenshot, so that a different next action is required, and checks whether the agent's action changes. The metric is the screen sensitivity index, or SSI, which discounts the variation that comes just from the model's own sampling randomness.

That's Table 2. Qwen3.5-9B's SSI rises from fifty-four point seven to sixty-three, and UI-Venus-2-9B's from seventy-two point one to seventy-five point five. For reference, Claude Sonnet 4.6 scores seventy-seven point three, and GPT-5.4 sixty-one point five.

This figure plots thirteen models, screen sensitivity across, OSWorld success up. The two are positively correlated, with a Pearson correlation of zero point seven two, and GPL moves both base models up and to the right.

The paper also walks through some cases. That toggle from earlier is Bluetooth, on a machine with no Bluetooth hardware, so the click does nothing. The base model says the switch is on and reports success. The trained model says the click didn't register, tries once more, then reads the message on the page, concludes there's no Bluetooth hardware, and reports failure, which is the correct outcome.

In another, the task is to lower a photo's brightness in GIMP, and one click accidentally sets it to one hundred nineteen. The base model says the brightness has been reduced. The trained model reads the one hundred nineteen, realizes it went the wrong way, changes it to minus twenty, and finishes the task.

### Comparison

The most telling comparison is against supervised fine-tuning, or SFT. Imitate the same trajectories with the same screen descriptions, and Qwen3.5-9B lands at thirty-five point nine percent, below the untrained thirty-seven point six. UI-Venus-2-9B also falls, from sixty-three point six to sixty-one point two.

And SFT trains on about four and a half times as many steps, without improving either measure. The authors take this as evidence that the gain comes from the counterfactual pairs, not from imitating the trajectories and descriptions.

The ablations are in Table 4. Text counterfactuals alone reach forty point six percent, image counterfactuals alone forty-one point nine, and both together forty-eight.

Using both also means more training updates. So the authors trained each single type for the same number of updates, and got thirty-nine point six and forty-four point six, still below the combination.

They also tested how the image counterfactuals are built. Replace the real-element edit with the random crops or random masking of earlier work, and success is forty-one point four and forty-four percent, while screen sensitivity over all responses actually drops below the base model.

One more experiment swaps the human demonstrations for the model's own successful runs on CUA-Gym, and the screen descriptions for the model's own reasoning, which leaves only image counterfactuals. UI-Venus-2-9B still goes from sixty-three point six to sixty-eight point six, about the same as the sixty-eight point three with human data.

As for side effects, on element localization every change is within one point, except a two point seven gain for Qwen on ScreenSpot-Pro, and the general multimodal benchmarks move by less than one point.

My read is that the real contribution here is turning a vague failure, agents not looking at the screen, into something you can train against and measure. And it's cheap: a thousand existing trajectories and a few dozen dollars of annotation buy Qwen3.5-9B more than ten points. That's practical for anyone building open computer-use agents.

My read is also that the gap is still large. The best result, UI-Venus-2-9B with GPL, is sixty-eight point three percent. In Table 1, Claude Opus 5 scores eighty-three point four, and Kimi K2.6 seventy-three point one. Some of those reference models ran with a hundred-step budget against GPL's fifty, so the comparison isn't exact.

### Limitations

The authors list three limitations. First, they only tested two nine-billion-parameter models, and measured task success only on OSWorld-Verified. Whether it carries over to larger models, or to web and mobile environments, is open.

Second, the screen descriptions depend on an external annotator. Removing it was only tried on UI-Venus, where only image counterfactuals were possible, so whether text counterfactuals can be built without an annotator is still an open question.

Third, high screen sensitivity doesn't mean the action is right. An action can change with the screen and still be wrong. Also, CUASense's element-level edits are built with the same pipeline GPL trains on, so the gains there are measured on edits similar to the training data. And the benchmark has only two hundred inputs.

### Future work

Looking ahead, the authors hope future work will treat grounding each action in the current screen as a training objective for computer use agents, alongside task success.

My read is that the idea isn't limited to desktops. Any agent trained on demonstrations in a changing environment, on the web, on phones, maybe even robots, could pick up the same habit of trusting history over what's in front of it. Building counterfactual pairs from real data is a cheap thing to try, though the paper doesn't test that, and it would need experiments to confirm.

That's today's Daily Frontier Papers. The paper is linked in the description.

