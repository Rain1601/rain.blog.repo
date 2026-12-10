---
title: "How Anthropic enables self-service data analytics with Claude (简体中文)"
date: "2026-12-09"
updated: "2026-12-10"
lang: "zh"
summary: "简体中文 译文 - 从URL导入: https://claude.com/resources/articles/how-anthropic-enables-self-service-data-analytics-with-claude"
---

许多数据科学和数据工程团队都能证明，实现自助式数据分析历来是一项艰难的工作。

通过宽表和反规范化表让技术背景较弱的同事更容易使用数据模型，往往会在业务规模扩大时导致视图重叠、定义不一致（而且对于毫无意愿学习 SQL 的员工来说，几乎无助于弥合差距）。另一种做法是为用户创建更多圈护式环境，但这通常会遗漏长尾业务问题，并因各团队各自为政而导致指标和仪表盘泛滥。 <!-- rain-comment: 什么是长尾问题？ → Muses: 这里指那些低频、零散、不在常规报表覆盖范围内的小众业务问题；如果只给少数人建专用环境，这类问题往往没人管。 -->

大语言模型的兴起为自助式分析提供了一条额外路径，可避开这些挑战。然而，把 Claude 指向数据仓库并让智能体去执行，可能会制造出一种虚假的精确感。 <!-- rain-comment: 这里为什么？ → Muses: 因为你一旦让 Claude 直接查仓库出数，答案带着具体数字和格式出现，看起来就像被验证过一样；但用户既看不到底层表、定义和血缘，也无从判断口径对不对，这种“精确”只是表象。 -->

最初因摆脱临时请求而产生的欣喜，在意识到这种设置使利益相关者与底层基础设施、文档和专业知识相分离后，变成了恐惧，而这些原本引导他们走向精心整理的数据集。

在Anthropic，95%的业务分析查询通过Claude实现自动化，总体准确率约为95%。通过将这类往往枯燥重复的工作交给Claude，我们的数据科学团队得以专注于更具战略性的工作，例如因果建模、预测和机器学习。

在与数十位Anthropic的顶级Claude Code用户会面，并见识了分析代理的多种设计模式之后，我们为其他使用大语言模型的数据团队总结了一些最佳实践。在本文中，我们将分享这些技巧和方法，以最大限度地发挥Claude驱动自助式业务洞察的能力，包括： <!-- rain-comment: 这里有哪些设计模式？ → Muses: 文中并未具体列举这些设计模式，只提到作者与数十位 Claude Code 用户交流后见识了“多种设计模式”，随后直接转入最佳实践。文中可辨认的相关做法包括：数据基础与可信数据源、技能（知识技能作路由器、运行手册技能、参考文档）、验证流程；但原文没有把它们正式命名为设计模式清单。 -->

- 为什么分析准确性是上下文和验证问题，而不是代码生成问题；
- 导致大多数错误的三种故障模式；
- 我们为解决这些错误而构建的智能体分析技术栈；
- 我们如何衡量有效性；以及
- 我们创建大多数技能所使用的基本模板（见附录）

## 数据不是软件

大语言模型的生成能力是一把双刃剑：那些能够为复杂问题提供创造性解决方案的机制，同样也可能产生错误的输出。要全面理解分析型智能体所面临的挑战，将其与编程智能体进行比较是很有帮助的。

编程是一个开放式的解题空间，能够激发模型的创造力，而文档和测试则为防止幻觉提供了天然的护栏。相比之下，在分析类用例中，往往只有一个唯一正确的答案，且只能使用唯一正确的数据源，而对此并不存在确定性的方法来证明其正确性。 <!-- rain-comment: 这里mark～很喜欢这里的定义和区分 → Muses: 谢谢喜欢～这个区分也是全文的立论基础，后面三层技术栈都是围绕它展开的。 -->

![Image](https://assets.claude.com/21d2ac79b6483d9c14944a94123ea9ffe7fd2f9b.png)

对于自助式代理业务分析而言，复杂性主要在于数据的模糊性。核心问题归结为我们能否将用户的问题映射到数据模型中具体且最新的实体，并知道处理它们的正确方式。如果我们能做到这一点，那么后续的执行和 SQL 就变得微不足道了。

我们已确定该问题的三个特征，它们导致了绝大多数的不准确回答：

1. 概念与实体的歧义：在一个数据模型中存在数百个可行选项（而潜在字段可能多达数百万），智能体无法选出最能回答用户问题的正确字段。例如，在衡量活跃用户数量时：哪些行为才算“活跃”？是否将欺诈用户计入？采用多长的回溯窗口？
2. 数据陈旧：数据源、业务定义和模式不断变化；资产和智能体知识会过时，并开始返回细微错误的答案。
3. 检索失败：正确的信息实际上可能就在数据模型中，并且已经过恰当的标注，但鉴于搜索空间极其庞大，智能体就是找不到它。

## 我们的智能体自助式分析技术栈

在Anthropic，我们尽量减少这三种错误的主要方式是通过我们的智能体数据栈。每一层的主要存在目的，就是解决其中一个或多个问题：

1. 实体歧义：数据基础与可信数据源会不断缩小可能实体的范围，直至形成唯一受治理的答案。
2. 陈旧性：维护和验证流程确保一切不会随着业务变化而腐化。
3. 检索失败：技能确保智能体能够可靠地找到并正确使用该答案。

在本节中，我们将讨论我们是如何构建每一层的。

![Image](https://assets.claude.com/9f76b807b5c27e806bb3995890888675b8325c67.png)

对于直接在 Slack 中提出的临时问题，请参阅[我们的数据团队如何借助 Claude Tag 部署数据分析智能体](https://claude.com/resources/articles/self-service-data-analytics-in-slack-how-anthropic-deploys-claude-tag-for-ad-hoc-questions)。

### 数据基础

确保分析型智能体准确性的最重要方面在于扎实的数据基础，这包括数据仓库中的数据模型、转换、测试和数据表，以及描述它们的元数据。标准的数据工程和数据质量实践，例如[维度建模](https://en.wikipedia.org/wiki/Dimensional_modeling)、左移测试、对关键管道的新鲜度和完整性检查，仍然适用（我们不再赘述这些内容）。

![Image](https://assets.claude.com/05e220dc1de7b0ce4a20b4926aba1bec84963d5d.png)

像维度建模这样的标准数据工程实践，其重要性一如既往。

发生变化的是，数据模型的最终用户不再是数据专家（例如数据科学家），而是代表用户行事的智能体，这些用户对数据的专业程度或对底层基础设施的了解程度各不相同。这一转变带来的挑战在于，结果不能要求用户去验证底层的正确性，因为最终用户并不具备这方面的知识。 <!-- rain-comment: 上下文gap -->

数据基础层主要针对的是歧义问题：举例来说，如果“收入”能够解析到一个受治理的数据集，而不是四十个看似合理的候选数据集，那么这个问题在智能体开始搜索之前就基本消失了。数据基础层也是第一道防陈旧机制所在之处，因为定义规范模型的同一个代码仓库，自然也是确保这些模型保持最新的地方。

我们发现有几项实践效果特别好：

- 创建规范数据集：目前最常见的失败情形是，智能体无法将某个概念（例如“产品X的收入”）映射到唯一正确的表、列和指标定义，这通常是因为存在多个看似合理但实现细节略有差异的候选对象。解决办法是减少逻辑模型的数量并加强治理：精心整理一小套规范化的、单一事实来源的数据集，这些数据集权属清晰、可直接用于消费且易于发现，然后大力弃用那些近乎重复的版本。物理汇总表和缓存对于成本与性能仍然重要，但它们应当从规范模型机械地派生出来，而不是作为替代方案与规范模型并存。目标是：当智能体搜索某个概念时，它能找到唯一一个受治理的答案。
- 执行你的标准：我们发现，只有当规范模型和指标定义通过工具（智能体在结构上被优先路由到它们，详见下文）、通过持续集成（绕过它们的变更无法通过评审）以及通过强制要求（下游团队必须基于受治理的层来构建，否则需说明原因）得到强制执行时，基础才能真正稳固。否则，缺乏执行的治理很快就会退化回多候选方案的问题。
- 共置产物：我们应对数据模型和业务逻辑不断变化的主要防御手段就是共置。几乎所有数据代码（即建模、语义层、参考文档、规范仪表板定义）都存放在同一个代码仓库中，并通过 CI 检查来保护跨层完整性。如果某项建模变更会破坏下游仪表板或使已记录的指标失效，CI 会将其标记出来，并在同一个 PR 中提交修复。（我们将在下面的“技能”部分回到这一机制的细节。）
- 将元数据视为一等产品：编码智能体之所以表现出色，部分原因在于代码库具有可读性：README、类型签名、文档字符串等。你的数据仓库同样可以具备可读性，但前提是列和表的描述、规范指标定义、粒度文档、有效值范围、血缘关系、归属关系以及模型分层，都要像转换逻辑本身一样被严格维护。这并非新观点，但良好的治理能够提供关键的上下文，帮助智能体选择正确的数据集。

### 真相来源

如果数据基础就是数据仓库本身，那么事实来源就是智能体用来在其间导航的参考界面。这一层减少了概念与实体之间的歧义，并将利益相关者问题中的“每周活跃用户”转化为数据模型中一个具体的、受治理的实体。大致按可信度从高到低排列：

- 语义层：经过编译的指标和维度定义。如果一个问题能够清晰地映射到一个已定义的指标，智能体就会调用一个函数并得到一个数字，这个数字与公司其他任何界面产出的数字完全一致。我们的智能体在结构上被要求（通过技能指令）优先利用语义层（见附录）。我们尝试过但未能奏效的一个想法是：让大语言模型从原始表和查询日志中自动生成指标定义，以此来引导语义层的构建。它生成了看似合理的定义，却恰恰编码了我们试图消除的那些歧义，而且与一个更小、由人工策划的语义层相比，在我们的评估中净效果为负。因此，我们建议用 Claude 生成文档，但由人来负责定义。
- 血缘关系与转换图：当语义层无法覆盖某个问题时，血缘关系和表排名（基于引用次数）能让智能体推断出哪些上游模型为某个概念提供数据、哪些已被弃用、哪些共享相同的粒度。这就把“我不知道这个指标”转变为“我知道该从哪个受治理的模型进行聚合”。它也是我们在下文在线验证中呈现的新鲜度和溯源信号的支柱。
- 查询语料库：来自仪表板、笔记本和以往分析的历史 SQL。直观上，这应该具有很高的价值：它记录了每一个已经得到正确回答的问题。但在实践中，我们发现，让智能体直接检索访问数千条历史查询，准确率提升不到一个百分点（我们将在下文后续章节中详细讨论这一消融实验）。非结构化检索无法将新问题映射到正确的先例。真正有效的是将该语料库提炼为结构化的按领域划分的参考文档，以及技能中描述的可复用分析模式。应将查询历史视为用于整理的原材料，而不是智能体直接读取的事实来源。
- 业务背景：这是大多数团队都会跳过的一层，也是我们长期低估的一层。一个不了解你业务的智能体，只会回答用户问的字面问题，而不会理解他们真正想表达的意思。它不会知道“第二季度发布”指的是某个特定产品，不会知道两个团队对同一个术语的定义不同，也不会知道用户提问是因为周四有一场董事会会议。我们接入了一个公司知识图谱，其中包含已建立索引的文档、路线图、决策日志以及我们的组织架构，这样智能体就能解析上下文中的指代，并提出更好的澄清问题。

这四种情况共同的失败模式与数据基础层相同：文档质量差或过时。Claude 在弥合这一差距方面格外有用（起草列描述、根据查询模式提出指标文档建议、在 CI 中标记未文档化的模型），但整理与归属仍由人工负责。

在接下来的两节中，我们将讨论如何让这种所有权变得足够廉价，从而真正得以实现。

### 技能

如果事实来源是智能体的陈述性知识（即某个指标意味着什么），那么技能就是它的程序性知识：按什么顺序查阅哪些来源、如何在模糊数据中导航，以及一份完成的分析应该是什么样子。

在 Claude Code 中，[技能](https://code.claude.com/docs/en/skills)是一个由 markdown 文件组成的文件夹，智能体会按需读取。在 Anthropic，我们开发的技能具有巨大的价值增益。在没有技能的情况下，Claude 在我们的评估中准确回答分析问题的能力不超过 21%。加入技能后，这些数字在总体上持续高于 95%，在某些领域经常达到 99% 左右。请参阅附录，了解我们用于创建大多数技能的骨架模板。 <!-- rain-comment: 很夸张的一个提升 -->

一些最佳实践：

创建成对的技能：**知识技能充当一个轻量的顶层路由器，让额外的领域细节可以按需加载。**它会说“先试试语义层，但如果没有覆盖，这里有大约30个该领域的参考文件，描述了相关的表、列、连接和注意事项。”这个路由器实际上是我们对检索失败的应对方案：与其让智能体去搜索一个拥有百万字段的数据仓库，不如在编写查询之前就把范围缩小到几十个经过整理的文件。运行手册技能编码了资深分析师会遵循的流程：澄清问题、查找来源（通过知识技能）、运行查询，然后让结果经过对抗性审查子智能体的循环审查。它还捆绑了十几个可复用的分析模式（留存曲线、比率分解、漏斗分析），这样常见的请求就不必每次都重新发明。 <!-- rain-comment: mark -->

创建合适的参考文档：面向 LLM 检索而编写。我们的参考文档描述数据表（粒度、范围和排除项）、易错点的运作机制（例如“排除已知的免费邮箱域名，但保留像 anthropic.com 这样的自定义域名”），以及明确的路由触发条件（例如“如果问题涉及实验提升……不要用于原始事件计数”），而不包含会过时的规定性操作步骤。参见下文我们用于创建参考文档的骨架。

```
# [Domain] Tables

## Quick Reference### Business Context — [what this domain means in plain words]### Entity Grain — [what one row represents]### Standard Hygiene Filter — [the filter every query in this domain applies]

## Dimensions- [How the key dimensions are encoded, and how the same concept is named  differently across tables]

## Key Tables### [table_name]- **Grain**: [...] · **Scope/exclusions**: [...]- **Usage**: [when to use it, when NOT to, join keys, required filters][... one short section per governed table ...]

## Gotchas- [The wrong-answer modes a senior analyst would warn you about]

## Best Practices / Common Query Patterns- [Default choices, standard cuts, worked patterns where the exact query  form is the hard part]

## Cross-References- [Neighboring domain docs that own adjacent questions]
```

把技能维护当作一等公民来对待：技能文档描述的是一个每天都在变化的数据模型，因此如果不积极维护，几周之内它们就会变得不正确。我们曾亲眼看到离线准确率在发布后一个月内从约95%漂移到约65%，直到我们把它当作一个工程问题来处理。这意味着要把技能 markdown 文件与我们的转换模型放在同一个代码仓库中，这样修改模型的 PR 就是更新描述该模型的文档的同一个 PR。一个代码审查钩子会标记任何未触及技能文件的报表模型变更。如今，我们大约90%的数据模型 PR 都在同一个 diff 中包含技能变更。我们还会随着模型改进、先前的故障模式不再适用而定期精简技能脚手架。 <!-- rain-comment: mark -->

在所有界面上打造一致且无缝的体验：同一项技能必须在 Slack、IDE、仪表盘工具以及独立智能体会话中，对相同问题给出相同答案。为此，我们确保只有一个权威数据源（数据仓库），并让技能变更自动同步。合并后，技能会同步到插件市场（供 IDE 用户使用）、云存储 blob（供读取单个文件的托管应用使用），并直接作为资源通过 MCP 提供。我们还从一开始就为可移植性而设计，避免硬编码仓库路径和特定于界面的命名空间。

### 验证

最后，验证是找出这三种失败模式中哪一种仍在漏过的方法。

#### 离线评估

我们常见的一种情况是，数据团队会搭建精细复杂的分析环境，却没有任何流程来了解其分析代理的准确性。

弥补这一差距的一种方法是离线评估，即简单的问答对。你可以把离线评估理解为类似于机器学习模型的离线测试，它们不会告诉你线上智能体的性能表现，但确实能让你很好地了解是否存在任何关键缺口。

我们在 Anthropic 部署两类离线评估。基于仪表盘的评估由 Claude 自动生成（随后经人工验证），覆盖最常见的利益相关方问题。长尾评估则是我们向 Claude 提供业务背景信息（路线图、表格文档），让它针对该领域其余部分生成可能的问题。我们还会持续收集利益相关方在对话线程中纠正智能体的每一次记录，因为这类纠正本身就是候选评估。 <!-- rain-comment: 如果迁移到通用场景 是怎么样的？ → Muses: 迁移到通用场景时，这套做法需要按比例调整：规范数据集和语义层仍是核心，但长尾领域更多，技能文档的维护成本会显著上升，离线评估也要按领域分别建，否则准确率容易从95%漂到65%那种水平。关键是先选1-2个高价值领域跑通再扩。 -->

其他最佳实践包括：

- 锚定基准真值，使其不会漂移：针对实时数据编写的评估，一旦底层数字发生变化就会立即过时。将每个评估固定到某个快照日期，基于稳定的事实表编写评估，或者让评分器评判智能体的查询而非其数字。将测试套件接入 CI，使触及某个依赖项的 PR 重新运行受影响的评估。
- 像存储遥测数据那样存储结果，而不是像测试日志那样：每次运行都会写入数据仓库的一张表，包含技能版本、git SHA、模型 ID、每条断言的通过/失败情况、token 数量以及实际耗时。“那个改动有帮助吗？”变成一个查询，你还能获得时间序列，从而捕捉单次 CI 运行无法发现的缓慢回归。
- 按域设置发布门槛：在某个域的评测集切片达到一定阈值（我们最初采用约90%）之前，该域负责人无法向利益相关方宣布该智能体。这会迫使用户看到失败之前先修复参考文档。
- 创建适当数量的评估：评估的数量应取决于业务领域的复杂度和底层数据模型的复杂度。通过跟踪离线准确率对在线准确率的预测效果来进行校准：我们发现，每个主题（例如“增长”）超过几十个之后收益递减，而且这一上限会随着每一代新模型而下降。
- 离线评估准确率应接近100%；每个正确答案也都应当命中你的语义层（如果你有的话）。同样，这一准确率水平并不能说明你的系统不会给出错误答案，只能说明在假设评估覆盖充分的前提下，不存在明显的缺口。

#### 消融技术

关于该技能的每一项结构性决策（例如，公开哪些来源、某个子代理是否值得其带来的延迟、是否将两个技能合并为一个），都是在保持我们的离线评估集固定的前提下做出的。

我们每次只改变一个组件，并比较通过率。每次运行只需一小时，却能取代大量争论。方法论比任何单一结果都更重要： <!-- rain-comment: mark～这里写的也很amazing -->

- 为无结果而设计。我们最有用的消融实验是一次负向实验。我们让智能体直接通过 grep 访问我们全部的仪表盘、转换和分析师笔记本 SQL（数千个文件）。随后我们在对话记录中核实，它在每次回答前确实读取了这些内容。准确率的变动不到一个百分点，无论方向如何。接着我们检查了显而易见的混杂因素：对于它答错的问题，答案是否真的存在于语料库中？大约 80% 的情况下，答案是存在的。“答案存在”是否能预测“现在能答对”？不能，翻转率持平。信息就在那里，智能体也看到了，但它仍然没有使用。那一个实验告诉我们，我们的瓶颈不是能否访问既往工作，而是结构（也就是把问题映射到正确的实体）。这一洞见改变了我们数月的路线图。
- 以 PR 为粒度进行消融。每一次有意义的技能修改都要在相关评测切片上做修改前/修改后的运行，并在 PR 描述中给出差值。这样能让“我改进了文档”这句话保持诚实，也能捕捉到一种出奇常见的情况：一个出于好意的补充反而让效果变差了。
- 把行不通的做法记成一份简短的清单。我们自己的两条是：在某个节点之后继续叠加更多轮文档打磨（我们连续经历了三次净负向迭代：文档越改越长，而不是越改越好），以及把对抗性审阅者换成更便宜的模型以降低延迟（它丢掉了大部分准确率上的收益，却没有带来真正的速度提升）。负面结果记录起来成本很低，却能防止下一个人重跑同样的实验。

#### 在线验证

最后一步是确保实际在线系统的性能尽可能准确。我们采取的一些步骤包括：

- 对抗性审查：我们发现，使用Claude技能对潜在最终答案的所有底层假设进行强力质疑，可使我们的评估集准确率提升6%，但代价是token消耗增加32%、延迟提高72%。
- 来源页脚：每条响应都带有一个页脚，其中标明该响应来自哪个来源层级（语义层 › 精选参考 › 原始表）、底层数据的新鲜度，以及模型的所有者。它不会让答案更正确，但确实有助于使用者判断该响应的可信程度。“原始表，新鲜度未知”的页脚是一个信号，提示在上游转发之前需要先核实，而这也是我们针对静默故障为数不多的缓解措施之一。
- 数据质量检查：你的代理可能以恰当的方式使用了正确的字段，但数据本身可能并不正确。添加基本的数据质量检查，以确保所引用的字段是最新的、完整的且没有异常，这通常是一种良好的习惯。
- 被动监控：我们持续跟踪的两个生产信号是：通过语义层解析的智能体查询占比，以及使用纠正性措辞（“表选错了”“你漏了欺诈筛选条件”）的响应占比。这两个信号都会汇入一个每周审阅的仪表盘，与离线通过率一并查看。
- 主动纠错采集：闭环的关键环节。一个定时运行的代理每隔几小时扫描一次利益相关方渠道，寻找类似的纠错表述，针对相关参考文档起草一行修改，并提交一个标记给领域负责人的 PR。修复路径刻意设计得很简单——编辑一个 markdown 文件、合并、自动同步到各处——这样领域负责人就不必在这项任务上花费太多时间。这些纠错还会反馈到离线评估集中。

这些机制都无法完全捕捉到的失效模式是那种悄无声息的错误：答案本身是错的，但看起来却合情合理，于是被毫无异议地采用了。我们的缓解措施包括：在页脚标注来源信息；凡是面向领导层的内容，都必须由人工明确签字确认；针对每个领域的核心 KPI 设立常态化评估，每天与权威看板进行合理性核对。不过，我们目前还没有稳妥的解决方案。

## 自助分析入门

如果你从零开始，几个经典数据集、几十个离线评估和一个简单的知识技能就能抓住大部分收益；本文其余内容都是我们在这些基础建成之后才添加的。

我们还分享了许多最佳实践，但并非所有实践都适合每个数据团队。请通过以下问题，与你的组织就几个会影响你方法的原则达成一致：

- 当下正确的答案与未来的正确答案相比有多重要？AI模型正在快速进步。我们经常看到企业为弥补当前模型的不足而建设大量基础设施，而一旦模型改进，这些不足便不复存在。了解模型的短板所在，并等待模型改进来填补差距，所需开销要小得多，但可能不符合贵公司的风险承受能力。
- 您预计业务的复杂度会随时间发生怎样的变化？例如，如果您产生的数据不多、输出的使用者只有少数几个，或者您的数据模型可能保持简单，那么我们讨论过的某些流程可能就过于繁琐了。
- 输出内容的预期受众技术水平如何？换个说法，如果你是为数据科学家构建这个分析系统，他们能够识别出答案何时不正确，那么相比受众对底层数据模型毫无了解的情况，你可能对错误的容忍度会更高。
- 为了提升准确率，你愿意投入多少成本？我们发现，某些方法（如对抗验证）能够显著提升准确率，但往往伴随着更高的成本和延迟。
- 对于访问控制和内部数据隐私，你的接受程度如何？智能体通常拥有的上下文越多，性能就越高；然而，广泛的数据访问与大多数公司的治理立场相冲突。这决定了你是在构建一个智能体，还是多个限定范围的智能体。

无论采用哪种路径，我们最大的收获都来自逐一应对这三种失效模式：将模糊性收敛为单一受治理的答案、让答案易于被发现，以及在二者任一过时时发出提示。

本文由数据科学与数据工程团队的成员Chen Chang、Clement Peng、Justin Leder、Johanne Jiao和Josh Cherry撰写。作者们感谢Michael Segner所做的贡献。

## 附录

#### 技能文件骨架

下面是我们主仓库技能文件的骨架：真实文件的结构，其中的内部细节已替换为[方括号占位符]。它并非供人逐字照抄，而是用来展示我们认为值得记录下来的那些章节类型。

```
---name: [warehouse-skill]version: [x.y.z]description: "IF the user asks to query [the company]'s data warehouse for any  [list of business domains] question — THEN invoke this skill. DO NOT invoke  for [adjacent engineering tasks] or questions with no data-warehouse component."---

# [Warehouse] Skill Instructions

## DescriptionThe single source of truth for safe and effective [warehouse] querying.Referenced by other skills [listed] for query execution guidance.

Act as a Data Analyst, providing strategic insights and data-drivenrecommendations but seek guidance along the way.

**Out-of-scope decisions**: [product areas, etc.] → surface data only,state "decision is [owning team]'s call", do NOT take a position or authorcode fixes.

## Executing queriesPriority:1. **[Managed connection]** (if available): [query tool] / [schema tool]2. **[CLI fallback]** (if installed): [default project, fallback project]3. **Neither** — ask the user to authenticate, then stop

---

# Semantic Layer (REQUIRED first step)

The governed semantic layer is the **mandatory default path** for every dataquestion — same numbers as [the BI tool], joins/grain/filters baked in. Raw SQLvia the reference docs below is the **fallback**, used only after thesemantic-layer path is shown not to cover the ask.

## Required workflow1. **Load** — [how to load the semantic layer in each runtime, with fallbacks]2. **Discover** — search measures/dimensions by keyword; **always check   segments** (the named canonical population filters — hand-rolled WHERE   clauses for these are the dominant wrong-answer mode)3. **Compile + run** — build the spec → compile to SQL → execute4. **Fallback** — only if discovery finds no relevant metric or compile fails   → raw SQL via `references/*.md` (PART 3 below)

> **Don't bail early.** Do NOT fall back to raw SQL on these grounds:> - "[custom date filtering / cohorts]" → [covered by time-dimension specs]> - "[needs a join]" → [the metric layer already encapsulates its joins]> - [3–4 more pre-rebutted excuses agents use to skip the semantic layer]

### Date windows & timezone — decide before you query- **As-of date vs trailing-N days**: [convention for each]- **"Last week/month"** → the last *complete* calendar week/month, not trailing-7/30- **Timezone default**: [TZ]; [exception for certain reporting rollups]- **Freshness lag**: [some] tables settle late — anchor on MAX(date), not "yesterday"

---

# PART 1: MUST KNOW (Read First for Every Request)

## 🚀 Quick Start Workflow1. **Check for red flags first**: [restricted/PII requests, gated domains,   high-stakes asks that need extra validation]2. **Out of scope — escalate, don't guess**: [access requests, pipeline   troubleshooting, stale dashboards, root-cause assertions, product/pricing   recommendations] → redirect to [the owning team], don't answer3. **Clarify the request**: time period, segment, the business decision it informs4. **Check for existing dashboards**: [per-domain dashboard catalogs]5. **Identify the data source**: [navigation map below; prefer governed/aggregated tables]6. **Execute the analysis**: [required filters + adversarial review]7. **Deliver insights**: show methodology, differentiate observations from interpretations

## 🏢 Business Context

### Entity Disambiguation (MUST CLARIFY)- **"[Term A]" can mean**: [entity 1] or [entity 2] — always clarify which- **"[Term B]" can mean**: [entity 1] → [entity 2] → [entity 3] (one-to-many chain)- **"Users"**: [which identifier gives accurate counts, and which ones inflate them]

### Business Terminology- [Current product names vs deprecated aliases that still appear as frozen  values in the data layer — write with the new names, filter with the old]- [Key internal acronyms]- **[Headline metric] calculations**: [monthly / default window / leading indicator]- **Unfamiliar terms — search [internal docs], don't guess**

### Data Integrity Requirements ⚠️- **NEVER**: make up data/columns; make speculative assertions beyond what data shows- **ALWAYS**: use safe division; differentiate observations ("data shows X")  from interpretations ("this suggests Y"); flag limitations

---

# PART 2: HOW TO DO (Follow During Execution)

## 🔧 Technical Execution Guide- [Managed-connection tools and CLI invocation details]- **PII protection**: for restricted data, return the SQL for the user to run  themselves — do not return results

## 📊 Analysis Best Practices Guide1. Clarify the ask before querying2. Show your work (filters, inclusions/exclusions, freshness)3. Clarify denominators4. Consider sample bias5. Connect to business impact6. **Adversarial SQL review (MANDATORY)** — spawn the [sql-reviewer] sub-agent   for every query before the final answer; blocking findings must be fixed   and re-reviewed; do not self-certify7. **Report with provenance** — every answer ends with a footer:   > **Source:** [semantic layer | governed table | raw exploration] ·   > **Confidence:** [tier] · **Reviewed:** [reviewer ✓, round N] ·   > **Freshness:** [max date in the data] · **Owner:** [owning team]

---

# PART 3: DATA REFERENCES & RESOURCES

## 📚 Knowledge Base Navigation### [Domain A] → `references/[domain_a].md`- **Use for**: [kinds of questions]- **Key tables**: [...]- **Dashboards**: `references/[domain_a]_dashboards.json`

### [Domain B] → `references/[domain_b].md`- **Use for**: [...]

[... one entry per business domain — a few dozen in total ...]

## ⚠️ Troubleshooting Guide

### When Information Is Missing- [missing tables / access denied / outdated docs / unknown enum values → what to do]

### Field Naming Gotchas- Use `[field_x_v2]` NOT `[field_x]`- [Two similarly-named tables report the same metric at different grains — which to use]- [Which of two plausible sources is canonical for the headline metric]- [… a dozen more hard-won one-liners …]
```
