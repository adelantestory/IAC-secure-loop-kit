# IaC Secure Loop — Overview

A short introduction to read before the demo or as a standalone reference. Pairs with the `iac-secure-loop-demo` repository.

## The problem

Every platform team has inherited infrastructure code that works but was never reviewed for security, isn't structured for scale, and deploys through a pipeline with no gates. The team knows it's a problem. It sits on a backlog. Nobody prioritizes it because the remediation and modernization work is tedious and time-consuming.

## What this demo shows

A monolithic Bicep file defining Azure infrastructure (App Service, SQL Database, Key Vault, VNet, NSG) gets pointed at by GitHub Copilot and GitHub Advanced Security. The demo walks through two things:

**First, the security gates.** Six planted misconfigurations — hardcoded secrets, overly permissive firewalls, disabled data protection, open management ports, missing HTTPS enforcement, no observability — are caught by push protection, Microsoft Security DevOps IaC scanning, and Copilot code review. Four are blocked mechanically. Two are flagged for human decision.

**Second, the maturity improvements.** Copilot coding agent refactors the monolith into a modular Bicep structure with proper parameters, resource tags, diagnostic settings, and a five-stage deployment pipeline. The IaC goes from inherited mess to production-ready.

## The thesis

Copilot doesn't just guard your IaC — it matures it. The gates catch what's wrong. Copilot transforms what works into what's production-ready.

## How to use the demo

Fork the repo. Enable GHAS and MSDO scanning. Push the `demo/01-copilot-audit` branch as a PR and watch the gates fire. Compare `main` (the inherited mess) to `demo/03-hardened` (the production-ready end state) for the full transformation.
