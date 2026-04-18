# Private — Talking Points: Platform / DevOps Engineer

Primary audience for this demo. They're the ones who inherited the mess, they'll implement the gates, and they're evaluating whether this actually saves time or creates more work.

## What they care about

- Will this slow down my deployments?
- How much of the remediation can I automate vs. doing manually?
- Does this work with my existing tools (Checkov, tfsec, existing pipelines)?
- Can I template this for all my repos or do I have to configure each one?
- What's the operational burden — workflows to maintain, scanners to update?

## What they'll push back on

**"We already have Checkov / tfsec / Trivy."**

Don't fight it. The right answer: MSDO includes Terrascan alongside Template Analyzer. The value isn't replacing what you have — it's integrating findings into the PR workflow (blocking merge, appearing as code scanning alerts) and feeding into Defender for Cloud for centralized visibility. Most mature teams run multiple scanners. Defense in depth.

**"The coding agent won't understand our custom modules."**

Partially true. The agent reads `.github/instructions/bicep.instructions.md` and follows it, but it can't know your private module registry unless you give it context. Two mitigations: (1) the instructions file can reference module naming conventions and registry URLs, (2) MCP servers can give the agent access to your internal module catalog. For the demo, Azure Verified Modules from the public registry are the reference point.

**"Adding five pipeline stages will slow our deployments."**

Honest counter: lint and validate add under 30 seconds. MSDO IaC scan adds 1-3 minutes depending on repo size. What-if adds 30-60 seconds. The manual approval gate is the only real "slowdown" — and it's the one they usually already want for production deployments. Net: 2-4 minutes added to PR pipeline time, most of it running in parallel.

**"We have 200 repos. How do I scale this?"**

Three patterns: (1) GitHub repo templates — create a template repo with the pipeline, instructions files, and CODEOWNERS pre-configured; new repos inherit everything. (2) Organization-level Copilot policies — enable code review, set agent permissions, configure MCP allowlists at the org level. (3) GitHub Security Campaigns — bulk-enable security features and drive remediation across repos.

## What in the demo to point at

When they ask about pipeline speed: show the hardened pipeline YAML. Point out that lint/validate/scan/what-if are separate jobs that can partially parallelize.

When they ask about scaling: point at `.github/instructions/bicep.instructions.md`. Explain that this file goes into the org's repo template and every new repo gets the standards automatically.

When they ask about customization: point at `.github/copilot-instructions.md`. Show that it's just markdown — they can add any standard they want.

## The redirect question

> "What percentage of your infrastructure changes go through a PR with a what-if preview right now? And what percentage go straight to deploy?"

Gets them describing their current pipeline maturity, which gives you hooks to map the demo's five-stage pipeline to their specific gaps.

## What not to say

- "This replaces your existing IaC pipeline." (It supplements and hardens it.)
- Specific scan times without qualifying ("depends on repo size and runner type").
- "Copilot writes better Bicep than your team." (Inflammatory and not the point.)
