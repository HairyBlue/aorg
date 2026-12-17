# AORG — Agent Organization Collection

> **Reusable, ready-to-import AI agent organizations and department teams across agentic platforms.**

**AORG** (`aorg`) is a multi-platform repository of importable AI agent organizations and department teams grounded in the [**ACON (Agentic Conventions & Control Plane Network)**](https://github.com/HairyBlue/acon) standard (*"Talk to one agent. Ship with a crew."*).

Each platform includes its own documentation and native import layout so you can add the department team or full/lite crew you need.

---

## Supported & Planned Platforms

| Platform Directory | Status | Included Teams (`teams/`) | Documentation |
| :--- | :---: | :--- | :--- |
| [**`t3code/`**](t3code/README.md) | Ready | 9 teams (49 bots) as T3 Code-native thread personalities + `ORCHESTRATOR.md` & `roster.json` | [Guide](t3code/docs/guide.md) · [Installation](t3code/docs/installation.md) |
| [**`openbot-run-templates/`**](openbot-run-templates/README.md) | Ready | • [**`full-crew/`**](openbot-run-templates/full-crew/) — 51-agent specialist template (`template.zip`)<br>• [**`lite-crew/`**](openbot-run-templates/lite-crew/) — 15-bot Engaging Crew template with `name-packs.json` (`template.zip`) | [README](openbot-run-templates/README.md) |
| [**`openmausbot/`**](openmausbot/README.md) | Ready | • [**`full-crew/`**](openmausbot/full-crew/README.md) — 9 department teams (49+ bots)<br>• [**`lite-crew/`**](openmausbot/lite-crew/README.md) — 15-bot Engaging Crew (`team.md`) with 100% lean skill parity (6 categorized skill suites + on-disk references) | [Full Crew](openmausbot/full-crew/docs/installation.md) · [Lite Crew](openmausbot/lite-crew/README.md) |
| `codync/` *(planned)* | Planned | Reserved for Codync agent organizations | — |
| `grokbot/` *(planned)* | Planned | Reserved for Grokbot agent organizations | — |

---

## Repository Structure

```text
aorg/
├── README.md                                     # Multi-platform index & overview
├── LICENSE                                       # MIT License + ACON provenance notice
├── openmausbot/                                  # OpenMausBot agent organization collection
│   ├── README.md
│   ├── full-crew/                                # 9 department teams (49+ bots) + acon/ + docs/
│   └── lite-crew/                                # 15-bot Engaging Crew (team.md + 21 lean skills/)
├── openbot-run-templates/                        # Ready-to-import OpenBot instance templates
│   ├── README.md
│   ├── full-crew/                                # 51-agent specialist template + template.zip
│   └── lite-crew/                                # 15-bot Engaging Crew template + name-packs.json + template.zip
└── t3code/                                       # T3 Code central bot registry & Global Orchestrator
    ├── README.md
    ├── ORCHESTRATOR.md                           # Global Orchestrator ("No Project" / Chief of Staff)
    ├── roster.json                               # Machine-readable index of 9 teams & 49 bots
    ├── docs/
    │   ├── guide.md
    │   └── installation.md
    └── teams/                                    # 9 department teams with Head + specialist bots
        ├── amazon-ops/
        ├── assistant/
        ├── automation-ai/
        ├── business/
        ├── content-creation/
        ├── engineering/
        ├── sales-outreach/
        ├── seo-growth/
        └── socials/
```

---

## License

Released under the [MIT License](LICENSE).
