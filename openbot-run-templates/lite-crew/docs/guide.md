# OpenBot Template Format Guide

This guide explains how **OpenMausBot (`team.mausteam.json` / `team.md`)** concepts map to **OpenBot** primitives in `team.openbot.json`.

---

## Concept Mapping

| OpenMausBot Concept | OpenBot Equivalent | Notes |
| :--- | :--- | :--- |
| `team.name` | **Sidebar Section** (`openbot.create_section`) | Keeps the team's agents and channel grouped in the sidebar. |
| `team.room` | **Channel** (`openbot.create_channel`) | Shared group chat with `instructions`, `leadAgentId`, `icon`, and `memberAgentIds`. |
| `team.room.defaultResponder` | `leadAgentId` on the channel | Routes channel requests that do not name a specific member. |
| `member.key` / `name` / `title` / `description` | `openbot.create_agent` fields | `description` is capped at 2,000 characters in OpenBot; longer rules live in `agentsMd`. |
| `member.appearance.color` | `avatarHue` | Mapped to OpenBot's allowed hues: `0, 30, 55, 100, 150, 185, 215, 245, 280, 320`. |
| `member.soul` + `rules-for-every-bot.md` | Agent workspace `AGENTS.md` | Written to each agent's workspace (`agentsMd`) so standing rules persist across chats. |
| `skills/<name>/SKILL.md` | **Local Skills** (`create_skill` + `install_local_skill`) | Same `SKILL.md` standard; registered once in OpenBot's shared skill library and attached per agent. |
| Project working folder | **Agent Folders** (`folders` / `add_agent_folders`) | OpenBot grants folder access per agent rather than per room. |

---

## `team.openbot.json` Schema

```json
{
  "format": "openbot.team",
  "version": 1,
  "id": "engineering",
  "name": "Software Engineering Crew",
  "description": "...",
  "section": { "name": "Software Engineering Crew" },
  "channel": {
    "name": "Engineering Room",
    "title": "...",
    "instructions": "...",
    "leadAgent": "tech-lead",
    "isolated": false,
    "icon": { "name": "code", "hue": 215 }
  },
  "skills": ["pragmatic-engineering", "..."],
  "agents": [
    {
      "key": "tech-lead",
      "name": "Tech Lead",
      "title": "Architecture & Delivery Lead",
      "description": "...",
      "avatarHue": 280,
      "skills": ["pragmatic-engineering"],
      "agentsMd": "# Tech Lead ...\n"
    }
  ]
}
```
