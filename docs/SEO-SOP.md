Gate override rule: if any supplied title/meta string exceeds its stated character gate, trim it semantically to fit and report the trim in the PR description. Never ship a supplied string verbatim over a gate.
PR discipline: every PR description must include the gate-outputs block. A PR opened without gate evidence is not merge-ready.
Every PR branch must include current main before open (rebase or merge main); stale-branch overwrites have caused three regressions (how-long stub, UK hub). Verify with git log on touched files before merge.
