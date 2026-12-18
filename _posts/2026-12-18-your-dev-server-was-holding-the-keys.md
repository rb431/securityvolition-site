---
layout: post
title: Your Dev Server Was Holding the Keys
date: 2026-12-18T11:37:01-05:00
tags: [vite, cve-2026-140097, dev-server, credentials, ai-tooling, dfir]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7539730452035592192/
source: https://www.helpnetsecurity.com/2026/12/15/cve-2026-140097-vite-dev-server-vulnerability-exploited/
type: post
---

Lupovis says the first implant family exploiting CVE-2026-140097 in Vite development servers "has been on our sensors since 15 November," per Help Net Security on Dec 15. CISA added the flaw to its KEV catalog on Dec 11. The evidence is in the sensor and honeypot telemetry.

The flaw lets an unauthenticated attacker run code on a Vite dev server exposed to the network. An exposed dev server was meant to be a convenience. Heh, heh the attackers found it convenient too.

What did they take? VulnCheck's Patrick Garrity said, "Lots of the activity targets credentials for AI and infrastructure access: OpenAI, Anthropic and Gemini keys, Claude and Codex credential files, AWS, GCP, Kubernetes, and GitHub tokens."

See, the dev server is cheap. The keys it can read are worth far more. Upgrading Vite closes the hole, but it leaves every copied key valid.

My position: if a Vite dev server was reachable from the internet, treat every secret it could read as burned.

In practice, that means:
- Give developer and AI-agent tooling short-lived, scoped credentials, such as SSO-brokered or OIDC-federated tokens, and keep long-lived API keys out of .env files.
- Rotate every secret on any dev server that was exposed, and bind dev servers to localhost.

Stolen tokens expire in hours and stay bound to a narrow scope, so a harvested .env file yields little.

https://www.helpnetsecurity.com/2026/12/15/cve-2026-140097-vite-dev-server-vulnerability-exploited/

#DFIR #DevSecOps #CredentialSecurity
