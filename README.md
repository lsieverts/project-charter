# Project Charter

**An open-source AI agent plugin and portable skill** for facilitating structured **Project Charter** conversations with a project team (or Sponsor/delegate), grounded in [Lisa Sieverts' Facilitated Change](https://lisasieverts.com) chartering methodology.

Project teams frequently skip writing a charter—or write vague, bureaucratic ones that don't force real decisions. `project-charter` gives teams a handy, repeatable way to build alignment **one question at a time**, and produces a clean Markdown `PROJECT-CHARTER.md` that both humans and AI agents can use as vital context from day one.

*Publicly available under the [MIT License](./LICENSE) — free to use, adapt, and share.*

---

## Quick Start

### Option 1: Install with `skills` CLI (Claude Code, Codex, Cursor, Windsurf, etc.)
```bash
npx skills add lsieverts/project-charter
```

### Option 2: Install as an Antigravity Plugin
```bash
git clone https://github.com/lsieverts/project-charter.git ~/.gemini/config/plugins/project-charter
```

### Option 3: Use in Any Web AI Chat (No Terminal Needed)
Paste the contents of [`skills/project-charter/SKILL.md`](./skills/project-charter/SKILL.md) into a new conversation (or custom project instructions) in Gemini, Claude, or ChatGPT, and say:
> *"Facilitate a Project Charter session with our team."*

---

## How to Run a Great Session
- **Best with the full project team:** Put one screen up for the group and work through the 12 questions together (typically 30–60 minutes). If the full team can't meet, the Sponsor or their delegate can run it solo.
- **One question at a time:** The skill keeps the room focused on one decision at a time, pushes back on vague wording or hidden trade-offs, and proposes concrete drafts for the team to react to.
- **Team-owned decisions:** The project team owns the charter decisions; the Sponsor signs off at the end (making changes only when absolutely necessary).
- **Never fake missing data:** If you don't know a baseline or stakeholder yet, the skill parks it in an **Open Follow-Ups** table with an owner and target date so you keep momentum.
- **Reuse the output:** Save the finished `PROJECT-CHARTER.md` in your project repository or shared workspace so both your team and your AI agents share the exact same context.

---

## What It Covers (12 Steps, One Question at a Time)

1. **The Need** — Current problem or opportunity *(resist describing the solution)*
2. **The One-Sentence Summary** — `The [team] will [verb] a [deliverable] for [primary customer].`
3. **The Product Goal** — Short, simple, inspiring — written in **present tense** as if already happened
4. **Tangible Deliverables** — Major parts and pieces that define "done"
5. **Success Metrics** — Pass/fail criteria backed by a current baseline and known measurement method
6. **Project Priorities** — Forced ranking **1–7, no ties** (Scope, Schedule, Cost, Quality, Team Satisfaction, Stakeholder Satisfaction, ROI)
7. **Project Obstacles** — Risks, ambiguity, fixed dates, and organizational friction
8. **Operating Environment** — Where, how, and on what tools the solution will actually be used
9. **Core Team** (`RACI-O`) — Members of the actual project team
10. **Crucial Stakeholders** (`RACI-O`) — Those few who can *kill or save* the project *(Sponsor required)*
11. **Other Stakeholders** (`RACI-O`) — Including regulators, other departments, and potential opponents *(no duplicates)*
12. **Project Name, Written By, and Date** — Asked last, once the project is crystal clear

*(**RACI-O Key:** **R**esponsible, **A**ccountable, **C**onsulted, **I**nformed, **O**ut of the Loop)*

---

## Repository Layout

```text
project-charter/
├── plugin.json                                     # Antigravity plugin manifest
├── LICENSE                                         # MIT License
├── README.md                                       # Getting-started guide & docs
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── config.yml
│       └── feedback.yml                            # Structured user feedback form
└── skills/
    └── project-charter/
        ├── SKILL.md                                # Portable cross-agent skill
        └── references/
            └── charter-template.md                 # Markdown charter output template
```

## Feedback
Tried `project-charter` with your team? I'd love to hear what worked, what felt clunky, or how it behaved in your AI tool of choice — **[share feedback via GitHub Issues](https://github.com/lsieverts/project-charter/issues/new/choose)**.

## Acknowledgements & Inspiration
This skill's interactive facilitation and packaging approach was inspired by the work of:
- **[pm-brain](https://github.com/phuryn/pm-brain)** by Paweł Huryn
- **[AI Hero — `grill-with-docs` / `grill-me`](https://www.aihero.dev/skills-grill-with-docs)** by Matt Pocock

## Author & License
Created by **Lisa Sieverts** ([Facilitated Change](https://lisasieverts.com)). Released under the [MIT License](./LICENSE).
