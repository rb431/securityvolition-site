---
layout: post
title: "Two Directories, One Eviction"
date: 2026-12-08T08:52:00-05:00
tags: [article, entra-id, active-directory, identity-recovery, tier-0, dfir]
linkedin_url: https://www.linkedin.com/pulse/two-directories-one-eviction-richard-brackett-tp14e/
type: article
---

Two Directories, One Eviction

TL;DR: Serious intrusions increasingly run through identity, and identity now lives in two places: on-premises Active Directory and Microsoft Entra ID, joined by a sync server and app credentials. Restoring domain controllers and resetting a few passwords evicts only half the intruder's options. I recommend planning, assigning decision rights for, and rehearsing one eviction across both directories, with Entra Connect and workload identities in Tier 0.

There is a pattern IR teams keep seeing, and it never gets less frustrating. An organization gets hit. It restores the domain controllers it trusts, resets passwords for the accounts it knows were touched, patches the hole the intruder came through, and tells the business the incident is over. A few weeks later something odd turns up in the sign-in logs. An application nobody recognizes has permissions. A user is approving MFA prompts they never triggered. The same intruder is back, and this time nobody believes the recovery plan.

I'm describing how recoveries tend to go wrong in general, with no single company in mind. The common thread is a recovery planned for one directory while the attacker had been working in two.

The hybrid identity attack surface

Most mid-size organizations no longer run purely on-premises identity or purely cloud identity. Active Directory still authenticates servers, file shares, and older applications. Microsoft Entra ID authenticates Microsoft 365, the SaaS portfolio, and a growing pile of cloud workloads. A sync component, Microsoft Entra Connect or Cloud Sync, copies identities between them.

Around that core sit things that rarely appear on a recovery plan: app registrations and service principals, which are the identities software uses to sign in; the secrets and certificates attached to them; registered MFA methods; refresh tokens and browser session cookies; and appliances that bind to Active Directory so people can use their normal logins. Each is a place to leave something behind. A domain restore touches only the first.

What this past month showed us

It's better to anchor an argument in reports rather than opinion, and I'll show the evidence type each time, because a vendor report and a news story are not the same thing.

First, Mitel MiCollab, in a November 26 SecurityWeek news report relaying research by Accenture's Apex Labs. Mitel announced patches on November 16 for five unauthenticated vulnerabilities, tracked as CVE-2026-133275, CVE-2026-133303, CVE-2026-133311, CVE-2026-133323, and CVE-2026-133324. Accenture found exploitation before the advisory, with a web shell deployed on November 15. In the case it observed, attackers executed commands on the MiCollab server "just 12 minutes after the first request, and gained root privileges within half an hour." They harvested more credentials and, "roughly 20 hours after their first observed request," reached internal backup and database servers. Accenture noted that the product's "frequent internet exposure and integration with Active Directory make it particularly attractive to hackers." An internet-facing box that trusts Active Directory became a path to the backups.

A word about AI, since the headline mentions it. The attacker's infrastructure communicated with two unnamed commercial AI API services, and Accenture says some of the activity "may have been driven by AI tools" while admitting it cannot determine precisely how the services were used. Suspected is the right word, and the identity lesson stands either way.

Second, Microsoft Threat Intelligence's November 5 vendor threat report. Microsoft says threat actors used an agentic AI offensive framework to search public GitHub repositories for exposed secrets, including application credentials. Its sentence on speed deserves a slow read: "In at least one case, Microsoft observed an AI agent advance from scanning GitHub for secrets to exfiltrating data from Azure Key Vault in just five minutes." Microsoft began seeing successful service principal sign-ins "as early as October 28, 2026," including a case where a multitenant credential compromised at a vendor reached multiple downstream tenants, and it notes that Todyl reported a similar campaign. Todyl's count, as summarized by the Start With Identity site, is 27 organizations, which Todyl calls a floor, with no Microsoft vulnerability involved. Its summary line fits on a sticky note: "If the credential is valid, the app is in." A service principal signing in with a secret has no MFA prompt to fail.

Third, a November 25 Huntress vendor blog post. A standard user who had not set up MFA was phished through an Evilginx proxy. The attacker registered their own MFA method, which Huntress says means a password reset won't lock them out. They then found the user owned a finance integration app carrying a directory-wide role management permission, created a secret for it with a two-year lifespan, and used the automation tool n8n to become Global Admin, which Huntress says took under six minutes. I'd read that as a demonstration of what loose tenant settings allow. It says nothing about how long attackers typically take. My Monday post, No Exploit Required: The Sign-In Was the Breach, covers session and MFA eviction at post length, so I won't repeat it here.

Fourth, a Microsoft service flaw rather than an attack on one customer. BleepingComputer reported on November 21, from a Microsoft notification to administrators, that a flaw in the Entra Connect Health API, introduced July 23, discovered November 9, and fixed server-side November 19, allowed unauthorized read-only access to tenant-level metadata. The exposed data included technical contact and administrator emails, tenant IDs and domain names, license tiers, and directory synchronization status. Microsoft said it identified no unauthorized configuration changes and that no passwords, hashes, tokens, valid cryptographic keys, or on-premises Active Directory topology were exposed. It has not said how many tenants were affected, and it advised expecting targeted phishing aimed at the exposed administrators.

Here is my suspicion: a list of hybrid tenants with the emails of the people who administer them is a useful shopping list for the attack in the third story. Microsoft did not say anyone used it that way.

Side by side, the shape repeats. An exposed appliance leads into Active Directory. A leaked app secret leads into Entra. An over-permissioned app turns a standard user into a Global Admin. A sync service leaks who administers the bridge between them. The path runs through both directories.

Why a password reset does not evict anyone

Refresh tokens and sessions. Microsoft documents that Entra access tokens last one hour by default and that an app can quietly redeem a refresh token for a new one. Revoking sign-in sessions invalidates refresh tokens and browser session cookies, with a possible delay of a few minutes. Access tokens already issued stay valid until they expire, and application-issued session tokens are controlled by the application.

Attacker-registered MFA. A new password hands the intruder a new prompt they still answer.

App secrets and certificates. A service principal credential has no relationship to any user's password. In the Huntress story the attacker created one on purpose so that blocking the user would not matter.

Kerberos on-premises. The krbtgt account signs the tickets every domain controller trusts. Tickets forged by an intruder with domain-level access remain good until that key changes, and a user password reset does nothing about it. Microsoft's forest recovery documentation says to reset the krbtgt password twice and wait 10 hours between resets, the default maximum ticket lifetime, longer if you changed that setting. The account keeps its two most recent passwords, so a single reset leaves the old key valid.

None of these show up when you look only at the users you already know about. The persistence sits next to the user.

The on-premises half

The first decision is how big a recovery you are doing. Microsoft's Active Directory Forest Recovery Guide addresses a forest-wide failure that leaves all domain controllers unable to function normally, and it includes a step titled "Determine how to recover." Most intrusions do not look like that on day one, which is the trap. A targeted eviction is faster and less disruptive, but it works only if you can show with evidence that the intruder never controlled the domain controllers or forged tickets. My judgment, not Microsoft's: if you cannot show that, plan as though you cannot trust the domain.

Whichever path you take, I wouldd want four things settled before an incident. Which domain controller backups are known to predate the compromise, kept offline, because a backup sitting on a share the intruder could reach is suspect whatever its label says. How you restore in isolation, since a recovered controller that rejoins a network with the attacker still on it does not stay recovered. The order of account resets, including privileged accounts, service accounts, and the krbtgt double reset with its wait built into the schedule. And which appliances bind to Active Directory and need their own credentials rotated. The MiCollab story is a reminder that an appliance holding directory credentials is a directory-level asset, whatever the vendor calls it.

The cloud half

Cloud-side work is faster to start and easier to underestimate. For a compromised hybrid user, Microsoft's revoke-access guidance says to disable the account in Active Directory, reset the password twice there, disable it in Entra, and revoke sessions.

Beyond users, I'd review every registered MFA method on accounts in scope and remove any the attacker added. I'd check every app registration and service principal for newly added secrets, certificates, and federated credentials, for who owns it, and for directory-wide permissions. And I'd rotate any secret the attacker could have read, such as Key Vault contents, storage keys, and connection strings, because Microsoft's report describes activity that went after exactly those. Conditional Access earns a look here too: block device code flow where you don't need it, and allow MFA registration only from trusted locations.

Microsoft Entra Backup and Recovery is useful, and its limits matter in an incident. Per Microsoft's documentation, the Standard plan takes a daily backup, keeps up to seven days, and is included with Entra ID P1 and P2. Premium, in preview, keeps up to 30 days. Hard-deleted objects cannot be recovered. Changes to objects synced from Active Directory show in difference reports but are excluded from recovery, because those come back through AD. Soft-deleted users, groups, app registrations, and service principals can be restored for 30 days, and hard deletion protection is in preview. Read those as planning inputs. A seven-day window helps only if you know the compromise is newer than the oldest backup, and for your hybrid users the answer to "how do we get these back" is Active Directory, which returns you to the on-premises plan.

Sequencing across both directories

What follows is my recommended approach at a decision level, built from the reports above and Microsoft's documentation. It is not a vendor procedure, and your environment will bend it. The logic is simple: if the directories keep synchronizing while you clean one, the other can undo your work, so order matters more than the speed of any single step.

Here is the order I would decide in. A named person declares identity compromised in both places, in writing, with the time. Next, contain the sync path. Pausing or isolating Entra Connect or Cloud Sync keeps changes from flowing across the bridge, and it costs the business something, since account and password changes stop crossing, which is why a manager belongs in that decision. With the bridge contained, work the cloud side that does not depend on the domain. Then evict on-premises, making the forest recovery or targeted eviction call on evidence and running the resets on a schedule that respects the krbtgt wait. Then treat the sync server as suspect: Microsoft says the Entra Connect server contains critical identity data and "must be treated as a Tier 0 component," and if an intruder could have reached it, I'd prefer rebuilding from clean media over cleaning in place, though a reasonable team could weigh that differently. Finally, verify before reconnecting. Review sign-ins, audit logs, app credentials, and MFA methods once more, reconnect, revoke sessions again, and watch both directories closely for a good while.

None of that is exotic. What makes it hard is that several teams own the pieces and the decision to pause sync or take identity offline is bigger than any of them.

The leadership questions

Who can decide to take identity offline, and do they know they are allowed to? If the answer takes a meeting to find, the plan is not ready. What does the business do while sign-ins are degraded or paused? Phones, ordering, and payroll all feel it. Who tells customers and regulators what, and when?

And how will you describe the timeline honestly? I won't put a number on it, because the reports and documentation I read give no reliable one for recovery as a whole. What I can say is that some pieces have waiting periods built in, like the gap between krbtgt resets, and that a recovery spanning several teams and two directories takes longer than anyone wants. Managers who hear that for the first time during an incident make worse decisions than managers who rehearsed it.

The takeaway

This month's reports differ on plenty, but they agree that identity is a path with two halves. A recovery plan covering one half plans to evict part of an intruder.

So here is the concrete version. Put Entra Connect or Cloud Sync servers, AD FS, PKI, backup consoles, and identity-integrated appliances in Tier 0, with dedicated admin accounts, no web browsing, and monitoring. Treat app registrations and service principals as privileged identities: no standard users owning powerful apps, short-lived secrets or certificates and managed identities in place of long-lived secrets, and secret scanning on your repositories. Keep a written hybrid identity recovery plan covering forest recovery versus targeted eviction, who decides, the order of operations, and known-good offline backups. Turn on Entra Backup and Recovery with hard deletion protection where available. Then hold a tabletop of the whole scenario with managers in the room at least once a year, before an intruder runs the drill for you.

Two directories, one eviction.

If you want to keep your investigation skills sharp, come work a few challenges on the DFIR CTF Board: https://ctf.securityvolition.com


Sources

SecurityWeek, "Mitel MiCollab Zero-Days Exploited in Suspected AI-Assisted Attacks," Nov 26, 2026 (news report relaying a vendor investigation by Accenture Apex Labs): https://www.securityweek.com/mitel-micollab-zero-days-exploited-in-suspected-ai-assisted-attacks/
Microsoft Threat Intelligence, "Threat actors use agentic AI tooling to find and abuse exposed secrets," Nov 5, 2026 (vendor threat report): https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/
Start With Identity, summary of Todyl's report on 27 organizations, Nov 3, 2026 (secondary summary of a vendor report): https://startwithidentity.com/blog/2026-11-03-actor-signs-in-as-entra-id-apps-with-stolen-secrets-across-27-organizations/
Huntress, "Three Attacks, Zero Exploits: When the Victim Does the Attacker's Job," Nov 25, 2026 (vendor blog post): https://www.huntress.com/blog/three-attacks-zero-exploits-microsoft-365
BleepingComputer, "Microsoft Entra Connect Health flaw exploited to steal tenant data," Nov 21, 2026 (news report quoting a Microsoft notification): https://www.bleepingcomputer.com/news/security/microsoft-entra-connect-health-flaw-exploited-to-steal-tenant-data/
Microsoft Learn, Microsoft Entra Connect prerequisites (vendor documentation): https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-prerequisites
Microsoft Learn, AD Forest Recovery, reset the krbtgt password (vendor documentation): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password
Microsoft Learn, Active Directory Forest Recovery Guide (vendor documentation): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-guide
Microsoft Learn, Revoke user access in an emergency in Microsoft Entra ID (vendor documentation): https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access
Microsoft Learn, user: revokeSignInSessions, Microsoft Graph v1.0 (vendor documentation): https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0
Microsoft Learn, Microsoft Entra Backup and Recovery overview (vendor documentation): https://learn.microsoft.com/en-us/entra/backup/overview
Microsoft Learn, Supported objects and recoverable properties in Microsoft Entra Backup and Recovery (vendor documentation): https://learn.microsoft.com/en-us/entra/backup/scope-supported-objects-limitations

#DFIR #EntraID #ActiveDirectory
