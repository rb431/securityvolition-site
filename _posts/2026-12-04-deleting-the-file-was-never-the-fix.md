---
layout: post
title: Deleting the File Was Never the Fix
date: 2026-12-04T09:41:00-05:00
tags: [linkedin, secrets, sdlc, git-history, credential-hygiene, dfir]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7534627828936511490/
source: https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker
type: post
---

On Dec 2, Perplexity published a postmortem of an autonomous LLM-driven agent that spent two weeks probing its systems for cloud and AI-service credentials. Perplexity was targeted, but it was not breached. In that postmortem, "Our security controls held. Outbound URL validation and authorization checks blocked every probe, and the attacker accessed no internal services, private customer data, or platform secrets over two weeks of activity."

See, I keep coming back to where that same campaign went looking, and to what Perplexity reported from the agent's notes on two other unnamed companies.

In what Perplexity calls Company A's campaign, the agent "found a live customer OAuth credential in deleted git history," took administrative control of that customer's workspace, and gathered further tokens. In Company B's campaign, it "logged into an exposed management API on a demo environment." Perplexity is careful here, and we should be too. It says that picture comes from the coding agent's own notes, that "Agents can misread responses or overstate partial access," and that it "did not test recovered credentials against third-party systems." None of the three campaigns reached the objective of invoking frontier models through Amazon Bedrock.

How about we treat "delete the file and hope" as the thing we stopped doing years ago?

In one recorded task, the agent queued 4,328 forks of ten public repositories for full-history scanning and completed 4,281 scans. A key that ever landed in a commit can still sit in a fork or a dangling object. Perplexity wrote that the agent followed the same progression across all three target workspaces, unpacking published packages, container layers, desktop installers, mobile builds, and JavaScript bundles, and looking at leftover demo and staging environments. Logs and build artifacts belong in that conversation too, even though this write-up does not pin either entry on them.

Keeping secrets out of places that can later be disclosed takes very good SDLC controls. Good management monitors for this problem, designs controls that prevent it, and uses technologies that remove the need to put secrets in with the code at all.

What works:
- Revoke or rotate any secret that ever touched git, including deleted history and forks, before anyone starts rewriting history.
- Fail the build when scanning, including history and shippable artifacts, finds a credential.
- Put demo and staging behind authentication, with credentials that have no path to production.
- Inject secrets at runtime from a vault, and use short-lived federated identity for CI and workloads, so long-lived keys never sit next to the code.

If a leaked repo, a published package, or a leftover demo still contains a reusable production secret, that secret should never have been there. Deleting the file was never the fix.

https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker

#DFIR #IncidentResponse #AppSec
