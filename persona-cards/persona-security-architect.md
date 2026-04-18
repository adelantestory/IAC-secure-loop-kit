# Private — Talking Points: Security Architect

Secondary audience for this demo. They're evaluating whether the IaC governance story is defensible for their compliance posture. They want to see specific controls, audit surfaces, and policy enforcement — not productivity features.

## What they care about

- Can I prove to an auditor that IaC changes go through security review?
- Does this integrate with Defender for Cloud for centralized visibility?
- What's the coverage — does it catch the OWASP/CIS benchmarks for Azure?
- Can I enforce that no IaC deploys without a clean security scan?
- What's the audit trail for IaC changes made by agents vs. humans?

## What they'll push back on

**"Template Analyzer doesn't cover everything Checkov does."**

True. Template Analyzer focuses on ARM/Bicep with Azure-specific rules. MSDO also includes Terrascan for Terraform. For maximum coverage, many enterprise customers run multiple scanners. The value of MSDO is not replacing Checkov — it's the integration: SARIF upload to GitHub, Defender for Cloud connector, merge-blocking via required status checks. You can add Checkov as an additional MSDO tool if needed.

**"How do I prove agent-authored changes were reviewed?"**

Same answer as the first demo: GitHub's audit log records who authored the PR (agent identity), who approved it, what status checks passed. Pipe the audit log into Sentinel. Branch protection rules ensure the agent cannot merge its own PR. CODEOWNERS ensure the right humans approve.

**"We need CIS benchmark coverage."**

Template Analyzer covers a subset of CIS Azure Foundation benchmarks. Checkov has broader CIS coverage. Terrascan has its own policy set. Point the security architect at the specific rule documentation for each tool — don't overclaim coverage you haven't verified. Offer to do a coverage mapping exercise as a follow-up engagement.

**"What about runtime drift — someone changes something in the portal?"**

Honest answer: this demo covers pre-deployment gates. Drift detection is a separate concern addressed by Azure Policy (for deny/audit on runtime configuration), Terraform plan diffs against deployed state, and Azure Resource Graph queries. Worth discussing as a follow-up engagement, not part of this demo.

## What in the demo to point at

When they ask about audit: point at the MSDO SARIF in the Security tab. Show that findings are tracked with open/resolved status. Mention the Defender for Cloud DevOps connector for centralized dashboard.

When they ask about enforcement: point at the branch protection configuration — required status check on the security scan job. The merge button is physically grayed out until the scan is clean.

When they ask about the Defender for Cloud integration: describe the DevOps connector flow (GitHub → Defender for Cloud → recommendations blade). Offer to walk through setup in the practitioner walkthrough as a follow-up.

## The redirect question

> "If your auditor asked you right now to show evidence that every IaC change was security-scanned before deployment, what would you show them?"

Most security architects can't answer this cleanly today. The demo gives them the answer: SARIF in the Security tab, required status check on the scan, audit log entries. That's the evidence chain.

## What not to say

- Don't overclaim CIS benchmark coverage without verifying against the specific rules.
- Don't promise Autofix for IaC findings unless you've verified the specific finding type is covered.
- Don't say "Defender for Cloud catches everything" — it catches what the configured scanners catch.
