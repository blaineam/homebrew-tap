# Security Audit

- **Last audit:** 2026-12-09 (AI-assisted, Claude, iterative loop)
- **Audited commit:** 12f8e288bf1f914c373b71afb9e53747c4df3da1
- **Result:** clean after 1 pass
- **Method:** see AUDIT-PROMPT.md template (checklist + fix-until-clean loop)

## Findings fixed
| # | Severity | Area | Summary | Fix commit |
|---|----------|------|---------|------------|
| - | - | - | No findings. All three casks use HTTPS release URLs from this owner's repos with a pinned sha256 (re-downloaded and re-hashed during the audit: all match). No workflows, no secrets in tree or history, no install scripts. | - |

## Accepted risks (do not re-raise)
- Cask integrity relies on the sha256 in the cask matching the GitHub release asset; the DMGs themselves are verified by Gatekeeper/notarization on the app side.

## Owner action required
- None. (Repo has no Dependabot/workflows because it has no dependencies.)

## History
| Date | Commit | Passes | Result |
|------|--------|--------|--------|
| 2026-12-09 | 12f8e28 | 1 | clean after 1 pass |
