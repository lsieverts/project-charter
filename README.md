# Project Charter

An AI agent plugin and portable skill for facilitating structured **Project Charter** conversations with a project team (or Sponsor/delegate), grounded in [Lisa Sieverts' Facilitated Change](https://lisasieverts.com) chartering methodology.

Instead of acting like a passive fill-in-the-blank form, `project-charter` acts as a warm, crisp executive facilitator: it guides the team through **4 focused rounds**, challenges vague language and hidden trade-offs, enforces real baselines and forced priority rankings, and produces a clean, shareable Markdown Project Charter.

## What It Covers (4 Rounds, 11 Sections)

1. **Why & What**
   - **The Need** (current problem or opportunity — no solution-smuggling)
   - **The One-Sentence Summary** (`The [team] will [verb] a [deliverable] for [primary customer].`)
   - **The Product Goal** (short, simple, inspiring — written in **present tense** as if already happened)
2. **Done & Success**
   - **Tangible Deliverables** (major parts and pieces that define "done")
   - **Success Metrics** (pass/fail criteria with a current baseline and known measurement method)
3. **Trade-offs & Reality**
   - **Project Priorities** (forced ranking **1–7, no ties**: Scope, Schedule, Cost, Quality, Team Satisfaction, Stakeholder Satisfaction, ROI)
   - **Project Obstacles**
   - **Operating Environment**
4. **People & Power (`RACI-O`)**
   - **Core Team**
   - **Crucial Stakeholders** (those few who can *kill or save* the project; Sponsor required)
   - **Other Stakeholders** (including regulators, other departments, and potential opponents; no duplicates)
   - **RACI-O Key:** Responsible, Accountable, Consulted, Informed, **Out of the Loop**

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
- **Other AI Agents (Claude Code, Codex, Cursor, Windsurf, etc.):** Copy `skills/project-charter/` into your agent's skills directory (or install via `npx skills add lsieverts/project-charter` once public).

## Author & License
Created by **Lisa Sieverts** ([Facilitated Change](https://lisasieverts.com)). Released under the [MIT License](./LICENSE).
