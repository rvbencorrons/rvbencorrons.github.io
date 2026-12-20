---
layout: post
title: "Building my first IDS with Suricata (and catching myself)"
date: 2026-12-20
---

## The goal

Build a small, isolated "company network" at home, put an IDS on it, attack it from a Kali machine and see what gets detected... and what doesn't.

## The lab

| Machine | IP | Role |
|---|---|---|
| Windows host | 192.168.50.1 | Analyst workstation |
| ids01 (Ubuntu Server 24.04) | 192.168.50.128 | Server + Suricata IDS |
| Kali Linux | 192.168.50.129 | Attacker |

Everything runs on VMware Workstation. The lab lives on its own host-only network (VMnet2), completely isolated from my home network, so no "attacks" ever leave the lab. The IDS has a second NIC (NAT) only to download updates and rules.

Small hardening details from day one: no sound card or unused hardware on the server, no extra packages, a non-generic admin username, and changing Kali's default password.

## What broke (and how I fixed it)

After installing **Suricata 8.0.9**, the service refused to start. Instead of guessing, I read the log:

```
Error: af-packet: eth0: failed to find interface: No such device
Warning: No rule files match the pattern /var/lib/suricata/rules/suricata.rules
```

Two problems:
1. The default config listens on `eth0`, but my interfaces are `ens33` and `ens34`. Fixed by setting `interface: ens34` (the lab NIC) and `HOME_NET: "[192.168.50.0/24]"`.
2. Zero rules loaded. Fixed with `suricata-update`, which downloaded the **ET Open** ruleset: ~54,000 active signatures.

Lesson: **always read the logs first**, and validate config changes with `suricata -T` before restarting.

## First alerts (before attacking anything)

```
ET INFO Possible Kali Linux hostname in DHCP Request Packet
```

Every time Kali booted or renewed its IP, it announced its hostname "kali" over DHCP, and Suricata flagged it. The attacker gave itself away before doing anything.

## Attacking myself with Nmap

I ran `nmap -sS -sV -O` from Kali against ids01:

| Attacker action | Detected? |
|---|---|
| SYN port scan (`-sS`) | ❌ No |
| Service detection (`-sV`) | ❌ No |
| OS detection (`-O`) | ✅ Yes (ICMP code 9 + TCP wscale anomalies) |
| Kali hostname via DHCP | ✅ Yes |

No alert said "Nmap": I had to **correlate** low-priority anomalies coming from the same source in short bursts. And the port scan itself went completely unnoticed: a detection gap.

## Closing the gap: my own rule

```
alert tcp any any -> $HOME_NET any (msg:"LAB - Possible TCP SYN port scan"; flow:stateless; flags:S,12; threshold:type both, track by_src, count 20, seconds 5; classtype:attempted-recon; metadata:mitre_technique_id T1046; sid:1000001; rev:1;)
```

In plain English: *alert once if the same IP sends 20+ SYN packets to my network in under 5 seconds.* The threshold avoids flooding the analyst with 1,000 identical alerts (alert fatigue).

Result after re-running `nmap -sS`:

```
[1:1000001:1] LAB - Posible escaneo de puertos TCP SYN ... 192.168.50.129 -> 192.168.50.128
```

Gap closed. ✅

## Lessons learned

- Read the logs before touching anything.
- Back up config files and validate before applying changes.
- Logs use UTC: Kali showed 06:11 -0500 and Suricata 11:11 UTC, the same moment.
- A good rule is not just about detecting, but about not drowning the analyst in noise.

## Next up

Sending these alerts to **Wazuh SIEM** to get dashboards, correlation and MITRE ATT&CK mapping.
