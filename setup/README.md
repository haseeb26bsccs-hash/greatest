# Project Template

Reusable Flutter project template with top-level folders, an agent commit-progression
skill, Windows/macOS keylogger setup, a changelog, and a ready-to-paste build prompt.

## Folder contract

| Folder | Purpose |
|---|---|
| `assets/` | Screenshots in `assets/screenshots/` and optional `icon.png` for app icon. |
| `.agents/` | The commit agent skill (`commit-progression-changelog-builder`). |
| `setup/` | Template scaffolding: `setup.ps1`, `setup.sh`, `keylogger/`, `AGENTS.md`, `COMMIT_COMMAND.md`, this README. |
| `apk/` | Release APKs copied here after `flutter build apk --release`. Generated, never hand-edited. |
| `Source-Code/` | The Flutter application. All `flutter` commands run from inside this folder. |

## Quick start (for a new project)

1. Click **Use this template** on GitHub → create your own repo → clone it.
2. Open the cloned folder in VS Code / Antigravity and run `setup/setup.ps1` (Windows) or `setup/setup.sh` (macOS).
3. Follow your own project prompt guide to build the Flutter app in `Source-Code/`, verify analyze/test/build, and copy the APK into `apk/`.

## The commit agent

`.agents/skills/commit-progression-changelog-builder/` contains `SKILL.md` and
`scripts/update_changelog.py`. Workflow per commit:

1. You stage files and the agent asks for a commit message.
2. Primary commit with your message.
3. A progression entry (3-4 line Progression Summary + 3-4 line Keylogger Report) is prepended
   to `CHANGELOG.md` and committed separately as `docs(changelog): record progression for <hash>`.
4. Both commits are pushed to `origin`.

There is exactly **one** copy of the agent (in root `.agents/`) and keylogger (in `setup/keylogger/`).
OpenCode auto-discovers `.agents/` at the root, wired up with a single `opencode.json` at the project root:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["./.agents/skills"],
  "instructions": ["AGENTS.md"],
  "commands": {
    "commit": {
      "description": "Commit staged files with the progression CHANGELOG workflow and push to origin",
      "template": "{file:setup/COMMIT_COMMAND.md}"
    }
  }
}
```

`/commit` is defined by that config and reads its prompt text from `setup/COMMIT_COMMAND.md`
(skills alone never appear in the `/` menu).

Helper script (run from the repository root):

```powershell
python .agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py `
  --changelog CHANGELOG.md --from-git `
  --keylog-dir setup/keylogger/Windows/logs `
  --summary "<3-4 line summary>" `
  --keylog-comparison "<3-4 line keylogger report>" `
  --auto-commit --auto-push
```

## Keylogger Logs

Session logs live in `setup/keylogger/Windows/logs/` (Windows) and `setup/keylogger/macos/logs/` (macOS).
The commit agent reads the latest log for the Keylogger Report section in `CHANGELOG.md`.
