Gate override rule: if any supplied title/meta string exceeds its stated character gate, trim it semantically to fit and report the trim in the PR description. Never ship a supplied string verbatim over a gate.
PR discipline: every PR description must include the gate-outputs block. A PR opened without gate evidence is not merge-ready.
Every PR branch must include current main before open (rebase or merge main); stale-branch overwrites have caused three regressions (how-long stub, UK hub). Verify with git log on touched files before merge.

Schedule single source of truth: the only IST class-start times referenced anywhere on the site are 05:00, 06:00, 07:00, 10:00, 11:00, 16:00, 18:00, 19:00. Gates test semantics, not raw strings; if a gate can be satisfied by encoding or rewording without fixing meaning, the gate is wrong - report the workaround openly.
