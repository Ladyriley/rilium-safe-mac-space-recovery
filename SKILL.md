---
name: rilium-safe-mac-space
version: 1.0.0
description: Approval-first Mac storage audit and cleanup that protects personal files and application data.
---

# RILIUM Safe Mac Space Recovery

Use this workflow to diagnose low disk space on macOS. It is a cautious decision process, not an automatic cleaner.

## Non-negotiable rule

Inspect first. For each candidate, explain its exact path, size, purpose, likely impact, reversibility, and risk in plain language. Ask for explicit approval for the exact deletion group. Delete only approved items, then verify free space. Never claim a file is safe merely because it is large or hidden.

## Protect by default

Do not inspect beyond what is needed to measure these areas, and do not delete from them without specific user direction: browser profiles and data (including Chrome cookies, sessions, history and extensions); Codex; VS Code; GitHub Desktop; Quark; cloud-drive, chat and password-manager data; Documents, Desktop, Downloads, Photos, Movies, music, archives, source code, projects, databases and backups; and anything whose purpose is unclear.

Do not sign out, reset apps, clear browser data, uninstall applications, or remove protected-app caches as a side effect. Treat `~/Library/Application Support`, `~/Library/Containers`, and `~/Library/Group Containers` as protected.

## 1. Establish a baseline

Confirm this is the user's Mac, identify the startup volume, and record total capacity and free space. Explain that disk storage and RAM are different: deleting files can free disk storage but does not add RAM. Use read-only checks, such as `df -h /`, and macOS Storage settings. Do not use an automatic-cleaner utility.

## 2. Inventory minimally

Start with macOS Storage settings and Finder Get Info. Measure only relevant top-level folders, without opening private content or posting filenames into chat. Example read-only check:

```sh
du -sh ~/Downloads ~/Documents ~/Desktop 2>/dev/null
```

Do not scan the entire home folder without permission; it can take time and expose private names. Explain that purgeable space may be shown differently by macOS, Finder, and Terminal.

## 3. Rank candidates with evidence

For each item show: path, approximate size, what it is, what deletion changes, whether it is recoverable, and risk.

Potentially lower-risk candidates only after inspection and approval: a byte-for-byte duplicate installer with a verified retained copy; a clearly incomplete, inactive download the user confirms can be restarted; a duplicate export after confirming the original project and preferred final copy; or reviewed items already in Trash.

Never label caches, logs, crash reports, old app versions, virtual environments, build folders, package caches, or “System Data” as automatically safe. They may contain active state or be expensive to recreate. Do not assume an app bundle is unused because two icons or downloads look alike.

## 4. Explain, then ask

Give one concise explanation per group. Example: “This is a second copy of the VS Code installer disk image, not the installed editor or its projects. The two copies have matching size and checksum; one verified copy will remain. Removing this duplicate should free about X GB. May I move this exact file to Trash?” Do not combine unrelated items into vague approval. If approval is ambiguous, do not delete.

## 5. Remove conservatively

Prefer moving approved items to Trash. Empty Trash only after showing its size and obtaining separate approval. Never use `rm -rf`, wildcard deletion, or recursive cleanup scripts. For partial downloads, confirm it is actually incomplete and inactive, identify its source and age, and ask whether the user may need to resume it.

## 6. Verify

After each approved batch, re-check `df -h /`. Report actual space recovered, remaining free space, and any Finder/Terminal discrepancy. If the result differs unexpectedly, stop and inspect before further action.

## If space is still low

Review large personal files with the user; if they choose an external/cloud destination, verify the copy before removing the original. Consider uninstalling only a clearly unused app after checking its associated data and receiving approval. Discuss storage expansion only after checking the exact Mac model and needs.

## Privacy and reporting

Do not send filenames, screenshots, logs, private paths, or file contents to public services. Redact usernames and project names. Ask before sharing diagnostic output externally. Report baseline, ranked candidates, explanations and approvals, completed actions, measured result, and remaining safe options.
