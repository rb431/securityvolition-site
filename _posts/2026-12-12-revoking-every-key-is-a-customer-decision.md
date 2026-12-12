---
layout: post
title: Revoking Every Key Is a Customer Decision
date: 2026-12-12T09:34:00-05:00
tags: [dfir, incident-response, third-party-risk]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7537525170236723202/
type: post
---

On Nov 30, Fortra took the Cobalt Strike download server offline and revoked all Cobalt Strike license keys after what it described as an "AI-driven cybersecurity event." It also disabled external-facing services for Cobalt Strike, Brand Protection, Suspicious Email Analysis, and Cloud Email Protection.

In a statement reported by BleepingComputer, Fortra said: "At this time, there is no evidence of customer information being compromised." Fortra is working to release Cobalt Strike 4.13.1 and to issue new licenses to all customers by the end of the week, and it told customers: "If you are running an engagement with 4.13, your installation will keep working until your 4.13 license expires."

When a security vendor is the one hit, containment decisions land directly on customers. Revoking every key is a reasonable call, and the lesson I take from Fortra is to plan the customer path ahead of time.

Be prepared:
- Know which customer-facing services can be shut off on their own.
- Test a bulk process to revoke and reissue customer licenses or keys.
- Keep customer notice templates ready that cover what is affected, what still works, and when the next update comes.
- Put a customer success or support owner on the IR bridge.

Have a runbook ready for vendor-side incidents that affect customers, pairing bulk revoke-and-reissue with a pre-approved customer notice.

https://www.bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack/

#DFIR #IncidentResponse #ThirdPartyRisk
