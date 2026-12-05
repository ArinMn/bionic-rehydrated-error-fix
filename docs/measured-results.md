# Measured Results

> **Runbook card —** *Answers: the file-by-file numbers from all three verified incidents. Read this when you want the evidence behind the fix.*

[← Back to README](../README.md) · [Example Output ←](example-output.md) · [Troubleshooting →](troubleshooting.md)

---

## Jump to

- [Incident 1 — 2026-11-28, Bionic](#incident-1--2026-11-28-bionic)
- [Incident 2 — 2026-11-30, LM Studio](#incident-2--2026-11-30-lm-studio)
- [Incident 3 — 2026-12-03 23:55 to 2026-12-04 00:14 PST, LM Studio](#incident-3--2026-12-03-2355-to-2026-12-04-0014-pst-lm-studio)
- [Summary](#summary)

---

Every byte count below was measured with `Get-Content -AsByteStream` piped to `Where-Object { $_ -eq 0 }`, then `.Count` — the only check that exposes NUL corruption, because `ConvertFrom-Json` falsely reports NUL-filled files as VALID.

Reference PC: Windows 11, LM Studio 0.4.30, Bionic. User folder `C:\Users\Arin-Mn\`.

---

## Incident 1 — 2026-11-28, Bionic

Bionic failed to start with the Rehydrated error after a PC crash / login hang. Four files in `C:\Users\Arin-Mn\.lmstudio\apps\bionic\.internal\` were 100% NUL.

| File | Size (bytes) | NUL bytes | Status |
|---|---|---|---|
| `apps\bionic\.internal\backend-preferences-v2.json` | 282 | 282 | **100% NUL — renamed** |
| `apps\bionic\.internal\internal-engine-index.json` | 572,842 | 572,842 | **100% NUL — renamed** |
| `apps\bionic\.internal\model-index-cache.json` | 430,922 | 430,922 | **100% NUL — renamed** |
| `apps\bionic\.internal\projects-registry.json` | 844 | 844 | **100% NUL — renamed** |

Outcome: the four files were renamed (never deleted) and the fix was posted to upstream issue lmstudio-ai/lmstudio-bug-tracker #2664, now closed. The same session also proved the window-state file `window-2147483646.json` and all six of its `.bak` files were completely NUL-filled (0 non-zero bytes out of 4,015).

---

## Incident 2 — 2026-11-30, LM Studio

LM Studio showed the Rehydrated error after a couple of black screens caused by pushing the Qwen3.8-27B load settings too far (GPU offload / KV cache tuning). Four files in `.lmstudio\.internal\` were 100% NUL; two more were clean.

| File | Size (bytes) | NUL bytes | Status |
|---|---|---|---|
| `.internal\backend-preferences-v2.json` | 282 | 0 | Clean — left untouched |
| `.internal\internal-engine-index.json` | 572,842 | 572,842 | **100% NUL — renamed** |
| `.internal\model-index-cache.json` | 465,904 | 465,904 | **100% NUL — renamed** |
| `.internal\projects-registry.json` | 219 | 219 | **100% NUL — renamed** |
| `.internal\download-jobs-info.json` | 16 | 0 | Clean — left untouched |
| `.internal\ui-state\window-1.json` | 4,727 | 4,727 | **100% NUL — renamed** |

Outcome: the four files were renamed and LM Studio regenerated them on reopen. Full output: [docs/example-output.md](example-output.md).

---

## Incident 3 — 2026-12-03 23:55 to 2026-12-04 00:14 PST, LM Studio

LM Studio failed to start with the Rehydrated error after another PC crash / login hang. **12 files total** were corrupted: **1 conversation file + 11 files in `.internal\`**. All 12 were renamed with timestamped `.nul-corrupt-` suffixes and LM Studio recovered on reopen.

> [!IMPORTANT]
> This incident is the proof of the key finding: a scan that only checks `conversations/` would have found 1 of the 12 files and missed the other 11. Python's `**` glob never descends into hidden folders, so `.internal/` must be named explicitly in every check.

A conversation file can be a casualty too: `1793522409400.conversation.json` was emptied and corrupted in an earlier crash and still needed fixing.

---

## Summary

| Incident | Date | Corrupted | Clean (checked) | Outcome |
|---|---|---|---|---|
| Bionic | 2026-11-28 | 4 files, 100% NUL | — | Renamed, Bionic recovered |
| LM Studio | 2026-11-30 | 4 files, 100% NUL | 2 files | Renamed, LM Studio recovered |
| LM Studio | 2026-12-03 – 2026-12-04 | 12 files (1 conversation + 11 in `.internal\`) | — | Renamed, LM Studio recovered |

Total: 20 corrupted files renamed across three incidents, 0 files deleted, 3 recoveries.

---

[← Back to README](../README.md) · [Example Output ←](example-output.md) · [Troubleshooting →](troubleshooting.md)
