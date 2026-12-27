[README.2.md](https://github.com/user-attachments/files/36898018/README.2.md)
<!--
  Hack The Box | Cybersecurity Portfolio
  Owner: mohamedbakria7-svg
  No external image URLs, image embeds, or badge services are used in this README.
-->

<div align="center">

# 🛡️ HACK THE BOX
## CYBERSECURITY PORTFOLIO

**OFFENSIVE SECURITY　◆　DEFENSIVE SECURITY　◆　TECHNICAL RESEARCH**

`[ RECON ]` ━━━━━━━━━ ` [ ANALYZE ]` ━━━━━━━━━ `[ INVESTIGATE ]` ━━━━━━━━━ `[ DOCUMENT ]`

**Explore. Analyze. Exploit. Investigate. Document.**

</div>

---

## 👨‍💻 About This Repository

Welcome to my **Hack The Box Cybersecurity Portfolio**.

This repository is a structured record of hands-on cybersecurity practice through **Machines**, **Sherlocks**, and **Challenges**. It brings together offensive security, defensive investigations, and technical problem-solving in one place.

The purpose of each write-up is to preserve the methodology, commands, tools, evidence, technical findings, and lessons learned. The focus is on understanding *why* a technique works, not only recording the final answer.

> **Portfolio approach:** Learn by doing · Verify every finding · Keep evidence · Document clearly · Improve continuously.

## 🧭 Explore the Repository

| Section | Focus | What you will find |
|:--|:--|:--|
| 🔴 **[Machines](./Machines/)** | Penetration Testing · Red Team | Reconnaissance, enumeration, exploitation, privilege escalation, Active Directory, and post-exploitation. |
| 🔵 **[Sherlocks](./Sherlocks/)** | DFIR · Blue Team | Digital evidence, event logs, network analysis, malware investigations, incident timelines, and threat hunting. |
| 🟣 **[Challenges](./Challenges/)** | Technical Security Research | Pwn, reverse engineering, cryptography, web, forensics, OSINT, mobile, and miscellaneous challenges. |

### Repository map

```text
HackTheBox-Writeups/
│
├── Machines/       # Offensive security and penetration-testing write-ups
├── Sherlocks/      # Defensive investigations and digital forensics
├── Challenges/    # Technical challenges and research notes
├── index.html      # CSS-animated portfolio page for GitHub Pages
└── README.md       # Repository overview and documentation
```

---

## 🔴 01 · Machines — Penetration Testing & Red Team

**Mission:** assess intentionally vulnerable systems, identify weaknesses, validate attack paths, and understand their security impact.

**Core areas**

- 🔎 Reconnaissance and information gathering
- 🌐 Network scanning and service enumeration
- 🧪 Vulnerability assessment and validation
- 💥 Initial access and exploitation
- 🔑 Credential discovery and password attacks
- ⬆️ Linux and Windows privilege escalation
- 🏢 Active Directory enumeration and security testing
- 🔄 Lateral movement, pivoting, and tunneling
- 🖥️ Post-exploitation and system analysis
- 🌍 Web application security

**Typical workflow**

`RECON` → `ENUMERATION` → `ANALYSIS` → `EXPLOITATION` → `PRIVILEGE ESCALATION` → `DOCUMENTATION`

➡️ **[Browse Machines](./Machines/)**

---

## 🔵 02 · Sherlocks — Digital Forensics & Blue Team

**Mission:** investigate simulated security incidents, examine digital artifacts, reconstruct attacker activity, and support evidence-based conclusions.

**Core areas**

- 🔬 Digital forensics and evidence examination
- 🚨 Incident response and investigation
- 🦠 Malware analysis and behavioral analysis
- 📡 Network traffic and packet analysis
- 📋 Windows event logs and system artifacts
- 🔍 Threat hunting and suspicious-activity detection
- 🕵️ Indicators of Compromise (IOCs)
- ⏱️ Event and attack timeline reconstruction
- 🧠 Threat intelligence and attacker behavior
- 🎯 MITRE ATT&CK mapping

**Typical workflow**

`SCENARIO` → `EVIDENCE COLLECTION` → `TRIAGE` → `CORRELATION` → `TIMELINE` → `FINDINGS`

➡️ **[Browse Sherlocks](./Sherlocks/)**

---

## 🟣 03 · Challenges — Technical Security Research

**Mission:** strengthen analytical thinking and technical problem-solving by examining focused security problems and understanding their underlying mechanisms.

| Category | Technical focus |
|:--|:--|
| 💥 **Pwn** | Binary exploitation, memory corruption, and low-level program behavior |
| 🔬 **Reverse Engineering** | Disassembly, debugging, binary analysis, and program logic |
| 🔐 **Cryptography** | Ciphers, encoding, cryptographic algorithms, and implementation weaknesses |
| 🌐 **Web** | Web technologies, application logic, and common vulnerabilities |
| 🧩 **Forensics** | File analysis, metadata, artifacts, and digital evidence |
| 🔎 **OSINT** | Open-source information gathering and correlation |
| 📱 **Mobile** | Mobile application behavior and security analysis |
| ⚙️ **Miscellaneous** | Programming, logic, and other technical topics |

**Typical workflow**

`READ THE PROBLEM` → `INSPECT` → `FORM A HYPOTHESIS` → `TEST` → `VALIDATE` → `WRITE UP`

➡️ **[Browse Challenges](./Challenges/)**

---

## 🧰 Tools & Technologies

Tools are selected according to the requirements of each lab and investigation. The following list describes areas of practical use and study; it is not a claim that every tool is used in every write-up.

| Area | Examples |
|:--|:--|
| Operating systems | Kali Linux, Linux, Windows |
| Scripting | Bash, Python, PowerShell |
| Network analysis | Nmap, Wireshark, tcpdump |
| Web security | Burp Suite, browser developer tools |
| Exploitation | Metasploit and lab-specific utilities |
| Active Directory | BloodHound, Certipy, Impacket, NetExec |
| Digital forensics | Volatility, EvtxECmd, KAPE, Autopsy |
| Reverse engineering | Ghidra, GDB, objdump, strings |
| Workflow & documentation | Git, GitHub, Markdown, terminal evidence |

---

## 🧪 Documentation Standard

Write-ups aim to be consistent, technically clear, and reproducible. The exact structure may vary depending on the lab type.

1. **Overview** — scenario, scope, and objectives.
2. **Environment** — target details and evidence provided by the lab.
3. **Enumeration / Triage** — services, artifacts, files, and relevant observations.
4. **Technical Analysis** — vulnerability validation, forensic correlation, or program analysis.
5. **Methodology** — commands, tools, reasoning, and investigative steps.
6. **Findings** — proof, answers, indicators, and conclusions.
7. **Lessons Learned** — important concepts, mistakes, and improvements.

> Sensitive values, access tokens, personal data, and unrelated secrets should never be included in public write-ups.

---

## 🎯 Learning Objectives

- Build practical skills across offensive and defensive cybersecurity.
- Improve technical reasoning, troubleshooting, and analytical thinking.
- Understand Linux, Windows, networking, web technologies, and Active Directory.
- Practice evidence-based investigations and reproducible testing methods.
- Become more effective at selecting tools and interpreting their output.
- Maintain clear technical notes that can be reviewed and improved over time.

---

## 🧩 Portfolio Principles

| Principle | Meaning |
|:--|:--|
| **Practical first** | Learn through authorized hands-on environments. |
| **Evidence matters** | Support conclusions with command output, logs, artifacts, or reproducible tests. |
| **Understand the technique** | Explain the reason behind each important step. |
| **Document responsibly** | Keep public write-ups free of real credentials and sensitive information. |
| **Continuous improvement** | Revisit notes, correct mistakes, and refine methodology. |

---

## ⚠️ Disclaimer

This repository is intended for **educational purposes and authorized cybersecurity training only**. Practical testing is performed in Hack The Box labs or other environments where explicit permission has been granted. Do not apply techniques documented here to systems without proper authorization.

---

<div align="center">

`[ LEARN ]`　◆　`[ ANALYZE ]`　◆　`[ INVESTIGATE ]`　◆　`[ IMPROVE ]`

**Knowledge Through Practice · Security Through Understanding**

<sub>Continuous Learning · Practical Research · Cybersecurity</sub>

</div>
