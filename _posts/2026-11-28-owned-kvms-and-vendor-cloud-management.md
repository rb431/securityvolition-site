---
layout: post
title: Owned KVMs and Vendor Cloud Management
date: 2026-11-28T09:20:01-05:00
tags: [edge-devices, tactical]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7532448216919859200/
source: https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/
type: post
---

Quick question for anyone running IT for a small office or a lab: do you know how many little KVM-over-IP boxes are plugged into your servers right now?

GL.iNet says attackers abused a flaw in its GoodCloud remote management service to push malware to customers' routers and KVM devices. The cloud side is fixed. The malware already sitting on infected devices isn't, and nobody knows yet whether attackers reached the computers behind those KVMs. An owned KVM is a keyboard, a screen and often a power button for whoever holds it, sitting below anything your EDR can see.

For responders, two points from the guidance stand out. Preserve evidence before you reset anything. And don't restore the old config afterward, because the developers of the community cleanup tool warn that malicious files in config directories can survive a normal firmware upgrade.

The control you should push: treat vendor cloud management on network and out-of-band gear as remote access, because that's what it is. In practice, that means:
- An inventory of every device phoning home to a vendor cloud, including the travel router somebody brought from home
- Cloud management turned off unless it has a named owner and a reason
- KVMs on an isolated management network, reachable only through your normal privileged access path
- These devices in scope for your next compromise assessment

https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/

#DFIR #IncidentResponse
