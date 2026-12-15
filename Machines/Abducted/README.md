# Hack The Box — Abducted

![Hack The Box](https://img.shields.io/badge/Platform-Hack%20The%20Box-black?style=for-the-badge&logo=hackthebox)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-Linux-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-User%20%7C%20Root-success?style=for-the-badge)

## Overview

| Field | Details |
|---|---|
| Machine | Abducted |
| Platform | Hack The Box |
| Operating System | Linux |
| Difficulty | Medium |
| IP Address | `10.129.28.158` |
| User | `scott` / `marcus` |
| Privilege Escalation | SUID Bash |
| Final Status | User + Root |

## 1. Initial Reconnaissance

The first step was to identify the target's exposed services and determine the available attack surface.

```bash
nmap -sC -sV -oN nmap_initial 10.129.28.158
```

### Scan Results

The scan identified SSH and SMB services:

- `22/tcp` — OpenSSH 9.6p1
- `139/tcp` — Samba
- `445/tcp` — Samba
- `5877/tcp` — Filtered

![Initial Nmap Scan](Screenshots/01-nmap-initial.png)

## 2. SMB Enumeration

After identifying SMB, I performed additional enumeration to inspect the supported protocols and security configuration.

```bash
nmap --script smb-os-discovery,smb-protocols,smb2-security-mode -p445 -oN nmap_smb 10.129.28.158
```

### Findings

- Multiple SMB dialects were supported.
- SMB signing was enabled but not required.
- The SMB service became a key area for further investigation.

![SMB Protocol Enumeration](Screenshots/02-smb-protocol-enumeration.png)

## 3. RPC Enumeration

I continued by querying the SMB RPC interface to enumerate available account information.

```bash
rpcclient -U scott -I 10.129.28.158
```

Inside the RPC shell:

```bash
querydispinfo
```

### Findings

The query revealed account information associated with:

- Username: `scott`
- Display Name: `Scott Mercer`

![RPC Query Display Information](Screenshots/03-rpcclient-querydispinfo.png)

## 4. SMB Share Access Testing

Next, I tested whether the `projects` share allowed anonymous access.

```bash
smbclient //10.129.28.158/projects -N
```

### Result

The server rejected the anonymous connection:

```text
tree connect failed: NT_STATUS_ACCESS_DENIED
```

This indicated that anonymous access was restricted.

![SMB Access Denied](Screenshots/04-smbclient-access-denied.png)

## 5. Initial Access — Printer Service

Further investigation of the exposed services led to a command-injection vulnerability in the printer service.

This provided an initial limited shell running as:

```text
nobody
```

The initial shell was limited, so further enumeration was required to identify credentials and possible privilege escalation paths.

## 6. Credential Discovery — Rclone

During post-exploitation enumeration, I discovered an Rclone configuration file:

```text
/opt/offsite-backup/rclone.conf
```

The stored configuration contained credentials that could be recovered using:

```bash
rclone reveal
```

The recovered credentials provided an opportunity to authenticate over SSH as `scott`.

## 7. Lateral Movement — Scott to Marcus

After obtaining access as `scott`, I investigated the Samba configuration and discovered a misconfiguration involving the `transfer` share.

The combination of Samba settings, including `wide links` and `force user`, allowed access to Marcus's home directory.

This made it possible to write an SSH public key into:

```text
~marcus/.ssh/authorized_keys
```

I then authenticated as `marcus` using the corresponding private key.

## 8. Privilege Escalation — Marcus to Root

While enumerating privileged services, I identified a systemd-related misconfiguration involving the `smbd` service.

By abusing the service override mechanism, I was able to configure `/bin/bash` with the SUID permission.

The final privilege escalation was performed using:

```bash
/bin/bash -p
```

### Root Access

The resulting shell provided root privileges.

```bash
whoami
```

Expected identity:

```text
root
```

## 9. Attack Path Summary

```text
Initial Reconnaissance
        |
        v
SMB / RPC Enumeration
        |
        v
Printer Service Command Injection
        |
        v
Initial Shell — nobody
        |
        v
Rclone Credential Discovery
        |
        v
SSH Access — scott
        |
        v
Samba Misconfiguration
        |
        v
SSH Access — marcus
        |
        v
systemd Service Override Abuse
        |
        v
SUID Bash
        |
        v
ROOT
```

## 10. Lessons Learned

- Enumerate every exposed service carefully.
- SMB and RPC can reveal useful information about users and system configuration.
- Configuration files may contain recoverable credentials.
- Misconfigured Samba shares can create lateral movement opportunities.
- systemd service permissions and overrides should be reviewed during privilege escalation enumeration.
- Always validate the impact of discovered misconfigurations.

## Evidence

The screenshots included in this writeup document the initial reconnaissance and SMB/RPC enumeration stages. The later exploitation stages are described from the preserved lab notes; original terminal screenshots for those stages can be added when available.

---

**Machine:** Abducted  
**Platform:** Hack The Box  
**Result:** User + Root  
**Writeup:** Completed
