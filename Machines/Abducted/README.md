# Hack The Box: Abducted — Medium

I recently completed **Abducted**, a Medium-difficulty machine on Hack The Box, where I worked through a chain of vulnerabilities and misconfigurations to obtain both user and root access.

The assessment began with network reconnaissance and SMB enumeration, which helped identify exposed services and potential entry points. By investigating Samba-related misconfigurations, I was able to establish an initial foothold on the target.

During the enumeration process, I discovered credentials stored in an Rclone configuration file. Recovering and reusing these credentials allowed me to gain access as a legitimate user and continue exploring the system. Further investigation revealed a misconfigured Samba share that provided a path for lateral movement to another account.

The final stage involved exploiting a systemd-related misconfiguration to escalate privileges and obtain root access, completing the machine.

## Key Takeaways

- **SMB & RPC Enumeration:** Identifying exposed services and misconfigurations.
- **Initial Access:** Exploiting a Samba-related weakness.
- **Credential Discovery:** Recovering credentials from an Rclone configuration file.
- **Lateral Movement:** Leveraging a misconfigured Samba share to access another account.
- **Privilege Escalation:** Abusing a systemd-related misconfiguration to obtain root privileges.

This machine was a great opportunity to practice Linux enumeration, understand how misconfigurations can be chained together, and improve my approach to troubleshooting and privilege escalation.

**Machine:** Abducted  
**Platform:** Hack The Box  
**Difficulty:** Medium  
**Status:** User & Root — Completed


Introduction to Abducted:


<img width="424" height="194" alt="Capture d&#39;écran 2026-11-27 070716" src="https://github.com/user-attachments/assets/097e158d-627d-4ab2-b210-76861417cc71" />


In this write-up, we will explore the “Abducted” machine from Hack The Box, categorised as a Medium difficulty challenge. This walkthrough will cover the reconnaissance, exploitation, and privilege escalation steps required to capture the flag

Enumerating the Abducted 


Reconnaissance

Nmap Scan:

<img width="448" height="107" alt="Capture d&#39;écran 2026-11-26 060432" src="https://github.com/user-attachments/assets/ecf2063c-7167-44ba-a73e-52238e432c0a" />


Nmap Output:

<img width="422" height="229" alt="Capture d&#39;écran 2026-11-27 071044" src="https://github.com/user-attachments/assets/a9471b49-9a1c-419c-8b8a-659761cfcf20" />


## Analysis

### Port 22/tcp — SSH
- **Service:** OpenSSH 9.6p1
- **Operating System:** Ubuntu Linux
- **Purpose:** Provides secure remote access to the target system through an encrypted SSH connection.
- **Observation:** The SSH service is exposed and may provide a potential access point if valid credentials or SSH keys are discovered.

### Port 139/tcp — NetBIOS-SSN
- **Service:** Samba smbd 4.6.2
- **Purpose:** Supports file and printer sharing through the NetBIOS session service.
- **Observation:** The detected Samba version makes further SMB enumeration worthwhile, particularly checking available shares and anonymous access.

### Port 445/tcp — SMB
- **Service:** Samba smbd 4.6.2
- **Purpose:** Provides SMB/CIFS file and resource sharing.
- **Observation:** This is an important entry point for further investigation. Enumerating accessible shares, permissions, and Samba configuration may reveal useful information or misconfigurations.

### Port 5877/tcp — Unknown
- **State:** Filtered
- **Service:** Unknown
- **Observation:** Nmap could not determine whether the port is open or closed because packet filtering prevented a conclusive response. Further investigation may be required.

### Summary

The initial scan revealed SSH and Samba services running on the target. The two Samba-related ports (139 and 445) are particularly interesting and will be the primary focus of the next enumeration stage.

**Next Step:** SMB and RPC Enumeration.

<img width="440" height="226" alt="Capture d&#39;écran 2026-11-27 071558" src="https://github.com/user-attachments/assets/c5425df1-4ec2-49a4-8125-343284d47e83" />

Port 445 is open with Microsoft-DS (Samba), supporting legacy SMB1 (2.0.2) along with SMB2 and SMB3 dialects up to 3.1.1 — the presence of SMB1 makes it vulnerable and should be disabled.


Samba Enumeration:

<img width="376" height="223" alt="Capture d&#39;écran 2026-11-27 071906" src="https://github.com/user-attachments/assets/8725d62e-e5ad-4ab6-b028-80b979e9c386" />

Running smbclient -L //10.129.28.158 -N enumerates the available SMB shares on the target. It successfully lists four shares: HP-Reception (Printer), projects (Disk), transfer (Disk), and IPC$ (IPC). However, it falls back to SMB1 and ultimately fails protocol negotiation, indicating the server has SMB1 disabled or restricted.

Samba Print Command Injection (CVE-2026-4480)


CVE-2026-4480 is a critical remote code execution vulnerability in Samba’s printing subsystem (CVSS ~9.8-10.0) disclosed in May 2026. It allows unauthenticated attackers to inject arbitrary shell commands through the %J (job name) substitution in the print command setting when a print job is processed

<img width="764" height="170" alt="Capture d&#39;écran 2026-11-27 072714" src="https://github.com/user-attachments/assets/8cf527b3-cfd8-4aaa-8ead-c98b39314282" />

Attempting to connect directly to the project’s share using smbclient //Target/projects -N results in NT_STATUS_ACCESS_DENIED. This shows that anonymous access is not permitted to the projects directory, which likely contains sensitive Hartley Group project files


Anonymous RPC Enumeration


<img width="377" height="98" alt="Capture d&#39;écran 2026-11-27 073112" src="https://github.com/user-attachments/assets/6a1eb287-a7a8-4de6-ab08-45df51dad4e2" />

Using rpcclient -U “” -N 10.129.28.158 establishes an anonymous RPC connection to the target. This is a key enumeration step as it allows us to query user and share information without authentication.
<img width="378" height="110" alt="Capture d&#39;écran 2026-11-27 073207" src="https://github.com/user-attachments/assets/d80b9b19-9a87-449e-bf7f-f1d883b7fa39" />

Inside rpcclient, running enumdomusers successfully enumerates domain users. It reveals the user Scott with RID 0x3e8, providing our first valid username on the system.




