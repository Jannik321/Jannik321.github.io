---
title: AI选题品味
date: 2026-12-17 20:07:00 +0800
---

作者是John Schulman，OpenAI的联合创始人，博客时间2017年，链接：

[<em>http://joschu.net/blog/opinionated-guide-ml-research.html?</em>](http://joschu.net/blog/opinionated-guide-ml-research.html?)

这个博客主要是给ML的新人一些研究建议，包括如何**选择研究问题**和**时间管理**

推荐了一些类似的博客：

- [<em>You and Your Research</em> by Richard Hamming](http://www.cs.virginia.edu/~robins/YouAndYourResearch.html)

- [<em>Principles of Effective Research</em> by Michael Nielsen](http://michaelnielsen.org/blog/principles-of-effective-research)

这个文章更侧重于 <em>the peculiar features of ML</em> (机器学习的特点？反正应该差不多是这个意思）

作者观点：<em>The key to success are <mark><strong>working on the right problems, making continual progress on them, and achieving continual personal growth</strong></mark></em>

- "机器学习领域，哪些发现和成果对我们来说最有趣且最有启发性？" ——实话说，我不知道，我觉得都挺厉害的，我无法声称某些工作很棒，因为我无法区分真的自己体会到了，还是听说如此

- "什么让这些工作脱颖而出？无论是改变你对某个问题的看法的突破性成果，还是可复用的算法思路，抑或是关于某些反复出现的疑惑的深刻洞见。"——在我看来，AI是无法脱离数学的。一个从机制层面解释问题，解决问题的工作，他们的解法往往是极具美观性的。不过，很显然这一句已经暴露了作者对于一个"好"的工作的定义。

  - <em>A groundbreaking result that <mark>changed other's perspective on some problem</mark></em>

  - <em>An algorithmic idea that's <mark>reusable</mark></em>

  - <em>A <mark>deep insight </mark>about some<mark> recurring questions</mark></em>

## Choosing Problems

作者将选择问题拆成了三部分：

### 1. Honing Your Taste：

- 选择值得做的问题的能力比技术更重要

- 科研品味的培养方法：<mark><strong>长期观察哪些想法在后续得以发展，哪些则被人们遗忘</strong></mark>

  他做了补充：You'll see which ones serve as building blocks for new ideas and results, and which ones are ignored because they are too compicated or too fragile, or because the incremental is too small

这一句话可以看出他的观点：

- <strong>好的作品：</strong>可以作为<strong>新想法或者结果</strong>的<mark><strong>构建基础(building block)</strong></mark>

- <strong>差的作品：</strong><mark><strong>过于复杂</strong></mark>或者<mark><strong>过于脆弱</strong></mark>、或是<mark><strong>渐进性改进的幅度过小</strong></mark>

他提出<mark><strong>一些培养科研品味的方法</strong></mark>：

1. 大量阅读论文，对这些论文进行批判性的评估，与对该领域有深入认识的人进行交流讨论

2. 与研究类似课题的人在一个组里工作，吸收他们的经验

3. 向有经验的研究者寻求建议，问问什么值得做。<em>Ideas are cheap, your skill comres in when you decide which one to work on, and how well you execute on it.</em>

4. 花时间思考哪些工作是有用且富有成效的(fruitful)，并思考：

    - When is theory useful?

    - When are empirical results <strong>transferable?</strong>

    - What causes some ideas to get wide uptake, whereas others are forgotten?

    - What are the <strong>trends</strong> in your field? <strong>Which lines of work will make the other ones obsolete?</strong>

他补充道：前三者是和他人一起完成的，但第四点则是我们独自完成(do alone)的。那些最有影响力的工作为什么往往集中爆发于在很少数的研究团队和机构，不是因为他们更聪明，而是因为他们具备<strong>更高密度的专业知识和视角(higher density of expertise and perspective)</strong>。(这应该是在论证为什么前三点要和别人一起讨论，后面则是一些鼓励话语，没有解释为什么第四点是需要我们独自完成的)

### 2. Idea-Driven vs Goal-Driven Research

在这部分，他首先阐述了这里存在两种方式，决定下一步做什么

- <em><strong>Idea-Driven:</strong></em> 关注文献的某个部分。当你阅读一篇说明如何做 X 的论文，你知道了如何把 X 做的更好，然后开展做一个项目来验证你的idea

- <em><strong>Goal-Driven:</strong></em> 构建出你希望实现的一些新的人工智能能力，解决那些中间出现的问题。在这个过程中，测试其他文献中的现有方法，开发自己的方法来改进他们

这两类方式并不相互排斥。idea-driven 的方式实际上也是离 goal 更近一步，作者在这里将 Goal-Driven 定义为：你的<strong>目标应该比这个子领域的目标更为具体</strong>，更侧重于第一次提出要做 X 这件事情，而不是说把 X 做的更好（your goal is more specific than your whole subfield's goal, and it's more like make X work for the first time than make X work better.)

<mark><strong>作者更倾向于 Goal-Driven</strong></mark>。作者认为，Idea-Driven 容易和别人撞 idea，因为大家都在阅读同一批文献，很有可能产出同一批想法。这条路线要求我们对自己研究的领域有着极其深刻的理解，以及与他人不同的视角。相比之下，Goal-Driven 可以让我们获得与众不同的视角，引导我们提出一些其他人不曾提出的问题，从而取得更大的进展。

- <em><strong>Case Study of Goal-Driven Research: My Work During Graduate School</strong></em>

  作者讲解了自己读PhD期间的工作，包括自己前期和后期的目标，自己的入手点，以及后续如何转变。作者将其单独分了一部分，但显然是为了解释上面 Goal-Driven 使用的。即便如此，值得一读。

- <em><strong>Godal Driven Research: Restrict Yourself to General Solutions</strong></em>

  作者认为，目标驱动的一个陷阱是，对<strong>目标理解的过于字面化</strong>。这里解释的比较抽象，作者说，你应该把搜索范围限定在<strong>看起来更通用、可应用于其他问题的解决方案中</strong>。(You should constrain your search to solutions that seem general and can be applied to other problems.)

  然后补充了一个例子，我的理解是，作者的意思是想要说，目标不是一个极其具体的能力，而是要定到一个尽可能可以迁移到其他领域的能力层面。和我自己的理解比较接近的则是，我不喜欢那些针对某个特定问题过度复杂化的设计，似乎是解决了模型在某一方面的能力缺失，但实际上只是单纯的在为了提分而已。

### 3. Aim Hight, and Climb Incrementally Towards High Goals

作者认为，一些聪明且勤奋的人没能做出卓越的研究，主要原因是他们处理的是不重要的问题。他说，当你着手展开一项项目研究时，应该问问自己：<mark><strong>潜在的收益有多大？</strong></mark>会是10%的改善，还是10倍的提升？(When you embark on a research project, you should ask yourself: how large is the potential upside?)

作者说，Incremental work are most useful in the context of a larger goal that you are trying to achieve，而后补充了AlexNet的工作作为例子。我认为，这是在避免大家将那些"提升很小"的工作判死刑，他的意思是，这些小的工作并非不重要，而是要为了一个大的目标去服务，而这个大的目标则应当代表着一种非渐进式的改进。

我的感受是，实际上，大家在模仿那些顶会写作的时候，其实是模仿了这一点，从形式上看，我们很难区分哪些工作是真的具备这样宏大的目标，而哪些工作则是关注了细枝末节。大多数情况下，我们都会在写作的时候刻意把这个所谓的故事讲大。用我的话说，很多人的技术思维很重，非常欣赏自己的技术细节，但却没有正确的看待他的读者想要读到什么。在这一部分，我认为，作者所倡导的Goal Driven未必指的是科研的过程中（虽然的确相当一部分人并不真的具备更宏观的目标），更有可能是要防范那些写作过程中，明明做了不错的工作，却没有把自己的工作和一个更宏观的目标结合起来的问题。

## Making Continual Progress

### 1. Keep a Notebook, and Review It

作者建议<mark><strong>准备一个notebook，记录每天的想法和实验</strong></mark>。我认同这一点，最近有在做记录，包括在学习的东西也会留痕，我认为这在AI时代格外重要，和AI的交互往往很快，决策、想法、实验结果，我们如果不意识到这一点，也会被AI带偏。人类工作的价值往往在于其可长期维护和迭代，一个好的作品也通常是迭代出来而非一次性生成的，AI降低了生成成本，人类应该稳住留痕、存档、迭代的这一步。

作者说，他会为每天为自己写一个条目，<mark>记录自己<strong>做了什么、已有的想法和实验结果</strong>，并且附上<strong>图和表格</strong></mark>，每一到两周做一次回顾，并讲信息压缩为一份总结。包括三个部分：<mark><strong>实验发现、见解、代码进展</strong>，再加上<strong>下一步计划/后续工作</strong></mark>。完成本周的回顾后，还会查看上一周的记录，以确定自己是否真的落实了上一周的事项。（事实上，每次组会品我老师对于大家分享的内容的态度时，我也体会的到这一点，我的老师非常在乎沟通时信息的密度，不要废话。如果把组会变成这样形式化的记录，沟通的效率或许会更高。）

随后作者补充了他认为这样做的价值：

- 笔记本刻意随时记录想法，便于回顾

- 笔记本有利于把实验结果集中在一起，便于检索

- 笔记本刻意监测自己的时间利用情况，改进时间管理

### 2. When to Switch Problems

作者先声明在一些具有挑战性的任务里，往往要花费大量的时间。有时候方法对了，细节错了，可能没有成效；有时候方法是错的，无论如何钻研都一定会失败。紧接着是一段有些直译会比较拗口的话，原文是这样的：In my experience, switching problems too frequently (and giving up on promising ideas) is a more commom failure mode than not switching enough. 我理解他的意思是，<strong>不要去频繁的切换想法</strong>。他后续补了一个例子，<mark>如果你在投入长时间做一件事，此时，可能脑子里会冒出另一个更有潜力的想法，如果那个新想法很容易尝试又的确很有潜力，那就去试试。但是，大多数情况下，新的想法的初步结果会不太理想，要实现他需要更长时间的努力。</mark>

作者补充了一个经验，我想大家也同样会有这样的困扰。他说，当你回顾过去数月一直在从事的项目时，往往会发现有很多小的死胡同，但你的大部分时间都投入到了那些能够产出可交付成果的项目上。但如果回顾自己的时间，会发现，那些半成品往往不是明确的失败，而是自己为了某个新的想法而放弃了他们。作者的建议是：<strong>你应该更努力的保持一致性。(you should make a stronger effort towards consistency and follow-through in the future)</strong>

他分享了一种自己未曾尝试的策略，即给自己的新想法预设一个时间预算，比如花一天时间去做与自己主要项目无关的事情。(事实上我曾这么试过，主观的说，我认为这并不可行，请相信自己的自负和贪婪。）

## Personal Development

这一段对于个人提升的建议，作者的笔风并不那么高效，而是更加诚挚，我便不加转译，简单提取几个观点：

<strong>定期留出时间用于个人提升，去提升自己对机器学习的总体知识</strong>(毕竟这是一篇面向ML新人的文章)。

他的理由是：如果不这么做，你可能会很快掌握自己日常工作所需的基础知识，然后陷入这种舒适区中。你需要主动跳出去掌握总体知识来拓展自己的舒适区

具体的，他给的建议是<strong>阅读教科书、论文</strong>，并且<strong>复现这些算法</strong>，建议将重点放在教科书和论文上。他认为，教科书尤其重要。理由是，教科书的知识更加密集，而论文往往只包含一个新观点，用过于简略的文字描述背景，且存在大量冗余信息等。而教科书汇聚了数十年的思想，并且按适当的顺序进行了整理等...(不止于此，但我就不打算细翻了)

除了教科书之外，他给的另一个建议是阅读<strong>你感兴趣的研究人员的博士论文</strong>（这是一个我不曾试过的想法但的确蛮有趣）。他说，一个ML的博士论文往往按照这样的顺序展开：（1）引言和背景材料；（2）此前在会议上发表的若干论文；（3）结论与展望 。其中（1）（3）可能会对我们有帮助。

除此之外，作者也建议大量阅读论文，尤其是初级阶段，建议花大量时间去复现其他工作。也应该留意那些领域发表的不那么突出的论文，用批判性的眼光去阅读和浏览他们，了解当前领域的趋势

从我个人的角度出发，我对建议的遵循是相当保守的。简单提炼其观点，粗糙的可以记为：鼓励阅读教科书拓展知识面；复现别人的工作加深理解和提高实操能力；阅读他人的博士论文或许可以对我们有帮助（我理解的是博士论文需要对某一领域发表自己的见解）；也要去批判性的看待那些不那么突出的工作。

## 我认为有价值的几个点

1. **科研品味可以通过观察其他工作后续的命运来培养**

    仔细考虑这一点，的确是一个我不曾想过的观点。我们生成某个工作经典或者某个工作好，就如我所说，我知道那些工作好，却不能确定自己是否真的体会到了他们好在哪儿。实际上，我能够体会到方法层面的美感，但美感永远只会是加分项，而不可能是别人延续他们工作的理由。

2. **目标驱动的含义是，要考虑从一个具体的新能力出发，而不只是改进已有方法**

    要试着提出现有文献没能提出的问题和目标，这个目标是可以很具体某个任务，但方法要能够迁移。这让我想到了transformer，仔细一想似乎的确体会有所不同

3. **选题的时候要看潜在收益，但实现的时候采用多个设计并没有什么问题**

    这则某种意义上意味着我需要改变自己对于某些复杂、不那么美的设计的排斥。这一点，我仍然需要多做考虑，目前体会并不深刻。

4. **做固定的记录、回顾**

    我也考虑过这一点，这个文章则是提供了更加形式化的记录方式。值得我照搬下来试一试

5. **不要频繁切换想法**

    这一点我有所体会。很多时候，往往我们会轻易的转向一个更容易有反馈，有产出的方向，但这与最初的科研品味的概念其实是相悖的。或者说，我们将会从事前设计目标，变成事后解释。不过，这个建议很有道理，功利层面是否真的更高效则未必。

6. **去看教科书、一些研究人员的博士论文，以及批判性的看待一些不那么突出的论文**

    教科书我依然保持怀疑，至少在我当下的目标仍然明确的情况下，我没有理由进行广泛的学习。或许未来会有需求，但大多数时候我自己都有明确的要学习的目标。

    博士论文是一个有趣的视角，我不曾考虑到这一点，但的确有道理，除了博士论文和一些综述性文章，很少有工作会系统性的去解读一个领域。

    一些新论文，之前刚入学的时候，老师并不希望我仅仅是阅读那些新工作。或者说，其实这是一个表达误区。我认为老师害怕的是我陷入把阅读当产出的自我欺骗中，这对于一个新人的确是一个很容易犯的错误。我认为自己依然需要广泛阅读，但和老师沟通的方式要做出改变，避免出现这样的误解。
