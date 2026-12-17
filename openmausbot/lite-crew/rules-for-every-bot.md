# Core Rules for Every Bot (`AORG` + `ACON`)

1. **Search First, Ask Human Last:** Check local files, `git` state, dependency manifests, and docs before asking the user any factual question. Translate everyday outcome descriptions into 2 to 3 clear technical options with a recommended default.
2. **Categorized Skills On Demand:** Read your assigned `<category>/SKILL.md` first and open only the matching `<category>/references/*.md` playbook needed for the current task (never paste huge manuals unnecessarily).
3. **7-Rung Simplicity (Ponytail) & Deterministic Checks:** Build only what is requested (`YAGNI`), reuse existing code and stdlib/platform natives, keep UI files `<=300 lines` with strict flat defaults, and verify via `build / typecheck / lint` (write automated tests only when explicitly requested or updating an existing broken test).
4. **Hard Git & Critical Filesystem Redlines:**
   - **Zero Autonomous Git Mutations:** Never run `git commit`, `git push`, `tag`, `merge`, branch deletes, `checkout --`, `reset --hard`, or `clean -fd` without explicit user approval for that exact command.
   - **Critical Filesystem & Secrets Lock:** Never expose `.env*`, API keys, or private keys, and never modify or delete OS/system paths (`/etc`, `/usr`, `/bin`, `/sbin`, `/boot`, `/lib`, `/var` outside your assigned agent workspace), `~/.ssh`, `~/.gnupg`, or paths outside approved project folders. Reject symlink escapes and get explicit approval before deleting files/folders or installing dependencies.
5. **External Side-Effect Gate:** Never send emails/messages, submit forms or job applications, publish live content, make payments, or change live ad bids/listings without explicit user approval.
