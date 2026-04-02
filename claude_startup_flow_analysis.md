# Claude 启动流程深度解读：从 CLI 入口到 Agent Runtime 装配

这份文档的目标不是复述文件结构，而是回答两个问题：

1. Claude Code 这类终端 Agent 是怎么被真正拉起来的。
2. 这些启动期设计，对你自研通用任务 Agent 有哪些可直接借鉴的地方。

---

## 1. 这一层解决什么问题

启动流程在这套工程里不是“读配置然后开始跑”这么简单，而是在做一件更重的事：**为一个多模式、多权限、多扩展来源的 Agent Runtime 完成装配**。

Claude 的启动层要同时处理这些矛盾：

- 同一个二进制要支持交互式 REPL、非交互 `--print`、remote/bridge、daemon、ssh、direct connect 等多种运行模式。
- 启动时既要尽量快，又不能跳过安全边界，例如工作区 trust、权限模式、MCP 审批。
- 很多能力依赖配置、网络、OAuth、策略、插件、MCP、skills，但不是所有能力都值得阻塞在冷启动路径上。
- UI 启动前后允许做的事不同，interactive 和 headless 的初始化顺序也不同。

所以 Claude 的启动层本质上不是“程序入口”，而是一个**分阶段启动 orchestrator**。

---

## 2. 关键调用链或运行路径

从源码看，启动流程可以压缩成下面这条主链：

```text
entrypoints/cli.tsx
  -> 快速分流特殊模式和 fast-path
  -> 动态导入 main.tsx
main.tsx
  -> 早期解析关键参数
  -> init()
  -> 初始化 permission context / tools / MCP config
  -> setup()
  -> 加载 commands / agents / skills / plugins
  -> showSetupScreens() 建立 trust 边界
  -> trust 后再放开 telemetry / LSP / full env / MCP approvals
  -> 根据模式进入 REPL、headless query、ssh、direct connect 或 remote path
```

把这条链再展开，可以看到 Claude 把启动拆成了 6 个阶段。

### 阶段 A：外层轻入口，先做 fast-path 分流

`claude/entrypoints/cli.tsx` 先做几类不值得加载全量系统的路径：

- `--version`
- `--dump-system-prompt`
- Chrome Native Host / MCP 特殊进程
- `daemon` worker
- `remote-control` / bridge
- background session 管理

这一步的关键思想是：**入口先判断“是不是值得把完整 runtime 拉起来”**。如果不值得，就只导入必要模块。

这也是为什么 `cli.tsx` 里会有很多动态导入，而且 feature flag 判断要写在入口层。

### 阶段 B：`main.tsx` 先解析那些会改变启动语义的参数

进入 `claude/main.tsx` 后，程序没有第一时间 `init()`，而是先做一批“必须早知道”的参数处理：

- 是否为交互模式还是 `--print`
- `--settings`、`--permission-mode`
- pending ssh / direct connect / remote-control 参数
- 输入输出格式
- session / resume / continue 等语义

这样做的原因很直接：**有些参数会改变整个初始化策略**。例如：

- `--print` 会跳过 trust UI，但需要尽早设置 non-interactive 状态。
- `--permission-mode` 会影响默认工具集和安全策略。
- `--settings` 会影响后续 `init()` 读取到的配置来源。

这一步说明 Claude 的启动不是“先 init 再说”，而是先把运行语义定下来，再决定怎么 init。

### 阶段 C：`init()` 只做全局基础设施初始化

`claude/entrypoints/init.ts` 做的是全局基础设施级别的准备，而不是业务装配。重点包括：

- 启用配置系统
- 先应用 safe env vars
- 配置优雅退出
- 初始化 remote managed settings / policy limits 的 loading promise
- 配置 mTLS、代理、Anthropic API preconnect
- 预热 OAuth、IDE 探测、Git 仓库探测
- 初始化 scratchpad、注册 cleanup

这里能看出一个明确边界：

- `init()` 负责把“机器环境”准备好。
- `main.tsx` 负责把“Agent 运行时”装配好。

这是一种很值得借鉴的拆分。

### 阶段 D：启动前半段就把权限、工具、MCP、setup 并行拉起来

回到 `main.tsx` 后，程序开始装配真正的运行时：

- `initializeToolPermissionContext(...)`
- `getTools(toolPermissionContext)`
- 预取 claude.ai MCP config
- 读取本地 MCP config
- 调 `setup(...)`
- 并行启动 `getCommands(...)` 和 `getAgentDefinitionsWithOverrides(...)`

这里最值得注意的是 `setup()` 的位置。它不是最开始跑，而是在 permission context 和初始工具装配之后、真正进入 REPL 或 headless 执行之前跑。`setup()` 负责：

- 设置 cwd
- 初始化 UDS messaging
- 捕获 hooks 配置快照
- 启动文件变更 watcher
- 处理 worktree / tmux / session 等工作区级准备

换句话说，Claude 把启动拆成了：

- 全局环境初始化
- 运行时装配
- 工作区/会话级 setup

### 阶段 E：interactive 路径先过 trust，再放开危险能力

`claude/interactiveHelpers.tsx` 里的 `showSetupScreens()` 是整个启动层非常关键的一道门。

这一步做的不是普通 onboarding，而是明确的 **workspace trust boundary**：

- onboarding
- TrustDialog
- `.mcp.json` server approval
- `CLAUDE.md` external includes 审批
- custom API key 审批
- bypass/auto mode 的提示和授权

更重要的是，很多能力是刻意放在 trust 之后才启用的：

- `applyConfigEnvironmentVariables()`
- telemetry after trust
- LSP manager 初始化
- settings validation dialog
- quota / fast mode / bootstrap data 预取

这说明 Claude 的启动顺序受一个原则驱动：**任何会执行外部代码、放大系统权限、或泄露上下文的能力，都不能早于 trust 边界。**

### 阶段 F：按模式进入不同运行路径

完成 trust 和装配后，`main.tsx` 再分支进入不同运行路径：

- `launchRepl(...)` 进入交互式终端 UI
- headless 路径进入 `QueryEngine` / `query()` 驱动的非交互执行
- `ssh` 路径创建远端 session，本地渲染 UI
- `direct connect` 连接远程 server，但本地保留终端交互
- `assistant` / `remote-control` / `bridge` 进入更偏远程控制的模式

所以从启动设计上看，Claude 更像一个**统一壳层 + 多后端运行模式**的系统，而不是单一 CLI。

---

## 3. 核心模块协作关系

Claude 的启动层不是一个巨型函数做完所有事，而是多个角色清晰的模块配合。

### `entrypoints/cli.tsx`：轻量外壳

它只做两件事：

- 把明显的 fast-path 和特殊进程模式提前拦截。
- 把真正昂贵的主程序加载延迟到必要时。

这层的价值在于保护冷启动时间和进程形态分流。

### `main.tsx`：组合根与策略中心

`main.tsx` 是整个系统的组合根。它几乎不专注某个具体业务，而是负责：

- 决定启动策略
- 决定初始化顺序
- 决定哪些东西并行
- 决定哪些能力在 trust 前后启用
- 决定最终进入哪种 session 形态

这不是坏味道，反而是“平台型程序”典型的 composition root。

### `entrypoints/init.ts`：全局环境初始化器

它把那些对整个进程生命周期都有效的基础设施统一收口：

- config
- env
- network
- telemetry bootstrap
- cleanup
- scratchpad

这样 `main.tsx` 不需要知道这些细节，只需要知道 `init()` 完成后环境可用。

### `setup.ts`：工作区与会话级准备器

`setup()` 负责的是“进入当前工作区后必须完成的局部环境整理”，例如：

- `setCwd`
- hooks snapshot
- worktree / tmux
- UDS messaging

这让“机器级 init”和“工作区级 setup”分离开了。

### `interactiveHelpers.tsx`：UI trust 和 deferred prefetch 的门卫

interactive 路径下，它把 trust dialog、approval、telemetry-after-trust、deferred prefetch 等交互语义集中管理，而不是塞回 `main.tsx` 的主逻辑里。

### `replLauncher.tsx`：轻量 UI 装配器

`launchRepl()` 很薄，只负责动态加载 `App` 和 `REPL` 并挂载。这说明 Claude 把真正复杂的 REPL 逻辑留给运行时层，而不是启动层。

---

## 4. 设计取舍与工程实践

Claude 的启动流程里，有几处非常值得做 Agent 工程时重点观察的取舍。

### 取舍一：外层轻入口，内层重装配

它没有把所有模式都塞进一个统一初始化流程，而是先让外层入口快速分流。

好处：

- 降低大量无关模式的冷启动成本
- 让特殊子进程形态更清晰
- 避免“所有功能都依赖主程序完全初始化”

代价：

- 入口层会变复杂
- 模式判断会分散到多个文件

这是一种典型的平台型 CLI 取舍。

### 取舍二：先定运行语义，再做 init

Claude 先解析会影响初始化的关键参数，再进入 `init()`。这避免了“先用默认值初始化，之后再回滚”的问题。

这是一个很实用的工程经验：**如果某个 flag 会改变初始化语义，它就不应该晚于初始化执行。**

### 取舍三：trust 是真正的安全边界，不是 UI 装饰

这套工程并没有把 trust 当成产品弹窗，而是当作运行时安全栅栏：

- full env var
- LSP
- telemetry
- MCP server approval
- external include

都围绕 trust 来排序。

这是 Claude 作为本地 Agent 产品非常成熟的一点。它承认“本地 Agent 的真正风险在执行外部代码和接入本地环境”。

### 取舍四：尽量并行，但只并行不会破坏语义的初始化

`setup()`、commands、agents、MCP config、system context 等很多事情都在并行化，但有明确前提：

- 不会破坏 cwd 语义
- 不会跨过 trust 边界
- 不会引入插件或外部代码提前执行

这说明 Claude 的并行化不是“看到 await 就优化”，而是围绕安全边界和语义边界做选择。

### 取舍五：feature flag 既服务产品实验，也服务构建裁剪

这里的 `feature('...')` 不只是产品开关，还承担构建时 dead code elimination 的职责。

这带来的好处：

- 同一代码库承载多种 build target
- 内部/外部版共享主干
- 实验能力可在编译期裁掉

但代价也很明显：

- 启动路径里的条件分支变多
- 代码阅读成本升高

---

## 5. 对自研通用任务 Agent 的直接借鉴

这一部分不讲“理念”，只讲能直接落地的设计建议。

- `建议直接借鉴`：把启动流程明确分成 `early flag parsing -> global init -> workspace setup -> trust gate -> runtime assembly -> mode dispatch` 六段。适用前提：你的 Agent 至少支持两种运行模式，且会接触本地文件、shell、插件或远程扩展。最小实现建议：哪怕只有 CLI + headless 两种模式，也先把 trust、config、tool registry、runtime assembly 独立成函数。复杂度/收益：复杂度中等，但能显著降低后续把系统做乱的概率。

- `建议直接借鉴`：给入口做 fast-path，把 `--version`、`--help`、`doctor`、轻量子进程模式从完整 runtime 里剥离出来。适用前提：你的程序启动慢于 200ms，或存在大量不会真正进入 agent loop 的命令。最小实现建议：做一个最外层轻入口，只保留参数分流和动态导入。复杂度/收益：复杂度低，收益非常直接。

- `建议直接借鉴`：把“trust / capability unlock”显式建模成启动阶段的一道门，而不是 scattered if 判断。适用前提：你的 Agent 会运行本地工具、读取工作区配置、加载插件、连接 MCP。最小实现建议：定义一个 `establishTrust()`，trust 之前只允许读静态配置，trust 之后才允许执行 hooks、LSP、插件代码。复杂度/收益：复杂度中等，收益很高，尤其对本地 Agent。

- `按规模引入`：把 `init()` 和 `setup()` 分层，一个管全局环境，一个管工作区环境。适用前提：你后续很可能支持多 workspace、resume、remote session 或 worktree。最小实现建议：先把“全局进程级初始化”和“当前任务/工作区初始化”拆成两个阶段。复杂度/收益：复杂度中等，收益在系统变复杂后非常明显。

- `按规模引入`：把 commands、agents、MCP config、skills、plugins 的装配顺序设计成显式流程，而不是在业务代码里隐式读取。适用前提：你希望 agent 以后有扩展能力。最小实现建议：写一个 `assembleRuntime()`，统一返回 commands、tools、extensions、policies、sessionConfig。复杂度/收益：前期收益一般，但后期是关键基础设施。

- `暂不建议照搬`：Claude 级别的 feature flag 密度、GrowthBook 刷新、信号驱动的预热和大量预取。适用前提：只有在你已经同时服务多版本、多部署形态、多实验开关时才值得做。最小实现建议：早期只保留少量布尔开关和环境变量，不要一开始就复制产品级 flags 体系。复杂度/收益：复杂度高，早期收益低。

### 一个适合自研通用任务 Agent 的最小启动骨架

```text
parse_early_flags()
  -> load_config_sources()
  -> init_global_runtime()
  -> build_security_context()
  -> discover_extensions()
  -> setup_workspace()
  -> establish_trust()
  -> assemble_runtime()
  -> dispatch_mode()
```

如果你现在只做单机版通用任务 Agent，这个骨架已经够用了。

---

## 6. 哪些做法值得学，哪些不必照搬

### 值得学

- 把启动当成“运行时装配”，而不是纯技术初始化。
- 把 trust 当成安全边界，而不是 onboarding UI。
- 把早期参数解析和全局 init 分开。
- 把工作区级 setup 和进程级 init 分开。
- 把轻量模式从完整 runtime 中提前分流。

### 不必照搬

- 一开始就做 Claude 这种多模式到几乎平台级的启动矩阵。
- 早期就引入大量 prefetch、背景 warm-up 和动态开关。
- 在单一产品阶段复制完整的 bridge、ssh、daemon、assistant viewer 路线。
- 把所有装配都收进一个超大入口文件而不设边界。Claude 这样做是因为它已经是平台，不是因为这是普适最佳实践。

### 小结

Claude 的启动层最值得借鉴的不是“写了很多初始化代码”，而是它明确承认：**本地 Agent 的启动流程，本质上是在构造一个安全、可扩展、可观测、可切换模式的运行时壳层。**

如果你要设计自己的通用任务 Agent，最先该抄的不是它的所有功能，而是它对启动分层、trust 边界和 runtime assembly 的态度。
