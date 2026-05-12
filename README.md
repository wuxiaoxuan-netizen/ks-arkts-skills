# 快手鸿蒙 AI Coding Skills
## KwaiShou AI Coding Skills for ArkTS Development
本仓库沉淀了一组面向 HarmonyOS/ArkTS 研发的 AI Coding Skills 与工具脚本，目标是把 AI 从单点“写代码工具”接入到更完整的鸿蒙研发链路中：先装配真实上下文，再基于证据做方案与实现，最后通过 LSP、静态检查、编译和日志回流形成验证闭环。

这套能力来自[「快手 x 华为」鸿蒙研发落地实践](https://mp.weixin.qq.com/s/MXecbb4eGyYRdWtkfAFtVg)中的阶段性沉淀。它面对的是 Android、iOS、HarmonyOS 三端并行后，被跨端语义一致性、平台能力差异、历史代码负担和交付效率共同放大的工程问题。
![alt text](image.png)
## 能力总览

| 目录 | 能力 | 主要用途 |
| --- | --- | --- |
| `arkts-code-lookup/` | ArkTS Public API 查询 | 根据需求、技术方案或 Android 代码片段，查找 HarmonyOS 对应 Kit、API、版本、权限和文档路径 |
| `arkui-codegen/` | ArkUI 生码约束 | 约束 ArkUI/ArkTS UI 代码生成，避免 `build()`、装饰器、ForEach、Builder 等高频编译违规 |
| `arkts-code-check/` | ArkTS 静态审查 | 检测会导致编译失败的 Critical 级 ArkTS/ArkUI/Sendable/Worker 规则问题 |
| `ets-lsp-check/` | ETS LSP 诊断 | 通过 ETS Language Server 获取接近 DevEco Studio 的语法和类型诊断，并支持 PostToolUse Hook 在 `.ets` 编辑后自动检查、回传错误上下文 |
| `harmony-build/` | HarmonyOS 工程编译 | 调用 DevEco Studio 内置 hvigor/ohpm，安装依赖、同步工程、构建 HAP 并分类错误 |
| `harmony-fix/` | 编译错误自动修复 | 从最新 hvigor 日志解析 ArkTS 代码错误，按文件聚合修复并循环编译验证 |
| `huawei-docs-scraper/` | 华为文档抓取 | 抓取 HarmonyOS 官方文档，转换为结构化 Markdown，供查询、审查和修复链路使用 |

> 文章中提到的代码定位、业务黑话映射、技术方案生成等上游能力，可以作为这套工具链的前置输入；当前仓库主要覆盖 API 知识库、ArkUI/ArkTS 生码约束、代码检查、LSP、编译修复和知识维护链路。


## Skills 快速开始

```text
.
├── arkts-code-lookup/      # HarmonyOS API 查询、版本/权限索引、Android 能力映射
├── arkui-codegen/          # ArkUI/ArkTS UI 生码约束
├── arkts-code-check/       # Critical 静态审查规则、检测器、测试用例
├── ets-lsp-check/          # ETS Language Server 诊断脚本与 Hook
├── harmony-build/          # HarmonyOS 工程编译 Skill
├── harmony-fix/            # 编译日志解析与自动修复 Skill
└── huawei-docs-scraper/    # HarmonyOS 官方文档抓取与 Markdown 修复
```

### 注意1：接入 ETS LSP Hook

`ets-lsp-check` 除了手动诊断，还提供 PostToolUse Hook 能力：Agent 每次编辑或写入 `.ets` 文件后，Hook 会自动调用 LSP 检查当前文件，并把行号、错误消息作为 `additionalContext` 回传给 Agent。这样 Agent 可以在同一轮改动后立刻修复新增错误，同时保留原有历史问题。

Hook 入口： Hook.md，让 AI 读取 Hook.md 注册 Hook

### 注意2：文档知识库

本仓库内置多套本地 HarmonyOS/ArkTS 参考资料：

- `arkts-code-lookup/arkts_code_lookup_references/`：API 查询资料，当前约 1400+ 个文件。
- `arkts-code-check/arkts_code_check_references/`：代码审查资料，当前约 300+ 个文件。
- `harmony-fix/references/`：编译修复资料，当前约 1400+ 个文件。

这些资料用于把模型约束回真实 HarmonyOS 工程语境中：API 是否存在、起始版本是多少、需要哪些权限、正确 import 和调用签名是什么、ArkTS/ArkUI 哪些写法会被编译器拒绝。

### 注意3：更新官方文档

`huawei-docs-scraper` 用于抓取 HarmonyOS 官方文档并转换为结构化 Markdown。


## 使用心得

1. **原始证据优先**：优先暴露真实文档、真实代码、真实日志和真实路径，减少二手摘要带来的信息损耗。
2. **问题密度优先于模板完整**：方案理解阶段围绕依赖边界、状态流转、迁移前提、灰度回滚和风险项提问，少做章节填充。
3. **生码必须进入 Harness**：ArkTS 公开语料有限，模型容易生成“语法像、工程不对”的代码，因此必须结合本地 API、ArkUI 约束、LSP 和编译验证。
4. **检查要尽早发生**：生成后越早进入 `ets-lsp-check` 和 `harmony-build`，集成成本越低。
5. **可观察性要保留**：输出中尽量保留文档路径、版本、权限、错误日志位置和修复依据，便于复盘和持续优化。

## 实践效果参考

在快手业务场景中，这类工具链已经用于多个 HarmonyOS 需求交付，分别有不同程度的提效。这些结果依赖模型生成速度，也依赖上下文装配、方案 grounding、代码生成和验证修复能否串成同一条链路。

## 参考资料

- PullFlow: [The Context Illusion: Why LLMs Don't Know Your Code Like You Think They Do](https://pullflow.com/blog/the-context-illusion-why-llms-dont-know-your-code-like-you-think-they-do/)
- Braintrust: [What is LLM observability?](https://www.braintrust.dev/articles/llm-observability-guide)
- Nelson F. Liu et al.: [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/)
- Shubham Ugare, Satish Chandra: [Agentic Code Reasoning](https://arxiv.org/html/2603.01896v2)
- [Framework-Aware Code Generation with API Knowledge Graph-Constructed Data: A Study on HarmonyOS](https://arxiv.org/abs/2512.00380)
- [When LLMs Meet API Documentation: Can Retrieval Augmentation Aid Code Generation Just as It Helps Developers?](https://arxiv.org/abs/2503.15231)
- OpenAI Developers: [Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex)
