# Claude Prompt Extraction README
## 致敬Anthropic
感谢 Anthropic 用一种没写进 roadmap 的方式，给开源社区补上了一堂顶级 Agent 工程实践公开课。Claude 没正式开源，但源码已经先出来做技术分享了。

这个目录当前最适合先读的文档是 [claude_prompt_extraction.md](/Users/zhangxiaomin/workspace/claude源码分析/claude_prompt_extraction.md)。

它不是源码说明，也不是 Prompt Engineering 教材，而是一份面向借鉴的 Claude 提示词整理稿：把当前仓库快照里能直接拿到的 prompt 内容抽出来，按场景归类，并补上了简短注释、来源文件、使用场景和中文版示例。

## 文档内容

主文档当前共整理了 111 条提示词，分为 5 组：

- 系统/运行时提示词：33 条
- 记忆/摘要提示词：4 条
- 命令/专项流程提示词：17 条
- 工具提示词：40 条
- 其他提示词：17 条

每条提示词统一包含：

- `来源文件`：一句话标出来自哪个文件
- `使用场景`：一句话说明它在 Claude 中解决什么问题
- `简要注释`：概括这条 prompt 的写法特点
- `英文原文`：尽量保留原始写法，便于直接观察结构
- `中文版示例`：方便快速理解语气、约束和组织方式

## 怎么看这份文档

如果你的目标是设计自己的 agent，推荐按下面顺序读：

1. 先看“系统/运行时提示词”，学习 Claude 怎么定义角色、边界、风险、输出风格和默认工作方式。
2. 再看“工具提示词”，学习它怎么告诉模型何时调用工具、何时不要调用、调用后结果要如何处理。
3. 接着看“记忆/摘要提示词”，学习长会话下的上下文压缩、记忆提取和 session 续跑。
4. 最后看“命令/专项流程提示词”，理解 Claude 怎样把复杂流程拆成阶段化执行提示。

## 借鉴重点

从这份整理里，最值得优先借鉴的是这几类写法：

- 先定义边界，再定义能力。Claude 很少只说“你能做什么”，更常见的是先讲“什么情况下不要做”。
- 大量使用触发条件。很多 prompt 会明确写“什么时候用”“什么时候别用”，而不是只给一个工具描述。
- 输出格式写得很硬。重要流程通常会指定结构、步骤、标签或返回格式，减少模型自由发挥。
- 复杂任务会阶段化。不是给一段大而泛的说明，而是拆成几个顺序清晰的小阶段。
- 风险动作会显式前置。和权限、 destructive action、外部系统交互有关的 prompt 都会主动提醒确认和止损。

## 使用建议

这份文档更适合拿来做“设计参考”，不建议直接整段照抄。更合理的用法是：

- 抄结构，不抄业务细节。
- 抄约束方式，不抄 Anthropic 专属设定。
- 抄“何时调用/何时停止/何时确认”的写法，不抄具体工具名。
- 先从 system prompt、tool prompt、memory prompt 三层抽象你自己的版本，再补命令级专项 prompt。

## 局限说明

- 文档基于当前本地仓库快照，不代表 Claude 全量线上 prompt。
- 中文版示例主要用于帮助理解，不等于 Anthropic 官方中文版本。
- 少量提示词很长，且带占位符、命令示例或 XML/tag 结构，阅读时应优先关注其组织方式，而不是逐句翻译质量。

## 相关文件

- 主文档：[claude_prompt_extraction.md](/Users/zhangxiaomin/workspace/claude源码分析/claude_prompt_extraction.md)
- 源码概览：[claude_source_analysis.md](/Users/zhangxiaomin/workspace/claude源码分析/claude_source_analysis.md)
- 启动流程分析：[claude_startup_flow_analysis.md](/Users/zhangxiaomin/workspace/claude源码分析/claude_startup_flow_analysis.md)
- 运行时分析：[claude_runtime_analysis.md](/Users/zhangxiaomin/workspace/claude源码分析/claude_runtime_analysis.md)
- 工具体系分析：[claude_tooling_system_analysis.md](/Users/zhangxiaomin/workspace/claude源码分析/claude_tooling_system_analysis.md)
- Harness 设计分析：[claude_harness_design_analysis.md](/Users/zhangxiaomin/workspace/claude源码分析/claude_harness_design_analysis.md)
