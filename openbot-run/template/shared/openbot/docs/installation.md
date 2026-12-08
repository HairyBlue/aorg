# Install an OpenBot Team

OpenBot's built-in **Server settings > Import** menu currently imports from Grok Bot, Hermes Agent, or another OpenBot computer. To import any `aorg/openbot` team cleanly, use your **Chief of Staff** with the included `aorg-team-importer` skill.

---

## Step 1: Give Chief of Staff Access to This Folder

If this `openbot/` folder is not already in `/var/lib/openbot/OpenBot/Shared`:
1. Open **Chief of Staff** > **Agent settings > Folders**.
2. Add the folder containing `openbot/` (and any project working folder you want the new team to access).

*(If you placed `openbot/` in `/var/lib/openbot/OpenBot/Shared/openbot`, Chief of Staff can already read it.)*

---

## Step 2: Import a Team

Send a message to **Chief of Staff**, for example:

> Read `skills/aorg-team-importer/SKILL.md` and import `teams/engineering/team.openbot.json`. Give the agents access to `/path/to/my/project`.

Chief of Staff will:
1. Create the **Sidebar Section** (`create_section`).
2. Create each **Agent** (`create_agent`) with its `name`, `title`, `description`, `avatarHue`, and optional `folders`.
3. Write each agent's `AGENTS.md` (`agentsMd`) into its workspace.
4. Register the team's `skills/<name>/SKILL.md` playbooks (`create_skill`) and install them onto the matching agents (`install_local_skill`).
5. Assign every agent and the new **Channel** (`create_channel`) into the team's Sidebar Section (`assign_agent_section`).

---

## Step 3: Approve & Verify

- **Folder approval:** If you passed project folders, OpenBot shows a confirmation card for folder access.
- **No auto-enabled routines:** Teams install with zero active scheduled routines; add routines later with `create_routine` only where needed.
- **Human-in-the-loop:** Agents will ask before sending external messages, publishing, or making destructive changes.
