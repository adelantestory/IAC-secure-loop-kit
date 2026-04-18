# IaC Secure Loop — Private Field Kit

Private companion to the `iac-secure-loop-demo` public demo repo. Contains the demo script, persona cards, diagrams, and conceptual overview.

**This repo is private. Never share it verbatim with customers.**

## Contents

```
demo-script.md                 Your live runbook — read before every demo
conceptual-overview.md         Pre-meeting reading sendable to customers
persona-cards/
  persona-platform-engineer.md   Primary audience
  persona-security-architect.md  Secondary audience
  persona-engineering-leader.md  Tertiary audience
extras/                        War stories and extra scenarios (add as you accumulate)
diagrams/
  iac-gates-flow.mmd            Gate flow diagram
  iac-transformation-matrix.mmd Before/after transformation visual
```

## Pre-engagement checklist

- [ ] Read the demo script
- [ ] Identify which personas will be in the room — read those cards
- [ ] Check github.blog/changelog for MSDO or Copilot IaC changes since last update
- [ ] Run `./scripts/reset.sh --local` on the demo repo
- [ ] Confirm browser tabs and VS Code preloaded per demo script

## Related repos

| Repo | Purpose |
|---|---|
| `iac-secure-loop-demo` | Public demo repo (what the customer sees) |
| `secure-agent-loop-demo` | First demo — Copilot + GHAS for application code |
| `secure-agent-loop-kit` | First kit — private field materials for the app-code demo |
| `field-ops` | Shared assets across all kits |
