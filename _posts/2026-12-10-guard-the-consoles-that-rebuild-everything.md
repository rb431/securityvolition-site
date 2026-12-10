---
layout: post
title: Guard the Consoles That Rebuild Everything
date: 2026-12-10T10:37:00-05:00
tags: [article, tier-0, management-plane, backup-security, vmware, rmm, dfir]
linkedin_url: https://www.linkedin.com/pulse/guard-consoles-rebuild-everything-richard-brackett-oqwoe
type: article
---

Guard the Consoles That Rebuild Everything

TL;DR: Two critical flaws in Veeam Service Provider Console, fixed by Veeam in August, are now reported as exploited, according to a Canadian government advisory citing open-source reporting. They point at a whole category. Backup, hypervisor, remote management, device management, out-of-band, privileged access, and pipeline consoles can reach every system you would restore. My view: protect them as Tier 0, and preserve their logs early.

On Wednesday, December 2, the Canadian Centre for Cyber Security added a single line to an advisory it first published in August: "Open-source reporting indicates that CVE-2026-58072 and CVE-2026-58073 are being exploited in the wild." BleepingComputer reported the update on December 4. Both flaws sit in Veeam Service Provider Console, the platform managed service providers use to run backup and recovery for their customers from one place.

I want to use this news carefully, because the interesting part is bigger than one product. Every organization has a handful of consoles that can touch almost everything else: the backup server, vCenter, the remote management tool, the device management portal, the out-of-band controllers on the physical servers, the privileged access vault, the build pipeline. Most of us treat those as important IT systems. I think they deserve to be treated as Tier 0, right next to domain controllers and Entra Global Admin. Let me show you why.

What we know about the Veeam console flaws

The vendor advisory first. Veeam's KB4893, published August 4, 2026, lists four vulnerabilities in Veeam Service Provider Console and says they "affect Veeam Service Provider Console 9.2.1.33875 and all earlier version 9 builds." All were fixed in build 9.3.0.35057. The two that matter here are rated Critical:

CVE-2026-58073, CVSS v4.0 score 9.5, described as "allowing an unauthenticated attacker to impersonate a managed agent and obtain that agent's credentials."

CVE-2026-58072, CVSS v4.0 score 9.0, described as "allowing arbitrary file write on the management server, which can lead to remote code execution." Its CVSS vector requires low privileges, and BleepingComputer describes it as exploitable by threat actors with low privileges.

Both were reported through HackerOne, which means Veeam's disclosure program did its job and a fix shipped months ago. Credit where it's due. The same KB carries a warning I wish every vendor printed: "once a vulnerability and its associated patch are disclosed, attackers will likely attempt to reverse-engineer the patch to exploit unpatched deployments."

Now the exploitation claim, and I want to be precise about its weight. It comes from a government advisory, CCCS AV26-777 Update 1, and that advisory attributes it to open-source reporting without naming the source. When I checked KB4893 on December 4, it was still marked last modified August 5 and did not tag either CVE as exploited. BleepingComputer, a news report, noted the same gap. I have not seen victim details or a vendor confirmation. So the honest summary is that a national cyber agency says exploitation is being reported, the vendor's page has not caught up, and the fix has been available since August. That is plenty of reason to patch today and to look for signs of trouble on any console that sat unpatched.

Here is my conclusion to all of this. A console that holds credentials for the agents it manages, across many systems and/or customers, is a credential store with a web front end. An attacker who can impersonate an agent or write files to that server is standing at the hub of the recovery plan.

This has happened before, across the whole category

None of this is new, and I don't say that to pick on anyone. The vendors below are examples of a category, and each of them shipped fixes. What they have in common is where the product sits.

Veeam Backup & Replication, CVE-2023-27532. A SecurityWeek news report from July 2024 recounts that Veeam patched it in March 2023 (CVSS 7.5), that exploitation allowed attackers "to extract encrypted credentials stored in the configuration database," and that CISA added it to the Known Exploited Vulnerabilities catalog in August 2023. The report relays research by Group-IB on an April 2024 EstateRansomware intrusion and by BlackBerry on a June 2024 Akira intrusion, both of which used the flaw.

Veeam Backup & Replication, CVE-2024-40711. Veeam disclosed and patched it on September 4, 2024. BleepingComputer reported in October 2024 that Sophos X-Ops incident responders saw it exploited in Akira and Fog ransomware attacks, together with previously compromised credentials, to add a "point" local account to the local Administrators and Remote Desktop Users groups. Sophos added that "attackers initially accessed targets using compromised VPN gateways without multifactor authentication enabled." CISA's Akira advisory, a government advisory last revised November 13, 2025, lists both Veeam CVEs.

VMware ESXi, CVE-2024-37085. In a July 2024 vendor threat report, Microsoft explained that domain-joined ESXi hypervisors treat any member of a domain group named "ESX Admins" as a full administrator by default, even if that group never existed, and that membership "is determined by name and not by security identifier (SID)." Microsoft saw ransomware operators create the group and add a user, and says that "in several cases, the use of this technique has led to Akira and Black Basta ransomware deployments." Microsoft disclosed it to VMware through coordinated disclosure and VMware released an update.

UNC3944, also tracked publicly as Scattered Spider. Google Threat Intelligence Group's July 2025 vendor threat report walks through an intrusion chain that starts with phone calls to an IT help desk and ends at the hypervisor. The actors used Active Directory access to reach vCenter, got a root shell on the vCenter appliance, enabled SSH on the ESXi hosts and reset their root passwords, powered off a domain controller VM and detached its virtual disk to copy NTDS.dit offline, then went after backups by adding a user to the "Veeam Administrators" group and deleting "all backup jobs, snapshots, and repositories" before encrypting from the hypervisor. Google's own framing is the sentence that stuck with me: the approach "circumvents traditional tiering models by attacking the underlying hypervisor that hosts all of your virtualized Tier 0 assets."

ConnectWise ScreenConnect, CVE-2024-1709. Huntress published vendor research on February 21, 2024, two days after ConnectWise released its advisory. ConnectWise rated the authentication bypass CVSS 10, told on-premises customers on 23.9.7 and below to update immediately, and had already patched cloud instances. Huntress showed that the flaw let an attacker reach the setup wizard on an already-configured server and create a new administrator. From there, ScreenConnect's normal extension feature runs .NET code "as SYSTEM on the ScreenConnect server."

SimpleHelp RMM, CVE-2024-57727. CISA's June 2025 government advisory AA25-163A says ransomware actors likely used this path traversal flaw in SimpleHelp 5.5.7 and earlier to reach the downstream customers of a utility billing software provider, and describes "a broader pattern of ransomware actors targeting organizations through unpatched versions of SimpleHelp RMM since January 2025." CISA added it to the KEV catalog on February 13, 2025, and points readers to SimpleHelp's own security advisory for the upgrade.

See, the specific bug changes every time. The position does not. Each of these consoles was trusted by the systems beneath it, and in each case reaching the console gave an attacker leverage over credentials, hypervisors, endpoints, or backups. That observation is my inference from the reports, and I think it holds.

What the guidance says, and where I'm going further

I want to be fair to the frameworks here, because I'm stretching one of them.

Microsoft's Enterprise Access Model, which is vendor documentation, says "Tier 0 expands to become the control plane and addresses all aspects of access control." It places "enterprise-wide IT management functions" in a separate management plane, and it asks you to "enforce hierarchy" in order "to prevent control of higher planes from lower planes." Microsoft does not list Veeam or vCenter as Tier 0, and I don't want anyone quoting this article as if it did.

My argument is this. If a console can power off your domain controllers, copy their disks, or delete the backups you would use to rebuild them, then that console already controls the control plane, whatever box it lives in on the diagram. The hierarchy rule says that should not be possible. The cleanest way to honor that rule, in my view, is to protect those consoles at Tier 0. Google's vSphere guidance points the same direction. It tells defenders to run "Tier 0 assets (Domain Controllers, PAM, Veeam etc)" in a dedicated, highly secured identity cluster and to avoid hosting identity, backup, or PAM systems "on the very virtualization platform they secure and authenticate."

CISA's Binding Operational Directive 23-02, from June 2023, is a government directive for federal civilian agencies. It covers management interfaces on devices including "out of band server management interfaces (such as iLo and iDRAC)" and says plainly that "these out of band interfaces should never be directly accessible via the public internet." You may not be a federal agency. The bar still fits. I would also take that further. Access to those management interfaces should be restricted from user endpoints and general network access. You should be using a protected admin system to reach those interfaces.

Veeam's own documentation deserves credit for saying the uncomfortable part out loud. Its user guide recommends putting backup infrastructure in "a management domain in a separate Active Directory forest" for large environments, or a separate workgroup for smaller ones, on a separate network, and says "inbound connectivity to backup servers from the internet must not be allowed." It also acknowledges that "a user with administrator privileges on the backup server can decrypt passwords" stored in the configuration database, the which we have seen with some simple PowerShell code running on the Veeam server. Veeam's security best practice guide warns that IPMI, iDRAC, and iLO "operate below the operating system and can override any protection the OS enforces, including immutability." Immutable backups are only as strong as the out-of-band controller under the repository.

The DFIR angle: get to the consoles before the rebuild

When an incident starts, attention goes to the endpoints that are on fire. The management plane often waits until someone decides to rebuild it, and a rebuild can quietly erase the record of what the attacker did there. My advice is to collect from the consoles early, ideally on day one, and to forward their logs somewhere the console admins cannot edit long before you need them.

Pull these early:
- Backup console: login history, changes to roles and groups such as "Veeam Administrators," new local admin accounts on the server (Sophos reported a "point" account), and any deleted jobs, restore points, or repositories. Google recommends watching the backup application's own audit logs for mass deletion events.
- vCenter: administrator logins from unusual places, SSH or shell enablement, ESXi root password resets, unexpected VM power-offs, and virtual disks detached from domain controllers or other Tier 0 VMs.
- ESXi hosts: shell and SSH activity, plus any "ESX Admins" group created or changed in Active Directory. Google notes that many environments lack centralized logging from ESXi and vCenter, so check whether those logs exist off the host before you count on them.
- RMM and remote access tools: session logs, newly created administrators, new extensions or plugins, and any mass software push.
- Out-of-band controllers (iLO, iDRAC, IPMI): console sessions, virtual media mounts, and firmware or configuration changes.
- Device management, PAM, and CI/CD: admin role changes, vault checkouts, new pipeline secrets or runners, and policy pushes to many devices at once.

Export first, then rebuild. If you have to choose, preserve the evidence from the console with the widest reach.

My article earlier this week, Two Directories, One Eviction, covers the identity eviction side of recovery, so I'll leave that there and stay with the consoles.

The controls I would put on the list

I'm writing for IR teams, IT leads, and managers at mid-size shops, so I'll keep this practical.

Start here:
- Inventory every admin path to identity and recovery. List each console that can change domain controllers, hypervisors, backups, or endpoints at scale, who can log in, and from where.
- Give those consoles dedicated admin identities that are separate from daily accounts and, where the vendor supports it, outside the production domain they manage.
- Administer them only from privileged access workstations.
- Put management interfaces on a management network with no path from user VLANs and no inbound internet access.
- Require phishing-resistant MFA on every console that supports it, including vCenter and the backup console.
- Keep immutable and offline backup copies, and lock down the out-of-band controllers beneath the repositories.
- On ESXi, enable lockdown mode and review the "ESX Admins" group. Microsoft documents an advanced host setting, Config.HostAgent.plugins.hostsvc.esxAdminsGroupAutoAdd, for turning off the automatic admin behavior.
- Set an emergency patch SLA for management-plane software that is measured in days. The Veeam console fix shipped in August, and the exploitation report came in December.
- Forward console login and audit logs off the box, to a place console admins cannot alter.

Managers, a few questions to bring to your next staff meeting. Who can log in to the backup console today, and are any of those accounts also everyday accounts? Which consoles can reach every server we own? If a managed service provider runs one of them for us, when did they patch it, and how would they tell us if it had been reached? Nobody should need a meeting to answer the first one.

The takeaway

The reports above cover different products and different years, and they keep landing in the same place. An attacker who reaches a management console gets leverage over everything that console manages, often including the backups you were counting on. Microsoft's model doesn't call these consoles Tier 0. I do, and I'd encourage you to protect them that way: separate identities, separate networks, phishing-resistant MFA, fast patching, and logs that survive a rebuild. Then check them early in every investigation.

Guard the consoles that rebuild everything.

If you want to keep your investigation skills sharp, come work a few challenges on the DFIR CTF Board: https://ctf.securityvolition.com


Sources

Veeam, KB4893: Vulnerabilities Resolved in Veeam Service Provider Console 9.3, published Aug 4, 2026 (vendor advisory): https://www.veeam.com/kb4893
Canadian Centre for Cyber Security, Veeam security advisory (AV26-777), Update 1, Dec 2, 2026 (government advisory citing open-source reporting): https://www.cyber.gc.ca/en/alerts-advisories/veeam-security-advisory-av26-777
BleepingComputer, "Hackers now exploiting critical Veeam flaws patched in August," Dec 4, 2026 (news report): https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/
SecurityWeek, "Year-Old Veeam Vulnerability Exploited in Fresh Ransomware Attacks," Jul 12, 2024 (news report relaying Group-IB and BlackBerry research): https://www.securityweek.com/year-old-veeam-vulnerability-exploited-in-fresh-ransomware-attacks/
BleepingComputer, "Akira and Fog ransomware now exploit critical Veeam RCE flaw," Oct 10, 2024 (news report relaying Sophos X-Ops incident response findings): https://www.bleepingcomputer.com/news/security/akira-and-fog-ransomware-now-exploiting-critical-veeam-rce-flaw/
CISA and partners, #StopRansomware: Akira Ransomware (AA24-109A), last revised Nov 13, 2025 (government advisory): https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-109a
Microsoft Threat Intelligence, "Ransomware operators exploit ESXi hypervisor vulnerability for mass encryption," Jul 29, 2024 (vendor threat report): https://www.microsoft.com/en-us/security/blog/2024/07/29/ransomware-operators-exploit-esxi-hypervisor-vulnerability-for-mass-encryption/
Google Threat Intelligence Group, "From Help Desk to Hypervisor: Defending Your VMware vSphere Estate from UNC3944," Jul 23, 2025 (vendor threat report): https://cloud.google.com/blog/topics/threat-intelligence/defending-vsphere-from-unc3944/
Huntress, "A Catastrophe For Control: Understanding the ScreenConnect Authentication Bypass (CVE-2024-1709 & CVE-2024-1708)," Feb 21, 2024 (vendor research): https://www.huntress.com/blog/a-catastrophe-for-control-understanding-the-screenconnect-authentication-bypass
CISA, "Ransomware Actors Exploit Unpatched SimpleHelp Remote Monitoring and Management to Compromise Utility Billing Software Provider" (AA25-163A), Jun 12, 2025 (government advisory): https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-163a
Microsoft Learn, Securing privileged access: Enterprise access model (vendor documentation): https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model
CISA, BOD 23-02 Implementation Guidance: Mitigating the Risk from Internet-Exposed Management Interfaces, Jun 13, 2023 (government directive guidance): https://www.cisa.gov/news-events/directives/bod-23-02-implementation-guidance-mitigating-risk-internet-exposed-management-interfaces
Veeam Help Center, Securing Backup Infrastructure, Veeam Backup & Replication 13 User Guide (vendor documentation): https://helpcenter.veeam.com/docs/vbr/userguide/securing_backup_infrastructure.html
Veeam, Security Best Practice Guide, Immutability (vendor documentation): https://bp.veeam.com/security/System-Resilience/Backup-Data-Hardening/Immutability.html

#DFIR #IncidentResponse #BackupSecurity
