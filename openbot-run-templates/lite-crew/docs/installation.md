# Install AORG on OpenBot

Import the entire 9-team organization in one step using [`../template.zip`](../template.zip).

---

## Step 1: Import `template.zip`

[`template.zip`](../template.zip) is an OpenBot Transfer bundle (`openbot-instance-transfer` v1) containing all **51 agents** (Chief of Staff + 50 crew agents), **71 local skills**, **9 sidebar sections**, **11 channels**, and every agent's `workspace/AGENTS.md` (with no chat history or personal API keys).

1. In OpenBot, open **Server settings > Import > Another OpenBot computer (Transfer)**.
2. Select [`template.zip`](../template.zip) and complete the import.

*(The extracted contents of `template.zip` are also browsable in [`../template/`](../template/).)*

---

## Step 2: Grant Folder Access (Optional)

1. If you are on Linux or WSL, follow [Linux / WSL Permissions Setup](wsl-permissions.md) so the `openbot` service user can access `/home/<USER-HERE>`.
2. Open **Agent settings > Folders** for any agents that need local file access and add your project root (for example `/home/<USER-HERE>`).
3. Agents can read and edit files there starting on the next message.

---

## Notes

- **No auto-enabled routines:** All crews import with zero active scheduled routines; add routines later only where needed.
- **Human-in-the-loop:** Agents ask before git commits/pushes, destructive actions, dependency installs, or external sends/publishing.
