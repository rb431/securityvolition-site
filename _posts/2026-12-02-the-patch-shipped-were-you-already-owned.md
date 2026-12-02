---
layout: post
title: "The Patch Shipped. Were You Already Owned?"
date: 2026-12-02T10:17:01-05:00
tags: [DFIR, IncidentResponse, VulnerabilityManagement]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7533912112960610305/
source: https://www.securityweek.com/drupal-installer-patch-left-a-gap-attackers-are-already-exploiting/
type: post
---

On November 25, Drupal warned that its November 18 installer patch (SA-CORE-2026-017, CVE-2026-132165) left a gap attackers are already using. CISA had added that CVE to KEV the day before. The new flaw is CVE-2026-136716 (SA-CORE-2026-019). Drupal wrote that "certain sites in unusual or incomplete install states remain vulnerable to site takeover following that advisory, including production sites." It added, "It is not apparent in the user interface if a site is in the affected vulnerable state, and sites that are already compromised may no longer be in the vulnerable state." The fix is in 11.4.14, 11.3.23, and 10.6.23. Production sites must run an update hook after upgrading.

"Patched" on the ticket does not tell you whether anyone got in first. Drupal later reported the original flaw was exploited on live sites as early as November 19 at 2:00 PM ET (19:00 UTC). See, patching does not evict anyone who already got in. For an internet-facing KEV item, the patch starts the review.

The bar here:
- Confirm the fixed version and that the update hook ran.
- Confirm installer and setup endpoints are not reachable in production.
- Review web and auth logs back to November 18, plus new admin accounts and changed files.
- A named owner signs off before the ticket closes.

You weren't done when the patch shipped.

https://www.securityweek.com/drupal-installer-patch-left-a-gap-attackers-are-already-exploiting/

#DFIR #IncidentResponse #VulnerabilityManagement
