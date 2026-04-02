# Claude Harness 设计深度解读：把模型、工具、安全与扩展包成运行外壳

这里的 harness 不是指独立的评测工程，而是 **agent runtime harness**：Claude 用来包裹模型、工具、权限、扩展、观测和运行模式的那层工程外壳。

这份文档要回答：

1. Claude 为什么需要 harness，而不是“模型 + 工具”直接拼起来。
2. 这些设计对你自研通用任务 Agent 有哪些直接借鉴价值。

---

## 1. 这一层解决什么问题

如果把 Agent 只看成“一个模型调用一些工具”，系统很快就会失控。原因是横切问题太多：

- 配置从哪里来，优先级如何叠加。
- 哪些能力应该在 trust 前后启用。
- 工具权限、sandbox、hooks、策略限制如何统一生效。
- 扩展来自内建、MCP、skills、plugins、remote connector 时如何统一接入。
- 日志、telemetry、profiling、usage、cost、debug trace 如何统一采集。
- CLI、headless、bridge、ssh、daemon 等多运行模式如何共享同一底盘。

Claude 的 harness 设计，本质上是在回答：

**怎样让一个复杂 Agent 系统变成“可启动、可控、可扩展、可观测、可恢复”的工程产品。**

---

## 2. 关键调用链或运行路径

从运行外壳角度看，Claude 的 harness 大致分成 5 条主线。

### 主线 A：启动 harness

```text
cli.tsx
  -> main.tsx
  -> init.ts
  -> setup.ts
  -> showSetupScreens()
```

这一条线负责：

- 模式分流
- 配置装载
- env 应用
- trust 建立
- workspace/session setup
- feature flag 与策略门控

也就是让“Agent 能以正确的姿势进入运行态”。

### 主线 B：执行 harness

```text
processUserInput
  -> QueryEngine / query()
  -> ToolUseContext
  -> tool execution runtime
  -> transcript / app state / session artifacts
```

这一条线负责：

- 把输入转成标准化会话事件
- 用统一 query loop 执行推理与工具调用
- 管理中断、恢复、继续、compact、resume

它让 Agent 从“多段逻辑拼接”变成“统一运行外壳中的状态机”。

### 主线 C：权限 harness

```text
permissionSetup.ts
  -> ToolPermissionContext
  -> tool filtering
  -> toolExecution permission resolution
  -> sandbox / ask / allow / deny / hooks / classifier
```

这一条线负责：

- 规则读取和上下文装配
- 启动期的工具可见性收缩
- 执行期的真正权限决策
- 自动模式、bypass、plan mode 等模式切换

这说明 Claude 把权限问题前置成了系统骨架的一部分。

### 主线 D：扩展 harness

Claude 不是只有内建功能，它把很多扩展来源统一收进壳层：

- MCP servers
- skills
- plugins
- agents
- bridge / remote session

这些扩展最终都会变成：

- command
- tool
- session capability
- runtime state

也就是说，Claude 的 harness 在做“扩展归一化”。

### 主线 E：观测 harness

Claude 在多个层面都内建了观测能力：

- startup profiler
- query profiler
- telemetry / event logging
- tool spans / permission decisions
- usage / cost 统计
- debug logging
- GrowthBook feature refresh 和 deterministic overrides

这意味着 Claude 把可观测性当成 runtime 的组成部分，而不是问题出现后再补日志。

---

## 3. 核心模块协作关系

### 配置与 feature gate：`config` + `growthbook`

Claude 的 harness 不是死代码，而是可配置、可裁剪、可实验的。

`services/analytics/growthbook.ts` 里很明显能看到两个目标：

- 运行时 gate：动态决定某些能力是否启用。
- harness determinism：支持 env override，方便 eval harness 或受控实验。

所以 GrowthBook 在这里既是实验系统，也是运行时能力门控。

### 权限与安全：`permissionSetup`、`permissions`、`interactiveHelpers`

安全不是附加模块，而是贯穿启动和执行的：

- 启动时有 trust dialog
- tool pool 暴露前有 deny rule 过滤
- 执行时有 allow / deny / ask / hook / classifier
- 部分能力只有 trust 后才真正启用

这套设计说明 harness 的职责之一，就是**保证 Agent 不是直接裸奔在宿主机上**。

### 扩展接入：`services/mcp`、`skills`、`plugins`

Claude 并没有让每种扩展各玩一套生命周期，而是尽量收敛到统一运行时模型里：

- skills 变成可声明式命令/能力
- plugins 变成命令、技能、MCP server 的来源
- MCP 最终变成统一 tool/resource/command 视图

这让扩展生态能落在统一 harness 上，而不是散乱外接。

### 执行上下文：`ToolUseContext` 和 AppState

Claude 的很多横切能力最后都会通过 `ToolUseContext` 和 AppState 注入到具体执行中：

- 当前工具池
- 当前模型
- mcp clients
- app state
- notification
- file history
- attribution
- SDK status

这说明 harness 最终不是“抽象理念”，而是具体的运行上下文结构。

### cleanup 与生命周期管理

`init.ts`、`setup.ts`、bridge 等模块里都能看到 cleanup 注册和优雅退出设计。这是 harness 的另一面：

**不仅要会启动，还要会清理。**

---

## 4. 设计取舍与工程实践

### 取舍一：把横切问题统一进壳层，而不是散到业务逻辑

Claude 没让每个子系统自己管理配置、权限、telemetry、debug，而是把它们变成统一 harness 的责任。

这带来的好处是：

- 子系统更专注业务
- 跨模式行为更一致
- 扩展更容易接入

### 取舍二：harness 既服务安全，也服务工程可维护性

很多人会把 harness 理解成“外面套一层壳”。Claude 这套代码更像：

- 安全壳
- 扩展壳
- 观测壳
- 生命周期壳

它真正解决的是复杂系统的治理问题。

### 取舍三：用统一上下文对象承载横切能力

`ToolUseContext`、AppState、bootstrap state 这些结构有点重，但它们让很多横切能力能统一接入：

- 通知
- 中断
- 文件历史
- attribution
- mcp state
- sdk status

这是一种典型的平台化设计：用上下文而不是参数爆炸。

### 取舍四：允许 harness 支持多运行模式

Claude 的 harness 天然支持：

- interactive
- headless
- bridge
- ssh
- direct connect
- remote viewer

这说明 Claude 不是给某个单一界面做 backend，而是在做一个“多表面共用的 agent engine”。

### 取舍五：可观测性从一开始就是壳层能力

Claude 的 profiling、usage、cost、telemetry 并没有分散在业务逻辑里，而是跟启动、query、tool execution 生命周期强绑定。

这让它更容易做：

- 性能诊断
- 灰度实验
- 问题回放
- 成本治理

---

## 5. 对自研通用任务 Agent 的直接借鉴

- `建议直接借鉴`：把 harness 视为“横切能力收敛层”，而不是一个抽象名词。适用前提：你的 Agent 已经不只是单次模型调用，而是开始接触工具、配置、扩展和长时任务。最小实现建议：先定义一个 `RuntimeHarness`，统一接管 config、security context、tool registry、telemetry、session lifecycle。复杂度/收益：复杂度中等，收益很高。

- `建议直接借鉴`：尽早把安全问题放进 harness，而不是塞进每个工具或每条业务路径。适用前提：你的 Agent 会接触文件系统、shell、网络或插件。最小实现建议：做一层统一 security gate，至少包含 trusted workspace、tool allowlist、sensitive capability unlock。复杂度/收益：复杂度中等，收益非常高。

- `建议直接借鉴`：把扩展统一归一化进 runtime，而不是每加一种扩展就开一条新旁路。适用前提：你计划支持外部连接器、MCP、插件、skills 或自定义命令。最小实现建议：所有扩展最终都落成统一的 `ToolSpec`、`CommandSpec` 或 `Capability`。复杂度/收益：复杂度中等，后期收益巨大。

- `建议直接借鉴`：把 profiling、usage、debug 和 transcript 作为 harness 的内建职责。适用前提：你准备把 Agent 用在真实任务里，而不是只做 demo。最小实现建议：至少统一记录 session id、turn id、tool call、cost、latency、错误。复杂度/收益：复杂度低到中等，收益很高。

- `按规模引入`：用统一上下文对象承载横切能力。适用前提：你的执行链已经有多层调用，参数开始爆炸。最小实现建议：从一个轻量 `ExecutionContext` 开始，不必一开始就做 Claude 这么大的 context。复杂度/收益：复杂度中等，收益会随系统复杂度增长而变大。

- `按规模引入`：构建多模式运行壳，让 CLI、server、worker 共用一个底盘。适用前提：你已经有多个入口面，或者很快会有。最小实现建议：先把 “入口层” 和 “执行层” 分开，执行层只消费统一事件和上下文。复杂度/收益：复杂度中高，但对平台化非常关键。

- `暂不建议照搬`：Claude 级别的 feature flag 密度、GrowthBook 体系、bridge/ssh/direct connect 的完整形态。适用前提：只有当你开始面对多产品形态、多灰度实验、多部署目标时才值得。最小实现建议：早期只保留最少配置层次和少量关键开关。复杂度/收益：复杂度高，早期收益低。

### 自研通用任务 Agent 的 harness 能力排序

如果你现在要开始做自己的 Agent，我建议按这个顺序引入 harness：

1. 安全边界：trust、工具权限、最小 allowlist
2. 统一运行上下文：session id、messages、tool registry、config
3. transcript 与 debug：保证可回放、可定位问题
4. 扩展归一化：让外部能力都走统一接入模型
5. 观测与成本：latency、usage、cost、turn tracing
6. 多模式壳：CLI、worker、server、remote surface 共享底盘

对大多数自研通用任务 Agent 来说，做到前 4 条就已经很有质量。

---

## 6. 哪些做法值得学，哪些不必照搬

### 值得学

- 把 harness 当成系统治理层。
- 把安全、扩展、观测、生命周期统一收敛到壳层。
- 用统一上下文对象把横切能力注入运行时。
- 让不同运行模式共用同一个底盘。
- 让 transcript、debug、usage 从一开始就是系统能力。

### 不必照搬

- 一开始就做 Claude 这种几乎平台级的运行壳复杂度。
- 过早复制完整的 GrowthBook、remote control、bridge、ssh、多 build target 体系。
- 在没有真实安全压力前就堆满 classifier、policy sync、managed settings。
- 在单机场景中复制所有跨进程、跨会话、跨远端的复杂度。

### 小结

Claude 的 harness 设计最值得你借鉴的地方，是它把 Agent 看成一个“需要被工程化托管”的系统，而不是“模型和工具的直接拼装”。

如果你要做自己的通用任务 Agent，越早把 harness 当成一级设计对象，后面越不容易被安全、扩展和可维护性反噬。
