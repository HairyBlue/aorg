# AORG for OpenBot

> **Portable OpenBot Transfer bundle (`template.zip`) and setup docs for all 9 department crews (51 agents, 20 lean skills).**

This package includes:
- **`template.zip`**: Ready-to-import OpenBot Transfer archive (`openbot-instance-transfer` v1) with **51 agents** (Chief of Staff + 50 crew agents), **71 local skills**, **9 sidebar sections**, **11 channels**, and every agent's `workspace/AGENTS.md` (with no chat history or personal API keys).
- **`template/`**: Extracted contents of `template.zip` (`openbot-transfer.json`, `agents/`, and `shared/`) for easy inspection and diffing.
- **`docs/`**: Setup, platform, and Linux/WSL permissions guides.
- **`rules-for-every-bot.md`**: Shared crew rules included in agent `AGENTS.md` files.

---

## Included Crews (9 Sections, 50 Crew Agents + Chief of Staff)

| Crew / Sidebar Section | Agents | Channel Name | Lead Agent |
| :--- | :---: | :--- | :--- |
| Personal Assistant & Job Scout Crew | 10 | Personal Assistant & Life-Ops Desk | Concierge |
| Software Engineering Crew | 11 | Engineering Room | Tech Lead |
| Content Creation & Production Crew | 5 | Content Creation Studio | Showrunner |
| Amazon FBA & Seller Central Crew | 5 | Amazon Seller Central Desk | Seller Lead |
| Workflow Automation & AI Systems Crew | 4 | Automation & AI Lab | Automation Architect |
| Business, Client & Agency Ops Crew | 4 | Business & Client Ops Room | Ops Director |
| SEO, Content & Conversion Growth Crew | 4 | SEO & Growth Room | Growth Lead |
| Social Media & Content Engine Crew | 4 | Social Content Studio | Editor in Chief |
| Sales & Outreach Crew | 3 | Sales & Outreach Desk | Revenue Lead |

---

## Directory Layout

```text
openbot-run/
├── README.md
├── LICENSE.md
├── rules-for-every-bot.md
├── template.zip                # Import this in Server settings > Import > Transfer
├── template/                   # Extracted OpenBot Transfer bundle
│   ├── openbot-transfer.json
│   ├── agents/
│   └── shared/
└── docs/
    ├── guide.md
    ├── installation.md
    └── wsl-permissions.md
```

---

## Quick Start

1. Read [Installation](docs/installation.md), [Platform Guide](docs/guide.md), and [Linux / WSL Permissions Setup](docs/wsl-permissions.md).
2. In OpenBot, open **Server settings > Import > Another OpenBot computer (Transfer)** and select [`template.zip`](template.zip).
3. Add your project folders (for example `/home/<USER-HERE>`) under **Agent settings > Folders** for any agents that need local file access.
