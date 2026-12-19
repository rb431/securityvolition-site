---
layout: post
title: When Microsoft Vouches for the Phish
date: 2026-12-19T08:52:01-05:00
tags: [softseal, microsoft-365, email-authentication, arc, phishing-resistant-mfa, dfir]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7540051315666776064/
type: post
---

Guardio Labs found attackers sending phishing email from the real addresses of 101 brands, like GitHub and UBS. Every message passed SPF and DMARC. Guardio named the technique SoftSeal, and Help Net Security covered it on Dec 15. The evidence: Guardio's analysis of collected phishing samples.

How did forged mail earn a genuine Microsoft seal? Attackers opened a free Microsoft 365 tenant and linked their own server through an inbound connector. A spoofed Received header carried an IP address from the brand's SPF record, and Enhanced Filtering for Connectors marked the mail spf=pass. Guardio researcher Shaked Biner wrote: "Microsoft cryptographically signed that fake spf=pass verdict with its ARC seal." The seal was real. The verdict inside it came from the attacker.

Every impersonated brand had configured email authentication properly. How much weight should an IR team give a passing result?

Treat a green SPF or DMARC result as one signal. Judge a phishing ticket by what the user did and where the link led.

My reasoning: sign-in is the last line of defense. Put phishing-resistant MFA first: FIDO2 passkeys or certificate-based sign-in for every user, enforced through Conditional Access, with legacy authentication blocked. Even when a perfectly authenticated phish lands and the user clicks, replaying that credential through a proxy fails.

https://www.helpnetsecurity.com/2026/12/15/microsoft-365-softseal-spoofing-phishing/

#DFIR #EmailSecurity #IdentitySecurity
