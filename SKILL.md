---
name: hermes-skill-dogfood
description: Explore a web app like a user and report reproducible bugs with evidence. Use when a user asks for this workflow or a closely related task.
---

# Dogfood QA

Perform exploratory quality assurance of a web app using realistic user journeys. Focus on reproducible defects, confusing states, accessibility regressions, and reliability gaps.

## Workflow

1. Define the tested surface and avoid destructive actions unless explicitly authorized.
2. Cover first-run, happy path, validation errors, refresh/reload, back navigation, empty states, and interrupted work.
3. Record exact steps, environment, expected result, observed result, severity, and evidence.
4. Distinguish defects from enhancement ideas.
5. Re-test a suspected fix and state whether it is resolved, regressed, or unverified.

Never submit forms, send messages, spend money, or delete data without explicit authorization.

<!-- JIT-HARNESS:START -->
## Harness contract

For runtime adaptation or benchmarking, read [docs/JIT-HARNESS.md](docs/JIT-HARNESS.md) and validate [harness/manifest.json](harness/manifest.json). Treat the manifest as a planning and verification contract, not as authority to invoke tools. Preserve the skill's existing approval boundaries, stop on permission ambiguity, and do not claim successful execution without re-reading the resulting artifact or state.
<!-- JIT-HARNESS:END -->
