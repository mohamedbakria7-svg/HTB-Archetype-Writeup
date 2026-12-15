# Hack The Box — Abducted

![Platform](https://img.shields.io/badge/Platform-Linux-black)
![Status](https://img.shields.io/badge/Status-User%20%2B%20Root-success)

## Machine Information

| Field | Value |
|---|---|
| Machine | Abducted |
| Target IP | `10.129.28.158` |
| Operating System | Linux |
| Difficulty | Medium |
| Status | User + Root Completed |
| Main Attack Surface | SMB / Samba |

---

## 1. Reconnaissance — Initial Nmap Scan

### Objective

Identify open ports and running services on the target.

### Command

```bash
nmap -sC -sV -oA initial 10.129.28.158
```

### Terminal Output

![Initial Nmap Scan](Screenshots/01-nmap-initial.webp)

### Results

| Port | State | Service | Version |
|---|---|---|---|
| 22 | Open | SSH | OpenSSH 9.6p1 |
| 139 | Open | NetBIOS | Samba 4.6.2 |
| 445 | Open | SMB | Samba 4.6.2 |
| 5877 | Filtered | Unknown | Unknown |

### Analysis

SMB is the primary attack surface discovered during reconnaissance. SSH is also exposed, but credentials are not yet available.

---

## 2. SMB Enumeration

### Objective

Identify supported SMB protocols and inspect the SMB signing configuration.

### Command

```bash
nmap --script smb-os-discovery,smb-protocols,smb2-security-mode \
-p445 -oA nmap_smb 10.129.28.158
```

### Terminal Output

![SMB Protocol Enumeration](Screenshots/02-smb-protocol-enumeration.png)

### Findings

- SMB 2.0.2
- SMB 2.1.0
- SMB 3.0.0
- SMB 3.0.2
- SMB 3.1.1
- Signing enabled but not required.

### Analysis

The SMB configuration provides useful information for further enumeration. We continue by querying the RPC service.

---

## 3. RPC Enumeration — User Discovery

### Objective

Enumerate account information through the SMB RPC interface.

### Command

```bash
rpcclient -U scott -I 10.129.28.158
```

Inside the RPC prompt:

```text
querydispinfo
```

### Terminal Output

![RPC User Enumeration](Screenshots/03-rpcclient-querydispinfo.png)

### Finding

The output identified:

| Account | Display Name |
|---|---|
| scott | Scott Mercer |

### Analysis

We identified a potentially useful account: `scott`.

---

## 4. SMB Share Access Testing

### Objective

Check whether the `projects` share allows anonymous access.

### Command

```bash
smbclient //10.129.28.158/projects -N
```

### Terminal Output

![SMB Access Denied](Screenshots/04-smbclient-access-denied.png)

### Result

```text
NT_STATUS_ACCESS_DENIED
```

### Analysis

Anonymous access is denied. We continue investigating other exposed services.

---

## 5. Initial Access — Printer Service

The printer service was found to be vulnerable to command injection.

This provided an initial limited shell as:

```text
nobody
```

The initial foothold allowed further inspection of accessible files and configuration data.

---

## 6. Credential Discovery — Rclone

The following configuration file was identified:

```text
/opt/offsite-backup/rclone.conf
```

The stored password was recovered using `rclone reveal`.

The recovered credentials enabled SSH authentication as `scott`.

---

## 7. User Access — Scott

SSH access was obtained using the recovered credentials.

```text
scott
```

This established user-level access to the target.

---

## 8. Privilege Escalation — Samba Misconfiguration

The `transfer` share contained a misconfiguration involving:

- `wide links`
- `force user`

This allowed access beyond the intended share directory.

The attack path was used to access Marcus's home directory and place an SSH public key in:

```text
~marcus/.ssh/authorized_keys
```

SSH access was then obtained as `marcus`.

---

## 9. Privilege Escalation — Root

A systemd override associated with the `smbd` service was abused to make `/bin/bash` SUID.

The privileged shell was obtained using:

```bash
/bin/bash -p
```

Root-level access was achieved.

---

## 10. Attack Path Summary

```text
Nmap Reconnaissance
       |
       v
SMB Enumeration
       |
       v
RPC User Discovery
       |
       v
Printer Command Injection
       |
       v
Shell as nobody
       |
       v
Rclone Credential Recovery
       |
       v
SSH as scott
       |
       v
Samba Misconfiguration
       |
       v
SSH as marcus
       |
       v
systemd Misconfiguration
       |
       v
ROOT
```

---

## 11. Key Takeaways

1. Enumerate all exposed services.
2. Investigate SMB and RPC carefully.
3. Inspect accessible configuration files for credential exposure.
4. Review Samba share settings and filesystem boundaries.
5. Inspect systemd service configurations during privilege escalation.

---

## Evidence Note

The screenshots above document the reconnaissance and SMB enumeration stages. Later exploitation stages are summarized from the preserved lab notes; original terminal screenshots for those stages should be added when available.

**Machine Status: User + Root Completed.**
