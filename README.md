# Project Charter

An AI agent plugin and portable skill for facilitating structured **Project Charter** conversations with a project team (or Sponsor/delegate), grounded in [Lisa Sieverts' Facilitated Change](https://lisasieverts.com) chartering methodology.

Instead of acting like a passive fill-in-the-blank form, `project-charter` acts as a warm, crisp executive facilitator: it guides the team **one question at a time**, challenges vague language and hidden trade-offs, enforces real baselines and forced priority rankings, and produces a clean, shareable Markdown Project Charter.

## What It Covers (12 Steps, One Question at a Time)

1. **The Need** (current problem or opportunity — no solution-smuggling)
2. **The One-Sentence Summary** (`The [team] will [verb] a [deliverable] for [primary customer].`)
3. **The Product Goal** (short, simple, inspiring — written in **present tense** as if already happened)
4. **Tangible Deliverables** (major parts and pieces that define "done")
5. **Success Metrics** (pass/fail criteria with a current baseline and known measurement method)
6. **Project Priorities** (forced ranking **1–7, no ties**: Scope, Schedule, Cost, Quality, Team Satisfaction, Stakeholder Satisfaction, ROI)
7. **Project Obstacles**
8. **Operating Environment**
9. **Core Team** (`RACI-O`)
10. **Crucial Stakeholders** (those few who can *kill or save* the project; Sponsor required; `RACI-O`)
11. **Other Stakeholders** (including regulators, other departments, and potential opponents; no duplicates; `RACI-O`)
12. **Project Name, Written By, and Date** *(asked last, once the project is crystal clear)*

*(**RACI-O Key:** Responsible, Accountable, Consulted, Informed, **Out of the Loop**)*

## Authority Model
- **The project team owns the charter decisions.**
- **The Sponsor signs off** (making changes only when absolutely necessary).
- Genuine unknowns (such as a missing metric baseline) are parked with an **Owner** and **Target Date** in an **Open Follow-Ups** table rather than fabricated.

## Repository Layout

```text
project-charter/
├── plugin.json                                     # Antigravity plugin manifest
├── LICENSE                                         # MIT License
├── README.md                                       # Documentation
└── skills/
    └── project-charter/
        ├── SKILL.md                                # Portable cross-agent skill
        └── references/
            └── charter-template.md                 # Markdown charter output template
```

## Using This Plugin / Skill

- **Antigravity:** Copy or symlink this repository into `~/.gemini/config/plugins/project-charter`.
- **Other AI Agents (Claude Code, Codex, Cursor, Windsurf, etc.):** Copy `skills/project-charter/` into your agent's skills directory, or install via:
  ```bash
  npx skills add lsieverts/project-charter
  ```

## Feedback
Tried `project-charter` with your team? I'd love to hear what worked and what could be sharper — [open a feedback issue](https://github.com/lsieverts/project-charter/issues/new/choose).

## Acknowledgements & Inspiration
This skill's interactive facilitation and packaging approach was inspired by the work of:
- **[pm-brain](https://github.com/phuryn/pm-brain)** by Paweł Huryn
- **[AI Hero — `grill-with-docs` / `grill-me`](https://www.aihero.dev/skills-grill-with-docs)** by Matt Pocock

## Author & License
Created by **Lisa Sieverts** ([Facilitated Change](https://lisasieverts.com)). Released under the [MIT License](./LICENSE).
