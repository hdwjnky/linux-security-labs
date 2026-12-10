\# SSH Security Lab



A full-lifecycle SSH security project on an isolated VMware network: attack a Linux server over SSH to demonstrate the credential-guessing threat, evaluate a reactive defense and find its limits, then harden the server to eliminate the attack surface entirely — and verify the hardening holds.



> ⚠️ \*\*Ethics \& scope:\*\* Every system is owned by me and runs on a fully isolated host-only virtual network with no route to the internet or any production network. No external or third-party systems were targeted.



\---



\## Lab Environment



| Role | System | IP (VMnet2, /27 host-only) |

|------|--------|-----------------------------|

| Attacker | Kali Linux | 172.19.201.30 |

| Target | Ubuntu Server 24.04 | 172.19.201.3 |

| Router | Router VM | 172.19.201.1 |

| Management host | Windows PC | 172.19.201.2 |



\*\*Hypervisor:\*\* VMware Workstation · \*\*Isolation:\*\* VMnet2 host-only, no external connection, static addressing.



!\[Host-only network](screenshots/01-network-hostonly.png)

\*VMnet2 host-only with no external connection — all attack traffic is sealed off from the production network and internet.\*



!\[ICMP allow-list](screenshots/02-icmp-allowlist.png)

\*Baseline hardening carried in from an earlier lab: ICMP echo-requests accepted only from an explicit `Echoes\_Allowed` set (management host and router).\*



\---



\## Part 1 — The Threat: SSH Password Guessing



With password authentication enabled, two accounts were created to contrast password strength: `weakuser` with a policy-compliant but predictable password (`Password123!` — 12 chars, 4 character classes), and `stronguser` with a long random password. Hydra was run against SSH from Kali with a targeted wordlist.



!\[Weak account cracked](screenshots/03-hydra-weak-cracked.png)

\*The weak account's password was recovered in \~5 seconds. It passed the 12-character / 3-class complexity policy yet still fell, because it was predictable.\*



!\[Strong account held](screenshots/04-hydra-strong-held.png)

\*The same attack against the strong account exhausted the wordlist with `0 valid password found`.\*



\---



\## Part 2 — Detection



Every attempt is recorded in `/var/log/auth.log` — the defender's view.



!\[Failed logins](screenshots/05-auth-failed-logins.png)

\*Repeated failed logins against both accounts from 172.19.201.30, several within the same second — the signature of an automated tool, not a human. Failures for real vs nonexistent usernames are logged differently, which can allow username enumeration.\*



!\[The breach](screenshots/06-auth-accepted-breach.png)

\*The compromise itself: `Accepted password for weakuser` from the attacker's IP, buried among the failures. In a real investigation, this is the line that confirms a breach.\*



\---



\## Part 3 — Reactive Defense (fail2ban) and Its Limit



`fail2ban` was configured to ban an IP after 3 failed attempts. This is where the lab's key finding emerged.



!\[fail2ban reactive limit](screenshots/07-fail2ban-reactive-limit.png)

\*fail2ban is \*\*reactive\*\*: it bans only after the failure threshold plus a short detection delay. Because the weak password sat at guess #4, it was cracked \*\*before\*\* the ban engaged — the attacker was banned immediately afterward (added to the nftables block set), but the account was already compromised on that run.\*



!\[Attacker locked out](screenshots/08-attacker-locked-out.png)

\*Once banned, a fresh connection from the attacker is refused where it previously got a password prompt. fail2ban stops sustained attacks — but it could not save a weak password that fell in the first few guesses.\*



\*\*Conclusion:\*\* fail2ban is a useful layer, not a cure. The durable fix is to remove the password-guessing vector altogether — which is what Part 4 does.



\---



\## Part 4 — Hardening: Eliminating the Attack Surface



Each control below closes a specific weakness demonstrated above.



\*\*Disable legacy protocol (SSHv1):\*\*

!\[SSHv1 disabled](screenshots/09-sshv1-disabled.png)

\*`ssh -1` is rejected — only the modern, secure SSHv2 is accepted.\*



\*\*Verify host identity:\*\*

!\[Host key verification](screenshots/10-host-key-verification.png)

\*The server's ED25519 host-key fingerprint matches the one the client is asked to confirm on first connect, protecting against man-in-the-middle impersonation.\*



\*\*Generate the key pair:\*\*

!\[SSH key generation](screenshots/20-ssh-keygen.png)

\*An ECDSA key pair is generated (recommended 384-bit). The private key stays on the client; only the public key is copied to the server.\*



\*\*Key-based authentication with a login banner:\*\*

!\[Key login + banner](screenshots/11-key-login-banner.png)

\*Logins require an ECDSA key with a passphrase, and a legal banner is shown before authentication.\*



\*\*Disable password authentication entirely:\*\*

!\[Password login denied](screenshots/12-password-login-denied.png)

\*This is the real fix for Part 1's attack. The Windows host — which has no authorized key — is denied with `Permission denied (publickey)`. With password auth

