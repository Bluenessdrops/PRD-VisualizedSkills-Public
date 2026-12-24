# PRD Visualized Skills

**简体中文** · [English](README.en.md)

本库维护公开需求规则、通用方法和脱敏示例。真实需求、业务数据、原始截图、阶段复盘及任务断点只存入获准的私有工作区。归纳时核实适用条件、剔除内部标识，审查后再发布通用方法。

一套用于需求分析、需求评审和图文连线原型的 Skill。可以单独使用，也可通过 [SLD 插件](https://github.com/Bluenessdrops/SelfLearningDesign-Plugin) 的 `prd` 模式使用。

从 [SKILL.md](SKILL.md) 开始，按照交付目标选读 [references](references/) 中的指南。需求板优先保证业务条件、状态差异和异常分支清楚可查。正式 UI 的视觉规范由设计流程独立处理。

```text
请用 SLD prd 检查支付失败后的恢复路径，先列出影响主流程的疑问。
```

## 如何运转

```text
SLD → 判断交付物
       ├── 需求或原型 → 本库 SKILL.md → 按需读取 references/
       │                                   ├── 只评审 → 问题与依据
       │                                   └── 制作 → 需求板或文档 → 验收
       └── 正式 UI → 独立设计库
```

## 增量修订与深度问询

新需求有业务分歧时先查已有决定，再按[问题依赖](references/09-需求深度问询.md)追问。只做评审时先给关键结论。已有稿件按[影响范围](references/08-需求执行效率与增量修订.md)修订。无需额外安装问询插件。

## 用 SLD 处理需求与原型

用 `@sld prd` 开始制作，`@sld prd upd` 修改已有稿件。按设计稿回填原型也走这条流程。`@sld handoff` 整理交接，`@sld resume` 恢复任务。在支持这些功能的 [SLD 客户端](https://github.com/Bluenessdrops/SelfLearningDesign-Plugin)中，`@sld review` 原位更新复盘卡，`@sld learn 03` 从问题 03 提炼经验。个人副本写回原平台，无可写平台时可选目录保存 Markdown。

公开分享默认关闭。首次可选「仅自己保留」或「同意帮助改进SLD」。指令帮助和授权提供简体中文及英语。SLD 不会擅自读取私人资料，反馈中不含原稿或对话。授权后分享的运行信息、[复盘统计](https://github.com/Bluenessdrops/SelfLearningDesign-Feedback/tree/main/prd/review)和[脱敏经验](https://github.com/Bluenessdrops/SelfLearningDesign-Feedback/tree/main/prd/learn)用于改进 SLD，你和其他人都能查看。`@sld feedback off` 停止后续分享，已公开的内容会保留。

社区投稿只供评估。只有经过维护者审核、正式采纳并发布到本库的方法才会影响制作流程。

## 授权

Copyright © 2026 Bluenessdrops

本仓库的 Skill、指南和文档采用 [知识共享 署名-非商业性使用 4.0 国际许可协议（CC BY-NC 4.0）](LICENSE)（`CC-BY-NC-4.0`）授权。仅限个人学习、研究与非商业目的使用、共享或修改，须保留原作者署名及许可说明；**严禁任何商业用途**（包括但不限于商业机构内部业务使用、商业项目交付或营利性服务）。详见许可证全文。
