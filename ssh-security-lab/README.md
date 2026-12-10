\# SSH Security Lab: Attack, Harden, and Validate



\*\*Course:\*\* ITSY 2300 — Operating System Security  

\*\*Tools:\*\* Kali Linux, Hydra, OpenSSH, fail2ban, ufw, TCP Wrappers, VMware Workstation  

\*\*Environment:\*\* Isolated host-only VMware network (VMnet2, /27)



> Built on and extended from my ITSY 2300 SSH hardening lab (L7). All testing was done on virtual machines I own, on an isolated network.



\## Overview



I attacked my own Ubuntu server over SSH to show how weak credentials fall, reviewed the attack in the logs, tested fail2ban and found where it fails, then hardened the server to remove the attack surface entirely and verified the hardening held. The goal was to see both sides: break in first, then make breaking in impossible.



\## Lab Environment



| Host | Role | IP |

|------|------|----|

| Kali Linux | Attacker | 172.19.201.30 |

| Ubuntu Server 24.04 | Target | 172.19.201.3 |

| Router VM | Router | 172.19.201.1 |

| Windows PC | Management host | 172.19.201.2 |



The whole lab runs on VMnet2, host-only with no external connection, so no traffic can leave to my home network or the internet. ICMP was already restricted to an allow-list from an earlier lab.



!\[Host-only network](screenshots/01-network-hostonly.png)

!\[ICMP allow-list](screenshots/02-icmp-allowlist.png)



\---



\## 1. Attack: SSH Password Guessing



I created two accounts to compare password strength: `weakuser` with a password that passes the server's policy but is predictable (`Password123!` — 12 chars, 4 character classes), and `stronguser` with a long random password. With password authentication still enabled, I ran Hydra from Kali against SSH using a targeted wordlist.



```bash

hydra -l weakuser -P passwords.txt -t 4 -V ssh://172.19.201.3

```



The weak account fell on the 4th guess in about 5 seconds — even though the password met a 12-character, 3-class complexity policy, it was still predictable. The same attack against the strong account ran through the whole list and found nothing.



!\[Weak account cracked](screenshots/03-hydra-weak-cracked.png)

!\[Strong account held](screenshots/04-hydra-strong-held.png)



\---



\## 2. Detection



Every attempt lands in `/var/log/auth.log`. This is what I would look at as a defender.



```bash

sudo grep "Failed password" /var/log/auth.log

sudo grep "Accepted" /var/log/auth.log

```



The failures came in bursts from one IP, several in the same second — the fingerprint of an automated tool, not a person typing. Buried in them was the line that actually matters: `Accepted password for weakuser`, the moment of compromise. I also noticed real and nonexistent usernames are logged differently, which can let an attacker enumerate valid accounts.



!\[Failed logins](screenshots/05-auth-failed-logins.png)

!\[The breach](screenshots/06-auth-accepted-breach.png)



\---



\## 3. Reactive Defense: fail2ban and Its Limit



I configured fail2ban to ban an IP after 3 failed attempts.



```ini

\[sshd]

enabled  = true

maxretry = 3

findtime = 10m

bantime  = 1h

```



This is where I found the key lesson. fail2ban is \*\*reactive\*\* — it only bans after the threshold plus a short detection delay. Because my weak password sat at guess #4, it got cracked \*before\* the ban engaged. Kali was banned a moment later (added to the nftables block set), but the account was already compromised on that run. Once banned, a fresh connection from Kali was refused where it had just given a password prompt.



!\[fail2ban reactive limit](screenshots/07-fail2ban-reactive-limit.png)

!\[Attacker locked out](screenshots/08-attacker-locked-out.png)



fail2ban slows an attacker and stops sustained attacks, but it could not save a weak password that fell in the first few guesses. The real fix is to remove the password-guessing vector completely, which is what I did next.



\---



\## 4. Hardening the Server



Each step below closes a specific weakness from the attack above.



\### Disable legacy protocol (SSHv1)



```bash

ssh -1 student@172.19.201.3

```



SSHv1 is rejected — only the modern, secure SSHv2 is accepted.



!\[SSHv1 disabled](screenshots/09-sshv1-disabled.png)



\### Verify the host key



The server's ED25519 host-key fingerprint matches the one the client is asked to confirm on first connect, which protects against man-in-the-middle impersonation.



!\[Host key verification](screenshots/10-host-key-verification.png)



\### Generate a key pair



I generated an ECDSA key pair (recommended minimum 384-bit). The private key stays on the client; only the public key goes to the server.



!\[SSH key generation](screenshots/20-ssh-keygen.png)



\### Key-based login with a banner



Logins now require the key and its passphrase, and a legal banner is shown before authentication.



!\[Key login and banner](screenshots/11-key-login-banner.png)



\### Disable password authentication



This is the real fix for the attack in Part 1. I set `PasswordAuthentication no` in `sshd\_config`. The Windows host, which has no authorized key, is now denied with `Permission denied (publickey)`. With no password to guess, the brute-force vector is gone, not just slowed.



!\[Password login denied](screenshots/12-password-login-denied.png)



\### Verbose logging of key usage



With `LogLevel VERBOSE`, the log records which key fingerprint authenticated, giving a clear audit trail.



!\[Key auth in logs](screenshots/13-key-auth-in-logs.png)



\### Centralize the keys



I moved `AuthorizedKeysFile` to `/etc/ssh/authorized\_keys/`, so key management is controlled by the admin instead of living in each user's home directory.



!\[Centralized keys](screenshots/14-centralized-keys.png)



\### Idle session auto-logout



Idle sessions are now closed automatically (via `TMOUT`), so an unattended session can't be hijacked. By default SSH never times out — `ClientAliveInterval` is 0.



!\[Idle auto-logout](screenshots/15-idle-auto-logout.png)



\### Disable forwarding and tunneling



I turned off X11, TCP, gateway-ports, stream-local, and tunnel forwarding, so SSH can't be used to pivot through the host.



!\[Forwarding disabled](screenshots/16-forwarding-disabled.png)



\### Lock down home directory permissions



```bash

sudo chmod 700 /home/\*

```



Each home directory is now `drwx------`, so users can't read each other's files.



!\[Home directory permissions](screenshots/17-home-dir-perms.png)



\### SFTP-only chroot jail



The `max` account is restricted to SFTP with no shell and chrooted to its home — it can't get a shell or reach anything outside its directory, like `/etc`.



!\[SFTP chroot](screenshots/18-sftp-chroot.png)



\### Host firewall (ufw)



ufw restricts SSH to the lab subnet — a network-layer control alongside the host-based rule below.



!\[ufw firewall](screenshots/21-ufw-firewall.png)



\### Network-layer access control (TCP Wrappers)



I allowed SSH only from the management host and denied everything else:



```text

\# /etc/hosts.allow

SSHD: 172.19.201.2

\# /etc/hosts.deny

SSHD: ALL

```



Kali is now reset at the connection handshake, \*before\* authentication — the strongest form of restriction, since the attacker never reaches the login at all. I also set `AllowUsers`/`AllowGroups` whitelisting (a user has to match both to connect), disabled root login, and applied pending security updates after taking snapshots.



!\[TCP Wrappers](screenshots/19-tcp-wrappers.png)



\---



\## Key Takeaways



\- \*\*Complexity is not strength.\*\* `Password123!` passed a 12-character, 3-class policy and still cracked in seconds because it was predictable.

\- \*\*fail2ban is a layer, not a cure.\*\* As a reactive control it can't stop a weak password that falls in the first few guesses — it slows attackers, it doesn't eliminate the vector.

\- \*\*Remove the attack surface, don't just slow it.\*\* Disabling password authentication made the Part 1 attack impossible, not just slower.

\- \*\*Defense in depth works.\*\* ufw and TCP Wrappers block unauthorized hosts before authentication; key-only auth, chroot jails, forwarding limits, and idle timeouts each close a separate weakness.

\- \*\*Logging drives response.\*\* Different log signatures for valid vs invalid usernames enable enumeration; failure-then-success patterns and verbose key logging are what reveal a compromise.



\## Lessons Learned



A key generated on the wrong machine won't authenticate — the private key has to live on the client that's connecting. The attacker and target clocks were also an hour apart, which would make cross-system log correlation harder in a real investigation (NTP would fix it).



!\[Key generated on wrong machine](screenshots/22-keygen-wrong-machine.png)



\## Skills Demonstrated



Online password attacks (Hydra) · wordlist profiling · `/var/log/auth.log` analysis · SSH hardening (key auth, protocol and forwarding restriction, SFTP chroot, access control, ufw + TCP Wrappers) · fail2ban · defense in depth · secure isolated lab design



Related: \[nftables firewall lab](../nftables-firewall) · \[firewalld hardening lab](../firewalld-hardening)



\---



\## Disclaimer



All testing was performed on virtual machines I own, on an isolated host-only network. Never test SSH attacks against systems you do not own or have explicit permission to test.

