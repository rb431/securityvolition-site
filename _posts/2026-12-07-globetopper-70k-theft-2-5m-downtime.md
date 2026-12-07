---
layout: post
title: "GlobeTopper: $70K Theft, $2.5M Downtime"
date: 2026-12-07T13:11:00-05:00
tags: [incident-response, api-security, business-continuity]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7535767921046822912/
source: https://www.bleepingcomputer.com/news/security/globetopper-loses-25-million-after-hackers-steal-70k-in-gift-cards/
type: post
---

The theft was $70,000. The estimated lost revenue was $2.5 million.

Those numbers come from iQSTEL's SEC filing about its GlobeTopper unit, a B2B gift card platform. An intruder got hold of API credentials and integration keys belonging to some of its business customers, and about $70k in gift cards got redeemed. GlobeTopper took the platform and affected servers offline on Oct 23, rebuilt on AWS, and started restoring commercial operations in stages on Nov 1.

I am not second-guessing the shutdown. With unauthorized activity still showing up the day after detection, pulling the plug can be the right call. But do the math on where the loss landed. Almost all of it was time offline.

That is the conversation I want you to have before the bad day(TM). If your customers integrate through API keys, how fast can you kill and reissue them without taking the whole platform down with them?

Done right, that is:
- Keys scoped per customer, with IP allowlists and velocity or spend limits, so one stolen key has a ceiling
- Bulk revoke and reissue that you have tested, with the customer notice already written
- Per-key telemetry good enough to flag a redemption pattern that does not fit

GlobeTopper says it reissued keys with extra access restrictions. Would it not have been better to have those in place before they needed them?

https://www.bleepingcomputer.com/news/security/globetopper-loses-25-million-after-hackers-steal-70k-in-gift-cards/

#IncidentResponse #CyberResilience
