# finder-copy-path

> Inherits from the global CLAUDE.md (`~/.claude/CLAUDE.md`). This file covers repo-specific conventions only.

## What This Is
macOS Finder extension that adds an always-visible "Copy Path" item to the right-click menu.

## Tech Stack
- Swift, AppKit, FinderSync framework
- XcodeGen for project file generation
- Targets macOS 13+

## Build Number
- Stored in `build.txt` (plain integer, root of repo)
- Bump on every commit: `echo $(($(cat build.txt) + 1)) > build.txt`
- Commit message format: `Build X: short summary`
- Always announce after bumping

## Dev Workflow
1. Edit Swift sources in `CopyPathHelper/` or `CopyPathExtension/`
2. Regenerate Xcode project: `xcodegen generate`
3. Build: `xcodebuild -project CopyPathHelper.xcodeproj -scheme CopyPathHelper -configuration Release build`
4. Reinstall: `cp -R ~/Library/Developer/Xcode/DerivedData/CopyPathHelper-*/Build/Products/Release/CopyPathHelper.app /Applications/`
5. Re-launch the app once so macOS notices the new build, then reload the extension:
   ```bash
   pluginkit -e ignore -i com.ojhurst.CopyPathHelper.CopyPathExtension
   pluginkit -e use    -i com.ojhurst.CopyPathHelper.CopyPathExtension
   ```
6. Test by right-clicking a file in Finder

## Repo-Specific Conventions
- Signed with **Developer ID Application: Oliver Hurst (WG8568VB25)** for distribution. The signing identity name and team ID are pinned in `project.yml`.
- The Developer ID cert + matching private key live in the **MBP login keychain only**. Builds that need to sign must run on the MBP (or any machine where the private key has been imported). The Studio can build ad-hoc for dev iteration but cannot produce a notarizable artifact.
- For distribution builds, run `./create-dmg.sh` on the MBP. It builds Release, renames the bundle to `CopyPath.app`, re-signs, packages a styled DMG with the existing `dmg-resources/background.png`, signs the DMG, submits to `xcrun notarytool`, and staples the ticket. Output: `dist/CopyPath.dmg` (filename matches the website's `releases/latest/download/CopyPath.dmg` URL).
- Notary creds (`APPLE_DEVELOPER_EMAIL`, `APPLE_TEAM_ID`, `APPLE_NOTARY_PASSWORD`) must be in the shell environment before running — pull from `secrets.json` via `secrets_cli.py env`.
- One-time setup on MBP: `brew install create-dmg xcodegen`.
- Sandbox entitlements grant absolute-path read-write so the extension can see paths anywhere on disk
- Architecture mirrors [finder-move](https://github.com/ojhurst/finder-move). Keep them in sync if patterns change.


## No time estimates, no stamina commentary
Do not estimate how long something will take. Do not comment on James's energy, time of day, or how long the session has run. Do not suggest pausing, saving for tomorrow, or coming back fresh. James decides when he is done. Just do the next thing.

## Checklists
This repo keeps its repeat routines as checklists in `checklists/` (James, 2026-12-03, after his Checklist Manifesto video): `<name>.json` is the checklist (each step: what, why, who does it, what counts as proof), `<name>.html` is built from it (never edit by hand), and `runs/<name>/<run>.json` records one run with a receipt per step and a picture when there is one (a thumbnail, a screenshot). Tool: `~/apps/cc/bin/repo-checklist-manager`. When work here follows a checklist, start a run, tick each step as it is done, and end the reply with `> ☑️ **Checklist**: <repo>/<name> · run <run>`, which Claude Code IDE draws as a live card. A routine done twice with no checklist gets one; a run that shows a gap adds a step. One-off extras are optional steps, never mandatory.
