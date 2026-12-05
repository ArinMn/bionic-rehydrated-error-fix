# Fix History

> **Runbook card —** *Answers: what broke, what changed, why — incident by incident. Read this when you want the history behind the fix.*

[← Back to README](../README.md) · [Troubleshooting ←](troubleshooting.md) · [Posting →](posting.md)

---

## Jump to

- [2026-11-28 — Bionic, 4 files in `apps\bionic\.internal\`](#2026-11-28--bionic-4-files-in-appsbionicinternal)
- [2026-11-30 — LM Studio, 4 files in `.internal\`](#2026-11-30--lm-studio-4-files-in-internal)
- [2026-11-29 — A different crash (not NUL-related)](#2026-11-29--a-different-crash-not-nul-related)
- [2026-12-03 23:55 – 2026-12-04 00:14 PST — LM Studio, 12 files](#2026-12-03-2355--2026-12-04-0014-pst--lm-studio-12-files)
- [v1.0 — 2026-12-05](#v10--2026-12-05)
- [Open items](#open-items)

---

The fix itself has not changed since the first incident: byte-check, rename only, never delete, reopen. What changed is what we learned about where the corruption hides.

| Date | Host | Corrupted | Learned |
|---|---|---|---|
| 2026-11-28 | Bionic | 4 files | `ConvertFrom-Json` falsely reports NUL-filled files as VALID |
| 2026-11-30 | LM Studio | 4 files | The manual commands that survive copy-paste from chat |
| 2026-11-29 | LM Studio | 0 — different crash | Not every startup failure is NUL corruption |
| 2026-12-03 – 2026-12-04 | LM Studio | 12 files | Name `.internal` explicitly; flag empty files and any NUL byte |

---

## 2026-11-28 — Bionic, 4 files in `apps\bionic\.internal\`

Bionic failed to start with the Rehydrated error after a PC crash / login hang. Four files in `C:\Users\Arin-Mn\.lmstudio\apps\bionic\.internal\` were 100% NUL: `backend-preferences-v2.json` (282 B), `internal-engine-index.json` (572,842 B), `model-index-cache.json` (430,922 B), `projects-registry.json` (844 B). The window-state file `window-2147483646.json` and all six of its `.bak` files were also completely NUL-filled (0 non-zero bytes out of 4,015).

The same session ruled out the VC++ runtime, Serena and all MCP servers, the current `window-1.json` and `global.json` (both valid), `projects-registry.json` (valid, 1,040 bytes), the SQLite databases (integrity `ok`), and disk health. The fix was posted to upstream issue lmstudio-ai/lmstudio-bug-tracker #2664, now closed.

**Learned:** `ConvertFrom-Json` falsely reports NUL-filled files as VALID. Only byte-level NUL counting exposes the corruption. Never trust a single validity check.

---

## 2026-11-30 — LM Studio, 4 files in `.internal\`

LM Studio showed the Rehydrated error after black screens caused by pushing the Qwen3.8-27B load settings too far. Four files in `.lmstudio\.internal\` were 100% NUL (see [docs/measured-results.md](measured-results.md)); two more were clean and left untouched. All four were renamed with timestamped `.nul-corrupt-` suffixes and LM Studio regenerated them on reopen.

**Learned:** the manual commands that survive copy-paste from chat — nested `Join-Path`, plain cmdlets only, no single-letter `$` variables, PowerShell 7 `-AsByteStream`. The bulk `Select-Object` check, the `-eq` array comparison, and the `foreach` loop with custom variables all failed when pasted.

---

## 2026-11-29 — A different crash (not NUL-related)

LM Studio failed to launch with `TypeError: Cannot read properties of null (reading 'get')`, caused by `window-1.json` holding `"latestPath": "/developer/docs"`. Fixed by renaming `window-1.json`. Recorded here so the two failures are not confused: not every startup failure is NUL corruption.

---

## 2026-12-03 23:55 – 2026-12-04 00:14 PST — LM Studio, 12 files

LM Studio failed to start with the Rehydrated error after another PC crash / login hang. **12 files total** were corrupted: 1 conversation file + 11 in `.internal\`. All 12 were renamed and LM Studio recovered. A conversation file, `1793522409400.conversation.json`, had been emptied and corrupted in an earlier crash and still needed fixing.

**Learned:** Python's `**` glob never descends into hidden folders, so a scan that only checks `conversations/` never sees `.internal/` — and `.internal/` held 11 of the 12 files. Name the `.internal` paths explicitly. Also flag empty files and any file with any NUL byte, not just 100% NUL.

---

## v1.0 — 2026-12-05

First public release of this repo: the `check-nul.ps1` script (check + rename, never delete), the full diagnostic playbook in `docs/`, and the incident record above.

---

## Open items

- [ ] **The underlying PC crash / login hang is unexplained.** Renaming files recovers the app; it does not explain why the PC crashes during writes. If it recurs, investigate the crash (event logs, crash dumps), not just the files. Tracked in [Issue #1](https://github.com/ArinMn/bionic-rehydrated-error-fix/issues/1).
- [ ] **Odd workspace entries** from the 2026-11-28 inspection are still unexplained: a directory named `%SystemDrive%`, an empty file named `=1.20,`, and a 72-byte file named `nul` under the Bionic project workspace. Do not delete or rename them without evidence.
- [ ] **The watcher.node native crash** is a separate issue from the Rehydrated error and is not fixed by this repo.
- [ ] **`check-nul.ps1` has never been executed.** No PowerShell on the build VM. It needs one run from the repo copy on a Windows machine before announcing.

---

[← Back to README](../README.md) · [Troubleshooting ←](troubleshooting.md) · [Posting →](posting.md)
