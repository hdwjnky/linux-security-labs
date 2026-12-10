# 📁 Linux Security Labs

Hands-on security labs I built in an isolated VMware home lab, practicing offensive and defensive skills on Linux. Each lab is self-contained with its own write-up, commands, and screenshots.

| # | Lab | What it covers |
|----|-----|----------------|
| 01 | [SSH Security Lab](ssh-security-lab/) | Attacking SSH credentials with Hydra, detecting it in auth.log, testing fail2ban's reactive limit, then hardening the server (key-only auth, SSHv1 off, forwarding off, SFTP chroot, ufw + TCP Wrappers, access control) to eliminate the attack surface |
| 02 | [nftables Firewall](nftables-firewall/) | Building a default-deny nftables ruleset, attacking it from Kali with TCP window and null scans, and checking rule counters, firewall logs, and SSH blocking |
| 03 | [firewalld Hardening](firewalld-hardening/) | firewalld zones and rich rules, restricting ICMP to an admin allow-list with ipsets, drop logging, verified against Kali scans and pings |

## Environment

Every lab runs on an isolated host-only VMware network (VMnet2) — no traffic reaches my home network or the internet. A typical setup is a Kali attacker, an Ubuntu target, and supporting VMs.

## Skills Demonstrated

Linux hardening · firewalls (nftables, firewalld) · password attacks and defense (Hydra, fail2ban) · log analysis · access control · secure isolated lab design

---

*All testing was done on virtual machines I own. Never test against systems you do not own or have explicit permission to test.*
