# Software Engineering Crew (`engineering`)

An importable 11-agent software engineering team for **OpenMausBot**, led by **Tech Lead (`tech-lead`)**.

*(Note: General progress reports use `daily-progress-reporter`. Prescribed MPOR/SPOR forms use `mpor-reporter` in [the Assistant team](../assistant/README.md).)*

## Contents

- [`team.md`](team.md) is the BotMRR v1 single-file package for **Teams → Import**.
- [`team.mausteam.json`](team.mausteam.json) is the legacy compatibility manifest (`openmaus.team` v1). Use the Markdown package to import skills and their references.
- [`skills/`](skills/) contains the standalone skill files. [`LICENSE.md`](LICENSE.md) contains the MIT license notice.

## Design skills on import

| Role | Bundled skills and use |
| --- | --- |
| UI/UX Designer | `design-app-workflow` for shared design and handoff, `better-interface` for broad audits, `find-animation-opportunities` for motion reviews, and `figma-use` when a task needs a native Figma artifact |
| Figbot | `figma-use` with the configured `figma` MCP integration (`https://mcp.figma.com/mcp`) on any supporting engine (e.g., Codex today, or AGY/others once supported) for live Figma inspection, canvas edits, and asset/handoff exports |
| Frontend | `design-app-workflow` for responsive behavior, component handoff, and verification of UI states against actual responses |
| Backend | `design-app-workflow` for the validation, permissions, and response contract |

File imports install these skills with their local references. Enable the applicable skills in each role's settings to make them discoverable. Access to native design artifacts depends on the role's existing app permissions.
