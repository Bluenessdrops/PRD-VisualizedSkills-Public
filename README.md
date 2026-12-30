# PRD Visualized Skills

**简体中文** · [English](README.en.md)

本库维护公开需求规则、通用方法和脱敏示例。真实需求、业务数据、原始截图、阶段复盘及任务断点只存入获准的私有工作区。归纳时核实适用条件、剔除内部标识，审查后再发布通用方法。

一套用于需求分析、需求评审和图文连线原型的 Skill。可以单独使用，也可通过 [SLD 插件](https://github.com/Bluenessdrops/SLD-Plugin) 的 `prd` 模式使用。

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

[SLD 0.18.1 安装与换源](https://github.com/Bluenessdrops/SLD-Plugin#codex) · `@sld update` 查询版本 · `@sld help` 浏览功能。首次只输入 `@sld` 可选择设计、需求或帮助。Codex 若提示钩子待审阅，请在 Hooks 中自行核对。其他客户端按各自安装说明操作。

用 `@sld prd` 描述目标。新产品先讨论主流程，确定方向后绘制低保真原型。已有原型按轮确认后集中修改。追问默认开启，用户可随时停止。正式 UI 制作请使用[设计规范库](https://github.com/Bluenessdrops/SelfLearningDesign-Public)。

`@sld hf` 保存当前进度，`@sld res` 先查未完成项、变更和交接。`@sld rev` 复盘，`@sld learn` 提炼候选经验。确认收尾后再用 `@sld arc` 归档，通过 `@sld list arc` 浏览归档。

本库只发布经审核的通用方法。项目材料和个人复盘留在本机或已授权的私有工作区。0.18.1 未启用真实社区反馈上传。查看 `@sld feedback status` 可核对服务状态。

## 授权

Copyright © 2026 Bluenessdrops

本仓库的 Skill、指南和文档采用 [知识共享 署名-非商业性使用 4.0 国际许可协议（CC BY-NC 4.0）](LICENSE)（`CC-BY-NC-4.0`）授权。仅限个人学习、研究与非商业目的使用、共享或修改，须保留原作者署名及许可说明；**严禁任何商业用途**（包括但不限于商业机构内部业务使用、商业项目交付或营利性服务）。详见许可证全文。
