---
name: patch-proposals
description: Propose and verify exact diffs for AI layer files.
version: 1.0.0
author: troysmith
license: MIT
metadata:
  hermes:
    tags: [patches, diffs, harness]
    related_skills: [ablate-ai-layer]
---

# Patch proposals for AI layer files

## When to Use

Use when the user asks for exact diffs to add or replace rules, skills, or hooks, not an ablation experiment.

## Procedure

1. Identify the exact target files and their root. A vault/repo diff and a Hermes-profile skill diff have different roots.
2. Write one unified diff per root with `a/`/`b/` paths, 3 lines of context, and one logical change per file/hunk.
3. Keep the detail in a non-always-loaded file; add a short pointer in the rule/skill.
4. Verify from the correct root:

   ```bash
   cd <root>
   patch --dry-run -p1 < /abs/path/proposal.diff
   ```

   A `File to patch:` prompt or a skipped hunk means the path, depth, or root is wrong. Fix it; do not apply.
5. Temp-apply and compare:

   ```bash
   tmp=$(mktemp -d)
   mkdir -p "$tmp/<path>"
   cp <target> "$tmp/<path>/"
   cd "$tmp" && patch -p1 < /abs/path/proposal.diff
   diff -u <target> <proposed>
   ```

   The result must be byte-identical to the proposed file.
6. Apply live only after approval; keep the original as rollback; label the proposal “not applied” until then.

## Pitfalls

- Do not use a single diff spanning roots; `patch` will prompt and skip.
- Do not claim “clean” from `--dry-run` alone; temp-apply and diff.
- Do not duplicate long policy text into always-loaded files; the rules stay short and point to the detail.
- If the target is blocked or protected (settings, hooks, secrets), propose a diff but do not apply; require explicit approval.
