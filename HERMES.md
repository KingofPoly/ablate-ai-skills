# Ablate AI Skills — Hermes fork

Fork of [coleam00/skills](https://github.com/coleam00/skills) (MIT), maintained for Hermes.

This branch (`hermes`) replaces 37 skill folders with the versions installed in the
`2nd-agent` Hermes profile. The other 3 upstream skills are intentionally left
untouched because Hermes' security scanner blocks them as DANGEROUS:

- `agent-config-audit`
- `drive-screen`
- `second-brain-prd`

The upstream `.claude/skills/<name>/` layout is preserved, so the repo still works
as a skills tap and with tools that expect that layout.

## Syncing upstream

```sh
git fetch upstream
git checkout hermes
git merge upstream/main
```

New upstream skills will land in `.claude/skills/`; copy them into Hermes with
`hermes skills install coleam00/skills/<name>` (or symlink them into
`~/.hermes/profiles/2nd-agent/skills/`). Resolve conflicts only on skills you
intentionally overwrote.

## Installed skills (37)

- ablate-ai-layer
- agent-browser
- ast-grep
- build-dark-factory
- build-signal-engine
- edit-video
- hooks-create
- opportunity-scan
- piv-commit
- piv-create-pr
- piv-fix-review-findings
- piv-implement
- piv-implement-issue
- piv-investigate-issue
- piv-plan-implementation
- piv-review-changes
- piv-review-pr
- piv-run-full-loop
- piv-slice-epic
- piv-validate
- plan-architecture
- plan-create-prd
- plan-create-stories
- plan-with-priorities
- prime-backend
- prime-codebase
- prime-frontend
- rules-check-drift
- rules-create-global
- second-brain-audit
- second-brain-fix
- setup-ai-tutor
- skills-create
- system-evolution-review
- system-execution-report
- worktree-create
- worktree-merge

## Blocked by Hermes' security scanner (3)

These are upstream and not replaced:

- `agent-config-audit` — 73 high-risk findings (credential/SSH access, `curl | bash`, persistence)
- `drive-screen` — 29 high-risk findings (desktop control / exfiltration patterns)
- `second-brain-prd` — 36 high-risk findings (credential/network access)

They can only be installed after the author removes the flagged patterns or you
explicitly accept the risk in a review; Hermes does not allow `--force` on a
DANGEROUS verdict.

## License

Upstream skills are MIT; see `LICENSE`. This fork's maintenance notes are original.