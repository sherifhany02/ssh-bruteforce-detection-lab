# SSH Brute-Force Detection and Hardening Lab

A hands-on home lab simulating a real-world SSH brute-force attack, detecting it through log analysis, and mitigating it with Fail2ban and SSH key-based authentication.

## Objective

Simulate an SSH brute-force attack against a Linux server in an isolated lab, detect the attack through authentication logs, automatically block the attacker, and harden the server so password-based attacks no longer work.

## Lab Environment

| Machine | Role | IP |
|---|---|---|
| Kali Linux (VMware) | Attacker | 192.168.246.133 |
| Ubuntu Server (VMware) | Target | 192.168.246.131 |

**Tools used:** OpenSSH, Hydra, Fail2ban, Linux authentication logs (`auth.log` / `journalctl`)

> All testing was performed on my own virtual machines, isolated on a local VMware network.

## Attack and Defense Flow

```
Kali (Hydra) --SSH brute force--> Ubuntu (OpenSSH)
                                     |-- auth.log   : detection
                                     |-- Fail2ban   : automatic blocking
                                     '-- SSH keys   : hardening
```

## Methodology

### 1. Prepare the target (Ubuntu)

Installed and configured the SSH and Fail2ban services, then created a test account with a deliberately weak password to simulate a vulnerable system.

```bash
sudo apt update
sudo apt install -y openssh-server fail2ban
sudo adduser testuser
ip a
```

### 2. Simulate the attack (Kali)

Ran a dictionary attack against the test account using Hydra with a small wordlist containing common weak passwords.

```bash
hydra -l testuser -P passwords.txt ssh://192.168.246.131
```

**Result:** Hydra recovered the valid password in a single pass, confirming the account was vulnerable to brute-forcing.

![Hydra attack result](screenshots/01-hydra-attack.png)
*Hydra successfully brute-forced the `testuser` SSH account.*

### 3. Detect the attack (Ubuntu)

Reviewed the authentication log to confirm the failed login attempts were recorded and could be traced back to the attacker's IP.

```bash
sudo grep "Failed password" /var/log/auth.log
```

**Result:** Multiple `Failed password for testuser` entries from the Kali IP (`192.168.246.133`), confirming the attack was detectable from server-side logs alone.

![auth.log failed password entries](screenshots/02-auth-log.png)
*Authentication log showing repeated failed login attempts from the attacking host.*

### 4. Block the attacker automatically (Fail2ban)

Configured a custom Fail2ban jail for SSH to ban any host exceeding 5 failed attempts within 10 minutes.

`/etc/fail2ban/jail.local`:
```ini
[sshd]
enabled  = true
maxretry = 5
findtime = 10m
bantime  = 10m
```

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

**Result:** After repeating the attack, Fail2ban automatically detected and banned the attacker's IP.

![Fail2ban banned IP](screenshots/03-fail2ban-banned.png)
*Fail2ban status showing the attacking IP under the banned list.*

### 5. Harden the server (SSH key authentication)

Replaced password authentication with SSH key-based authentication and disabled root login, closing the attack vector entirely.

```bash
# On Kali
ssh-keygen -t ed25519
ssh-copy-id hassa@192.168.246.131
ssh hassa@192.168.246.131
```

`/etc/ssh/sshd_config.d/00-hardening.conf`:
```
PasswordAuthentication no
PermitRootLogin no
```

```bash
sudo sshd -t
sudo systemctl restart ssh
sudo deluser --remove-home testuser
```

**Result:** Login succeeded instantly with no password prompt, and password authentication was fully disabled afterward.

![SSH key login success](screenshots/04-ssh-key-login.png)
*Logging in with an SSH key — no password required.*

## Results Summary

| Stage | Outcome |
|---|---|
| Attack simulation | Weak password recovered via Hydra in one pass |
| Detection | Attack fully traceable through `auth.log` |
| Blocking | Attacker IP automatically banned by Fail2ban |
| Hardening | Password login disabled; key-based login only |

## Skills Demonstrated

- Offensive security basics: dictionary/brute-force attacks (Hydra)
- Log analysis and incident detection (Linux auth logs)
- Intrusion prevention configuration (Fail2ban)
- Linux server hardening (SSH key authentication, disabling root login)

## Lessons Learned

- Weak passwords can be cracked in seconds even with a small wordlist — password policy matters as much as patching.
- Centralized, readable logs are the first line of defense; without them, this attack would have gone unnoticed.
- Automated blocking (Fail2ban) buys time, but the real fix is removing the vulnerable authentication method (passwords) entirely.
