# PRD Visualized Skills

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

## English

This skill supports requirements analysis, review and annotated prototypes. Start with [SKILL.md](SKILL.md) and follow its links to the relevant [guides](references/). The guides are in Chinese. Use it directly or select `prd` in the [SLD plugin](https://github.com/Bluenessdrops/SelfLearningDesign-Plugin). Production UI design follows a separate workflow.

```text
SLD → Identify the deliverable
       ├── PRD or prototype → SKILL.md → relevant guides → review or create and verify
       └── Production UI → independent design library
```

## 授权 / License

Copyright © 2026 Bluenessdrops

本仓库的 Skill、指南和文档按 [GNU 通用公共许可证第 3 版](LICENSE)（仅此版本，`GPL-3.0-only`）授权。对外分发受该协议覆盖的修改版时，须保留授权和版权声明，标明修改及日期，并按 GPLv3 授权和提供相应源码。单纯使用或内部修改无需公开发布。详见许可证全文。

The skill, guides and documentation are licensed under the [GNU General Public License version 3 only](LICENSE) (`GPL-3.0-only`). You may redistribute and modify them under those terms. They are distributed without any warranty, including the implied warranties of merchantability or fitness for a particular purpose.

## 增量修订与深度问询 / Incremental review and interview

新需求有业务分歧时先查已有决定，再按[问题依赖](references/09-需求深度问询.md)追问。只做评审时先给关键结论。已有稿件按[影响范围](references/08-需求执行效率与增量修订.md)修订。无需额外安装问询插件。

For new requirements, resolve decisions in dependency order. For reviews, surface blockers first. For edits, preserve stable IDs and trace the affected rules. No separate interview plugin is required.
