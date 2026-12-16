---
name: update-plugins
description: Update all marketplaces and every installed plugin (skills, agents, hooks, MCP servers) to their latest versions, then say what changed and what the user must run to load them. Use only when the user types /update-plugins or asks to update or refresh their plugins or marketplace skills.
---

# Update plugins

Pull the newest versions of every marketplace and installed plugin, and report what changed.

## Steps

1. Record the current versions: `claude plugin list --json`. Keep each plugin's `id`, `version` and `scope`.
2. Update every marketplace: `claude plugin marketplace update` (no name updates all of them). If one fails, note it and carry on.
3. Update each installed plugin, one call per plugin id from step 1: `claude plugin update <id>`. Do not stop at the first failure. If a plugin asks to accept a marketplace command (`--accept-command`), do not accept it: list it in the report for the user to decide.
4. Read `claude plugin list --json` again and compare it with step 1.
5. Report in plain language, not a table: which plugins changed (old version to new version), which were already current, and which failed with the reason.
6. End by telling the user to run `/reload-plugins` in this session to load the new versions. Say that sessions already running elsewhere keep the old text until they run `/reload-plugins`, and that a skill invoked before the reload still has the old text, so it must be invoked again. You cannot run `/reload-plugins` yourself.

## Rules

- Update first, reload second. A reload before the update only re-reads the old copy.
- Only change plugin installs. Do not edit settings, marketplace lists or plugin source files.
- This updates Claude Code on this machine only, not claude.ai.
- Do not commit or push anything.

sync-test-1
