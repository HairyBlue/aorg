# Linux / WSL Permissions Setup for OpenBot

When OpenBot runs as a Linux system service (`openbot.service`), it runs under the dedicated `openbot` user account rather than your personal login user (for example `<myuser>`). Because Linux home directories (`/home/<user>`) default to `750` (`drwxr-x---`), OpenBot cannot enter or edit your project folders until you grant access.

Use this guide whenever you set up a new workstation or reformat WSL.

---

## 1. Check the OpenBot User & Service

```bash
id openbot
systemctl status openbot.service
```

---

## 2. Add `openbot` to Your User Group

This lets `openbot` traverse your home directory (`/home/<user>`) and read group-accessible folders (`<your-user>` is the group name, and `openbot` joins it):

```bash
sudo usermod -aG <your-user> openbot
sudo systemctl restart openbot.service
```

Verify the running service picked up the new group:

```bash
id openbot
```

*(Note: Restarting `openbot.service` is required so the background process reloads its group memberships.)*

---

## 3. Grant Read/Write Access to Your Projects Folder (Recommended: Default ACLs)

Using `setfacl` with a **default ACL (`-d`)** ensures `openbot` can read and write both existing files and any new repos/files you create later, without opening private dotfiles like `~/.ssh`:

```bash
sudo apt update && sudo apt install -y acl
sudo setfacl -m u:openbot:x /home/<your-user>
sudo setfacl -R -m u:openbot:rwX /home/<your-user>/<projects-dir>
sudo setfacl -R -d -m u:openbot:rwX /home/<your-user>/<projects-dir>
```

Verify the ACLs:

```bash
getfacl -p /home/<your-user>/<projects-dir>
```

---

## 4. Fallback Without `acl` (Group Write + `setgid`)

If you prefer not to install `acl`:

```bash
chmod -R g+rwX /home/<your-user>/<projects-dir>
find /home/<your-user>/<projects-dir> -type d -exec chmod g+s {} +
```

*(Note: New folders created by `git clone` or tools with a `022` umask may still default to `755` and require `chmod g+rwX` again.)*

---

## 5. Enable Folder Access in the OpenBot UI

1. Open your agent in OpenBot (for example **Chief of Staff**).
2. Go to **Agent settings > Folders**.
3. Add `/home/<your-user>/<projects-dir>` (or a specific repo folder inside it).
4. The agent can read and edit files there starting on the next message.
