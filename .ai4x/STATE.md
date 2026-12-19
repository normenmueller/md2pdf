# Current handoff

Snapshot: 2026-12-19 UTC. Read [BEHAVIOR.md](BEHAVIOR.md) and
[CONTEXT.md](CONTEXT.md) alongside this file. Check the current branch,
revision and working tree before starting a new task.

# Integration and scope

[PR #13](https://github.com/normenmueller/md2pdf/pull/13) was squash-merged
into trunk at f0eb4e3de9e6829ca542601a3cd76038700f1f75. GitHub confirmed
the merge. Local origin/trunk and live trunk matched that commit. Its tree
matched the tested fix/sample-diagram-png tip 92a82e4 exactly.

The user requested a post-merge memory update, commit and push. Branch
chore/pr-13-handoff started from the clean merge revision. Only this
session's .ai4x/STATE.md changed. Prior approvals do not extend to new
merges, branch deletion or releases.

# Verification

- The fix corrected the IDAT CRC in doc/exp/assets/sample-diagram.png.
  Only bytes 53-56 changed. The single white pixel was preserved and
  all three PNG chunk CRCs passed.
- Before the merge, make verify passed and the README command
  ./src/app/md2pdf.sh -- doc/exp/main.md produced 25 pages.
  pdfimages confirmed eight image placements.
- The md2pdf Cloud instance matched the latest published environment
  version at handoff. During setup, make verify-pdf passed for all six
  templates. Runtime tests were not repeated for this memory-only update.

# Next task

The PNG repair is integrated. No setup blocker or product decision remains.
Start from the current trunk for new work and follow the user's next request.
Issue #7 and downstream acceptance remain outside this task.
