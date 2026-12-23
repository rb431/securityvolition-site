---
layout: post
title: "Your Vendor Took Its Cloud Offline. Did You Check Your Entra ID?"
date: 2026-12-23T08:43:00-05:00
tags: []
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7541498602192359424/
source: https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/
type: post
---

Ivanti suspended all of its IT Service Management cloud environments on Monday, Dec 21, after an AI-powered cyberattack spread beyond its Washington data center region, BleepingComputer reported on Dec 22. Ivanti said the attackers used AI tools like the ARTEX penetration testing framework.

The shutdown made headlines. The stolen credentials deserve more attention.

Ivanti customers reported that threat actors used stolen client secrets to authenticate to Microsoft Entra ID tenants, search mailboxes, and establish persistence. Microsoft tracks this campaign as Storm-3429. Microsoft said the activity involved "unauthorized access and use of application credentials used to access Microsoft Graph, conduct reconnaissance, search mailboxes, and establish persistent access."

Your vendor can pull the plug on its own cloud. The app credentials it left in your tenant keep working on their own schedule.

The risk here is that a SaaS integration often holds a service principal in your Entra ID tenant. If that app has broad Graph permissions and a long-lived secret, the blast radius reaches your identity plane. Waiting for vendor restoration leaves stolen credentials active.

Done right, that is:
- Scope every third-party service principal to the Graph permissions it needs.
- Replace static client secrets with short-lived certificates or workload identity federation.
- Apply Conditional Access for workload identities to limit sign-ins by location or risk.
- Alert on unusual Graph mailbox searches and new app consent.

https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/

#DFIR #IdentitySecurity #CloudSecurity
