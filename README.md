\# Linux Security Labs



A collection of hands-on labs practicing offensive and defensive security on isolated Linux systems in a VMware home lab. Each lab is self-contained with its own write-up and screenshots.



\## Labs



\### \[SSH Security Lab](ssh-security-lab/)

Full lifecycle on an SSH server: brute-force the credentials with Hydra, detect the attack in the logs, test fail2ban and find its reactive limit, then harden the server (key-only auth, SSHv1 off, forwarding disabled, SFTP chroot, ufw + TCP Wrappers, access control) to eliminate the attack surface — and verify it holds.



\### \[nftables Firewall](nftables-firewall/)

Building and testing an nftables firewall, validated with Kali port scans.



\### \[firewalld Hardening](firewalld-hardening/)

Host hardening with firewalld rules and service restriction.



\---



\*All labs run on an isolated host-only network. No external or third-party systems are ever targeted.\*



\---



\## Skills



Linux hardening · password attacks \& defense · log analysis · nftables / firewalld / TCP Wrappers · fail2ban · Hydra · secure lab design

