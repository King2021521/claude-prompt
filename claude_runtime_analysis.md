# Claude 运行时深度解读：会话内核、消息流与持续执行

这份文档回答两个问题：

1. Claude 在真正运行时，怎么把一次输入变成一轮持续的 agent 执行。
2. 这些运行时设计，对你自研通用任务 Agent 有什么可直接迁移的价值。

---

## 1. 这一层解决什么问题

Claude 的运行时要解决的，不是“发一个模型请求然后打印结果”，而是管理一个**持续存在的会话内核**。

它面对的核心难题包括：

- 用户输入不是一次性的，系统要维护多轮会话状态。
- 模型回复可能触发多个 tool use，工具执行后还要继续追问模型。
- 响应是流式的，中途可能出现 fallback、interrupt、prompt too long、max output tokens 等恢复路径。
- 上下文会变大，必须有 compact、collapse、resume、预算控制等治理机制。
- interactive 和 SDK/headless 共享同一套执行底盘，但输出形态不同。

所以 Claude 运行时的核心不是“请求封装”，而是一个**围绕消息流、工具流和状态流构建的 agent loop**。

---

## 2. 关键调用链或运行路径

Claude 的运行时有两条主路径，但它们共享同一个底盘。

### 路径 A：interactive REPL

```text
launchRepl()
  -> App + REPL 挂载
REPL
  -> PromptInput / queue / commands / merged tools / app state
  -> handlePromptSubmit()
  -> processUserInput()
  -> query()
  -> 流式 assistant message / tool_use / tool_result / stop hooks / continuation
```

从 `claude/screens/REPL.tsx` 可以看到，REPL 是一个非常重的运行时壳层，它负责：

- 输入管理
- 队列管理
- 背景任务导航
- MCP/IDE/remote 状态接入
- 消息渲染
- query 事件消费
- 中断、恢复、权限请求、通知等 UI 行为

REPL 本身不是“模型逻辑”，更像是一个**会话控制面板**。

### 路径 B：headless / SDK

```text
QueryEngine.submitMessage()
  -> processUserInput()
  -> 构造 system prompt / tool context / app state
  -> 调 query()
  -> 记录 transcript / usage / permission denials
  -> 输出 SDK message / result
```

`claude/QueryEngine.ts` 的职责，是把 REPL 之外的执行场景也收敛到同一套 query 内核里。

它自己不重写 agent loop，而是负责：

- 处理 SDK/headless 的前置输入
- 生成 system init message
- 管理 transcript、usage、permission denials
- 把 `query()` 的输出翻译成 SDK 侧消息协议

所以你可以把它理解成：**`QueryEngine` 是会话适配器，`query.ts` 才是执行内核。**

### `handlePromptSubmit()`：把 UI 输入接进运行时

`claude/utils/handlePromptSubmit.ts` 是 interactive 路径很重要的一层。它不是简单把 prompt 传给模型，而是先做：

- slash command / local jsx command 判断
- pasted content / text refs 展开
- query guard 协调
- `processUserInput(...)`
- 决定是否需要真正进入 query

这说明 Claude 不是“输入框 -> 模型”，而是“输入框 -> 输入处理层 -> 运行时内核”。

### `query()`：真正的 agent loop

`claude/query.ts` 是整套系统的核心执行循环。把它抽象后，大致是：

```text
prepare state
  -> memory/skill prefetch
  -> compact / snip / collapse / token budget setup
  -> callModel(streaming)
  -> 收集 assistant messages / tool_use blocks
  -> 如无 tool use，处理 stop hooks / recovery / completion
  -> 如有 tool use，执行 runTools 或 StreamingToolExecutor
  -> 生成 tool results
  -> 把新消息并回 messages，继续下一轮
```

这说明 Claude 的“单轮执行”其实是一个 while-loop，而不是一个 request-response。

### `query()` 里的几个关键恢复路径

Claude 的运行时成熟度，主要体现在它把失败当成正常路径来处理。

典型恢复流程包括：

- prompt too long：先尝试 context collapse，再尝试 reactive compact。
- max output tokens：先尝试 escalation，再尝试自动续写恢复。
- fallback model：fallback triggered 后重试同一轮请求。
- user interrupt：补 synthetic tool_result，关闭中间状态。
- stop hooks blocking：把 hook 结果追加回消息流，然后继续。

这意味着 Claude 的 query loop 不是“happy path”，而是**恢复优先的有限状态机**。

---

## 3. 核心模块协作关系

运行时主要由 5 类模块协作完成。

### `REPL.tsx`：交互壳层

它负责：

- 从用户角度组织输入、输出、状态和面板
- 把权限请求、MCP 弹窗、通知等 UI 行为接进来
- 驱动 `handlePromptSubmit()` 和 `query()`

这层更像“控制台前端”，不是业务执行核心。

### `handlePromptSubmit.ts`：输入归一化与调度入口

它把原始用户输入变成可执行任务，先处理本地命令、引用展开、队列和 guard，再决定是否进入模型循环。

这层的价值是把“用户输入语义”和“运行时执行语义”分开。

### `QueryEngine.ts`：会话适配器

它主要出现在 SDK/headless 路径中，负责：

- 拉 system prompt parts
- 组装 `ProcessUserInputContext`
- 跟踪 permission denials
- 记录 transcript、usage 和 result
- 把 `query()` 输出转成 SDK 消息

所以 QueryEngine 更像一个“session façade”。

### `query.ts`：执行内核

它是最核心的一层，管理：

- 跨迭代 state
- 消息数组
- tool use / tool result
- compact / collapse / budget / stop hooks
- model streaming / fallback / retry

这是 Claude 真正的 runtime heart。

### `AppStateStore.ts` 与 bootstrap state：状态底座

运行时并不是只靠局部变量维持。Claude 用了两层状态：

- `state/AppStateStore.ts`：更偏 UI / session state
- `bootstrap/state.ts`：更偏全局 runtime counters / toggles / shared state

这让 REPL、query、tool execution、MCP、remote 等子系统能共享会话态。

---

## 4. 设计取舍与工程实践

Claude 的运行时设计里，有几处非常典型的工程取舍。

### 取舍一：把“会话”当一等对象，而不是“请求”

Claude 没有把 agent 执行建模成一次次独立请求，而是把消息数组、工具状态、compact 结果、预算、权限、任务状态都挂在同一个会话里。

好处：

- 容易支持 resume、compact、budget continuation、tool summaries
- interactive 和 SDK 可共享同一套语义
- 多轮工具调用更自然

代价：

- 状态管理复杂
- 运行时逻辑明显比 stateless agent 重

### 取舍二：`QueryEngine` 和 `query()` 分层

Claude 没让 REPL 和 SDK 各自维护一套 loop，而是用：

- `QueryEngine` 管外层会话适配
- `query()` 管核心执行循环

这是很重要的抽象：**不要让“接入方式”决定“执行内核”。**

### 取舍三：把治理逻辑塞进主循环，而不是外挂

compact、collapse、token budget、stop hooks、fallback、resume support，都不是外围 cron 逻辑，而是内建到 query loop 里。

原因很现实：这些能力都会改变消息流，必须和主循环共享同一份状态。

### 取舍四：流式输出与工具执行交错，而不是完全串行

Claude 支持 streaming tool execution，这意味着：

- assistant 流式输出时就能逐步识别 tool_use
- 完成的工具结果可以尽早回填

这不是所有 Agent 都必须做，但它体现了一个成熟 runtime 的方向：**尽量减少“模型流结束后再统一执行所有工具”的等待时间。**

### 取舍五：失败恢复被设计成运行时能力

Claude 的很多逻辑都在围绕“失败后如何继续”展开。这和很多 demo 型 Agent 的差别很大。

成熟 Agent runtime 的特点往往不是“能成功跑”，而是：

- 失败后怎么恢复
- 恢复后怎么保持消息流一致
- 中断后怎么让 transcript 仍然可恢复

---

## 5. 对自研通用任务 Agent 的直接借鉴

- `建议直接借鉴`：把运行时抽成“会话内核”，不要把每次用户输入直接绑定为一次孤立模型调用。适用前提：你的 Agent 需要多轮工具调用、任务恢复、预算控制或长时执行。最小实现建议：先定义一个 `SessionState`，里面至少有 `messages`、`tool_context`、`budget`、`artifacts`、`pending_tasks`。复杂度/收益：复杂度中等，但这是从 demo 走向可用系统的分水岭。

- `建议直接借鉴`：明确拆分 `input processing` 和 `query loop`。适用前提：你既要支持 slash command、本地操作，又要支持真正的 agent query。最小实现建议：写一个 `process_user_input()`，专门负责引用展开、局部命令、上下文注入、输入规范化；再把真正的模型循环独立成 `run_session_turn()`。复杂度/收益：复杂度低，收益很高。

- `建议直接借鉴`：在运行时层显式管理消息类型，而不是只用字符串对话。适用前提：你的 Agent 会用工具，或者以后会支持 resume/debug。最小实现建议：至少区分 `user`、`assistant`、`tool_use`、`tool_result`、`system` 五类消息。复杂度/收益：复杂度低，收益极高。

- `建议直接借鉴`：把失败恢复设计成主循环的一部分。适用前提：你的 Agent 会长时间运行，且会遇到上下文过长、工具失败、用户中断、模型 fallback。最小实现建议：在主循环里显式建模 `retry`, `recover`, `continue`, `stop` 四类转移，不要靠异常散落控制流程。复杂度/收益：复杂度中等，收益非常高。

- `按规模引入`：把 compact、context collapse、token budget 这些治理能力内建到 loop。适用前提：会话上下文会长期增长，或者你开始关心成本与稳定性。最小实现建议：先做最简单的 token budget 和 summary compact，不必一开始就做 Claude 这种多级 compact。复杂度/收益：复杂度中高，但对长任务 Agent 很关键。

- `按规模引入`：给 interactive 和 SDK/headless 路径共享同一执行底盘。适用前提：你以后可能有 CLI、Web、worker、server-side orchestrator 多入口。最小实现建议：先把 query loop 写成纯逻辑层，前端/UI 只负责消费事件。复杂度/收益：前期复杂度中等，后期收益巨大。

- `暂不建议照搬`：早期就实现 Claude 级别的 streaming tool execution、tool summary、context collapse、多层恢复链。适用前提：只有当你已明显遇到 latency、上下文窗口或恢复一致性问题时再做。最小实现建议：先把状态机和消息模型做对，再做高级恢复与 streaming 优化。复杂度/收益：复杂度高，早期收益有限。

### 一个适合通用任务 Agent 的最小 runtime 架构

```text
UI / API / Queue
  -> process_user_input()
  -> session_engine.run_turn()
      -> prepare context
      -> call model
      -> collect tool uses
      -> execute tools
      -> append tool results
      -> decide continue / stop / retry
  -> persist session artifacts
```

如果你只先做到这一步，就已经比“prompt in, answer out”的 demo 可靠得多。

---

## 6. 哪些做法值得学，哪些不必照搬

### 值得学

- 把 runtime 建成会话内核，而不是 request wrapper。
- 把输入处理层和执行引擎层分开。
- 用显式消息类型承载工具执行和恢复语义。
- 把失败恢复、预算、compact 等治理逻辑收进主循环。
- 让 interactive 与 headless 共享同一执行底盘。

### 不必照搬

- 一开始就复制完整的 REPL UI 壳层和复杂状态树。
- 早期就做 streaming tool execution 和多层 compact 链。
- 过早追求 Claude 那种“任何错误都自动恢复”的复杂状态机。
- 在还没有稳定消息模型前，就把 resume、summary、tool summary 全部加进去。

### 小结

Claude 运行时最值得你借鉴的地方，不是它“功能很多”，而是它很清楚：**Agent 不是一次请求，而是一个持续管理状态、工具、恢复和成本的会话内核。**

如果你要做通用任务 Agent，最先该学的是它对 runtime 边界的划分，而不是它所有复杂机制的最终形态。
