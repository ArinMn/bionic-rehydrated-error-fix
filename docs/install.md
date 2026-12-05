# Install

> **Runbook card —** *Answers: how to set up and run the fix. Read this when you are about to run the fix.*

[← Back to README](../README.md) · [Architecture →](architecture.md)

---

## Jump to

- [Not Bionic-only](#not-bionic-only)
- [Requirements](#requirements)
- [Setup](#setup)
- [Use](#use)
- [What the script checks](#what-the-script-checks)
- [Manual commands (one file at a time)](#manual-commands-one-file-at-a-time)
- [Restart rules](#restart-rules)
- [Copy-paste rules that keep the commands intact](#copy-paste-rules-that-keep-the-commands-intact)
- [Command-line use](#command-line-use)

---

## Not Bionic-only

The same corruption hits LM Studio itself, because Bionic runs inside LM Studio's Electron process and both apps rehydrate the same kind of JSON state files at startup. The procedure below is identical for both hosts: the only difference is which folders hold the corrupted files. Bionic's live in `.lmstudio\apps\bionic\.internal\`; LM Studio's live in `.lmstudio\.internal\`. Check both.

---

## Requirements

- Windows 10 or 11
- PowerShell 7 (`-AsByteStream` is PowerShell 7 syntax; `-Encoding Byte` is rejected in PowerShell 7)
- Bionic and LM Studio fully closed before you touch any file

> [!WARNING]
> `check-nul.ps1` has **never been executed** — there is no PowerShell on the build VM. It needs one run from the repo copy on a Windows machine before announcing.

---

## Setup

1. Download this repo (Code → Download ZIP) or clone it:

```text
git clone https://github.com/ArinMn/bionic-rehydrated-error-fix.git
```

2. Copy `check-nul.ps1` somewhere convenient, for example your Desktop or `C:\Users\<you>\.lmstudio\`.
3. Close Bionic and LM Studio completely. Check Task Manager — no `LM Studio.exe` process may be running. A running process can hold a lock or rewrite a file mid-check.

---

## Use

**Step 1 — Check (read-only, changes nothing):**

```powershell
.\check-nul.ps1
```

**Step 2 — Rename only the corrupted files:**

```powershell
.\check-nul.ps1 -Rename
```

Each corrupted file is renamed with a timestamped `.nul-corrupt-` suffix, for example `window-1.json.nul-corrupt-20261130-012233`. Nothing is deleted. The corrupted file stays on disk as evidence.

**Step 3 — Reopen Bionic or LM Studio.** It regenerates the renamed files fresh and the Rehydrated error is gone. No chat history, models, or settings are lost — those live elsewhere (conversations in `.lmstudio\conversations\`, settings in `settings.json`, models in `.lmstudio\models\`). Only window layout and open tabs reset.

---

## What the script checks

The script names the hidden folders explicitly — it does **not** rely on a recursive glob to find them:

| Folder | What lives there |
|---|---|
| `.lmstudio\.internal\` | Engine index, model index cache, project registry, backend preferences, download jobs |
| `.lmstudio\.internal\ui-state\` | Window state (`window-1.json`) |
| `.lmstudio\conversations\` | Conversation files (`*.conversation.json`) |
| `.lmstudio\apps\bionic\.internal\` | Bionic's own state files |

A file is flagged **CORRUPT** when it is empty (an empty file also breaks `JSON.parse`) or when it contains **any** NUL byte — not just 100% NUL. A file is **CLEAN** only when it has zero NUL bytes.

---

## Manual commands (one file at a time)

> [!CAUTION]
> A plain JSON-validity check is a false positive — PowerShell `ConvertFrom-Json` reported NUL-filled files as "VALID" in the Bionic case. Only the byte count exposes the corruption.

If you prefer to check by hand, count NUL bytes one file at a time.

Count NUL bytes in one file:

```powershell
(Get-Content -Path (Join-Path (Join-Path (Join-Path $env:USERPROFILE ".lmstudio") ".internal") "model-index-cache.json") -AsByteStream | Where-Object { $_ -eq 0 }).Count
```

For `window-1.json` the path has one more level (`ui-state`):

```powershell
(Get-Content -Path (Join-Path (Join-Path (Join-Path (Join-Path $env:USERPROFILE ".lmstudio") ".internal") "ui-state") "window-1.json") -AsByteStream | Where-Object { $_ -eq 0 }).Count
```

Rename one confirmed corrupted file (do NOT delete):

```powershell
Rename-Item -Path (Join-Path (Join-Path (Join-Path $env:USERPROFILE ".lmstudio") ".internal") "model-index-cache.json") -NewName ("model-index-cache.json.nul-corrupt-" + (Get-Date -Format "yyyyMMdd-HHmmss"))
```

---

## Restart rules

- Close Bionic and LM Studio **fully** before checking or renaming. If either is running, close it first and re-run the check.
- After renaming, reopen the app normally. No restart of Windows is needed.
- If the Rehydrated error comes back after a later crash, run the check again — a new crash can zero-fill a new set of files.

---

## Copy-paste rules that keep the commands intact

These rules come from the 2026-11-30 fix, where pasted commands were mangled in chat:

- Build paths with nested `Join-Path` (separate string arguments) — never a literal `\.` in a path, because `\.` loses its backslash when pasted from chat into PowerShell.
- Use only plain cmdlets (`Get-Content`, `Get-ChildItem`, `Where-Object`, `Rename-Item`), `$env:USERPROFILE`, and `.Count`.
- Do not use single-letter `$` variables (`$p`, `$b`, `$z`) or .NET type literals (`[IO.File]`, `ReadAllBytes`) — they convert to mathematical Unicode characters on paste.
- Use PowerShell 7 syntax: `-AsByteStream` (not `-Encoding Byte`, which PowerShell 7 rejects).
- Keep commands as short as possible; long one-liners with many variables are the ones that get mangled.

---

## Command-line use

```powershell
# Check a different .lmstudio folder
.\check-nul.ps1 -LmStudioRoot "D:\backup\.lmstudio"

# Check only (default — no -Rename means nothing changes)
.\check-nul.ps1

# Rename the corrupted files
.\check-nul.ps1 -Rename
```

---

[← Back to README](../README.md) · [Architecture →](architecture.md)
