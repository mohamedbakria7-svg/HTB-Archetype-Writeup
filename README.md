<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║                                                                  ║
║        ██╗  ██╗████████╗██████╗                                  ║
║        ██║  ██║╚══██╔══╝██╔══██╗                                 ║
║        ███████║   ██║   ██████╔╝                                 ║
║        ██╔══██║   ██║   ██╔══██╗                                 ║
║        ██║  ██║   ██║   ██████╔╝                                 ║
║        ╚═╝  ╚═╝   ╚═╝   ╚═════╝                                  ║
║                                                                  ║
║        H A C K   T H E   B O X                                   ║
║        C Y B E R S E C U R I T Y   P O R T F O L I O             ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

**OFFENSIVE SECURITY　◆　DEFENSIVE INVESTIGATIONS　◆　TECHNICAL RESEARCH**

` RECON ` ━━━ ` ANALYZE ` ━━━ ` EXPLOIT ` ━━━ ` INVESTIGATE ` ━━━ ` DOCUMENT `

**Knowledge Through Practice · Security Through Understanding**

</div>

---

## 🟢 About This Repository

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Welcome to my Hack The Box Cybersecurity Portfolio — a          │
│  structured record of hands-on practice through Machines,        │
│  Sherlocks, and Challenges.                                      │
│                                                                 │
│  Each write-up preserves the full methodology — commands,        │
│  tools, evidence, findings, and lessons learned.                 │
│                                                                 │
│  The focus is on understanding WHY each technique works.         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

> [!IMPORTANT]
> **Portfolio Approach** — Learn by doing · Verify every finding · Preserve evidence · Document clearly · Improve continuously.

> [!TIP]
> Every write-up answers three questions: **What** did I do? **Why** did it work? **How** did I verify it?

---

## 🗺️ Repository Architecture

```
HackTheBox-Writeups/
│
├── ▓▓ Machines/       ← Offensive security & penetration-testing write-ups
├── ▓▓ Sherlocks/      ← Defensive investigations & digital forensics
├── ▓▓ Challenges/     ← Technical challenges & research notes
└── ▓▓ README.md       ← Portfolio overview and documentation
```

| Track | Focus | What You Will Find |
|:--|:--|:--|
| 🔴 **[MACHINES](./Machines/)** | Penetration Testing · Red Team | Reconnaissance, enumeration, exploitation, privilege escalation, Active Directory, post-exploitation |
| 🔵 **[SHERLOCKS](./Sherlocks/)** | Digital Forensics · Blue Team | Digital evidence, event logs, network analysis, malware investigations, timelines, threat hunting |
| 🟣 **[CHALLENGES](./Challenges/)** | Technical Security Research | Pwn, reverse engineering, cryptography, web, forensics, OSINT, mobile, misc |

---

## 🔴 01 · MACHINES
### Penetration Testing & Red Team

```
╭──────────────────────────────────────────────────────────────────╮
│  MISSION                                                          │
│  ────────────────────────────────────────────────────────────    │
│  Assess intentionally vulnerable systems, identify weaknesses,   │
│  validate attack paths, and understand their security impact.    │
╰──────────────────────────────────────────────────────────────────╯
```

**Core Areas**

| Area | Practical Focus |
|:--|:--|
| 🔎 Reconnaissance | Information gathering and attack-surface discovery |
| 🌐 Enumeration | Network scanning, service detection, directory discovery |
| 🧪 Vulnerability Analysis | Identifying and validating security weaknesses |
| 💥 Initial Access | Foothold discovery and controlled exploitation |
| 🔑 Credential Attacks | Credential discovery, password attacks, authentication testing |
| ⬆️ Privilege Escalation | Linux and Windows escalation paths |
| 🏢 Active Directory | Domain enumeration and directory security testing |
| 🔄 Lateral Movement | Pivoting, tunneling, movement across authorized lab networks |
| 🖥️ Post-Exploitation | System analysis and impact assessment |
| 🌍 Web Security | Web application testing and vulnerability analysis |

**Workflow**

```
┌────────┐   ┌─────────────┐   ┌──────────┐   ┌───────────────┐
│ 01     │──▶│ 02          │──▶│ 03       │──▶│ 04            │
│ RECON  │   │ ENUMERATION │   │ ANALYSIS │   │ EXPLOITATION  │
└────────┘   └─────────────┘   └──────────┘   └───────────────┘
                                                     │
                                                     ▼
┌──────────────┐   ┌────────────────┐
│ 06           │◀──│ 05             │
│ DOCUMENTATION│   │ PRIVILEGE ESC. │
└──────────────┘   └────────────────┘
```

**[→ Browse Machines](./Machines/)**

---

## 🔵 02 · SHERLOCKS
### Digital Forensics & Blue Team

```
╭──────────────────────────────────────────────────────────────────╮
│  MISSION                                                          │
│  ────────────────────────────────────────────────────────────    │
│  Investigate simulated security incidents, examine digital       │
│  artifacts, reconstruct attacker activity, and support           │
│  evidence-based conclusions.                                     │
╰──────────────────────────────────────────────────────────────────╯
```

**Core Areas**

| Area | Practical Focus |
|:--|:--|
| 🔬 Digital Forensics | Evidence acquisition, preservation, examination |
| 🚨 Incident Response | Incident triage, analysis, response procedures |
| 🦠 Malware Analysis | Static and behavioral analysis of suspicious files |
| 📡 Network Analysis | Packet inspection and suspicious-traffic investigation |
| 📋 Log Analysis | Windows Event Logs and system artifacts |
| 🔍 Threat Hunting | Identifying suspicious behavior and attack traces |
| 🕵️ IOCs | Identifying and documenting Indicators of Compromise |
| ⏱️ Timeline Analysis | Reconstructing events and attacker activity |
| 🧠 Threat Intelligence | Understanding adversary behavior and techniques |
| 🎯 MITRE ATT&CK | Mapping observed activity to tactics and techniques |

**Workflow**

```
┌──────────┐   ┌──────────┐   ┌────────┐   ┌─────────────┐
│ 01       │──▶│ 02       │──▶│ 03     │──▶│ 04          │
│ SCENARIO │   │ EVIDENCE │   │ TRIAGE │   │ CORRELATION │
└──────────┘   └──────────┘   └────────┘   └─────────────┘
                                                   │
                                                   ▼
┌────────────┐   ┌──────────┐
│ 06         │◀──│ 05       │
│ FINDINGS   │   │ TIMELINE │
└────────────┘   └──────────┘
```

**[→ Browse Sherlocks](./Sherlocks/)**

---

## 🟣 03 · CHALLENGES
### Technical Security Research

```
╭──────────────────────────────────────────────────────────────────╮
│  MISSION                                                          │
│  ────────────────────────────────────────────────────────────    │
│  Strengthen analytical thinking and technical problem-solving    │
│  by examining focused security problems and understanding        │
│  their underlying mechanisms.                                    │
╰──────────────────────────────────────────────────────────────────╯
```

**Challenge Categories**

| Category | Technical Focus |
|:--|:--|
| 💥 **Pwn** | Binary exploitation, memory corruption, low-level program behavior |
| 🔬 **Reverse Engineering** | Disassembly, debugging, binary analysis, program logic |
| 🔐 **Cryptography** | Ciphers, encoding, cryptographic algorithms, implementation weaknesses |
| 🌐 **Web** | Web technologies, application logic, common vulnerabilities |
| 🧩 **Forensics** | File analysis, metadata, artifacts, digital evidence |
| 🔎 **OSINT** | Open-source information gathering and correlation |
| 📱 **Mobile** | Mobile application behavior and security analysis |
| ⚙️ **Miscellaneous** | Programming, logic, other technical topics |

**Workflow**

```
┌─────────────┐   ┌─────────┐   ┌─────────────┐
│ 01          │──▶│ 02      │──▶│ 03          │
│ UNDERSTAND  │   │ INSPECT │   │ HYPOTHESIZE │
└─────────────┘   └─────────┘   └─────────────┘
                                        │
                                        ▼
┌─────────────┐   ┌──────────┐   ┌────────┐
│ 06          │◀──│ 05       │◀──│ 04     │
│ WRITE UP    │   │ VALIDATE │   │ TEST   │
└─────────────┘   └──────────┘   └────────┘
```

**[→ Browse Challenges](./Challenges/)**

---

## 🛠️ Technology Stack

```
╔════════════════════════════════════════════════════════════════════╗
║  OPERATING SYSTEMS    │  Kali Linux  ·  Linux  ·  Windows          ║
║  SCRIPTING            │  Bash  ·  Python  ·  PowerShell            ║
║  NETWORK SECURITY     │  Nmap  ·  Wireshark  ·  TShark  ·  tcpdump  ║
║  WEB SECURITY         │  Burp Suite  ·  Dev Tools  ·  curl         ║
║  EXPLOITATION         │  Metasploit  ·  Lab utilities              ║
║  ACTIVE DIRECTORY     │  BloodHound  ·  Certipy  ·  Impacket       ║
║                       │  NetExec                                   ║
║  DIGITAL FORENSICS    │  Volatility  ·  EvtxECmd  ·  KAPE  ·  Autopsy║
║  REVERSE ENGINEERING  │  Ghidra  ·  GDB  ·  objdump  ·  strings    ║
║  DOCUMENTATION        │  Git  ·  GitHub  ·  Markdown               ║
╚════════════════════════════════════════════════════════════════════╝
```

---

## 📋 Documentation Standard

```
┌──────┬─────────────────────────────────────────────────────────┐
│  01  │  Overview  — scenario, scope, objectives                │
├──────┼─────────────────────────────────────────────────────────┤
│  02  │  Environment  — target details and provided evidence    │
├──────┼─────────────────────────────────────────────────────────┤
│  03  │  Enumeration / Triage  — services, artifacts, files     │
├──────┼─────────────────────────────────────────────────────────┤
│  04  │  Technical Analysis  — validation, correlation          │
├──────┼─────────────────────────────────────────────────────────┤
│  05  │  Methodology  — commands, tools, reasoning              │
├──────┼─────────────────────────────────────────────────────────┤
│  06  │  Findings  — evidence, answers, indicators              │
├──────┼─────────────────────────────────────────────────────────┤
│  07  │  Lessons Learned  — concepts, mistakes, improvements    │
└──────┴─────────────────────────────────────────────────────────┘
```

> [!CAUTION]
> Sensitive values, access tokens, personal data, and unrelated secrets are **never** included in public write-ups.

---

## 🎯 Learning Objectives

```
▸  Build practical skills across offensive and defensive cybersecurity
▸  Improve technical reasoning, troubleshooting, and analytical thinking
▸  Understand Linux, Windows, networking, web technologies, and Active Directory
▸  Practice evidence-based investigations and reproducible testing methods
▸  Become more effective at selecting tools and interpreting their output
▸  Maintain clear technical notes that can be reviewed and improved over time
▸  Develop a balanced understanding of attack techniques and defensive investigation
```

---

## ⚖️ Portfolio Principles

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃  PRINCIPLE                ┃  COMMITMENT                           ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│  Practical First          │  Learn through authorized hands-on    │
│                           │  environments                         │
├───────────────────────────┼───────────────────────────────────────┤
│  Evidence Matters         │  Support conclusions with output,     │
│                           │  logs, artifacts, or reproducible     │
│                           │  tests                                │
├───────────────────────────┼───────────────────────────────────────┤
│  Understand the Technique │  Explain the reasoning behind each    │
│                           │  important step                       │
├───────────────────────────┼───────────────────────────────────────┤
│  Document Responsibly     │  Keep public write-ups free of        │
│                           │  credentials, tokens, and sensitive   │
│                           │  data                                 │
├───────────────────────────┼───────────────────────────────────────┤
│  Continuous Improvement   │  Revisit notes, correct mistakes,     │
│                           │  refine methodology                   │
└───────────────────────────┴───────────────────────────────────────┘
```

---

## ⚠️ Disclaimer

```
╭──────────────────────────────────────────────────────────────────╮
│  ⚠  EDUCATIONAL & AUTHORIZED TRAINING ONLY                       │
│  ─────────────────────────────────────────────────────────────   │
│                                                                  │
│  This repository is intended for educational purposes and        │
│  authorized cybersecurity training only. Practical testing is    │
│  performed in Hack The Box labs or other environments where      │
│  explicit permission has been granted.                           │
│                                                                  │
│  Do not apply techniques documented here to systems without      │
│  proper authorization.                                           │
│                                                                  │
╰──────────────────────────────────────────────────────────────────╯
```

---

<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║                                                                  ║
║      L E A R N   ◆   A N A L Y Z E   ◆   I N V E S T I G A T E   ║
║                          ◆   I M P R O V E                       ║
║                                                                  ║
║      Knowledge Through Practice · Security Through Understanding ║
║                                                                  ║
║      Continuous Learning · Practical Research · Cybersecurity    ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

</div>
