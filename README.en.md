# PRD Visualized Skills

[简体中文](README.md) · **English**

This library maintains public requirements guidance, reusable methods and de-identified examples. Keep real requirements, business data, original screenshots, reviews and task checkpoints in an authorized private workspace. Check where a method applies, remove internal identifiers and review it before publication.

Use the skill on its own or through the [SLD plugin](https://github.com/Bluenessdrops/SLD-Plugin/blob/main/README.en.md) to analyze and review requirements or draw annotated prototypes. Start with [SKILL.md](SKILL.md) and follow the relevant [guides](references/), written in Chinese. A requirements board should make business conditions, state changes and exceptions easy to trace. The [design library](https://github.com/Bluenessdrops/SelfLearningDesign-Public/blob/main/README.en.md) handles production UI.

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

[Install SLD 0.18.0 or switch sources](https://github.com/Bluenessdrops/SLD-Plugin/blob/main/README.en.md#codex). Use `@sld update` to check the version and `@sld help` for commands. Send `@sld` to choose design, requirements or help. Review hooks in Codex if prompted. Follow the instructions for your own client.

Use `@sld prd` to describe the goal. Start with the main flow and a low-fidelity prototype. Confirm revisions in rounds. Follow-up questions are on by default and stop when requested. Use the [design library](https://github.com/Bluenessdrops/SelfLearningDesign-Public/blob/main/README.en.md) for production UI.

Save progress with `@sld hf`. Use `@sld res` to review open items, changes and handoff details. Run `@sld rev` to review work and `@sld learn` to propose lessons. When finished, use `@sld arc` to archive and `@sld list arc` to browse.

This library publishes reviewed methods only. Keep personal reviews and project materials locally or in an authorized private workspace. Live community submissions are disabled in 0.18.0. Use `@sld feedback status` to check availability.

## License

Copyright © 2026 Bluenessdrops

The skill, guides and documentation are licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](LICENSE) (`CC-BY-NC-4.0`). Permitted strictly for personal study, research, and other **noncommercial purposes** with proper attribution; **any commercial use is prohibited** (including internal business use by commercial organizations). They are provided without warranty of any kind.
