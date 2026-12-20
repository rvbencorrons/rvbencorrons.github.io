---
layout: post
title: "Building my first IDS with Suricata (and catching myself)"
date: 2026-12-20
---

---
layout: post
title: "Building my first IDS with Suricata (and catching myself)"
date: 2026-12-20
---

So this weekend I finally sat down and built the lab I'd been thinking about for a while. The idea was simple: set up a tiny fake company network at home, put an IDS in the middle, attack it from Kali and see what actually gets caught. Spoiler: less than I expected at first.

## The setup

Nothing fancy. My desktop, VMware Workstation and two VMs:

- **ids01**: Ubuntu Server 24.04 running Suricata, IP 192.168.50.128
- **Kali**: the bad guy, 192.168.50.129
- My Windows host sits on the same lab network as 192.168.50.1

I created a separate host-only network (VMnet2) just for the lab, so nothing I do in there touches my real home network. The Ubuntu box has a second NIC on NAT only so it can pull updates and rules.

First small "problem" of the day: VMware decided to show up in French. Turns out you can force English by renaming the `messages\fr` folder in the install directory. Not exactly security work, but it counts as troubleshooting, right?

While installing Ubuntu I also noticed the installer only gave half the disk to the root volume (about 11 GB out of 23). For a box whose whole job is writing logs, that would have filled up fast, so I extended it to the full size before continuing. I also removed the sound card from the VM, skipped all the optional packages and didn't use "admin" as username. Small things, but they add up.

## Suricata didn't want to start

Installed Suricata 8.0.9 from the OISF repo, checked the service... `failed`. Great start.

Instead of googling random fixes I went to the log first:

```
Error: af-packet: eth0: failed to find interface: No such device
Warning: No rule files match the pattern /var/lib/suricata/rules/suricata.rules
```

So, two things. The default config listens on `eth0`, but my interfaces are called `ens33` and `ens34`. And on top of that it had zero rules loaded, so even if it started it would have been watching everything and detecting nothing.

Fix: backed up `suricata.yaml`, set `HOME_NET` to `192.168.50.0/24`, changed the interface to `ens34` (the lab one) and ran `suricata-update` to get the ET Open ruleset. About 54,000 rules active after that. Restarted, and this time it came up fine.

## It caught Kali before I even attacked

I opened `fast.log` with `tail -f` and before running a single command from Kali, this showed up:

```
ET INFO Possible Kali Linux hostname in DHCP Request Packet
```

Every time Kali booted (and I rebooted it a few times, long story involving a password I forgot and a VM I had to rebuild) it asked for an IP and basically said "hi, my name is kali". Funny, but also a good reminder: in a real company, a box called "kali" showing up on the network is something you'd want to know about.

## Scanning my own server

From Kali I ran:

```
sudo nmap -sS -sV -O 192.168.50.128
```

Nmap found what you'd expect: only SSH open, the exact OpenSSH version, Linux, and even that it was a VMware VM. All in 16 seconds.

On the Suricata side I got a bunch of these:

```
SURICATA ICMPv4 unknown code
SURICATA TCP wscale over maximum
```
![Nmap scan from Kali (bottom) and Suricata alerts on ids01 (top)](/assets/img/nmap-vs-suricata.png)
None of them says "Nmap" anywhere. They're low priority anomalies, but they all came from the same IP in short bursts, about five times in a row. That's Nmap's OS detection retrying with weird packets (ICMP with code 9, TCP options over the limit). You only see it if you look at the pattern and not at each alert alone.

What really surprised me was what *didn't* show up. The port scan itself, a thousand SYN packets, triggered nothing. ET Open doesn't alert on a plain SYN scan by default, probably because it would be way too noisy in a real network. So there was my first detection gap.

## Writing my own rule

I created a `local.rules` file (so `suricata-update` doesn't overwrite it) with this:

```
alert tcp any any -> $HOME_NET any (msg:"LAB - Posible escaneo de puertos TCP SYN"; flow:stateless; flags:S,12; threshold:type both, track by_src, count 20, seconds 5; classtype:attempted-recon; metadata:mitre_technique_id T1046; sid:1000001; rev:1;)
```

(Yes, the message is in Spanish. My lab, my rules.)

Basically: if the same IP sends 20 or more SYN packets to my network in 5 seconds, alert once. The threshold part matters, otherwise one scan would give me hundreds of identical alerts, and that's exactly how analysts end up ignoring things.

Adding it to the config wasn't smooth either. I managed to duplicate the `rule-files:` line in the YAML and messed up the indentation. Luckily I checked with `grep` and `suricata -T` before restarting, so the IDS never went down. After fixing it, the test showed 53,763 rules loaded. One more than before. Mine.

Ran `nmap -sS` again and:

```
[1:1000001:1] LAB - Posible escaneo de puertos TCP SYN [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.50.129:42430 -> 192.168.50.128:23
```
![My custom Suricata rule catching the SYN scan](/assets/img/custom-rule-alert.png)
One alert, right source, right target. Honestly, that felt great.

## What I'm taking from this

The logs tell you what's wrong almost every time, you just have to read them before touching stuff. Test configs before applying them. Timestamps are in UTC (Kali said 06:11, Suricata said 11:11, same moment), which already makes me understand why SOCs are strict about that. And having 54k rules doesn't mean you're covered: you only know what you detect when you actually test it.

Next step is sending all of this to Wazuh, so I can stop staring at a terminal and start correlating things properly.


Sending these alerts to **Wazuh SIEM** to get dashboards, correlation and MITRE ATT&CK mapping.
roperly.


Sending these alerts to **Wazuh SIEM** to get dashboards, correlation and MITRE ATT&CK mapping.
