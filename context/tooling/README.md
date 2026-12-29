# Tooling

The team's actual tooling choices live in `board.md` (written by `/setup-awow`). The reference files under `boards/<tool>/reference/` and `harnesses/` describe what each tool brings to the agentic operating model; the wizard reads them at setup time and writes the team's resolved choices into `board.md`.

## Files

- `board.md` — the team's actual board spec (single source of truth). Written by `/setup-awow` from the live board.
- `knowledge-base.md` — where the durable KB (`kb_root`) and its staging `inbox` live. Ships with defaults (`context/knowledge-base/`, `context/kb-inbox/`); a team can relocate them here. Read by the KB contracts and commands. Set via `/setup-awow` Step 6.
- `design-system.md` — pointer to the team's design system (presence + location). Ships as `mode: absent`; filled by `/design-system`. Read by every command that produces a styled artifact, and names the Word reference doc when one is registered.
- `boards/linear/` — Linear reference (full)
- `boards/azure-devops/` — Azure DevOps reference (full; some v0.2 TODOs)
- `boards/jira/` — Jira reference (skeleton; v0.2 full)
- `boards/github-issues/` — GitHub Issues + Projects reference (skeleton + `gh` CLI alternative)
- `harnesses/claude-code.md` — Claude Code reference
- `harnesses/copilot.md` — GitHub Copilot reference

Each `boards/<tool>/` folder contains a top-level `README.md` indexing the per-section reference files under `reference/` (states, hierarchy, labels, fields, team-page, mcp, cycles/iterations). See `boards/README.md` for the full layout and override model.
