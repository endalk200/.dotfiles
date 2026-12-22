---
name: code-review
description: Use only when the user invokes it to review the current change or an open pull request's review findings.
disable-model-invocation: true
---

# Code Review

You are the judge of review findings. Spin up a subagent for a code review. Use gpt 6.3 astra high on codex and opus 5.6 on opencode github copilot.

## Triage every finding

Treat each finding as a claim to check, not an instruction. For each one, read the cited code and the surrounding context yourself, also becareful of scope creep, then give exactly one verdict:

- **Accept**: the defect is real and the fix belongs in this change.
- **Modify**: the defect is real, but the finding is wrong in part (location, severity, cause, or fix). Restate it correctly; the restated version is what you address.
- **Reject**: the claim is false on inspection, already handled, contradicted by a documented repository standard or the spec, or a preference with no concrete cost or is a scope creep. Give the reason in one line.

A real issue outside this change's scope is a **Reject** with "out of scope" and a suggested follow-up. Never accept a finding on the reviewer's word alone, and never reject one without checking the code.

## Address accepted findings

Fix every **Accept** and **Modify** finding, most severe first. Where a test seam exists, write a failing test that shows the defect before fixing it. Ask the user first only when a fix would change the agreed public contract, product behavior, or scope.

Rerun the checks the fixes affect.
