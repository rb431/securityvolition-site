---
layout: post
title: The Chickens are Coming Home to Roost
date: 2026-11-30T08:47:01-05:00
tags: [artex, agentic-ai, compensating-controls, vulnerability-management, risk-acceptance, dfir]
linkedin_url: https://www.linkedin.com/pulse/chickens-coming-home-roost-richard-brackett-7ojme/
source: Grok Bot Vault/DFIR Mentor/2026-11-29 AI Compromise Frameworks Article Brief.md
type: article
---

The Chickens are Coming Home to Roost

TL;DR: Agentic frameworks like ARTEX are already showing up in live intrusions, working old, well-known weaknesses at machine speed. A risk acceptance written for a human-speed attacker is now mispriced, because the time from foothold to privileged access can be hours or less. My advice is to pair every neglected basic control with a compensating control that still limits the damage when the primary one fails.

On November 25, Microsoft Threat Intelligence published a long defender's guide to ARTEX, an open-source, AI-driven penetration testing framework. The first paragraph names who has been using it, and the list is not short: "both state-sponsored and financially motivated threat actors such as Storm-0940, Storm-3358, Onyx Sleet, Pearl Sleet, Crystal Typhoon, and Salt Typhoon." A few lines later comes the sentence I keep rereading: "Depending on the threat actor's configuration and the target's defenses, ARTEX can advance from reconnaissance to persistent, privileged access to a target organization in a matter of minutes."

Minutes.

There's an old saying about chickens coming home to roost. For years, a lot of us have lived with known weaknesses. The patch that would land in the next change window. The admin console that was only going to be on the internet for a week. The service account nobody wanted to touch because something important might break. The vendor connection nobody revisited after the contract ended. Somebody wrote a risk acceptance, a manager signed it, and the leftover exposure was judged tolerable.

Most of those decisions were made in good faith. They were priced for an attacker who worked at human speed and had to pick which door to try next. That attacker still exists. Now they have help, and the help doesn't sleep.

## What ARTEX actually is

Microsoft is plain about this: "ARTEX does not introduce new attack techniques." Google Threat Intelligence Group says much the same in its October 30 report: "While the mechanics of the intrusions remain the same, such as using compromised credentials and targeting unpatched systems, the speed and scale at which frameworks can exploit these known weaknesses introduces a new defensive challenge."

So what does it do? Per Microsoft and CERT-EU, the operator gives ARTEX an objective in plain language and a scope. It breaks that into goals and hands them to AI agent workers that run ordinary offensive tools for reconnaissance, credential attacks, web exploitation, and lateral movement. Findings pile up in a graph. It doesn't ship its own model; operators plug in whatever LLM provider they choose. CERT-EU adds that ARTEX relies on configurable rules and the model itself to stay in scope and avoid destructive actions, and that "there is no hard technical enforcement."

Microsoft says GitHub user Autumn-27 published it as open source in July 2026. The FBI's November 13 FLASH alert estimates it reached 1,500 to 2,000 GitHub stars within 10 weeks, and says the developer took the repository down on October 8 after reports of abuse. That didn't put the toothpaste back in the tube. Forks kept going, and Microsoft reports that in November a China-based security company claimed ownership and began offering commercial access to "ARTEX Pro." The FBI, citing researchers, counted more than 1,600 publicly exposed ARTEX consoles as of early November.

Now the part that matters for anyone holding a risk acceptance memo. Each of these is a vendor or government report of live intrusions:

- Microsoft (threat intelligence report, October 21) says Storm-0940 used ARTEX after the ConnectWise Cloud Backup supply-chain compromise to attempt sign-ins to more than 2,250 tenants, including "multiple instances where the time from initial targeting to privileged access was less than 3 hours." The FBI alert repeats both figures.
- Google, citing Wiz research on an overlapping cluster, says the actor was typically moving "from their first compromised account to deep system access in around four hours and in one case as rapidly as 15 minutes."
- CrowdStrike (threat intelligence report, October 29) describes a separate China-nexus campaign it calls VAPOR PANDA running ARTEX against more than 200 organizations in at least 14 countries over 11 days, with confirmed post-exploitation at nine.
- The FBI alert also ties ARTEX to financially motivated attacks on South Korean financial institutions that exposed personal information on about 67,000 people.

## It isn't only ARTEX

ARTEX gets the headlines, but it has company.

Unit 42 reports that from August to September 2026, a cluster it tracks as CL-STA-1238 used a fork of an open-source framework called Cairn to run 25 operations against at least 19 organizations, getting unauthorized access or data at 10 of them. Among the outcomes Unit 42 lists are persistent administrator accounts created in a production system and more than one million personal records exposed at one organization.

Gambit Security, working from an attacker staging server it recovered, describes a financially motivated operator chaining open-source harnesses against online retailers: Strix to find vulnerabilities, Cairn to exploit them, and Hermes to run the campaign. Between September 10 and 15 alone, 105 attack projects launched and at least 27 companies were compromised to varying degrees, with at least 600,000 unexpired card records taken from two of them. The operator's own cost review showed "a mean of $25.46 over 101 completed scans." Gambit calls its write-up an interim report and says some findings lean partly on the attacker's AI logs, which it cross-checked where it could. Even with that caveat, twenty-five dollars a target is a number worth sitting with.

Google also reports seeing HexStrike AI, an open-source harness that lets an LLM client call more than 150 security tools, abused alongside ARTEX and Cairn in incident response engagements. Separately, it tracked an actor using a customized platform built on open-source PentAGI for reconnaissance and vulnerability scanning across organizations in Asia from late August to early October.

None of this came out of nowhere. In November 2025, Anthropic disclosed that a group it assessed "with high confidence was a Chinese state-sponsored group" had jailbroken Claude Code and pointed it at roughly thirty targets, succeeding in a small number of cases. Anthropic estimated the AI did 80 to 90 percent of the campaign, with humans stepping in at "perhaps 4-6 critical decision points." Anthropic's own caveat is worth repeating too: the model "occasionally hallucinated credentials or claimed to have extracted secret information that was in fact publicly-available." These tools make mistakes. They also never get tired, and against a backlog of known weaknesses, that turns out to be enough.

## The price of the risk is moving

Here's where the chickens land.

The attacker's clock keeps getting shorter. Mandiant's M-Trends 2026, built from its 2025 incident investigations, puts mean time to exploit at "an estimated -7 days, meaning exploitation is routinely occurring before a patch is even released." Verizon's 2026 DBIR, an analysis of 2025 breach data, found that vulnerability exploitation became the top breach entry point for the first time in the report's 19 years, at 31 percent of breaches. Verizon describes AI as "shrinking the window for defense from months to mere hours." That phrase is Verizon's characterization, not a measured average, but the direction is hard to argue with.

Our clock, meanwhile, is getting longer. Verizon's summary of the same report says that only 26 percent of vulnerabilities on CISA's Known Exploited Vulnerabilities list were fully remediated, down from 38 percent the year before, and the median time to full remediation rose to 43 days from 32. These are the bugs we already know attackers use. Why on earth are we getting slower at them?

And the bill for a realized event keeps climbing. IBM's 2026 Cost of a Data Breach Report, a Ponemon study of breaches at 602 organizations, puts the global average at a record $4.99 million, up 12 percent, and the US average at a record $11.5 million.

I want to be careful about insurance, because it would be easy to overstate. Premiums are not soaring. Marsh's Global Insurance Market Index shows cyber rates down 4 percent globally in Q3 2026, the thirteenth straight quarterly decline, with US rates flat after a long run of decreases. Nobody's premium doubled overnight. What changed is the thing underneath the premium. A risk acceptance written when exploitation took weeks, and an intruder needed days to get from a foothold to admin, is now being tested by public tooling that can try the same paths in hours and sometimes minutes. Same exposure. Very different odds. The memo didn't get updated, but the risk it describes did.

## What IR teams are seeing

Read across these reports and the failure points are familiar, which is the uncomfortable part. Unpatched or misconfigured web applications. Management interfaces reachable from the internet. A trusted partner app with more permission than anyone remembered granting. Keys that leaked once and were never rotated. CrowdStrike describes an operator handing the agent "a 2022 directory export from the organization's mail server containing authentication keys that had likely not been rotated since the export." It also describes the operator telling agents to find Windows hosts that had no endpoint sensor.

Nothing exotic. Just the backlog, worked at machine speed.

## Neglected basics, and what saves you when they fail

Every organization has primary controls that are behind. That's normal. The question is what still limits the damage on the day one of them fails. Here are nine pairs.

### 1. Patching, backed by exposure reduction

The primary control is a patch program that moves fast on internet-facing and identity systems. Where it usually breaks is the quarterly change window and the KEV item that sits open for weeks. When you can't patch in time, shrink the exposure instead: pull the service off the internet, disable the vulnerable component, put it behind a jump path, or add a tight virtual patch or WAF rule for that specific flaw. Then turn up logging and hunt on that asset until the fix lands. CERT-EU adds one I would underline: keep low-severity findings in the remediation cycle, because these frameworks chain small misconfigurations into bigger paths.

### 2. Asset inventory, backed by continuous external scanning

You can't patch or watch what you don't know you run, and most inventories are incomplete. Don't wait for perfect. Scan your external attack surface continuously, and adopt a flat rule that management planes are never public without a written, dated exception. CERT-EU and Microsoft both put exposure reduction near the top of their ARTEX guidance.

### 3. MFA, backed by conditional access and session protection

Gaps here tend to hide in legacy protocols and in the important app that never got enrolled. Move toward phishing-resistant MFA (FIDO2 or passkeys) at the identity provider, turn off legacy authentication, use conditional access to challenge or block risky sessions, and add session protections so a stolen cookie is harder to replay. Microsoft's data shows why the detection side pays off. A Storm-0940 password spray generated more than 151,000 failed logons against 327 accounts, peaking at 2,900 failures per minute, and Microsoft observed "no successful authentication." Machine speed is loud, if lockouts and alerting are actually in place.

### 4. EDR coverage, backed by allowlisting and independent isolation

Servers, jump hosts, VDI, and systems someone decided were "unreachable" often run without a sensor. VAPOR PANDA's operator went looking for exactly those. Where EDR is missing or untrusted, use application allowlisting on high-value servers, restrict egress, add network detection, and ship logs somewhere the endpoint can't touch. Make sure you can isolate a host without relying only on the EDR console.

### 5. Backups, backed by immutability and real restore tests

The usual gap is backups that share an identity store with production, plus restores nobody has ever run. M-Trends documents ransomware operators going after backup infrastructure and hypervisor management, and deleting backup objects from cloud storage. Keep offline or immutable copies, decouple backup infrastructure from corporate Active Directory, treat hypervisor and backup consoles as Tier-0, and run a restore test with a stopwatch.

### 6. Least privilege, backed by just-in-time access and key rotation

Standing domain admin, shared local admin passwords, oversized cloud roles, and signing keys that never rotate make an agent's job easy. CrowdStrike's examples include LAPS passwords read by the agent and abuse of resource-based constrained delegation. Use tiered administration, just-in-time elevation, unique local admin passwords, and short-lived cloud credentials. After any suspected leak, rotate signing keys and service credentials, including the ones sitting in old exports and backups.

### 7. Logging, backed by central storage the source can't alter

Ninety days of logs kept on the appliance itself is a common setup. M-Trends notes one edge backdoor reaching dwell times of nearly 400 days, which makes a 90-day window close to a blindfold. Send identity, VPN, firewall, EDR admin, cloud control-plane, and application logs to central storage the source system can't edit, and keep them long enough to investigate. Google's ARTEX guidance specifically calls out non-interactive identity logs and service-principal sign-ins. If you don't collect those, you won't see this behavior.

### 8. Segmentation, backed by egress control

Flat networks and servers with unrestricted outbound access let one foothold go everywhere. Treat VPN pools as untrusted, limit east-west paths from DMZ and internet-facing systems, alert when one of those systems suddenly starts scanning or speaking LDAP and SMB to the inside, and restrict server egress so connections to webhook services, OAST tools, tunneling platforms, and unexpected AI services either stand out or fail. Microsoft notes that operators rotate IP addresses and user agents, so behavior is the more durable signal.

### 9. Secrets and partner apps, backed by service-principal monitoring

Long-lived secrets in repos, stale app consents, over-broad third-party OAuth apps, and nobody watching service-principal sign-ins are the quiet ones. In the ConnectWise case, Microsoft says ARTEX sped up abuse of applications that had already been granted access, letting the actor operate "without requiring an interactive user sign-in." In another case Microsoft describes, an AI agent went from searching GitHub for client secrets to taking data from Azure Key Vault in five minutes. Turn on secret scanning, prefer short-lived credentials, tighten app consent, alert on unusual service-principal sign-ins and credential changes, and keep a partner offboarding process that actually revokes access.

## One step to take this month

You won't patch everything in time. Neither will I, and neither will anyone reading this. So here's the concrete step.

Pull your active risk acceptances for internet-facing systems and known exploited vulnerabilities. For each one, write down how long an attacker would need to get from that weakness to privileged access, assuming the hours these reports describe instead of the weeks the memo assumed. Next to it, name the compensating control that would contain them if they got in. If you can't name one, send that acceptance back to the person who signed it, with a date for a decision.

The weaknesses were already on the books. The bill just came due.

## Sources

- Microsoft Threat Intelligence, "What defenders need to know about ARTEX, the agentic AI framework threat actors abuse," Nov 25, 2026 (vendor threat intelligence report): https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/
- Microsoft, "AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise," Oct 21, 2026 (vendor threat intelligence report): https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/
- Google Threat Intelligence Group, "ARTEX and Friends: Enter Agentic Offensive Frameworks," Oct 30, 2026 (vendor threat intelligence report drawing on incident response engagements): https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks
- Google Threat Intelligence Group, "GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold," Nov 16, 2026 (vendor threat intelligence report): https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold
- FBI FLASH-20261113-001, Nov 13, 2026 (government advisory): https://www.ic3.gov/CSA/2026/261113.Pdf
- CERT-EU, "From Penetration Testing to Cyber Threat: Beware of ARTEX," Nov 5, 2026 (government CERT advisory): https://cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex
- CrowdStrike, "VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign," Oct 29, 2026 (vendor threat intelligence report): https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/
- Unit 42, "Attackers Use Autonomous AI to Target Semiconductor, Defense and Civil Society Sectors," Nov 2026 (vendor threat intelligence report): https://unit42.paloaltonetworks.com/cairn-framework-ai-autonomous-attacks/
- Gambit Security, autonomous AI agents against online retailers, Sep 22, 2026 (vendor interim report from a recovered attacker server): https://gambit.security/blog-posts/autonomous-ai-agents-online-retailers-25-a-company
- Anthropic, "Disrupting the first reported AI-orchestrated cyber espionage campaign," Nov 13, 2025 (AI provider incident disclosure): https://www.anthropic.com/news/disrupting-AI-espionage
- Mandiant, "M-Trends 2026," Mar 23, 2026 (annual report from incident investigations): https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026
- Verizon, 2026 Data Breach Investigations Report announcement, May 19, 2026 (breach dataset analysis): https://www.verizon.com/about/news/breach-industry-wide-dbir-finds
- Verizon, 2026 DBIR Executive Summary (breach dataset analysis): https://www.verizon.com/business/resources/reports/dbir/2026-dbir-executive-summary.pdf
- IBM and Ponemon Institute, Cost of a Data Breach Report 2026 (survey-based study of 602 breached organizations): https://assets.ibm.com/adobe/assets/urn:aaid:aem:21111142-1251-4369-86fb-57b82f5bb108/original/as/Cost%20of%20a%20Data%20Breach%20Report%202026.pdf
- IBM newsroom summary, Jul 29, 2026 (vendor press release): https://newsroom.ibm.com/2026-07-29-ibm-study-one-in-four-malicious-breaches-are-ai-enabled,-costing-companies-6-million-on-average
- Marsh, Global Insurance Market Index, Q3 2026, Oct 21, 2026 (insurance broker market index): https://www.marsh.com/en/corp/about/news/global-commercial-insurance-falls-5-percent-q3-2026.html

If you want to keep your investigation skills sharp, come work a few challenges on the DFIR CTF Board: https://ctf.securityvolition.com
