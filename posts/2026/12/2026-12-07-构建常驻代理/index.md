---
title: "构建常驻代理"
date: "2026-12-07"
updated: "2026-12-07"
lang: "zh"
summary: "简体中文 译文 - 从URL导入: https://claude.com/resources/articles/building-always-on-agents"
---

常驻代理会无限期运行，决定如何在多个会话中以及何时采取行动。本指南将介绍它们的核心基础组件以及这些组件如何协同工作。

过去几个月里，我们看到了常驻代理的重新兴起。

常驻代理是有状态且主动的，这意味着它们能够跨会话管理上下文，并在没有直接监督的情况下采取行动。在底层，它们与其他代理运行在相同的[核心循环](https://www.anthropic.com/research/building-effective-agents)上。区别在于外围架构，该架构由一些基础构件组成，用于控制代理何时唤醒、运行之间保留哪些内容，以及它们的工作如何传达给用户。

这一回升在很大程度上归功于近期的模型进步，这些进步使常驻运行的智能体在实际运行中更加可行。首先，最新模型具有更好的判断力：它们在理解用户意图以及判断何时需要确认方面更加可靠。其次，智能成本正在下降，而长周期任务受益最大。例如，在[一项长周期编程基准测试](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)中，Opus 5.5 每解决一个任务的成本比 Opus 5 低 78%，而在典型工作负载下则低 40%。

客户已经开始询问我们如何将这类体验集成到他们自己的产品中。一些公司希望让他们现有的智能体更具主动性，而另一些公司则希望[从头开始构建它们](https://claude.dev/blog/building-effective-agent-automations/)。

本文拆解了常驻智能体背后的基础构件，并逐一说明它们如何协同运作。

## 始终在线代理背后的循环

常驻智能体实际上并非“始终在线”。这只是对用户体验的一种描述。

实际上，智能体大部分时间都处于休眠状态，只是定期醒来执行工作。每一段工作称为一次运行：智能体接收一个事件，完成任务，然后保存关于所发生情况的信息。运行在会话中进行，会话是消息和工具调用的记录。一旦运行结束，智能体便重新进入休眠，这个循环会无限重复。

![Animated diagram of an always-on agent’s timeline: long stretches asleep with no tokens spent, broken by brief runs. Each run has four steps: an event arrives, a session starts, the agent loop runs, and the run writes back to stored state that carries over between runs.](https://assets.claude.com/5dc803bf06d6e92e4aecae762da096626e2fa9ec.gif)

## 核心原语

常驻智能体的周边架构包含五个核心原语：**事件收件箱、定时器、记忆、权限和发件箱。** <!-- rain-comment: 这里的设计是核心～利用事件触发的机制和定时。很优雅和简洁清晰的设计。 -->

让我们逐一看看每个组件。

### 事件收件箱

大多数 AI 智能体仅在用户发送消息时才会运行。相比之下，常驻智能体可以由多种类型的事件触发，包括 webhook、定时任务和后台作业。

一种诱人的做法是让每个事件源直接调用智能体，但这存在几种失效情形。例如，两个事件同时到达可能启动相互竞争的运行，而一次崩溃则可能彻底丢失一个事件。 <!-- rain-comment: 这里的坑没有踩到，不过很合理。如果单个event作为trigger，那么就有并发/竞争的问题 -->

这正是事件收件箱的用武之地。各个来源不再直接调用代理，而是将事件发送到收件箱，由工作进程从中取出处理。

最简单的版本包含三个组成部分：

- 一个持久的事件列表，通常是一个数据库表；
- 一个处理程序，通常是HTTP端点，负责将事件写入列表；以及
- 一个工作进程，通常是后台服务，从列表中读取数据。

收件箱应跟踪每个事件的状态，并且可以根据来源中的唯一标识符对事件进行去重。关系型数据库非常适合用作收件箱，每个事件都作为新行追加。我们建议从每个用户一个收件箱开始，但如果需要更高的并行度，你可以进一步拆分。

![Diagram of the event inbox. A handler (an HTTP endpoint) writes each event to the inbox, a database table that tracks status and drops duplicates, and wakes the worker. The worker reads what’s pending, starts the run, waits for it to finish, and marks the events done.](https://assets.claude.com/bb08543a505cea3a24c88c718ceec4405e9c0a79.png)

当新事件到达时，处理程序会将事件写入收件箱并唤醒工作进程。工作进程读取所有待处理内容并启动一次运行。延续先前工作的事件（例如用户的回复）会恢复现有会话，而其他所有事件则启动新会话。

随后，worker 将事件传递给 agent loop，等待运行结束，并将相应事件标记为已完成。实现细节可能较为复杂，因此以下是一些最佳实践：

- 处理程序应快速确认事件。某些来源（例如 webhook 提供方）会将缓慢的响应视为失败。处理程序仍可执行轻量级检查，但任何更深入的验证（例如检查提示注入）都应在运行期间完成。
- 收件箱应当是唯一可信的数据来源。当工作进程被唤醒时，它应当首先从收件箱中拉取最新的事件。这样一来，如果工作进程在运行中途终止，新的工作进程可以接续处理同一个事件并进行重试。
- 一个收件箱在同一时间只应有一个活跃的工作进程。这样可以防止两次运行重复处理同一项工作或相互覆盖。当运行过程中出现新事件时，你可以选择将其推送到下一次运行、合并到当前运行中，或者中断当前运行并重新开始。
- Worker 应将待处理事件批量合并。例如，如果用户连续发送多条消息，Worker 可以将它们合并为一次运行，这样智能体只需回复一次。

### 定时器

与事件收件箱配合使用时，定时器能让常驻运行的智能体具备主动性。定时器通常分为两类：跟进或日程。跟进是智能体为自己设定的截止时间，例如检查某条回复。而日程则是按已知节奏重复发生的任务，例如每日简报。

定时器存放在它们自己的持久化存储中，通常是另一个数据库表，与收件箱分开。收件箱应只保存已准备好处理的事件。后续任务和调度可以共用相似的架构，但调度还需要跟踪其重复规则。

![Diagram of timers. A run sets a timer in a database table, either a follow-up set by the agent or a schedule set by the user. A scheduler finds what’s due and adds an event to the event inbox, which starts the next run.](https://assets.claude.com/c16694e6d979a2ace84d03da0544297b7245c0a8.png)

计时器本身不会主动发起运行。相反，调度器（通常是一个后台服务）会以固定间隔轮询存储，并触发所有到期项。每次轮询时，调度器会：

1. 扫描存储并查找已到期的计时器。
2. 根据每个计时器的类别对其进行更新。
  1. 后续跟进应标记为已完成。
  2. 计划应将其到期时间更新为下一次发生的时间。
3. 向收件箱添加一个事件并唤醒工作进程。

对于调度器，你可以自行构建服务，也可以使用持久化执行引擎。

### 记忆

常驻智能体在多次彼此独立的运行中持续工作，并依靠记忆来保持连续性。 <!-- rain-comment: 这里当时我也没有设计清楚，数据库或许是better solution。之前我的想法也是文件组织，但是确实这种方式不好 -->

与事件收件箱和定时器类似，记忆也应当拥有自己的存储。在我们的产品中，例如 Claude Code 的 [自动记忆](https://code.claude.com/docs/en/memory) 和 Messages API 的 [记忆工具](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)，这一功能是以文件目录的形式实现的。对于常驻运行的智能体而言，这些目录应当映射到持久化存储，通常是数据库或对象存储。这样一来，记忆的寿命就能超过工作进程。 <!-- rain-comment: 这里当时我也没有设计清楚，数据库或许是better solution。之前我的想法也是文件组织，但是确实这种方式不好 -->

一般来说，记忆只应保存智能体无法再次查询到的内容。如果某些信息已经存在于其他系统中，例如问题跟踪器，则应保存一个指向该信息的指针。以下是常驻智能体应存储的记忆类型细分：

- 用户指令：用户关于智能体行为的任何指令都应保存在各自的文件中，并在每次运行开始时加载。用户不会总是在场引导智能体，因此这些指令必须在多次运行之间延续。
- 用户备注：智能体应保存它了解到的关于用户的信息，例如用户的角色、偏好，或用户给出的任何纠正。你可以从一个文件开始，随着笔记增多再拆分为多个小文件。在后一种情况下，每次运行开始时只加载一个索引，但智能体可以在需要更多细节时将各个文件拉入上下文。
- 过往消息：智能体应记录已经告知用户的内容，避免重复。它可以将这些信息存储在一个单独的文件中，在每次运行开始时加载，也可以让工作程序加载智能体与用户最近几条消息。
- 任务进度：对于每个正在进行的任务，智能体应维护一个进度文件，记录已完成的工作和剩余的工作。这样，任何新的运行都可以读取该文件，并从上次运行中断的地方继续。与用户笔记类似，每次运行开始时只加载一个索引，但智能体在需要更多细节时可以将各个文件拉入上下文。

下图展示了一个示例配置。

![Diagram of an example memory setup as a directory of files. instructions.md, index.md, and reported.md are loaded at the start of every run, while the notes/ and progress/ folders are read when needed. The agent writes to memory during the run.](https://assets.claude.com/e5d209d7ef9b3455dec8a27b777dc12bdf806699.png)

以上内容描述的都是运行期间保存的记忆。你还可以加入“做梦”机制，它会回顾过去的会话以整理记忆。“做梦”可以替换过时的条目，并发现只有在多次运行中才会显现的模式。如果你想了解更多，我们[关于智能体记忆的文章](https://www.anthropic.com/research/components-of-agent-memory)对此有更详细的介绍。

#### 在上下文窗口内

在开展任何工作之前，智能体会加载系统提示、工具定义和记忆文件。这部分初始上下文“开销”会包含在每次运行中，因此我们建议保持精简，并使用[提示缓存](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)来降低成本。

新会话启动时仅带有这部分上下文开销以及触发本次运行的事件。而现有会话则会带回其先前运行中的消息和工具调用。

如果会话变得过长，你可以选择[压缩较早的消息](https://platform.claude.com/docs/en/build-with-claude/compaction)，或者开启一个新会话。这两种方式都会丢失细节，因此任何需要持久保留的内容都应随时保存到记忆中。

![Animated chart of context used over time. A fixed band for the system prompt, tools, and memory is present on every run. An existing session brings back its whole transcript and grows until compaction turns the older transcript into a summary.](https://assets.claude.com/48757f0a147acfe841c943674c6214d34ed4405a.gif)

### 权限

权限正是常驻代理风险最大的环节。一次运行[持有用户的访问权限](https://claude.com/resources/articles/agent-identity-access-model)，并且按设计在无人值守的情况下运行。对于每一次工具调用，代理都需要决定是自行继续、阻止该调用，还是等待批准。

权限组件与其他代理所使用的组件相同：

- 凭证存储：常驻型智能体往往需要密码或访问令牌等敏感的用户凭证才能发挥作用。推荐的做法是在智能体环境之外设置一个代理，由它向对外请求中添加凭证。智能体发送不带凭证的请求，代理在转发之前注入真实的凭证。
- 自动模式：一个始终在线的智能体应当能够在无需用户持续输入的情况下工作。我们已经在 Claude Code 中通过[自动模式](https://www.anthropic.com/research/claude-code-auto-mode)解决了这一问题的一个版本。自动模式使用[分类器审查高风险操作](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents#chapter-3)，并阻止它们判定为危险的操作，以便 Claude 找到更安全的处理方式。不过，对于最重要的决策，用户审查仍然是必要的。
- 延迟的工具调用：在 Claude Code 中，[钩子可以延迟一次工具调用](https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later)，并等待用户提供更多输入。同样的模式也适用于常驻智能体，它们在执行某些操作前可能需要澄清或批准。当一次调用被延迟时，本次运行结束，会话在调用中途被保存。该请求会展示给用户（例如通过用 [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview) 构建的交互式卡片），用户的回答会作为收件箱中的一个事件返回。该事件会启动一次新的运行，利用用户的输入恢复已保存的会话。在延迟调用等待响应期间，工作进程可以处理其他事件，因此智能体不会被阻塞。

### 发件箱

对于大多数 AI 智能体而言，响应在生成过程中会以流式方式传输给用户，因此用户可以实时跟随 Claude 的推理过程，看它如何分析问题、调用工具并撰写答案。

另一方面，常驻智能体的大部分工作都在后台完成。用户得到的是结果和少量细节，而不是完整的逐步分解过程。

![Diagram of the outbox. A run ends with nothing to say, a send tool call, or a deferred tool call that asks the user. Messages go to the outbox, a database table, and a dispatcher delivers them to the user. A deferred request can go through the outbox or be shown in your own interface.](https://assets.claude.com/700b5f3a446f22493c0307ec65751b6b2f82ccb7.png)

一次运行可能以三种方式之一结束：

- 代理向发件箱发送一条消息，
- 代理决定无需发送任何内容，或者
- 代理使用延迟工具调用来请求权限或额外输入。

大多数常驻运行的智能体只需一个“发送”工具就能把消息直接送达用户。只有当你希望控制智能体发送消息的节奏，或让智能体能够从错误中恢复时，才需要一个正式的待发件箱。

发件箱是一张独立的待发送消息表，类似于事件收件箱。此外还有一个调度器，通常是后台服务，类似于工作进程。调度器读取待处理的消息，决定要投递哪些消息，并将这些消息发送给用户。来自延迟工具调用的请求既可以通过发件箱处理，也可以直接在界面中显示。

除了消息投递之外，调整智能体发送消息的数量也很重要。发送过多消息的智能体会变得嘈杂，而发送消息不足的智能体则会遗漏用户需要知道的事情。我们建议[构建评估](https://claude.dev/blog/automating-eval-design-and-hillclimbing/)来找到合适的平衡点。在实践中，智能体最好先保持安静，然后随着时间的推移赢得用户更多的关注。

## 一切如何相互契合

以下是五个基本要素如何组合在一起，用于自定义构建：

![Animated diagram of how the five primitives fit together. Timers and the event inbox start a run, the run works with memory and permissions inside a session, and the outbox delivers messages to the user, whose answer comes back as an event.](https://assets.claude.com/9f8df7b2dcc9d4637d27f37dae6e40a2a5851c8a.gif)

每次运行都始于收件箱中的一个事件，无论是用户消息、webhook 还是定时器。当工作进程接收到一个事件时，它会启动一次运行，并在新的或现有的会话中唤醒智能体。智能体读取其记忆以获得基线，在其权限范围内执行操作，然后将其学到的任何内容更新到记忆中。运行完成后，智能体向发件箱推送一行记录，由调度器将消息投递给用户。

这些环节共同构成一个循环。一次运行可以设置一个定时器，稍后再次唤醒智能体；而当用户回复某条消息时，其答复会作为收件箱中的一个事件返回。每次运行都很短暂，但这个循环会无限持续下去，这正是让智能体感觉始终在线的原因。

![Animated diagram of an always-on agent built with Claude Managed Agents. Schedules, memory, permissions, and the session and run are built in; follow-up timers, the event inbox, and the outbox are parts you build. A scheduled deployment starts a session directly, without going through the inbox.](https://assets.claude.com/80bc5b4a24843e8211d5f22ca4c86bebc3219797.gif)

## 致谢

由 William Hu 撰写。特别感谢 Rodrigo Olivares 和 Michael Segner 的贡献。
