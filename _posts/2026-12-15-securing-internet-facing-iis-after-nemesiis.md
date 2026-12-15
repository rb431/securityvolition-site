---
layout: post
title: Securing Internet-Facing IIS After NemesIIS
date: 2026-12-15T09:47:00-05:00
tags: [iis, aspnet, nemesiis, cve-2026-142748, hardening, patching, dfir]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7538615605499985921/
source: https://www.rapid7.com/blog/post/etr-nemesiis-cve-2026-142748-critical-unauthenticated-remote-code-execution-in-microsoft-net-framework
type: post
---

On Dec 8, Microsoft shipped fixes for CVE-2026-142748, nicknamed NemesIIS: a critical (CVSS 9.8) unauthenticated code injection flaw in the ASP.NET runtime compilation pipeline on .NET Framework. Within a day, GreyNoise reported exploitation in the wild. How fast can you say which of your internet-facing IIS servers this touches?

What the sources say

Rapid7's analysis (vendor research) lists .NET Framework 3.5 through 4.8.1 on Windows Server 2016, 2019, 2022 and 2025. SecurityWeek's report (news) quotes Microsoft's advisory: "Successful exploitation could allow the attacker to execute code with the permissions of the affected web application". It also relays Searchlight Cyber's finding that "a fresh Windows installation with IIS and ASP.NET enabled and the default website configuration unchanged" was affected. Rapid7 notes the application must use ASP.NET runtime compilation. OpenAI says the same shared code gives unauthenticated remote code execution on Exchange.

watchTowr's honeypot telemetry captured exploitation, VulnCheck published proof of concept material, and CISA added CVE-2026-142748 to its KEV catalog on Dec 9.

Here's what I think.

I think the patch is the easy part. Attackers on the internet seem to inventory IIS servers faster than the teams that pay for them. watchTowr's Jake Knott said: "For many organizations, the hardest part of patching and remediation will be finding every server it applies to and relying on third-party applications to patch."

What I would want to see:
- An inventory of every internet-facing IIS server with its .NET Framework build, checked against the fixed build for its branch, such as 4.8.4813.0 for 4.8 (Rapid7's table). Third party ASP.NET products get a question to the vendor.
- An emergency patch path that includes the restart. Microsoft advises restarting, and Rapid7 recommends patching outside normal cycles. Nothing says "emergency patch" quite like waiting three weeks for a Sunday reboot window.
- Interim cover while a restart waits. Microsoft published Azure WAF custom rules, which Rapid7 calls supplementary protection.
- Least privilege for app pools. The code runs with the permissions of the web application, so give each pool its own ApplicationPoolIdentity (the Microsoft Learn default) and grant file access to that identity only.
- Log review for the exposed window. watchTowr suggests searching web server and WAF logs for request paths with crafted characters, such as encoded quotation marks or line separators.

Microsoft Learn documents IIS request filtering and removeServerHeader, though no source I read says they stop this flaw.

Today, build one list: each internet-facing IIS server with its .NET Framework build and the date it restarted after patching. Any server missing that date gets investigated first.

https://www.rapid7.com/blog/post/etr-nemesiis-cve-2026-142748-critical-unauthenticated-remote-code-execution-in-microsoft-net-framework

#DFIR #IIS #PatchManagement
