---
layout: post
title: It Is Past Time to Audit the Code You Already Shipped
date: 2026-12-16T08:19:00-05:00
tags: []
linkedin_url: https://www.linkedin.com/pulse/past-time-audit-code-you-already-shipped-richard-brackett-fqmie/
type: article
---

It is past time for major software vendors such as Broadcom, which owns VMware, and SAP to put real resources into auditing the code they have already shipped, using the latest frontier models. They should suspend new feature development until they have found the exploitable flaws already sitting in that code.

This week made the case again.

On Dec 15, CISA added CVE-2026-123903 to its Known Exploited Vulnerabilities catalog. The flaw is an improper authentication bug in VMware vCenter Server, in the VMware Directory Service. Broadcom disclosed it on Nov 24 and rated it 9.8. CISA says an unauthenticated remote attacker with network access can bypass authentication and perform privileged directory operations, including creating an administrator account and reading sensitive vCenter SSO information. (Guys, guys, can we have a month or two without an authentication bypass???? Pretty please?? You are the ransomware actors best friend right now...)

The Register reported Hive Pro's finding that an AI-assisted attacker used the bug against an internet-facing vCenter in Japan, five days after the fix shipped. The appliance had not been patched. The attacker created a directory user that looked like a service account, added it to the administrators group, and within 69 seconds dumped more than 1,500 SSO directory entries. Those entries included certificates, identity provider settings, and license keys. The attacker also stole the Security Token Service SAML signing private key. An account planted before the patch still works after it.

The same week, SecurityWeek reported that Onapsis saw automated exploitation of CVE-2026-120017 in SAP NetWeaver. SAP rated the flaw 10.0 and patched it on its November patch day, Nov 10. The bug is a missing verification of the signature on an incoming SAML assertion. An attacker with no credentials needs network access to the assertion consumer service, or to another service with SAML enabled, and the name of an existing user. Forged responses in the activity Onapsis saw were unsigned and named privileged accounts such as DDIC and SAP*. Onapsis reported the exploitation attempts. It did not report successful logons. Many of these systems are reachable from the internet because Fiori front ends are often exposed.

A directory that leaves a claimed administrator identity on the connection after a failed bind. A service provider that does not check the signature on the assertion it trusts. How about we stop calling each of these a one-off patch story?

My position is that the vendors are past due. Attackers are already using AI to turn published research into working tools. Hive Pro said the vCenter attacker took a public proof of concept and turned a read-only proof into a persistent attack tool, stripping out the safety checks. The people who build the software should be using the same class of tools, the latest frontier models, to hunt the exploitable flaws already in the code. Shipping the next feature while those flaws are still there puts the cost on the customer.

A feature freeze will be unpopular. Customers ask for features, and roadmaps sell renewals. I understand that. I also understand what happens after an authentication bypass on vCenter or SAP NetWeaver. The responders, the customers, and the insurers pay for the bug. The vendor ships a patch and moves on.

I am not claiming a model audit finds every bug. No review does, and a vendor that promised zero remaining flaws would be selling a fantasy. The ask is narrower and harder to dodge. Treat the exploitable flaws already in the product as the work that comes before the next feature. Put the best available review tools, and the engineers who can judge what those tools find, on that work. Keep new feature development stopped until that pass is done.

What we need to see:

- A public commitment from the major vendors to pause new features on the products attackers keep walking through, including management planes, identity services, and internet-facing business systems.
- Model-assisted review aimed at authentication, authorization, and signature checks, with engineers who can throw out a false finding and chase a real one.
- A record customers can read: what was reviewed, what was fixed, and what is still open.

Customers cannot wait for that change in priority.

In practice, that means:

- Patch vCenter to 9.1.2, 9.0.2.0300, or 8.0 U3m, and keep vCenter off the public internet.
- After patching, review the vCenter administrators for accounts you did not create. If the system was exposed, rotate the STS signing certificate and the credentials an intruder could have taken.
- Apply SAP's November fix for CVE-2026-120017. If you do not use SAML, make sure those endpoints are not exposed. Review SAML activity and privileged logons, including DDIC and SAP*, for signs of a forged logon.

Managers, ask your vendors one question at the next renewal: how much engineering this year went into finding exploitable flaws already in the product, and how much went into the next feature?

If you want to keep your investigation skills sharp, come work a few challenges on the DFIR CTF Board: https://ctf.securityvolition.com

Sources

The Register, Dec 15, 2026: https://www.theregister.com/security/2026/12/15/critical-vmware-vcenter-auth-bypass-bug-exploited-to-hijack-sso-directory-and-steal-secrets/5316858

CISA, Dec 15, 2026: https://www.cisa.gov/news-events/alerts/2026/12/15/cisa-adds-two-known-exploited-vulnerabilities-catalog

SecurityWeek, Dec 16, 2026: https://www.securityweek.com/max-severity-sap-netweaver-vulnerability-exploited-in-attacks/
