# Current Handoff

Snapshot: 2026-12-19 UTC. Read BEHAVIOR.md, CONTEXT.md and this file,
then check Git. Historical approvals do not authorize new publication.

# Scope and repository

The user requested a fix for the README example after Cloud setup and
designated .ai4x as project memory. The user authorized a commit and push
of the PNG repair and this handoff. Branch fix/sample-diagram-png starts
at 697a204, which matched both origin/trunk and live trunk before commit.
The checkout was clean before the repair.

# Result and verification

- Repaired the IDAT CRC in doc/exp/assets/sample-diagram.png. Only bytes
  53-56 changed. The 1x1 white pixel and compressed stream are unchanged.
  All three PNG chunk CRCs passed. No CLI or template changes were needed.
- make verify passed. The documented ./src/app/md2pdf.sh -- doc/exp/main.md
  produced 25 pages. pdfimages listed eight image placements. The Markdown
  alt text is not a visible caption, so searching extracted text for it
  did not verify embedding. The generated main.pdf is ignored.
- Cloud setup previously passed make verify-pdf for all six templates.
  It was not repeated for this asset-only fix. The running environment
  matched the latest published Cloud version at inspection.

# Next action

Review the fix branch before integration. No open setup blocker.
Keep issue #7 and downstream acceptance outside this task.
