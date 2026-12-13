# OpenBot Run Collection

Two ready-to-import OpenBot instance templates sharing the same 71-skill pool:

- **`full-crew/`** — The full 51-agent specialist template (9 sidebar sections, 11 channels).
- **`lite-crew/`** — The consolidated 15-bot persona template (5 sidebar sections, Engaging Crew default) with `template.zip` ready for OpenBot import.

## Customizing Bot Names (`lite-crew/`)

In `lite-crew/`, all skills, sidebar sections, and channels bind to immutable `agentKey`s (e.g., `orchestrator`, `personal-assistant`, `storyboard-director`), not display names.

1. Open `lite-crew/template/shared/openbot/name-packs.json`.
2. Set `activePack` to `"engaging-crew"` (default), `"nameryn-ai"`, `"classic-pro"`, or `"playful"`, or add per-key overrides under `"custom"`.
3. Sync each agent's `name` in `openbot-transfer.json` and `shared/openbot/roster.json`, then re-zip `template/` into `template.zip`.
