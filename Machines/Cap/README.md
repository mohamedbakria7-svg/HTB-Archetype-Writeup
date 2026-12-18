# Hack The Box — Cap

## Machine Information

| Field | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Cap |
| Operating System | Linux |
| Difficulty | Easy |
| Initial Access | IDOR / FTP Credentials |
| Privilege Escalation | Linux Capabilities |
| User | Nathan |
| Final Status | User + Root |

---

## 1. Initial Reconnaissance

Start by identifying the exposed TCP services and their versions.

### Nmap Scan

```bash
nmap -sC -sV -oN nmap_initial.txt <TARGET_IP>
```

**Command explanation:**

- `-sC`: Runs Nmap's default scripts.
- `-sV`: Identifies service versions.
- `-oN`: Saves the scan in normal output format.
- `<TARGET_IP>`: The IP assigned by the current HTB instance.

### Nmap Results

![Nmap Reconnaissance](01-nmap-recon.png)

**Analysis:**

The scan identifies the exposed services and provides the initial attack surface.

The documented Cap attack path involves the following services:

| Port | Service | Relevance |
|---|---|---|
| 21/tcp | FTP (vsftpd 3.0.3) | FTP authentication traffic |
| 22/tcp | SSH | Remote access |
| 80/tcp | HTTP (Gunicorn) | Security Dashboard and packet captures |

These services provide the starting point for further enumeration.

Do not include an old target IP in the public write-up because HTB instance addresses can change.

---

## 2. Web Enumeration — Security Dashboard

After identifying the HTTP service, open the web application in a browser.

```text
http://<TARGET_IP>/
```

The application exposes a Security Dashboard and a Security Snapshot feature.

### Security Dashboard and IDOR

![Web Dashboard and IDOR](02-web-idor.png)

**Analysis:**

Inspect the generated capture link and pay attention to the resource identifier in its URL.

The vulnerable resource pattern is:

```text
/data/<ID>
```

The issue is an Insecure Direct Object Reference (IDOR).

By changing the resource identifier, it may be possible to access a capture belonging to another user without proper authorization checks.

A commonly documented test uses an earlier identifier such as:

```text
/data/0
```

Verify the behavior against the live lab and preserve the actual request and response as evidence.

**Why is this important?**

The vulnerability provides access to packet captures that may contain sensitive network information.

---

## 3. PCAP Analysis — FTP Credential Discovery

After accessing the packet capture, download it and analyze it locally.

Do not upload the PCAP file to GitHub because it may contain credentials and other sensitive information.

### FTP Traffic Analysis

```bash
tshark -r <capture.pcap> -Y 'ftp' -T fields \
-e frame.number -e ip.src -e ip.dst \
-e ftp.request.command -e ftp.request.arg
```

**Command explanation:**

- `-r`: Reads the local capture file.
- `-Y 'ftp'`: Filters FTP packets.
- `-T fields`: Displays selected fields.
- `-e`: Specifies the fields to display.

### PCAP Analysis Results

![PCAP FTP Analysis](03-pcap-ftp.png)

**Analysis:**

The packet capture contains FTP communication with authentication information.

FTP does not encrypt authentication data by default, which means credentials can potentially be recovered by inspecting the captured traffic.

These credentials provide a possible route to remote access.

Keep the recovered password out of screenshots and the public repository.

---

## 4. Initial Access — SSH

Using the recovered credentials, authenticate to the target through SSH.

### SSH Connection

```bash
ssh nathan@<TARGET_IP>
```

After connecting, verify the account and host context:

```bash
whoami
id
hostname
```

### SSH Access — Nathan

![SSH Access Nathan](04-ssh-nathan.png)

**Analysis:**

Successful authentication provides an interactive shell as the user `nathan`.

This confirms that the credentials recovered from the FTP traffic can be used to access the target system.

**Key lesson:**

Credential exposure through one service can become an entry point to another service.

The user-level objective was successfully completed.

Do not publish the recovered password or user flag.

---

## 5. Privilege Escalation Enumeration — Linux Capabilities

After obtaining initial access, investigate possible privilege escalation paths.

First, inspect permitted sudo commands:

```bash
sudo -l
```

Then enumerate Linux file capabilities:

```bash
getcap -r / 2>/dev/null
```

**Command explanation:**

- `getcap`: Displays file capabilities.
- `-r`: Searches recursively.
- `/`: Starts the search from the filesystem root.
- `2>/dev/null`: Suppresses permission-related error messages.

### Capability Discovery

![Linux Capability Discovery](05-capability-discovery.png)

**Analysis:**

The documented finding is:

```text
/usr/bin/python3.8 = cap_setuid+ep
```

Linux capabilities divide traditional root privileges into smaller permissions.

The `cap_setuid` capability allows a process to change its user ID.

When this capability is assigned to a general-purpose interpreter such as Python, a user who can execute that interpreter may be able to change the process UID to 0.

This discovery provides the privilege escalation path.

---

## 6. Privilege Escalation — Python cap_setuid

The discovered capability allows Python to change its process UID.

### Python Exploitation

```bash
/usr/bin/python3.8 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

### Python setuid Results

![Python setuid Exploitation](06-python-setuid.png)

**Analysis:**

The command uses Python's `os` module.

- `os.setuid(0)`: Changes the process UID to 0.
- `os.system("/bin/bash")`: Starts a Bash shell.

Because Python possesses the `cap_setuid` capability, it can perform this operation without requiring an existing root shell.

This provides a shell with root privileges.

---

## 7. Root Verification

After obtaining the elevated shell, verify the resulting identity.

### Verify Root Access

```bash
whoami
id
```

Then retrieve the root flag locally:

```bash
cat /root/root.txt
```

### Root Verification Results

![Root Verification](07-root-verification.png)

**Analysis:**

The `whoami` command confirms the current account.

The `id` command provides additional confirmation that the shell is running with UID 0.

Successfully accessing `/root/root.txt` confirms completion of the root-level objective.

Do not include the actual root flag value in the public repository.

---

## 8. Lessons Learned

This machine demonstrates several important penetration testing concepts:

- **Nmap Enumeration:** Identifying exposed services and versions.
- **IDOR:** Understanding the importance of object-level authorization.
- **PCAP Analysis:** Investigating captured network traffic.
- **FTP Security:** Understanding the risks of plaintext authentication.
- **Credential Reuse:** Using exposed credentials to access another service.
- **SSH:** Establishing remote access to Linux systems.
- **Linux Capabilities:** Identifying dangerous permissions assigned to executables.
- **Privilege Escalation:** Exploiting `cap_setuid` through Python.

---

## 9. Conclusion

Cap demonstrates how multiple security weaknesses can be chained together to achieve complete system compromise.

The attack path begins with an IDOR vulnerability in the web application, which exposes a packet capture containing FTP authentication information.

The recovered credentials provide SSH access as `nathan`.

Finally, an incorrectly assigned Linux capability on the Python interpreter allows privilege escalation to root.

**Final Result: User + Root**

---

## Evidence and Security Notes

- Use personal screenshots captured during the lab.
- Redact passwords, credentials, cookies, and tokens.
- Never publish user or root flag values.
- Do not upload PCAP files or private keys.
- Avoid including outdated HTB target IP addresses.
- Verify every command and finding against the actual lab evidence.

## Completion Checklist

- [x] Nmap reconnaissance screenshot.
- [x] Web Dashboard and IDOR screenshot.
- [x] PCAP and FTP analysis screenshot.
- [x] SSH access screenshot.
- [x] Linux capabilities screenshot.
- [x] Python privilege escalation screenshot.
- [x] Root verification screenshot.
