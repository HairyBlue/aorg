# AORG for OpenBot

> **OpenBot-native agent organization templates converted from `HairyBlue/aorg` (`openmausbot`).**

This directory packages all **9 department teams**, **50 agents**, and **39 `SKILL.md` playbooks** into **OpenBot format**:
- **Sidebar Sections** (`create_section`) for department grouping
- **Channels** (`create_channel`) with lead routing and shared instructions (replacing OpenMausBot `room`)
- **Agents** (`create_agent`) with valid OpenBot `avatarHue` values and `<= 2000`-char descriptions
- **`AGENTS.md`** per agent (holding each agent's `soul`, full rules, and `rules-for-every-bot.md`)
- **Local Skills** (`skills/<name>/SKILL.md`) ready for `openbot.create_skill` + `openbot.install_local_skill`
- **Importer Skill** (`skills/aorg-team-importer/SKILL.md`) so your Chief of Staff can provision any team in one turn

---

## Included Teams (`teams/`)

| Team | Agents | Skills | Channel Name | Lead Agent |
| :--- | :---: | :---: | :--- | :--- |
| [`amazon-ops`](teams/amazon-ops/README.md) | 5 | 4 | Amazon Seller Central Desk | `amazon-ops-lead` |
| [`assistant`](teams/assistant/README.md) | 10 | 7 | Personal Assistant & Life-Ops Desk | `concierge` |
| [`automation-ai`](teams/automation-ai/README.md) | 4 | 3 | Automation & AI Lab | `automation-architect` |
| [`business`](teams/business/README.md) | 4 | 3 | Business & Client Ops Room | `ops-director` |
| [`content-creation`](teams/content-creation/README.md) | 5 | 4 | Content Creation Studio | `showrunner` |
| [`engineering`](teams/engineering/README.md) | 11 | 9 | Engineering Room | `tech-lead` |
| [`sales-outreach`](teams/sales-outreach/README.md) | 3 | 3 | Sales & Outreach Desk | `sales-lead` |
| [`seo-growth`](teams/seo-growth/README.md) | 4 | 3 | SEO & Growth Room | `seo-lead` |
| [`socials`](teams/socials/README.md) | 4 | 3 | Social Content Studio | `social-lead` |

---

## Directory Layout

```text
openbot/
├── README.md
├── LICENSE.md
├── rules-for-every-bot.md
├── roster.json
├── docs/
│   ├── guide.md
│   └── installation.md
├── skills/
│   └── aorg-team-importer/
│       └── SKILL.md
└── teams/
    └── <team-id>/
        ├── team.openbot.json
        ├── README.md
        ├── AGENTS.md
        └── skills/
            └── <skill-name>/
                └── SKILL.md
```

---

## Quick Start

1. Read [Installation](docs/installation.md), [Platform Guide](docs/guide.md), and [Linux / WSL Permissions Setup](docs/wsl-permissions.md).
2. Add this `openbot/` folder (or your cloned `aorg` repo) to your **Chief of Staff** under **Agent settings > Folders**.
3. Ask Chief of Staff:
   > Use `skills/aorg-team-importer/SKILL.md` to import `teams/assistant/team.openbot.json` (and attach `/path/to/my/project` if needed).
