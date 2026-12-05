<div align="center">

# 🔧 Fix the Bionic Rehydrated Error

**Bionic won't start with a Rehydrated error? Corrupted JSON files are the cause — find them and fix them without deleting anything.**

[![PowerShell 7](https://img.shields.io/badge/PowerShell-7-blue?style=flat-square&logo=powershell)](https://learn.microsoft.com/powershell/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-blue?style=flat-square&logo=windows)](https://www.microsoft.com/windows)
[![Bionic](https://img.shields.io/badge/Bionic-blue?style=flat-square)]()
[![LM Studio](https://img.shields.io/badge/LM_Studio-orange?style=flat-square)]()
[![Fix v1.0](https://img.shields.io/badge/Fix-v1.0-brightgreen?style=flat-square)]()
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)](LICENSE)

*An incident runbook: fix first, understand second. Everything below is measured, not guessed.*

</div>

---

## TL;DR

| | |
|---|---|
| **Problem** | Bionic (or LM Studio) will not start. It shows a `Rehydrated error` dialog and stops. |
| **Cause** | A PC crash zero-filled JSON state files to 100% NUL bytes. `JSON.parse` fails at line 1, column 1. |
| **Fix** | Close both apps, byte-check the state files, rename only the corrupted ones, reopen. Nothing is deleted. |
| **Proof** | 3 incidents, 20 corrupted files renamed, 0 files deleted, 3 recoveries. See [Results](#results-at-a-glance). |
| **Script** | [`check-nul.ps1`](check-nul.ps1) (4,490 B) — check with `.\check-nul.ps1`, rename with `.\check-nul.ps1 -Rename` |

> [!WARNING]
> `check-nul.ps1` has **never been executed** — there is no PowerShell on the build VM. It needs one run from the repo copy on a Windows machine before announcing. Do not treat it as run-tested until that happens.

---

## Fix it now — the runbook

Mitigation first. Diagnosis comes after the app is working again.

- [ ] **1. Close Bionic and LM Studio completely.** Check Task Manager — no `LM Studio.exe` process may be running. A running process can hold a lock or rewrite a file mid-check.
- [ ] **2. Open PowerShell 7** and get this repo (or copy `check-nul.ps1` to your PC).
- [ ] **3. Check for corruption** — read-only, changes nothing:

```powershell
.\check-nul.ps1
```

- [ ] **4. Rename only the corrupted files** — adds a timestamped `.nul-corrupt-` suffix, deletes nothing:

```powershell
.\check-nul.ps1 -Rename
```

- [ ] **5. Reopen Bionic or LM Studio.** It regenerates the renamed files fresh and the Rehydrated error is gone.

**Verify it worked:** the app opens with no Rehydrated dialog. No chat history, models, or settings are lost — those live elsewhere. Only window layout and open tabs reset.

Full setup, the manual one-file-at-a-time commands, and the copy-paste rules that keep PowerShell commands intact: [docs/install.md](docs/install.md).

---

## Works with

This is **not Bionic-only**. The same corruption hits LM Studio itself, because Bionic runs inside LM Studio's Electron process and both apps rehydrate the same kind of JSON state files at startup. The fix procedure is the same for both: byte-check the state files, rename only the corrupted ones, reopen.

| Host | Status |
|---|---|
| **Bionic** | ✅ Tested — fix verified live in the 2026-11-28 incident (4 files in `apps\bionic\.internal\` renamed, Bionic recovered) |
| **LM Studio** | ✅ Tested — fix verified live in the 2026-11-30 incident (4 files in `.internal\` renamed) and the 2026-12-03 incident (12 files renamed) |

Both hosts were verified in real incidents on the reference PC, not in a lab. The 2026-11-28 incident verified the Bionic paths; the 2026-11-30 and 2026-12-03 incidents verified the LM Studio paths.

Sister repo, same root cause and fix pattern, different paths (LM Studio's `.lmstudio\.internal\`): [ArinMn/lm-studio-rehydrated-error-fix](https://github.com/ArinMn/lm-studio-rehydrated-error-fix).

---

## What happened

| | |
|---|---|
| **Symptom** | At startup, Bionic or LM Studio shows a dialog and will not start at all. There is no partial load, no fallback, and no way past the dialog. |
| **Dialog** | `Failed to Start LM Studio — Rehydrated error: SyntaxError: JSON.parse: unexpected character at line 1 column 1 of the JSON data` |
| **Meaning** | "Rehydrated" means the app is reloading its saved state (window layout, project registry, model indexes, conversations) from JSON files on disk. `JSON.parse` fails at line 1, column 1, which means the file does not even start with valid JSON — it starts with a NUL byte. |
| **Where to look** | The error is **not** written to `main.log` — that log only shows a hardware survey and a clean exit — because the failure happens in the renderer (UI) process, not the main process. Do not keep re-reading `main.log` once those two lines are seen; it is exhausted as evidence. |

### The cause

A PC crash, black screen, or login hang while the app is writing state files zero-fills them: every byte becomes NUL (`0x00`). A file that was valid JSON becomes 100% NUL bytes. An empty file breaks `JSON.parse` the same way. This is a zero-write corruption, not an encoding issue, and there is no good backup to restore — the `.bak` files can be zero-filled too.

![How the error happens](https://raw.githubusercontent.com/ArinMn/bionic-rehydrated-error-fix/main/docs/images/how-it-happens.svg)

> [!NOTE]
> The crash causes the corruption, not any tool you ran. The model-tools tool writes nothing to disk except tok-speed history; it did not corrupt the files — the crash did. If the PC crash or login hang itself recurs, investigate the crash (event logs, crash dumps), not just the files. The underlying crash is itself unexplained.

### The fix, step by step

![The fix](https://raw.githubusercontent.com/ArinMn/bionic-rehydrated-error-fix/main/docs/images/the-fix.svg)

Close Bionic and LM Studio fully, byte-check the state JSONs, rename **only** the corrupted files with a timestamped `.nul-corrupt-` suffix, never delete anything, and reopen. The app regenerates the renamed files fresh.

**Check first, rename only what is broken, reopen.**

---

## The key finding: name `.internal` explicitly

> [!IMPORTANT]
> Python's `**` glob never descends into hidden folders, so a scan that only checks `conversations/` never sees `.internal/` — and `.internal/` is where most of the corrupted files live. Name the `.internal` paths explicitly in every check. Also flag **empty** files (an empty file also breaks `JSON.parse`) and **any** file with **any** NUL byte, not just 100% NUL.

> [!CAUTION]
> Never trust a single validity check: PowerShell `ConvertFrom-Json` **falsely reports NUL-filled files as VALID**. Only byte-level NUL counting exposes the corruption.

---

## Results at a glance

Three incidents, all fixed the same way — rename only, never delete:

| Incident | Corrupted files | Where | Outcome |
|---|---|---|---|
| 2026-11-28 | 4 files, 100% NUL | `C:\Users\Arin-Mn\.lmstudio\apps\bionic\.internal\` | Renamed, Bionic recovered |
| 2026-11-30 | 4 files, 100% NUL (2 more clean) | `C:\Users\Arin-Mn\.lmstudio\.internal\` | Renamed, LM Studio recovered |
| 2026-12-03 23:55 – 2026-12-04 00:14 PST | 12 files total: 1 conversation file + 11 in `.internal\` | `.lmstudio\conversations\` and `.lmstudio\.internal\` | Renamed, LM Studio recovered |

A conversation file can be a casualty too: `1793522409400.conversation.json` was emptied and corrupted in an earlier crash and still needed fixing. Check `conversations/` as well as `.internal/` — but name both paths explicitly.

Full numbers and the file-by-file tables: [docs/measured-results.md](docs/measured-results.md).

---

## Example output

Real run from the 2026-11-30 incident (trimmed):

| File | Size (bytes) | NUL bytes | Status |
|---|---|---|---|
| `.lmstudio\.internal\backend-preferences-v2.json` | 282 | 0 | Clean — left untouched |
| `.lmstudio\.internal\internal-engine-index.json` | 572,842 | 572,842 | **100% NUL — renamed** |
| `.lmstudio\.internal\model-index-cache.json` | 465,904 | 465,904 | **100% NUL — renamed** |
| `.lmstudio\.internal\projects-registry.json` | 219 | 219 | **100% NUL — renamed** |
| `.lmstudio\.internal\download-jobs-info.json` | 16 | 0 | Clean — left untouched |
| `.lmstudio\.internal\ui-state\window-1.json` | 4,727 | 4,727 | **100% NUL — renamed** |

**If a file has any NUL bytes at all, or is empty, rename it — do not load the app on top of it.**

Full output: [docs/example-output.md](docs/example-output.md).

---

## What was ruled out

<details>
<summary><strong>Checked and not the cause — expand for the full list</strong></summary>

These were all checked and are **not** the cause: the VC++ runtime (reinstalled, no fix), Serena and all MCP servers (disabled, no fix), the current `window-1.json` and `global.json` (both valid JSON), `projects-registry.json` (valid, 1,040 bytes, when checked on 2026-11-28), the SQLite databases (integrity `ok`, 0 invalid session or draft JSON), and disk health (all disks Healthy). The watcher.node native crash (WinDbg: C++ exception `e06d7363`, type `Napi::Error`, symbol `watcher+18ec7`) is a **different** issue — do not conflate it with the Rehydrated error. Full detail: [docs/troubleshooting.md](docs/troubleshooting.md).

Upstream issue [lmstudio-ai/lmstudio-bug-tracker #2664](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2664), filed by ArinMn, is **closed**.

</details>

---

## Open items

- [ ] **The underlying PC crash / login hang is unexplained.** Renaming files recovers the app; it does not explain why the PC crashes during writes. Tracked in [Issue #1](https://github.com/ArinMn/bionic-rehydrated-error-fix/issues/1) — investigate the crash (event logs, crash dumps), not just the files.
- [ ] **`check-nul.ps1` has never been executed.** No PowerShell on the build VM. It needs one run from the repo copy on a Windows machine before announcing.
- [ ] **The watcher.node native crash is a separate issue** from the Rehydrated error and is not fixed by this repo.

---

## Docs

| Page | Read this when |
|---|---|
| [docs/install.md](docs/install.md) | You are about to run the fix — full setup, the check script, manual commands, restart rules, copy-paste rules |
| [docs/architecture.md](docs/architecture.md) | You want to know how the error happens, the fix algorithm, and the rules that keep the fix safe |
| [docs/example-output.md](docs/example-output.md) | You want the full real check output from the 2026-11-30 incident |
| [docs/measured-results.md](docs/measured-results.md) | You want the file-by-file numbers from all three incidents |
| [docs/troubleshooting.md](docs/troubleshooting.md) | The fix did not work, or a command came out mangled — every common failure and its exact fix, plus what was ruled out |
| [docs/fix-history.md](docs/fix-history.md) | You want the incident history — what broke, what changed, why |
| [docs/posting.md](docs/posting.md) | You are publishing or re-checking this repo — layout, pre-push checklist, suggested description and topics |

---

## Security note

> [!WARNING]
> During troubleshooting, `ng-mcp.json` / `mcp.json` were pasted into a chat session, and those files contained live GitHub and Meta API credentials. If you ever paste a config file anywhere, check it for credentials first — and rotate any credential that was exposed. No credential values are reproduced anywhere in this repo. See [SECURITY.md](SECURITY.md).

---

*Fix v1.0 · 2026-12-05 · Built for the reference PC (Windows 11, LM Studio 0.4.30, Bionic) · **Check first, rename only what is broken, reopen.***
