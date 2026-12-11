---
layout: post
title: The Mitigation Is Not the Patch
date: 2026-12-11T08:21:00-05:00
tags: [Exchange, OWA, CVE-2026-145693, incident response]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7537144411328282625/
type: post
---

On Dec 6, Microsoft disclosed CVE-2026-145693, an Exchange Server zero-day in Outlook Web Access (OWA) that attackers are already exploiting. A crafted email opened in OWA can run arbitrary JavaScript in the user's browser. No security update is out as of this posting. Exchange SE gets an automatic interim mitigation through the Exchange Emergency Mitigation Service (EEMS), or the EOMT script where EEMS is unavailable.

In its advisory, as BleepingComputer relayed it, Microsoft wrote: "This is an emergency mitigation, not a permanent security update." The mitigation does not protect OWA in Internet Explorer or Edge IE mode. Exchange 2016 and 2019 are out of support and will not be patched. CISA added the flaw to KEV on Dec 7 and gave federal agencies until Thursday, Dec 10.

Did the mitigation actually apply on your servers? I think "EEMS will handle it" is an easy assumption.

The minimum here:
- Confirm EEMS is reaching Microsoft on every Mailbox server, or that EOMT ran on air-gapped ones.
- Block or retire IE mode access to OWA.
- Set a migration or isolation date for any exposed Exchange 2016 or 2019.
- Review OWA and IIS logs and mailbox rule changes since early December.
- Name an owner to check again when the real patch ships.

That is verified handling of emergency mitigations on internet-facing mail servers.

https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/

#DFIR #Exchange #VulnerabilityManagement
