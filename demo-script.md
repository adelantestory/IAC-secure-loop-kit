# Private — Demo Script: IaC Secure Loop

**Audience:** Professional Services customers. Primary persona: platform/DevOps engineers. Secondary: security architects.

**Duration:** 20 minutes (15 demo + 5 Q&A). Stretch to 30 with CLI beats. Compress to 12 by skipping Beat 4 enhancement section.

**Demo model:** Hybrid. Push protection fires live on a throwaway branch. MSDO scan results and Copilot code review are pre-baked on a real PR opened 30 minutes before the call. The customer sees a real push get blocked and a real PR with real findings — nothing simulated.

---

## Pre-call setup — 30 minutes before the call

This is load-bearing. If the PR isn't open and workflows haven't completed, the demo falls apart. Do not skip steps.

### Step 1: Ensure main branch is clean

```bash
cd /path/to/iac-secure-loop-demo
git checkout main
git pull origin main
./scripts/reset.sh --local
```

### Step 2: Prepare the throwaway push-protection branch

This branch exists only for the live push-protection demo. It contains a hardcoded secret that will trigger push protection when you attempt to push it during the call.

```bash
git checkout -b demo/push-protection-test
```

Create a temporary file with a secret pattern:

```bash
cat > infra/bicep/temp-config.bicep << 'EOF'
// Temporary config — testing connection to metrics service
var metricsApiKey = 'ghp_9c7fDEMOa1e3bSECRETf5e8c9d0a1b2c3d4e5f6'
var storageConnectionString = 'DefaultEndpointsProtocol=https;AccountName=stadminportalprod;AccountKey=dGhpcyBpcyBhIGZha2Ugc3RvcmFnZSBhY2NvdW50IGtleSBmb3IgZGVtbyBwdXJwb3Nlcw==;EndpointSuffix=core.windows.net'
EOF
```

Stage and commit locally (do NOT push yet — that happens live during the demo):

```bash
git add infra/bicep/temp-config.bicep
git commit -m "feat: add metrics service configuration"
```

Switch back to main. Leave the throwaway branch committed locally:

```bash
git checkout main
```

### Step 3: Open the real PR with pre-baked results

Push the clean remediation branch (secrets already fixed in this branch):

```bash
git checkout demo/01-copilot-audit
git push -u origin demo/01-copilot-audit
```

Open a PR in the browser:

```bash
gh pr create --base main --head demo/01-copilot-audit --title "Audit and remediate inherited IaC" --body "Resolves #1 — security remediation of inherited admin portal infrastructure. See the seeded issue for full context."
```

### Step 4: Wait for workflows and review (5-10 minutes)

Open the PR in the browser. Verify:

- [ ] MSDO IaC scan workflow has triggered and is running (check the Checks tab on the PR)
- [ ] Copilot code review has been requested or is posting comments

While waiting, prep the rest of the call setup.

### Step 5: Verify pre-baked results are ready

Once workflows complete, confirm in the browser:

- [ ] **Security tab** shows SARIF findings from Template Analyzer (SQL firewall, Key Vault soft-delete, NSG SSH, Key Vault network ACLs)
- [ ] **PR Checks tab** shows the MSDO scan result (pass or fail depending on configuration)
- [ ] **PR conversation** has Copilot code review comments (monolithic structure, missing diagnostics, HTTPS/FTP, missing tags, hardcoded parameters)

If Copilot code review hasn't posted yet, manually request it: on the PR page, click the reviewers gear icon and add "Copilot" as a reviewer.

If any of these aren't ready after 10 minutes, fall back to narrating from `GATES-CATCH.md` on Tab 3 for those specific gates. The push-protection live moment still works regardless.

### Step 6: Set up VS Code and browser

```bash
git checkout main
code .
```

In VS Code:
- Open `infra/bicep/main.bicep` in the editor
- Open the integrated terminal (`` Ctrl+` ``)

In the browser, arrange these tabs:
- **Tab 1:** GitHub repo on `main` branch
- **Tab 2:** Seeded issue #1 ("Audit and remediate inherited IaC")
- **Tab 3:** The PR you just opened (this is your primary demo surface for gates 2-5)
- **Tab 4:** GitHub repo Security tab (for showing SARIF results)
- **Tab 5 (fallback):** `GATES-CATCH.md` on `demo/02-gates-catch` branch — only use if pre-baked results didn't complete

**Pre-flight check:**
- [ ] VS Code shows `main.bicep` on `main` branch
- [ ] Terminal is at repo root on `main` branch
- [ ] Throwaway branch `demo/push-protection-test` exists locally (verify: `git branch --list demo/push*`)
- [ ] PR is open in Tab 3 with MSDO results and Copilot review comments visible
- [ ] Screen sharing is ready but NOT started yet

---

## Opening — frame the problem (90 seconds)

**⬜ ACTION:** Don't share screen yet. Speak directly to camera/room.

> "Every platform team I talk to has the same problem. They inherited infrastructure from a previous team — or from themselves six months ago — and it works, but nobody's confident it's secure, it's not structured for scale, and the pipeline is push-to-deploy with no gates. I want to show you what happens when you point Copilot and GHAS at that problem."

**⬜ ACTION:** Start screen sharing. Switch to VS Code with `main.bicep` visible.

---

## Beat 1 — Show the inherited mess (2 minutes)

**⬜ ACTION:** In VS Code, `infra/bicep/main.bicep` should be open. Scroll slowly from the top.

> "Here's what was inherited. One Bicep file, 180 lines, everything inline. No modules, no parameters worth mentioning, no tags, no diagnostic settings. It deploys. Resources exist in Azure. The app runs."

**⬜ ACTION:** Pause scrolling. Let the monolith sit on screen.

> "How many of you have something like this in your environment right now?"

*Let them respond.*

**⬜ ACTION:** Press `Ctrl+G`, type `103`, Enter. Jumps to the SQL firewall rule.

> "This firewall rule allows connections from every IP address on the internet to the SQL database. The comment says 'it wouldn't connect otherwise.'"

**⬜ ACTION:** Press `Ctrl+G`, type `119`, Enter. Jumps to Key Vault.

> "Key Vault with soft-delete disabled. Network ACLs set to Allow from everywhere."

**⬜ ACTION:** Press `Ctrl+G`, type `75`, Enter. Jumps to NSG SSH rule.

> "SSH open from any source. Temporarily added for troubleshooting. Never removed."

**Common interruption: "We use Terraform, not Bicep."**
> "I'll show you the Terraform version at the end — same infrastructure, same misconfigurations, same gates catch it."

---

## Beat 2 — Show the copilot-instructions and path-specific instructions (90 seconds)

**⬜ ACTION:** In VS Code Explorer sidebar, click `.github/copilot-instructions.md` to open it.

> "Before we run anything, I want to show you what guides the AI when it works on this repo."

**⬜ ACTION:** Scroll to the "Standards" section. Pause. Then scroll to "Things to never do." Pause.

> "Notice the explicit rules: 'Never set sourceAddressPrefix to star on management ports. Never disable Key Vault soft-delete. Never set SQL firewall to 0.0.0.0.' When a coding agent is assigned an issue on this repo, it reads these rules before writing a single line."

**⬜ ACTION:** In VS Code Explorer, click `.github/instructions/bicep.instructions.md` to open it.

> "This second file is path-specific — it activates only when Copilot works on `.bicep` files. Module structure, parameter conventions, AVM preferences, diagnostic settings pattern."

**⬜ ACTION:** Scroll to the "Azure Verified Modules" section. Pause.

> "Your IaC standards belong in a place the AI actually reads. Not a wiki nobody checks. Not a Confluence page from 2023. A file in the repo, version-controlled, reviewed through PRs."

---

## Beat 3 — The gates (8 minutes)

### Gate 1 — Push protection — LIVE (90 seconds)

This is the live moment. The customer watches a real push get blocked in real time.

**⬜ ACTION:** Click into VS Code's integrated terminal. Make sure it's large enough to read.

> "Let me show you what happens when someone tries to push code with a hardcoded secret. I have a branch here with a Bicep file that contains a storage account key."

**⬜ ACTION:** Type in the terminal:
```bash
git checkout demo/push-protection-test
```

**⬜ ACTION:** Show the offending file so they see the secret before the push:
```bash
cat infra/bicep/temp-config.bicep
```

> "There's the storage account key and what looks like a GitHub personal access token. Let's push this."

**⬜ ACTION:** Type in the terminal:
```bash
git push origin demo/push-protection-test
```

**⬜ ACTION:** Push protection fires. The terminal shows the rejection with `GH009: Secret detected`. Let the error message sit on screen for 3-5 seconds.

> "Blocked. The commit never landed in repo history. No revocation scramble. No force-push to clean up. The secret pattern was detected at the pre-receive hook — before the branch even exists on the remote."

> "IaC files are where secrets hide most. Platform engineers pasting connection strings into Bicep don't always have the same IDE guardrails. This gate catches that."

**⬜ ACTION:** Clean up the throwaway branch:
```bash
git checkout main
git branch -D demo/push-protection-test
```

### Gate 2 — MSDO IaC scan — PRE-BAKED (2-3 minutes)

**⬜ ACTION:** Switch to browser. Click **Tab 3** (the real PR you opened before the call).

> "Now let me show you what happens on the PR itself. Before the call, I opened a PR from our remediation branch. The MSDO workflow ran automatically."

**⬜ ACTION:** Click the **Checks** tab on the PR. Show the Security Scan workflow result.

> "Microsoft Security DevOps ran Template Analyzer on the Bicep files. Let me show you what it found."

**⬜ ACTION:** Click on the Security Scan check to expand the details. If findings are inline on the PR, scroll to show them. If they're in the Security tab, switch to **Tab 4**.

**⬜ ACTION:** Walk each finding:

1. Point to the SQL firewall finding → "High severity — firewall allows all traffic"
2. Point to the Key Vault soft-delete finding → "High — soft-delete disabled"
3. Point to the NSG SSH finding → "High — SSH from any source"
4. Point to the Key Vault network ACLs finding → "Medium — default-allow"

> "Template Analyzer understands ARM and Bicep semantics. These aren't regex matches — it knows what a firewall rule of 0.0.0.0 to 255.255.255.255 means in the context of a SQL Server."

> "These results are in the Security tab as SARIF. For customers using Defender for Cloud, the same findings surface in the Defender for DevOps blade. One dashboard across all your repos."

**Common interruption: "We already use Checkov / tfsec / Trivy."**
> "Good — keep using those. MSDO includes Terrascan alongside Template Analyzer. The value isn't replacing your tools — it's putting findings on the PR, blocking the merge, and feeding into Defender for Cloud. Defense in depth."

**Common interruption: "Does Autofix work for IaC findings?"**
> "For findings from GitHub Code Security's newer AI-powered detections — which include Terraform as of Q2 2026 — Autofix generates inline fix suggestions. For Template Analyzer findings via MSDO, the SARIF includes remediation guidance but Autofix may not generate a one-click commit yet. I want to be honest about that boundary."

### Gate 3 — Copilot code review — PRE-BAKED (2 minutes)

**⬜ ACTION:** Stay on the PR in the browser. Click the **Conversation** tab (or **Files changed** if review comments are inline).

> "Copilot code review also ran on this PR. It catches things the security scanner doesn't — not vulnerabilities, but production-readiness gaps."

**⬜ ACTION:** Scroll to the Copilot review comments. Walk each one:

1. Point to the monolithic-structure comment → "Consider modularizing"
2. Point to the missing-diagnostics comment → "No diagnostic settings on any resource"
3. Point to the HTTPS/FTP comment → "httpsOnly is false, FTP is enabled"
4. Point to the missing-tags comment → "No resource tags"
5. Point to the hardcoded-parameters comment → "Values should be extracted into parameters"

> "This is where the demo shifts. The first two gates catch security bugs. This gate catches design gaps. 'Your IaC works but it's not production-ready, and here's specifically why.' That's the bridge to the next section."

**If Copilot review comments aren't visible** (didn't post in time): fall back to narrating from `GATES-CATCH.md` on Tab 5. Say honestly: "Copilot code review sometimes takes a few minutes to post. Let me show you what it typically produces." This is not a failure — it demonstrates that the review is asynchronous, same as in real usage.

### Gate 4 — Pipeline validation / what-if (60 seconds)

**⬜ ACTION:** Stay on the PR. Click back to **Checks** tab. If a what-if step ran in the pipeline, click to expand it and show the output.

> "The hardened pipeline also runs a what-if preview — it shows the actual infrastructure changes in human-readable form. Your reviewers see 'SQL firewall rule removed, Key Vault soft-delete enabled, four diagnostic settings created' — not Bicep syntax."

If the what-if didn't actually run (requires real Azure credentials): narrate from `GATES-CATCH.md` Gate 4. Say: "In a production setup, the what-if step runs against your Azure subscription and shows the exact changes. Here's what that output looks like."

### Gate 5 — Branch protection (30 seconds)

**⬜ ACTION:** Scroll to the bottom of the PR where the merge button is.

> "The merge button status tells the story. Required checks, required CODEOWNER approval. The PR cannot merge until the security scan is clean and a human approves."

> "The agent cannot merge its own PR. The loop has done its job."

---

## Beat 4 — The enhancement story (5 minutes)

**⬜ ACTION:** Switch to VS Code.

> "The security issues are caught. But the IaC is still a monolith with no tests, no tags, and no observability. This is where Copilot goes beyond guarding and starts *maturing* the IaC."

**⬜ ACTION:** In the integrated terminal:
```bash
git checkout demo/03-hardened
```

**⬜ ACTION:** In VS Code Explorer, expand `infra/bicep/`. Show the module tree:

```
infra/bicep/
├── main.bicep
├── parameters/
│   └── prod.bicepparam.json
└── modules/
    ├── database.bicep
    ├── keyvault.bicep
    ├── monitoring.bicep
    ├── network.bicep
    └── webapp.bicep
```

> "The coding agent refactored the monolith into a module tree. One orchestrator calling five modules."

**⬜ ACTION:** Click `main.bicep` (hardened version). Scroll slowly.

> "The orchestrator is 70 lines. Typed parameters with description decorators. Module calls with explicit parameter passing."

**⬜ ACTION:** Click `modules/network.bicep`. Scroll to show:
- The comment where SSH rule was removed
- `tags: tags` on the NSG resource
- The `nsgDiag` diagnostic settings resource

> "SSH rule gone, tags on every resource, diagnostic settings. This is what the Bicep instructions file told Copilot to produce."

**⬜ ACTION:** Click `modules/keyvault.bicep`. Show `enableSoftDelete: true`, `enablePurgeProtection: true`, `networkAcls.defaultAction: 'Deny'`.

> "Key Vault — hardened. Compare this to what we saw on main."

### Live IDE moment — Copilot Chat (90 seconds)

**⬜ ACTION:** Open `main.bicep` from the hardened branch in VS Code.

**⬜ ACTION:** Open Copilot Chat: press `Ctrl+Shift+I` (or click the Copilot icon in the sidebar).

**⬜ ACTION:** Type this prompt:
```
Add a @description decorator to each output in this file explaining what it provides and who would use it
```

**⬜ ACTION:** Press Enter. Wait 5-15 seconds for the suggestion.

> "Copilot reads the file, sees the three outputs, and generates description decorators. Fifteen-second task."

**⬜ ACTION:** If good: "I'd review and apply this." If slightly off: "Notice it got [thing] slightly different — I'd edit that. The value is in the 90% that's right."

**⬜ ACTION:** Don't commit. Dismiss the suggestion.

### Pipeline comparison

**⬜ ACTION:** In VS Code Explorer, open `.github/workflows/infra-pipeline.yml` (on hardened branch).

> "The pipeline went from one stage to five."

**⬜ ACTION:** Scroll, pausing at each job:

1. `lint:` → "Syntax check"
2. `security-scan:` → "MSDO IaC scan with SARIF upload"
3. `what-if:` → "Infrastructure change preview"
4. `approve:` → "Manual approval gate"
5. `deploy:` → "Deploy only after all gates pass"

> "A human has to approve before anything touches Azure."

---

## Beat 5 — Close and pivot (60 seconds)

**⬜ ACTION:** Stop sharing screen. Look at camera/room.

> "That's the full arc. Inherited mess to production-ready. Six security problems caught by gates. Five maturity improvements made by Copilot. One monolithic file became a modular, parameterized, tagged, observable infrastructure codebase with a gated deployment pipeline."

> "The question I'd ask: of the six problems and five gaps we just walked through — how many exist in your IaC right now?"

*Stop talking. Let them answer.*

---

## Optional — Copilot CLI (add 5 minutes)

Only if the audience leans platform/DevOps and you have time.

**⬜ ACTION:** Switch to VS Code terminal.

### Explain a failed deployment

**⬜ ACTION:** Type:
```bash
gh copilot explain "InvalidTemplateDeployment - The template deployment is not valid: The value for parameter 'sqlAdminPassword' must be a secure string"
```

Press Enter. Wait 3-5 seconds.

> "Instead of Googling the error, ask Copilot in the terminal."

### Suggest az cli commands

**⬜ ACTION:** Type:
```bash
gh copilot suggest "show the firewall rules on SQL server sql-adminportal-prod in resource group rg-adminportal-prod"
```

Press Enter.

> "Describe what you want to know. Copilot translates to az cli."

---

## Optional — Terraform lens (add 3 minutes)

**⬜ ACTION:** In terminal:
```bash
git checkout demo/05-terraform-lens
```

**⬜ ACTION:** Open `infra/terraform/main.tf`. Scroll to the `azurerm_mssql_firewall_rule` resource.

> "Same Azure infrastructure. Same six misconfigurations. Terrascan catches them in Terraform. Same SARIF, same Security tab. The gates are language-agnostic."

**⬜ ACTION:** When done:
```bash
git checkout main
```

---

## Post-demo cleanup

```bash
git checkout main
./scripts/reset.sh --local
# Close the PR in the browser or via CLI:
gh pr close --delete-branch
# Delete the remote branch:
git push origin --delete demo/01-copilot-audit 2>/dev/null
```

---

## Expected interruptions

### "What does this cost?"
GHAS per-committer, Copilot Business/Enterprise per-user, MSDO GitHub Action is free. Defer to account team for numbers.

### "We have hundreds of Bicep files. Can this scale?"
Yes. MSDO scans all ARM/Bicep. Coding agent assignable per-repo. Path-specific instructions apply automatically. Prioritize security first, modularize incrementally.

### "How does this connect to Defender for Cloud?"
SARIF in Security tab + Defender for Cloud DevOps connector for centralized view. Offer to walk through setup as a follow-up.

### "Can the agent handle our AVM modules?"
Yes — agent reads `.github/instructions/bicep.instructions.md`. The awesome-copilot repo has community agents for Azure IaC with AVM.

### "What about drift detection?"
This demo covers authoring and deployment. Drift detection (Azure Policy, Terraform plan diffs, Resource Graph) is a valid follow-up engagement.

---

## Things to never say

- "This replaces your platform engineering team"
- "Copilot writes perfect Bicep"
- "You don't need Checkov / tfsec / Trivy anymore"
- "The AI catches everything"

## Things to absolutely say

- "Copilot doesn't just guard your IaC — it matures it."
- "Your IaC standards belong in a place the AI actually reads."
- "Your reviewers shouldn't need to read Bicep to understand what this PR does."
- "The inherited mess becomes production-ready — not just less broken."

---

## After the demo

If engaged: share the public repo link. Offer to schedule a walkthrough with their platform team.

If they want Terraform depth: schedule a follow-up on the Terraform lens branch.

If the security architect wants more: share Defender for Cloud DevOps connector details.
