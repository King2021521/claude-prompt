# Claude 工具体系深度解读：从工具池装配到权限执行运行时

这份文档的重点是把 Claude 的工具系统拆开看清楚，并回答：

1. 模型到底是如何安全地调用外部能力的。
2. 这些设计对自研通用任务 Agent 的工具体系有什么直接借鉴价值。

---

## 1. 这一层解决什么问题

对于一个真正可工作的 Agent，工具系统不是“加几个函数给模型调”这么简单。Claude 的工具体系要解决至少五个问题：

- 让模型看到什么工具。
- 在什么权限上下文下允许模型调用工具。
- 工具调用是否能并发，是否能中断，是否需要人工确认。
- 工具结果如何写回消息流并进入下一轮推理。
- 工具调用如何被审计、回放、追踪和恢复。

这说明 Claude 的工具系统本质上是一个**受控执行运行时**，而不是一个 helpers 集合。

---

## 2. 关键调用链或运行路径

Claude 的工具调用链可以压缩成下面这条主线：

```text
tools.ts
  -> 定义 built-in tools
  -> 按 permission context 过滤
  -> 与 MCP tools 合并
query.ts / QueryEngine.ts
  -> 把 tools 塞进 ToolUseContext
模型返回 tool_use
  -> toolOrchestration.runTools()
  -> toolExecution.runToolUse()
  -> hook + permission + sandbox + tool.call()
  -> 生成 tool_result / attachment / progress message
  -> 写回消息流并继续下一轮 query
```

### 步骤 A：`tools.ts` 先定义“系统可能拥有的工具全集”

`claude/tools.ts` 里有一个明确的“工具全集”定义：

- 文件工具：Read / Edit / Write / NotebookEdit
- shell 工具：Bash / PowerShell
- WebFetch / WebSearch
- Agent / Team / Task 系列工具
- LSP、Config、AskUserQuestion 等运行时工具
- MCP 资源工具
- 若干 feature-gated 工具

这一层并不关心当前会话能不能用，而是先定义“理论上可用”的工具基座。

### 步骤 B：按 `ToolPermissionContext` 过滤成当前可见工具集

工具并不会直接暴露给模型。`getTools(permissionContext)` 会先做几层过滤：

- simple / bare 模式裁剪
- deny rule 预过滤
- REPL mode 下隐藏 primitive tools
- `tool.isEnabled()` 动态可用性判断

这一步很关键：**Claude 在 prompt 发送前就尽量把不该看到的工具从模型视野里拿掉**，而不是等模型调用了再拒绝。

### 步骤 C：把 built-in tools 和 MCP tools 装配成统一工具池

`assembleToolPool()` 的职责非常清楚：

1. 取当前 built-in tools。
2. 用 deny rules 再过滤 MCP tools。
3. 合并后按名称排序。
4. 去重，built-in 优先。

这意味着 Claude 把不同来源的工具统一成了同一种运行时抽象。

模型不需要知道一个工具来自：

- 内建实现
- MCP server
- skill
- plugin 注入

它只看到统一的 tool schema 和统一的调用语义。

### 步骤 D：模型产生 `tool_use` 后进入编排层

`claude/services/tools/toolOrchestration.ts` 会先做一层编排：

- 判断哪些工具是 concurrency-safe
- 把只读或并发安全的调用打成并发批次
- 把有副作用的调用按顺序串行执行
- 在执行完毕后再应用 context modifier

这一步的重点不是调用工具，而是**决定调用顺序和上下文更新顺序**。

### 步骤 E：`toolExecution.ts` 负责真正的工具运行

`claude/services/tools/toolExecution.ts` 是整个工具体系最重的地方。它串起了：

- pre-tool hooks
- permission decision
- telemetry / tracing
- sandbox / classifier / hook decision
- tool.call()
- tool result 归一化
- error classification
- result storage / content replacement

这个顺序很值得注意：

1. 先跑 hook。
2. 再做 permission resolution。
3. permission allow 后才真正 `tool.call(...)`。
4. 工具执行结果再被包装为消息写回。

这说明 Claude 明确采用的是 **permission-first execution**。

### 步骤 F：tool result 重新回到消息流

工具执行不是独立 side effect，工具结果最终会变成：

- `user` message with `tool_result`
- attachment message
- progress message
- hook decision message

然后这些消息再回到 `query.ts` 的主循环中，成为下一轮模型上下文的一部分。

这点非常关键：**Claude 的工具执行不是“模型外的旁路”，而是消息流的一部分。**

---

## 3. 核心模块协作关系

### `Tool.ts`：统一抽象层

`claude/Tool.ts` 定义了工具体系的统一抽象，包括：

- `Tool`
- `ToolUseContext`
- `ToolPermissionContext`
- progress / validation / context update 所需的基础类型

这让不同来源和不同能力的工具能共享一套运行时协议。

### `tools.ts`：工具注册与工具池装配

它负责回答两个问题：

- 系统理论上有哪些 built-in tools。
- 当前会话最终暴露给模型的工具池是什么。

### `permissionSetup.ts` 与 permissions 相关模块：权限装配

工具能不能用，并不是工具自己决定，而是先由权限系统生成 `ToolPermissionContext`：

- mode
- alwaysAllowRules
- alwaysDenyRules
- alwaysAskRules
- additional working directories

这一步发生在 tool runtime 之外，但直接决定工具可见性与执行语义。

### `toolOrchestration.ts`：调度层

这一层把一批 `tool_use` 组织成：

- 串行执行
- 并发执行
- 上下文修改器延后提交

这样工具系统就不会把调度逻辑散落到每个工具实现里。

### `toolExecution.ts`：执行层

这是最像“mini runtime”的部分。它处理：

- hook
- permission
- tracing
- 执行
- 错误
- 结果消息化

因此它其实不是单纯的 executor，而是**工具调用生命周期管理器**。

### MCP 子系统：外部工具接入层

MCP 不是另一个工具系统，而是 Claude 工具体系的一个输入来源。`services/mcp/client.ts` 负责把 MCP server 提供的工具、资源、鉴权状态接进同一 runtime。

这就是为什么 Claude 能把 built-in 和 MCP 工具放到一个统一池子里。

---

## 4. 设计取舍与工程实践

### 取舍一：先过滤“可见性”，再判断“可执行性”

Claude 并没有把所有工具都展示给模型，再靠 permission reject 来兜底。它先用 deny rules 和 mode filter 把不该出现的工具从 prompt 中剔除。

这很重要，因为：

- 减少模型误用错误工具的概率
- 降低 prompt 复杂度
- 提高缓存稳定性

### 取舍二：把权限和工具定义分离

工具只声明“我是什么、怎么执行、是否启用”，而权限系统负责“当前是否允许”。这让工具本身不需要了解 session policy 细节。

这是一个很成熟的边界：

- 工具关注能力。
- 权限上下文关注治理。

### 取舍三：把调度单独抽成编排层

很多项目会直接在主循环里 `for tool_use in tool_uses: execute()`。Claude 单独做了 `toolOrchestration.ts`，说明它意识到调度本身是独立复杂度：

- 并发安全判断
- 批次划分
- context modifier 提交顺序

如果工具开始变多，这一步会非常有价值。

### 取舍四：把 tool result 视为消息，而不是裸返回值

Claude 工具体系不是“拿到返回值然后内存里改点状态”，而是明确生成 tool_result message，再写回 transcript 和消息数组。

这带来几个好处：

- 可 resume
- 可审计
- 可被模型下一轮推理消费
- 可在 UI 中渲染

### 取舍五：权限、hooks、sandbox、telemetry 一起放在工具生命周期里

Claude 不把这些横切逻辑散落在四处，而是统一串在 tool execution 生命周期上。这说明它在架构上承认：

**工具调用是 Agent 风险和复杂度最集中的地方。**

---

## 5. 对自研通用任务 Agent 的直接借鉴

- `建议直接借鉴`：把工具定义和工具治理拆开。适用前提：你希望后续支持多个工具来源，或者会对工具做审计和权限控制。最小实现建议：先定义统一的 `Tool` 抽象，再定义独立的 `ToolPolicyContext` 或 `PermissionContext`。复杂度/收益：复杂度低到中等，收益极高。

- `建议直接借鉴`：在模型看到工具之前，先做工具池过滤。适用前提：你的工具数量超过 5 个，或者不同 session 下可用工具不同。最小实现建议：先做一个 `assemble_tool_pool(session_ctx)`，统一决定模型可见工具，而不是让调用时再到处 if。复杂度/收益：复杂度低，收益很高。

- `建议直接借鉴`：把工具执行结果消息化。适用前提：你打算支持多轮 tool use、resume、debug trace 或任务回放。最小实现建议：工具统一返回 `ToolExecutionResult`，再由 runtime 转成 `tool_result` 消息写回消息流。复杂度/收益：复杂度中等，但这是做稳定 Agent 的关键基础设施。

- `建议直接借鉴`：至少把工具生命周期拆成 `pre-check -> permission -> execute -> normalize result -> append message` 五步。适用前提：你会允许 shell、filesystem、HTTP、external connector 等高风险工具。最小实现建议：不要把 permission check 写进每个工具里，而是让执行器统一处理。复杂度/收益：复杂度中等，收益很高。

- `按规模引入`：增加“编排层”去处理串行和并发安全。适用前提：你已经不止一个工具，且工具之间副作用强弱差异明显。最小实现建议：先给工具增加一个 `is_concurrency_safe()` 判断，再在 orchestrator 里做简单批处理。复杂度/收益：复杂度中等，收益随工具数量上升而增加。

- `按规模引入`：把 MCP、plugin、remote connector 都收敛到统一工具抽象。适用前提：你未来想做开放扩展生态。最小实现建议：先确保所有外部工具来源最后都能变成统一的 `ToolSpec` 和 `ToolCallResult`。复杂度/收益：前期复杂度中等，后期平台化收益巨大。

- `暂不建议照搬`：早期就复制 Claude 这种权限模式、classifier、hook、telemetry 的全家桶。适用前提：只有当你的 Agent 已经进入真实工作流、有安全压力或多人共享环境时才值得。最小实现建议：先从静态 allowlist 和统一 executor 开始，等工具风险变高再引入动态策略。复杂度/收益：复杂度高，早期收益有限。

### 一个适合自研 Agent 的推荐工具抽象

```text
Tool
  - name
  - input_schema
  - output_schema
  - is_enabled(ctx)
  - is_concurrency_safe(input)
  - call(input, exec_ctx)

ToolExecutor
  - pre_check()
  - resolve_permission()
  - run()
  - normalize_result()
  - emit_messages()

ToolPolicyContext
  - allow / deny / ask
  - working directories
  - session mode
  - audit flags
```

对于通用任务 Agent，这已经是一个足够健康的起点。

---

## 6. 哪些做法值得学，哪些不必照搬

### 值得学

- 统一工具抽象，不管工具来自哪里。
- 先决定模型可见工具，再决定调用时是否允许。
- 把 tool result 视为消息流的一部分。
- 用统一 executor 串起 permission、hooks、sandbox、telemetry。
- 给工具系统单独的 orchestrator，而不是把调度散落进主循环。

### 不必照搬

- 早期就实现 Claude 级别的多权限模式和 classifier。
- 一开始就支持内建工具、MCP、plugin、skills、remote 工具全部统一。
- 过早引入非常重的 telemetry 和 tracing 细节。
- 在工具还很少时就做复杂并发批处理和 streaming tool execution。

### 小结

Claude 的工具体系最值得你借鉴的地方，不是“工具多”，而是它把工具调用当成了一个独立运行时来治理。

如果你要设计自己的通用任务 Agent，最值得先学的是：

- 工具池装配
- 权限上下文
- 统一执行器
- tool result 消息化

这些能力一旦打好底，你后面再接 shell、web、filesystem、MCP，系统都不容易失控。
