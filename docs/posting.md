# Posting

> **Runbook card —** *Answers: repo layout, the pre-push checklist, and the suggested description and topics. Read this when you are publishing or re-checking this repo.*

[← Back to README](../README.md) · [Fix History ←](fix-history.md)

---

## Jump to

- [Repo layout](#repo-layout)
- [Checklist before pushing](#checklist-before-pushing)
- [Limitations](#limitations)

---

## Repo layout

```text
bionic-rehydrated-error-fix/
├── README.md               ← this repo's front page (incident runbook: fix first, explain second)
├── check-nul.ps1           ← the fix: byte-check + rename-only, never deletes
├── LICENSE                 ← Apache 2.0, Copyright 2026 Arin Menasakanian
├── SECURITY.md             ← supported versions, private vulnerability reporting
├── social-preview.png      ← 1280×640 banner
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── dependabot.yml      ← weekly version updates
├── .devcontainer/
│   └── devcontainer.json   ← Codespaces prebuilds
└── docs/
    ├── install.md          ← full setup, manual commands, copy-paste rules
    ├── architecture.md     ← how the error happens, the fix algorithm, safety rules
    ├── example-output.md   ← the full real check output (2026-11-30)
    ├── measured-results.md ← file-by-file numbers from all three incidents
    ├── troubleshooting.md  ← every common failure, what was ruled out
    ├── fix-history.md      ← incident history — what broke, what changed, why
    ├── posting.md          ← this page
    └── images/
        ├── how-it-happens.svg  ← chevron flow diagram: how the error happens (6 steps)
        └── the-fix.svg         ← chevron flow diagram: the fix (7 steps)
```

GitHub renders the tables, callouts, and collapsible sections in these files natively. The chevron flow diagrams are standalone SVG files under `docs/images/`, linked from the README and `docs/architecture.md`.

---

## Checklist before pushing

- [ ] Verify every file is non-empty and has the correct content — run the check script's logic against the incident tables before announcing the repo.
- [ ] Keep the README short — the detail lives in `docs/`, linked from the README. Do not paste the full incident tables back into the README.
- [ ] **Never commit a full `mcp.json`, a token, or any other credential.** A full working `mcp.json` contains other servers and, in at least one case on the reference PC, an authorisation token in a header. During troubleshooting, `ng-mcp.json` / `mcp.json` were pasted into a chat session and contained live GitHub and Meta API credentials — those credentials should be rotated, and no credential value is reproduced anywhere in this repo.
- [ ] Replace the example user path (`Arin-Mn`) in the docs with your own Windows user folder if you are not the reference user — or keep it as the worked example and add your own path alongside.
- [ ] Re-run the check script once from the repo copy before announcing: `.\check-nul.ps1` on any machine with a `.lmstudio` folder. If it prints a clean/corrupt table, the repo copy is good.
- [ ] US spelling throughout (maximizes, not maximises). Check the whole repo, not just the README.
- [ ] Only the host actually tested live gets a ✅ in the Works with table. Everything else is "Should work" with a reason.

> [!WARNING]
> The checklist item above has **not** been done yet: `check-nul.ps1` was never executed — there is no PowerShell on the build VM. Do not announce the repo as run-tested until one run from the repo copy on a Windows machine has happened.

Suggested repo description:

```text
Bionic won't start with a Rehydrated error? Corrupted JSON files are the cause — find them and fix them without deleting anything.
```

Suggested topics: `bionic`, `lm-studio`, `troubleshooting`, `json`, `windows`, `error-fix`

---

## Limitations

- **Tested on one machine.** The fix was verified live in three incidents on the reference PC (Windows 11, LM Studio 0.4.30, Bionic). The procedure is the same on any Windows LM Studio / Bionic install, but only that machine is verified end to end.
- **Windows + PowerShell 7 first.** Paths and the `-AsByteStream` check come from a Windows PowerShell 7 setup. The corruption pattern (zero-filled JSON) is not Windows-specific in principle, but the script and commands are.
- **The fix recovers the app; it does not fix the crash.** If the PC crash or login hang recurs, investigate the crash itself (event logs, crash dumps). The underlying crash is itself unexplained.
- **The watcher.node native crash is a different issue** and is not fixed by this repo.

---

[← Back to README](../README.md) · [Fix History ←](fix-history.md)
