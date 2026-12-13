# AGENTS.md — `openbot-run` Template Rules

## Template Scope (Strict)
When updating `template/` or `template.zip` from an OpenBot Transfer export:
- **Include only reusable organization assets:** core agents, the 9 department crews (`settings.sidebarSections` and their department channels), local/shared skills, `AGENTS.md` files, and general automations (workflows and paused/reusable routines).
- **Exclude all working or project-specific rooms and folders:** never include active client/personal project channels or project sidebar folders (such as `ACTIVE PROJECTS`, `PICTO PROJECTS`, `Dynamis Sport Studio`, `Davao del Sur Website`, `OLJ Job Scout & Auto-Apply`, or similar one-off project rooms). Strip them from `channels` and `settings.sidebarSections` in `template/openbot-transfer.json` before re-zipping `template.zip`.
- **Keep exports sanitized:** never include chat history, channel message history, personal API keys, or machine-specific paths without `/home/<USER-HERE>` placeholders.
