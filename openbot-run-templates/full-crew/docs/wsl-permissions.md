# Linux / WSL Permissions Setup for OpenBot

When OpenBot runs as a Linux system service (`openbot.service`), it runs under the dedicated `openbot` user account rather than your personal login user (for example `<myuser>`). Because Linux home directories (`/home/<USER-HERE>`) default to `750` (`drwxr-x---`), OpenBot cannot enter or edit your project folders until you grant access.

Use this guide whenever you set up a new workstation or reformat WSL.

---

## 1. Check the OpenBot User & Service

```bash
id openbot
systemctl status openbot.service
```

---

## 2. Add `openbot` to Your User Group

This lets `openbot` traverse your home directory (`/home/<USER-HERE>`) and read group-accessible folders (`<USER-HERE>` is the group name, and `openbot` joins it):

```bash
sudo usermod -aG <USER-HERE> openbot
sudo systemctl restart openbot.service
```

Verify the running service picked up the new group:

```bash
id openbot
```

*(Note: Restarting `openbot.service` is required so the background process reloads its group memberships.)*

---

## 3. Grant Read/Write Access to Your Home Directory (Recommended: Default ACLs)

Using `setfacl` with a **default ACL (`-d`)** on `/home/<USER-HERE>` lets `openbot` enter your home directory and automatically inherit read/write access on any new project folder or `git clone` you create there, without opening private dotfiles like `~/.ssh`.

### Instant Setup (All New Folders Going Forward)

```bash
sudo apt update && sudo apt install -y acl
sudo setfacl -m u:openbot:x /home/<USER-HERE>
sudo setfacl -d -m u:openbot:rwX /home/<USER-HERE>
```

### Also Grant Access to Existing Folders (Fast, Skips Caches & Dotfiles)

Avoid running `setfacl -R` directly on `/home/<USER-HERE>` because it walks huge hidden caches (`~/.cache`, `~/.vscode-server`, `~/.nvm`, `node_modules`). Instead, prune hidden folders and `node_modules`:

```bash
find /home/<USER-HERE> -mindepth 1 \( -name '.*' -o -name 'node_modules' -o -name 'venv' \) -prune -o -exec sudo setfacl -m u:openbot:rwX {} +
find /home/<USER-HERE> -mindepth 1 \( -name '.*' -o -name 'node_modules' -o -name 'venv' \) -prune -o -type d -exec sudo setfacl -d -m u:openbot:rwX {} +
```

*(For a single existing folder, you can also run `sudo setfacl -R -m u:openbot:rwX /home/<USER-HERE>/<folder>` and `sudo setfacl -R -d -m u:openbot:rwX /home/<USER-HERE>/<folder>`.)*

Verify the ACLs:

```bash
getfacl -p /home/<USER-HERE>
```

---

## 4. Fallback Without `acl` (Group Write + `setgid`)

If you prefer not to install `acl`, grant group write on any visible folder under `/home/<USER-HERE>`:

```bash
chmod -R g+rwX /home/<USER-HERE>/<folder>
find /home/<USER-HERE>/<folder> -type d -exec chmod g+s {} +
```

*(Note: New folders created by `git clone` or tools with a `022` umask may still default to `755` and require `chmod g+rwX` again.)*

---

## 5. Enable Folder Access in the OpenBot UI

1. Open your agent in OpenBot (for example **Chief of Staff**).
2. Go to **Agent settings > Folders**.
3. Add `/home/<USER-HERE>` (for example `/home/<your-user>`).
4. The agent can read and edit files across your projects there starting on the next message.
