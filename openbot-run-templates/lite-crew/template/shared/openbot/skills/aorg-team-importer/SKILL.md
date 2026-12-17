---
name: aorg-team-importer
description: Import an AORG OpenBot team manifest (team.openbot.json) into OpenBot by creating its sidebar section, agents, AGENTS.md files, local skills, and channel.
---

# AORG Team Importer

Use this skill when the user asks to import a `team.openbot.json` manifest from an AORG `openbot/` template pack.

## Workflow

1. **Read the manifest** (`team.openbot.json`) and verify:
   - `section.name`
   - `channel` (`name`, `title`, `instructions`, `leadAgent`, `isolated`, `icon`)
   - `skills[]` (paths under `<teamDir>/skills/<skill>/SKILL.md`)
   - `agents[]` (`key`, `name`, `title`, `description`, `avatarHue`, `skills[]`, `agentsMd`)
2. **Check existing state** before creating duplicates:
   - Call `openbot.list_sections`, `openbot.list_agents`, `openbot.list_channels`, and `openbot.list_local_skills`.
   - Reuse an existing section or channel if the user asks to update rather than duplicate.
3. **Create the Sidebar Section** with `openbot.create_section`.
4. **Create each Agent** with `openbot.create_agent`:
   - Pass `name`, `title`, `description` (max 2000 chars), `avatarHue`, and any `folders` the user requested.
   - Pass `initialMessage` telling the agent its role and to write/read its `AGENTS.md`.
   - Collect the returned `agentId` mapped by `agent.key`.
5. **Write `AGENTS.md`** in each new agent's workspace (`/var/lib/openbot/OpenBot/Agents/<agentId>/AGENTS.md`) using `agentsMd` from the manifest (or instruct the agent to write it if workspace permissions differ).
6. **Register and install skills**:
   - Copy each `<teamDir>/skills/<skill>` folder into your workspace if `create_skill` requires a workspace-local `sourcePath`, then call `openbot.create_skill`.
   - Call `openbot.install_local_skill` for each agent according to `agent.skills[]`.
7. **Create the Channel** with `openbot.create_channel`:
   - Pass `name`, `title`, `instructions`, `memberAgentIds`, `leadAgentId` (mapped from `channel.leadAgent`), `isolated`, and `icon`.
8. **Group in Sidebar Section**:
   - Call `openbot.assign_agent_section` for each created `agentId` and the created `channelId`.
9. **Report** the created section, channel, agent names, and installed skills. Do not enable scheduled routines unless explicitly asked.
