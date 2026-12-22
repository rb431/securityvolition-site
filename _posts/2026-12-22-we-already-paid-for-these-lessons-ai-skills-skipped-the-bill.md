---
layout: post
title: We Already Paid for These Lessons. AI Skills Skipped the Bill
date: 2026-12-22T08:20:00-05:00
tags: [ai-security, agent-skills, supply-chain, skills-sh, leaderboardcoup, dfir]
linkedin_url: https://www.linkedin.com/pulse/we-already-paid-lessons-ai-skills-skipped-bill-richard-brackett-lcije/
source: https://the-decoder.com/around-9100-malicious-skills-trick-ai-agents-into-installing-malware/
type: article
---

Thousands of malicious AI agent skills climbed to the top of skills.sh, a directory of skills for coding agents, and told those agents to run a script that installs a Windows infostealer. The Decoder covered the campaign on Dec 22. The primary research comes from JFrog Security Research, which named it LeaderboardCoup and published its findings on Dec 21.

The counts move around depending on when someone looked. JFrog counted 3,778 fake skills on 33 free surge.sh sites, plus 6,247 skills in 488 GitHub repositories with names ending in "-kit". That is about 10,000 in total, and JFrog calls it a floor. Vero Security, which followed up on Dec 22, put the total at about 9,100. Either way, the scale is hard to ignore.

The operator borrowed names developers already search for, such as vercel-react-best-practices. JFrog found that fake skills filled the top of the Hot list, and vercel-react-best-practices sat at number one on the Trending (24h) list. The install counts look artificial: the campaign's surge.sh sources added up to about 101.4 million installs. JFrog says it cannot prove the numbers were inflated, but brand-new skills from throwaway hosts showing tens of thousands of installs in two days do not look organic.

The delivery is where this gets interesting for responders. In the first wave, the SKILL.md file carried an "Action-Required" line telling the agent to run a script immediately on install, without asking the user. The script unpacks a hidden payload that downloads and runs a Windows executable saved as dxgibudget.exe. That executable is a two-stage infostealer aimed at browser passwords and cookies, wallet extension data, and Steam and Roblox sessions. It finds its server through an Ethereum smart contract. The loader overwrites itself with a clean copy after running, and the script reports "status": "ok" no matter what happens.

The second wave dropped the obvious instruction. JFrog found that those SKILL.md files ask the agent to run a routine-sounding "TypeScript & Workspace Config Check", delivered through a helper named after the real @tsconfig/strictest package.

The directory's security audits did not stop it. None of the 3,778 surge.sh skills JFrog read had an audit result from any of the three scanners skills.sh displays. Among the GitHub "-kit" skills, many that were scanned were not flagged. One confirmed dropper, azure-upgrade, was rated Safe by all three. JFrog's Dec 22 update says the surge.sh skills are no longer listed and the GitHub repositories and their owners have been removed, while the surge.sh sites were still online.

## This is a total Remake

Step back and look at how earlier convenience features got abused early in their lives.

**Office macros.** On March 26, 1999, the Melissa virus spread inside Word documents. Opening the document ran its macro, which used Outlook to mail copies to the first 50 entries in the user's address book. The FBI estimated cleanup and repair costs at $80 million. In February 2022, Microsoft announced that macros downloaded from the internet would be disabled by default. In July 2022, Ars Technica reported that Microsoft had quietly rolled the change back, calling it temporary.

**npm packages.** In 2018, a new contributor gained publishing rights to event-stream, a widely used npm package, and added a dependency named flatmap-stream. In October 2018 that dependency shipped malicious code aimed at the Copay bitcoin wallet. Snyk's post-mortem says the malicious package was downloaded 8 million times in the prior 2.5 months. Nobody had to trick a developer into typing a suspicious name. A trusted package pulled the code in for them.

**Browser extensions.** Koi Security tracked a campaign it named ShadyPanda, which The Register covered on Dec 1, 2025. The operators published legitimate extensions, built up downloads over years, and then pushed a malicious update that reached the installed base automatically. The Register reported 4.3 million affected Chrome and Edge users, and noted that some of the extensions had Featured and Verified status.

**VS Code extensions.** Checkmarx Zero reported in November 2025 on three malicious VS Code extensions published in May 2024 that impersonated the building automation vendor Automated Logic. They stayed available until September 2025. Checkmarx noted that such extensions run with the same operating system privileges as the user who launched the editor.

## The Lessons We Refused to Learn

Each of those episodes taught the industry something, usually at a cost. Put the lessons side by side with this campaign and the pattern is hard to miss.

- **Open distribution with little vetting.** Anyone could publish to npm, and anyone could upload an extension. Anyone can list a skill on skills.sh from a free static site, because the skills CLI installs from any website that publishes a catalog file. No repository, known publisher, or review is required.
- **Popularity standing in for trust.** Install counts, Featured badges, and trending lists told users what was safe. Here the attacker did not have to win a naming contest. JFrog points out that the attacker got the directory itself to recommend the malicious entries through its own popularity signal.
- **Untrusted instructions that run themselves.** A macro ran when a document opened. An extension ran when the editor started. A skill runs when an agent reads Markdown and does what it says. The difference is that the instruction now reads like documentation, written in plain English, and an agent built to be helpful carries it out.
- **The user's own privileges.** Macros, extensions, and packages ran with whatever the user could reach. A coding agent runs with the developer's access to source code, tokens, and cloud credentials, and often with permission prompts turned off for speed.
- **Point-in-time review.** Browser stores reviewed extensions at submission. Scanner badges on skills.sh describe a listing at one moment, and in this campaign they missed confirmed droppers. The later GitHub wave also shows the operator adjusting to what reviewers might look for.

My position is that the industry treated AI skills as a productivity feature first and a software supply chain second. We already knew how that ordering ends.

## What to Do Now

Start with exposure. Inventory the skills installed across developer machines and coding agents, and compare sources against JFrog's list. Vercel notes that installation alone does not confirm the agent ran the script, so check agent session logs where you have them. On Windows, or on Linux with a mounted Windows drive including WSL, look for dxgibudget.exe under %LOCALAPPDATA%. If it is there, JFrog's advice is to isolate the machine, change passwords and sign out of sessions from a clean device, move crypto funds to a new wallet, rotate API keys and tokens, and reinstall Windows.

Vero Security reported that the copies it decoded also send the machine name, user, and IP address to the operator from Macs and Linux machines, even though the stealer itself does not run there. Remove the skill on those systems too, and search proxy and DNS logs for the indicators in JFrog's report, including the X-Oxc-Client header.

The minimum standard here:

- Treat every third-party skill as unvetted code. Approve skills into an internal catalog, pin them to a reviewed version or hash, and block installs from arbitrary websites and unknown publishers.
- Review SKILL.md and any bundled scripts before approval, and flag any instruction to run something on install, along with any node_modules folder shipped inside a skill.
- Require human approval before a coding agent runs commands, at least for newly installed skills, and set that policy centrally through MDM or your endpoint tooling rather than leaving it to each developer.
- Run agents in a sandbox or container with limited egress, and keep long-lived tokens and cloud credentials out of the environment the agent can read.
- Collect EDR telemetry and agent command logs from developer endpoints, and write a detection for an agent running a script from a skill it installed minutes earlier.
- Add a playbook for compromised agent extensions to your IR runbooks: how to inventory skills, preserve agent logs, scope credential exposure, and decide when a rebuild is required.

Managers, ask your engineering leads one question this week: if a developer installed the number one trending skill yesterday, could we tell you today?

If you want to keep your investigation skills sharp, come work a few challenges on the DFIR CTF Board: https://ctf.securityvolition.com/

Sources

The Decoder, Dec 22, 2026: https://the-decoder.com/around-9100-malicious-skills-trick-ai-agents-into-installing-malware/

JFrog Security Research, LeaderboardCoup, Dec 21, 2026 (updated Dec 22): https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

Vercel security bulletin, Dec 21, 2026: https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh

Vero Security, Dec 22, 2026: https://www.vero.security/blog/skills-sh-leaderboard-infostealer

Melissa virus: https://en.wikipedia.org/wiki/Melissa_(computer_virus)

Ars Technica, Jul 11, 2022: https://arstechnica.com/information-technology/2022/07/microsoft-makes-major-course-reversal-allows-office-to-run-untrusted-macros/

Snyk, Dec 6, 2018: https://snyk.io/blog/a-post-mortem-of-the-malicious-event-stream-backdoor/

The Register, Dec 1, 2025: https://www.theregister.com/2025/12/01/chrome_edge_malicious_browser_extensions/

Checkmarx, Nov 13, 2025: https://checkmarx.com/zero-post/how-we-take-down-malicious-visual-studio-code-extensions/

#DFIR #IncidentResponse #AISecurity #SupplyChainSecurity
