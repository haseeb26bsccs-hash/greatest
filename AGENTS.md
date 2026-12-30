# AGENTS.md

## Commit workflow — required for every commit

Every commit in this repository **must** use the
[`commit-progression-changelog-builder`](.agents/skills/commit-progression-changelog-builder/SKILL.md)
skill.

For each commit:

1. **Check staged files** (`git diff --cached --name-only`). If nothing is staged, stop and ask the user to run `git add` first.
2. **Ask the user for the commit message** and wait for their reply.
3. **Commit the already-staged files** (keep `CHANGELOG.md` out of this commit).
4. **Prepend the progression entry to `CHANGELOG.md`** (Progression Summary + Keylogger Report).
5. **Commit `CHANGELOG.md` separately** as `docs(changelog): record progression for <hash>`.
6. **Push both commits to `origin`** (`git push -u origin HEAD`).

Never force-push. Never commit secrets or `android/local.properties`.

## Required tools

Before running Flutter builds or generating the release APK, check whether **Git**, **Flutter SDK**, **JDK (17+)**, and **Android SDK** are installed (see [README.md](README.md)). Install only what is missing and verify with `flutter doctor`.
