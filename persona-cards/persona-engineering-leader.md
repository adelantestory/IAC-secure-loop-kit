# Private — Talking Points: Engineering Leader

Tertiary audience for this demo. They're evaluating ROI on the platform investment and whether the productivity story is real. Keep the framing short and outcome-oriented — they don't want a walkthrough of Bicep syntax.

## What they care about

- Does this reduce the time to production for infrastructure changes?
- Does this reduce the risk of security incidents from IaC misconfigurations?
- What's the adoption path — how disruptive is it to my current teams?
- What's the cost — tooling, licensing, and team time to implement?

## What they'll push back on

**"My platform team is already overloaded."**

Acknowledge it. The framing that works: this doesn't add work to the platform team — it automates the work they're already doing manually (security review, standards enforcement, modularization). The gates run automatically in the pipeline. The Copilot instructions file is a one-time setup per repo (or per org template). The ongoing cost is maintenance of the instructions file and pipeline, which is comparable to maintaining any CI/CD pipeline.

**"What's the actual time savings?"**

Be careful. Don't invent numbers. What you can say with confidence: the inherited-mess-to-production-ready transformation you just watched — modularization, security fixes, diagnostic settings, pipeline hardening — would take a platform engineer 2-4 days of focused work to do manually. The coding agent produced it in minutes with human review. The review is still the bottleneck, but the authoring time collapses.

## What in the demo to point at

Don't point at the demo. For engineering leaders, the summary table at the end of GATES-CATCH is the artifact: six problems caught, five improvements made, inherited mess → production-ready. That's the visual. Show it for 30 seconds and move to the conversation.

## The redirect question

> "If your team could take every inherited-mess IaC repo through a security audit and modernization pass in days instead of weeks, how many repos would you prioritize first?"

This gets them quantifying the backlog, which makes the ROI real and specific rather than abstract.

## The close

> "I'd recommend picking one repo — ideally one that's been on the 'we need to clean this up' list for a while — and running this loop on it as a proof of value. Two weeks, one repo. If the output doesn't justify the investment, we stop."
