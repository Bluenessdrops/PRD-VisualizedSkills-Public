# PRD Visualized Skills

[简体中文](README.md) · **English**

This library maintains public requirements guidance, reusable methods and de-identified examples. Keep real requirements, business data, original screenshots, reviews and task checkpoints in an authorized private workspace. Check where a method applies, remove internal identifiers and review it before publication.

Use the skill on its own or through the [SLD plugin](https://github.com/Bluenessdrops/SelfLearningDesign-Plugin/blob/main/README.en.md) to analyze and review requirements or draw annotated prototypes. Start with [SKILL.md](SKILL.md) and follow the relevant [guides](references/), written in Chinese. A requirements board should make business conditions, state changes and exceptions easy to trace. The [design library](https://github.com/Bluenessdrops/SelfLearningDesign-Public/blob/main/README.en.md) handles production UI.

```text
Use SLD prd to review recovery after payment failure. List open questions that affect the main flow first.
```

## How it works

```text
SLD → Identify the deliverable
       ├── Requirements or prototype → SKILL.md → relevant guides
       │                                          ├── Review → findings and evidence
       │                                          └── Create → board or document → verify
       └── Production UI → separate design library
```

## Incremental changes and interviews

Check existing decisions before asking about unresolved business rules. Follow [question dependencies](references/09-需求深度问询.md). In a review, lead with blockers. For [incremental edits](references/08-需求执行效率与增量修订.md), preserve stable IDs and trace the affected rules. No separate interview plugin is required.

## Using SLD for requirements and prototypes

Use `@sld prd` to start or `@sld prd upd` to revise an existing deliverable. Updating a prototype from a UI design belongs in this workflow. `@sld handoff` prepares a handoff and `@sld resume` resumes work. In compatible [SLD clients](https://github.com/Bluenessdrops/SelfLearningDesign-Plugin/blob/main/README.en.md), `@sld review` updates the same review card and `@sld learn 03` extracts a lesson from issue 03. Keep a personal copy on the original platform or choose a folder for Markdown.

Sharing is optional and off by default. The first prompt offers **Keep to myself** or **I agree to help improve SLD**. Help and consent use Simplified Chinese or English. SLD won’t access private materials without permission or include the original work or conversations in feedback. Anyone, including you, can view the [review statistics](https://github.com/Bluenessdrops/SelfLearningDesign-Feedback/tree/main/prd/review) and [de-identified lessons](https://github.com/Bluenessdrops/SelfLearningDesign-Feedback/tree/main/prd/learn) shared with execution details to help improve SLD. `@sld feedback off` stops future sharing. Existing posts remain public.

Only methods reviewed and adopted by the maintainer and published in this library can affect the workflow. Community submissions never change the rules automatically.

## License

Copyright © 2026 Bluenessdrops

The skill, guides and documentation are licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](LICENSE) (`CC-BY-NC-4.0`). Permitted strictly for personal study, research, and other **noncommercial purposes** with proper attribution; **any commercial use is prohibited** (including internal business use by commercial organizations). They are provided without warranty of any kind.
