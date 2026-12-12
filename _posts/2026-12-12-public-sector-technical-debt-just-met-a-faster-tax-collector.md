---
layout: post
title: Public-Sector Technical Debt Just Met a Faster Tax Collector
date: 2026-12-12T14:17:00-05:00
tags: [dfir, ai-security, technical-debt]
linkedin_url: https://www.linkedin.com/pulse/public-sector-technical-debt-just-met-faster-tax-richard-brackett-ijzde/
type: article
---

TL;DR: Attackers have hit unemployment systems in at least 17 states since Dec 4, and at least seven states took their portals offline. A government official told AP the attacks were AI-backed. That AI link still rests on one unnamed source. The debt underneath is well documented: GAO reported in 2023 that 34 of 53 states and territories still ran legacy unemployment IT. Isn't it obvious that agentic attack tools make old weaknesses cheap to find? So the bill arrives everywhere at once. Plan for that.

Technical debt never sends a reminder notice. It sends a collector. This month the collector visited at least 17 states in the same week.

Here is what happened. On Wednesday, Dec 9, a government official told The Associated Press that artificial intelligence attacks had hit "at least 17 states' unemployment systems over the last six days, causing at least seven to take their portals offline," in AP's words. The official worked in an affected state and was not authorized to speak publicly. AP reports the attacks began Friday, Dec 4. The official described spikes in unemployment insurance claims from deceased people and an unusual number of changes to claimants' email and banking details.

By Friday, Dec 11, The Record by Recorded Future News had walked through the damage state by state. Maryland's system was offline "in response to a cybersecurity incident." Louisiana's site was down. Kansas said its site was down because of cyberattacks and that it was working with the Department of Labor. Missouri's site was down for several days and came back Thursday evening. Connecticut, Pennsylvania and Tennessee posted banners about platform issues and upgrades in the coming days. Utah said payments would be delayed "due to a system issue." New Jersey said its online application portal was unavailable. Texas announced "emergency maintenance" on several business systems, including Unemployment Benefits Services and WorkInTexas. New York said its system "remains secure and available for customers."

The Labor Department's inspector general, Anthony D'Esposito, told The Record his office "is aware of cybersecurity incidents affecting state workforce agencies and is taking swift action in coordination with our federal and state partners."

The same report covers a separate incident. Illinois took its Statewide Accounting Management System offline after the third-party maintainer, CGI, reported "suspicious activity." The Record calls SAMS "the central engine for processing state payments to employees, retirees and vendors," and says CGI's issues also reached Iowa, Colorado and Arizona. Nothing I read ties the CGI event to the unemployment attacks.

What we know, and what we do not

I want to be careful here. The AI angle is the headline, and it is also the thinnest part of the evidence but how would it not be here while it's rampaging everywhere else?

Confirmed in public reporting:
- Unemployment portals in multiple states went offline or degraded, per the state notices The Record collected.
- The DOL inspector general confirmed coordination with federal and state partners.
- CGI reported suspicious activity, and Illinois took SAMS offline.
- Autonomous AI attack frameworks exist and are in use. Amazon and Google have both published threat reports on them.

Still open:
- The AI attribution rests on one unnamed official speaking to AP.
- No public forensic report describes the initial access path or the tooling.
- No one has named an actor. Former senior FBI official Cynthia Kaiser wrote on LinkedIn that APT41 "would be one of the first groups I looked at," and added that investigators "are likely trying to pull down the technical indicators that might give them more insights into who ultimately is behind these attacks."
- Nothing public links Artex or Cairn to these outages. The Record names those tools as context for a wider trend.

The debt was already on the books

Legacy IT in unemployment programs is no secret. GAO's audit report GAO-23-105478, published in July 2023, cites National Association of State Workforce Agencies data: "as of June 2023, 34 of the 53 states and territories were still using legacy IT systems to support their UI benefits systems, tax systems, or both." GAO adds that many states "continue to rely on legacy IT systems developed in the 1970s and 1980s," some written in COBOL. Six of the eight states GAO studied were replacing systems "that ranged from 7 to about 50 years old." GAO put the overall UI system on its High-Risk List in June 2022.

COBOL arrived in 1959. Some of these platforms are closer to retirement than the people defending them.

Those numbers are three years old, and some states have modernized since. The point stands. The debt was documented and carried forward, year after year, because the system still ran.

Why the bill comes due all at once

This is my reasoning. Old weaknesses used to be survivable because finding them took skilled human hours. Attackers had to choose targets. That rationing quietly protected a lot of old systems. Agentic tools remove the rationing.

Amazon Threat Intelligence published a vendor threat report on Nov 20 about an actor it assesses with moderate confidence as Chinese-nexus. The actor ran Cairn, an open-source autonomous penetration testing framework. The operator gave the agents a list of IP addresses and the goal to "obtain shell access." Against one target, the agents kept going "over roughly 16 hours and 148 sequential actions" and failed. Against another, they tested more than 30,000 credential combinations. Against a medical imaging application, they found a previously unknown path traversal flaw. In about 11 minutes, they went "from mapping the application's API to arbitrarily writing files on the server." Amazon also notes the operator left the Cairn server open to the internet without authentication. Even the robots inherit their owners' habits.

Read those durations again. One operation ran for roughly 16 hours and chained 148 sequential actions. Another ran for more than six hours and tested more than 30,000 credential combinations. The Record notes that agents like these can spend days testing different ways in. Amazon does not say whether either university noticed or responded, and neither operation succeeded, so I will keep this narrow. Here is my reasoning. When an automated agent can keep probing a target for hours or days without anyone blunting it, that says something about the defender's detection and response posture. Activity at that volume should trigger an alert and a human decision long before the agent runs out of ideas. If it does go unnoticed for that long, detection is logging activity it never escalates, and response waits for business hours. An agent works through the night and never takes a lunch break.

Google Threat Intelligence Group reported on Oct 30 that it and Mandiant saw threat actors use ARTEX, Hexstrike and CAIRN in incident response engagements. Google states my thesis better than I can: "While the mechanics of the intrusions remain the same, such as using compromised credentials and targeting unpatched systems, the speed and scale at which frameworks can exploit these known weaknesses introduces a new defensive challenge."

See, that is the whole story of technical debt. The weaknesses are old. The labor cost of finding them collapsed like the 2008 housing prices. A machine never gets bored on day three of probing a login page.

Shared vendors widen the blast radius

The CGI event shows a second pattern. When one maintainer supports several state governments, one incident can touch all of them. Shared services save money right up until the day they share an incident. I make no claim about what happened inside CGI, because the public record does not say. My point is architectural. Every shared platform and every shared credential improves the attacker's math.

The controls I would fund first

These recommendations are my practitioner reasoning. Only the rate-limit language below comes from a source.

My short list for public-sector IT leaders and IR teams:
- Shrink the external attack surface. Inventory every internet-facing benefit and payment portal, pull anything that has no business being public, and scan yourself from the outside on a schedule. The attackers already do.
- Put legacy portals behind a modern front door. That means modern identity and MFA in front of the old application, a web application firewall, and rate limits on logins, claim filing, and account changes. Mandiant's guidance in the Google report calls for "rate limits, recipient limits, transaction thresholds, and abuse controls" on high-impact business functions.
- Treat a change to a claimant's email, phone, or bank account as a high-risk event. Alert on bursts of those changes, on many accounts changed from one source, and on claims that match death records. Hold the first payment to new bank details for review.
- Rehearse degraded mode. Decide in advance how claims get taken and payments go out while the portal is dark, and run that drill before you need it.
- Isolate every vendor with a path into your environment. Give each one separate credentials and network paths, log their sessions on your own systems, and write down how to cut them off within an hour.
- Preserve logs early. Forward portal, WAF, identity, and vendor access logs to storage the portal admins cannot alter.
- Alert on sustained automated probing and enumeration against legacy portals. Track failed logins, requests for paths that do not exist, and bursts of account lookups per source over minutes and hours. Send those alerts to someone who can act at 2 AM.
- Build a response loop that moves faster than the agent. Pre-approve blocking and rate-limit steps for probing sources, so the on-call responder can act within minutes. Because an agent wins by iterating, cut the iteration short before it finds the way in.

Managers, one question for your next budget meeting: which of our public portals would we rather turn off than defend? If the answer is none, the modernization line item just became a security line item.

The takeaway

Technical debt compounds quietly for years. Then a tool arrives that collects it at machine speed. The agencies in this week's news did not create their debt this month, and the full fix will not land this month either. What you can do this month is shrink what faces the internet and practice running without the portal.

If you want to keep your investigation skills sharp, come work a few challenges on the DFIR CTF Board: https://ctf.securityvolition.com


Sources

The Record by Recorded Future News, Jonathan Greig, "US Labor Department coordinating with states after cyberattacks on unemployment systems," Dec 11, 2026 (news report): https://therecord.media/dept-of-labor-coordinating-with-states-unemployment-incident
The Associated Press, "AI attacks hit at least 17 states' unemployment systems and 7 take portals offline, AP source says," Dec 9, 2026 (news report citing one unnamed government official): https://apnews.com/article/unemployment-systems-offline-cyberattacks-dcaa6e2515043c3442e8b0be5e305b6e
The Associated Press, "Maryland becomes first state to declare emergency over cyberattacks targeting government agencies," Dec 11, 2026 (news report): https://apnews.com/article/unemployment-systems-offline-cyberattacks-ai-states-f1b7a062c2e6266ad4f1fb999c92f292
U.S. GAO, "Unemployment Insurance: DOL Needs to Further Help States Overcome IT Modernization Challenges" (GAO-23-105478), published Jul 10, 2023 (GAO audit report): https://www.gao.gov/products/gao-23-105478
Amazon Threat Intelligence, CJ Moses, "Chinese-nexus actor's Cairn AI agents found a zero-day on their own," AWS Security Blog, Nov 20, 2026 (vendor threat report): https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/
Google Threat Intelligence Group, "ARTEX and Friends: Enter Agentic Offensive Frameworks," Oct 30, 2026 (vendor threat report with Mandiant defensive guidance): https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks

#DFIR #IncidentResponse #PublicSector
