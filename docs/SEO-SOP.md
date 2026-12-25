Gate override rule: if any supplied title/meta string exceeds its stated character gate, trim it semantically to fit and report the trim in the PR description. Never ship a supplied string verbatim over a gate.
PR discipline: every PR description must include the gate-outputs block. A PR opened without gate evidence is not merge-ready.
