# Private — Demo Script: IaC Secure Loop

**Audience:** Microsoft Industry Solutions Engineer running a live demo for Professional Services customers. Primary persona: platform/DevOps engineers. Secondary: security architects.

**Duration:** 20 minutes (15 demo + 5 Q&A). Can stretch to 30 if CLI beats are included. Can compress to 12 by skipping enhancement section.

**Setup before the call:**
- Repo cloned, `main` branch checked out
- Browser tabs preloaded: (1) repo on `main`, (2) seeded issue #1, (3) `GATES-CATCH.md` on `demo/02-gates-catch`
- VS Code open with `infra/bicep/main.bicep` from `main` visible
- Terminal open with `gh` authenticated to your personal account
- `demo/03-hardened` branch ready to switch to for the after state
- Run `./scripts/reset.sh --local` if demo was used previously

---

## Opening — frame the problem (90 seconds)

**What you say:**

> "Every platform team I talk to has the same problem. They inherited infrastructure from a previous team — or from themselves six months ago — and it works, but nobody's confident it's secure, it's not structured for scale, and the pipeline is push-to-deploy with no gates. I want to show you what happens when you point Copilot and GHAS at that problem."

**Why this opening works:** You're not selling a feature. You're naming a pain they already feel. The "or from themselves six months ago" line gets a knowing laugh from platform engineers because it's true.

---

## Beat 1 — Show the inherited mess (2 minutes)

**What you do:** Open `infra/bicep/main.bicep` in VS Code. Scroll once, slowly.

**What you say:**

> "Here's what was inherited. One Bicep file, 180 lines, everything inline. No modules, no parameters worth mentioning, no tags, no diagnostic settings. It deploys. Resources exist in Azure. The app runs."

Pause. Then:

> "Now let me ask — how many of you have something like this in your environment right now?"

*Let them respond. They will. Almost every platform team has inherited IaC that looks like this.*

Then scroll to line 103 (the SQL firewall rule):

> "This firewall rule allows connections from every IP address on the internet to the SQL database. The comment says 'it wouldn't connect otherwise.' That's the kind of thing that's in your IaC right now if nobody's reviewed it."

**Common interruption: "We use Terraform, not Bicep."**
> "I'll show you the Terraform version at the end — same infrastructure, same misconfigurations, same gates catch it. The demo uses Bicep as the primary language but the scanning is language-agnostic."

---

## Beat 2 — Show the copilot-instructions and path-specific instructions (90 seconds)

**What you do:** Open `.github/copilot-instructions.md`, then `.github/instructions/bicep.instructions.md`.

**What you say:**

> "These two files are the governance layer for Copilot in this repo. The first one is repo-wide instructions — what the agent reads before starting any task. The second one is path-specific — it only applies when Copilot is working on Bicep files."

Scroll through the Bicep instructions:

> "Notice what's in here: use Azure Verified Modules, always include diagnostic settings, always add tags, never set sourceAddressPrefix to star on management ports. These are your organization's IaC standards, expressed as a markdown file. When the coding agent generates Bicep, it reads this first."

**Demo beat:** This is the "standards-as-prompt" moment. Platform engineers immediately see the value — they've been trying to enforce IaC standards through wikis nobody reads. This is the same content, in a place the AI actually reads.

---

## Beat 3 — Walk the security remediation gates (8 minutes)

**What you do:** Switch to the `GATES-CATCH.md` tab. Walk one gate at a time.

### Gate 1 — Push protection (60 seconds)

> "First gate. The inherited Bicep has a storage account key hardcoded in the app settings, and a SQL password in plaintext. Push protection catches both patterns before the branch is even pushable. The commit never lands in repo history."

> "I want to call out something specific to IaC: these files are *more* likely to have hardcoded secrets than application code. Platform engineers pasting connection strings into Bicep files don't always have the same IDE guardrails that application developers have. Push protection is the most impactful single gate for IaC repos."

### Gate 2 — MSDO IaC scan (3 minutes — spend time here)

> "Second gate. The pipeline runs Microsoft Security DevOps with the IaC category. Template Analyzer scans the Bicep and produces four findings."

Walk each finding:
- SQL firewall 0.0.0.0-255.255.255.255 → high
- Key Vault soft-delete disabled → high
- NSG SSH from * → high
- Key Vault network ACLs default-allow → medium

> "Template Analyzer understands ARM and Bicep semantics. These aren't regex matches — it knows what a firewall rule of 0.0.0.0 to 255.255.255.255 means in the context of a SQL Server."

> "Results upload as SARIF to GitHub's Security tab and appear as code scanning alerts on the PR. For customers using Defender for Cloud, the same findings surface in the Defender for DevOps blade — one dashboard across all your repos."

**Common interruption: "We already use Checkov / tfsec / Trivy."**
> "Good — keep using those for depth. MSDO actually includes Terrascan alongside Template Analyzer. The value here isn't replacing your existing tools — it's putting the findings in the PR itself, blocking the merge, and feeding into Defender for Cloud so your security team has one view. Defense in depth."

**Common interruption: "Does Autofix work for IaC findings?"**
> "For findings surfaced through GitHub Code Security's newer AI-powered detections — which include Terraform configurations as of Q2 2026 — Autofix does generate inline fix suggestions. For Template Analyzer findings via MSDO, the SARIF output includes detailed remediation guidance but Autofix may not generate a one-click commit suggestion. I want to be honest about where that boundary is right now."

### Gate 3 — Copilot code review (2 minutes)

> "Third gate. Copilot code review reads the full PR and catches things the security scanner doesn't — because they're not security vulnerabilities, they're production-readiness gaps."

Walk the five findings: monolithic structure, missing diagnostics, HTTP-only/FTP, missing tags, hardcoded parameters.

> "This is where the demo shifts. The first two gates catch security bugs. This gate catches design gaps. 'Your IaC works but it's not production-ready, and here's specifically why.' That's the bridge to the next section."

### Gate 4 — Pipeline validation / what-if (90 seconds)

> "Fourth gate. The hardened pipeline runs what-if, which shows the actual infrastructure changes in human-readable form. Your reviewers don't need to read Bicep to understand what this PR does to your infrastructure."

Show the what-if output from GATES-CATCH.

> "This is the gate platform engineers appreciate most. It's what they'd manually run before any deployment. Having it automated in the PR pipeline, visible in the PR checks, means every reviewer sees the infrastructure diff — not just the code diff."

---

## Beat 4 — The enhancement story (5 minutes)

**What you say as transition:**

> "The security issues are fixed. But the IaC is still a monolith with no tests, no tags, and no observability. This is where Copilot goes beyond guarding and starts *maturing* the IaC."

**What you do:** Switch to `demo/03-hardened` in VS Code. Show the module tree.

> "The coding agent refactored the monolith into a module tree. One orchestrator calling five modules. Each module has typed parameters with description decorators, outputs for inter-module references, and diagnostic settings."

Open `modules/network.bicep` briefly:

> "Notice: the SSH rule is gone, every resource has tags from a shared parameter, and there's a diagnostic settings resource for the NSG. This is what the `.github/instructions/bicep.instructions.md` told Copilot to produce."

**Live IDE moment (90 seconds):** If time permits and the room is engaged, open `main.bicep` from the hardened branch in VS Code and do one live Copilot Chat interaction:

Type in Copilot Chat:
> "Add a @description decorator to each output explaining what it provides and who would use it"

Let Copilot generate the output decorators. This is a small, safe, impressive live moment.

**Then show the pipeline:**

> "The pipeline went from one stage — push to deploy — to five stages: lint, security scan, what-if preview, manual approval gate, deploy. The approval gate uses GitHub environment protection rules. Same human gate concept as the first demo, applied to infrastructure."

---

## Beat 5 — Close and pivot (60 seconds)

**What you say:**

> "That's the full arc. Inherited mess to production-ready. Six security problems caught by gates. Five maturity improvements made by Copilot. The IaC went from one monolithic file to a modular, parameterized, tagged, observable infrastructure codebase with a proper deployment pipeline."

> "The question I'd want to ask: of the six problems and five gaps we just walked through — how many of those exist in your IaC right now?"

*Stop talking. Let them answer. This is the discovery pivot.*

---

## Expected interruptions

### "What does this cost?"

Same answer as first demo: GHAS per-committer, Copilot Business/Enterprise per-user, MSDO GitHub Action is free. Don't quote specific numbers — defer to account team.

### "We have hundreds of Bicep files. Can this scale?"

Yes. MSDO scans all ARM/Bicep files in the repo. CodeQL-based IaC scanning (via the community extractor or the new AI-powered detections) also scales across the repo. The coding agent can be assigned issues per-repo. The path-specific instructions apply to all Bicep files automatically.

The harder scaling question is modularization: for a large existing codebase, you'd prioritize security remediation first (automated, scalable), then modularize incrementally by service area.

### "We use Terraform, not Bicep."

Switch to `demo/05-terraform-lens` if time permits. Otherwise: "The gates work the same way — MSDO includes Terrascan for Terraform scanning. The path-specific instructions pattern works for `.tf` files too. I can show you the Terraform version as a follow-up."

### "How does this connect to Defender for Cloud?"

The SARIF upload to GitHub's Security tab is one surface. For centralized visibility, connect the GitHub repo to Defender for Cloud via the DevOps connector. Findings appear in the Defender for Cloud recommendations blade alongside your runtime security posture. Point the security architect at the practitioner walkthrough for setup steps.

### "Can the agent handle our custom Bicep modules / AVM modules?"

Yes — the coding agent reads the `.github/instructions/bicep.instructions.md` file, which can include instructions to use AVM modules from the public registry. The awesome-copilot repo on GitHub has community-contributed custom agents specifically for Azure IaC with AVM.

### "What about drift detection?"

Honest answer: this demo covers the authoring and deployment pipeline. Drift detection (when someone changes infrastructure via the portal and the IaC doesn't match) is a valid and important follow-up topic. Tools like Azure Resource Graph queries, Terraform plan diffs against deployed state, and Azure Policy can address drift. It's a separate engagement.

---

## Things to never say

- "This replaces your platform engineering team" (opposite of the message)
- "Copilot writes perfect Bicep" (it doesn't — review still matters)
- "You don't need Checkov / tfsec / Trivy anymore" (defense in depth, don't position against existing tools)
- "The AI catches everything" (it doesn't, and the demo specifically shows what it misses)

## Things to absolutely say

- "Copilot doesn't just guard your IaC — it matures it." (The thesis)
- "Your IaC standards belong in a place the AI actually reads." (Standards-as-prompt)
- "Your reviewers shouldn't need to read Bicep to understand what this PR does to your infrastructure." (The what-if beat)
- "The inherited mess becomes production-ready — not just less broken." (The before/after)

---

## After the demo

If engaged: share the public repo link and offer to schedule a walkthrough with their platform team on setting up MSDO + Copilot for their IaC repos.

If they want Terraform depth: schedule a follow-up focused on the Terraform lens branch.

If the security architect wants more: share the Defender for Cloud DevOps connector setup from the practitioner walkthrough.
