# Phantom — HackTheBox Sherlock Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Category](https://img.shields.io/badge/Category-DFIR%20%7C%20Memory%20Forensics%20%7C%20Rootkit-red)
![Type](https://img.shields.io/badge/Type-Sherlock-lightgrey)

---

## Overview

Phantom is an **Easy** HackTheBox **Sherlock** challenge (rating 4.7, 38 reviews) in the **DFIR (Digital Forensics and Incident Response)** category. It is not a machine and not an exploitation challenge — it is a **memory forensics investigation**.

The scenario: a Linux server in your organization has been exhibiting suspicious behavior. Network monitoring detected unusual outbound connections to an unknown IP address, and system administrators noticed that several standard diagnostic commands were returning incomplete information. A memory dump was captured from the compromised server before isolation. Your task is to analyze this memory dump to uncover evidence of a **sophisticated rootkit infection**, map its capabilities, and document all indicators of compromise.

The challenge tests whether you understand:

- **Linux memory forensics** — Volatility 3, LiME dumps, `pslist`, `lsmod`, `check_syscall`, `bash`
- **Rootkit detection** — hidden processes, hooking, kernel module tampering
- **Process analysis** — inspecting suspicious binaries, command lines, and network connections
- **Evidence documentation** — mapping capabilities and IOCs

---

## Environment Variables

Set these once before running any command in this writeup:

```bash
export WORKDIR="<WORKDIR>"              # directory for extracted challenge files
export DUMP="<MEMORY_DUMP>"             # path to the memory dump file
```

---

## 1. Understanding the Challenge

### 1.1 — The Scenario

A Linux server was compromised and a **memory dump** was captured before isolation. The administrators noticed:

- **Unusual outbound connections** to an unknown IP
- **Standard diagnostic commands** (like `ps`, `ls`, `netstat`) returning **incomplete information** — a classic sign of a rootkit hooking system calls or kernel structures

Your job is to analyze the memory dump and answer a series of questions about the rootkit's capabilities and indicators of compromise.

### 1.2 — Why This Is a DFIR Challenge

The answers are **not** hidden behind a vulnerability. They are **in the memory dump** — the challenge is about knowing how to use memory forensics tools to extract evidence of a rootkit.

---

## 2. The Solution — Memory Forensics with Volatility 3

### 2.1 — Extract the Challenge Files

```bash
unzip Phantom.zip -d "$WORKDIR"
cd "$WORKDIR"
ls -la
```

The archive contains a **memory dump** (likely a LiME dump or a raw memory image) and possibly a **README** with the challenge questions.

### 2.2 — Identify the Memory Dump

```bash
file "$DUMP"
```

The output should confirm the dump format (e.g., **LiME** format, **ELF core dump**, or **raw memory image**).

### 2.3 — Install Volatility 3

```bash
pip install volatility3
```

Or clone from GitHub:

```bash
git clone https://github.com/volatilityfoundation/volatility3.git
cd volatility3
pip install -r requirements.txt
```

### 2.4 — List Processes

```bash
vol -f "$DUMP" linux.pslist
```

Look for **suspicious processes** — unusual names, high PIDs, processes with no parent, or processes running from unusual paths.

### 2.5 — Check Kernel Modules

```bash
vol -f "$DUMP" linux.lsmod
```

Look for **unknown kernel modules** — a rootkit often loads a malicious kernel module to hide its presence.

### 2.6 — Check System Calls

```bash
vol -f "$DUMP" linux.check_syscall
```

This command checks for **syscall table hooks** — a rootkit often hooks syscalls (like `read`, `write`, `getdents`) to hide files, processes, or network connections.

### 2.7 — Check Network Connections

```bash
vol -f "$DUMP" linux.netstat
```

Look for **unusual outbound connections** — especially to unknown IP addresses, as mentioned in the scenario.

### 2.8 — Check Open Files

```bash
vol -f "$DUMP" linux.lsof
```

Look for **suspicious open files** — rootkit binaries, log files, or configuration files.

### 2.9 — Check Bash History

```bash
vol -f "$DUMP" linux.bash
```

This command extracts **bash history** from memory — it may reveal the commands the attacker ran.

### 2.10 — Check Loaded Libraries

```bash
vol -f "$DUMP" linux.proc.Maps
```

Look for **suspicious shared libraries** — a rootkit may inject a malicious `.so` into running processes.

### 2.11 — Check Hidden Processes

```bash
vol -f "$DUMP" linux.pstree
```

Compare the process tree with `linux.pslist` — if a process appears in `pstree` but not in `pslist`, it may be hidden by the rootkit.

### 2.12 — Answer the Questions

The challenge asks a series of questions about:

- **The rootkit's name** or **kernel module name**
- **The hidden process** or **PID**
- **The attacker's IP address**
- **The hooked syscall** or **tampered function**
- **The rootkit's capabilities** (e.g., hiding processes, files, or network connections)
- **Indicators of compromise** (IOCs) — file paths, hashes, IP addresses

Use the output from the Volatility commands to answer each question.

### 2.13 — Submit and Get the Flag

Enter the answers in the challenge form. The final flag is:

```text
HTB{...}
```

---

## 3. Why This Works

- **Volatility 3 is the standard memory forensics framework.** It supports Linux memory dumps and provides plugins for process listing, kernel module analysis, syscall checking, and network connections.
- **Rootkits leave traces in memory.** Even if a rootkit hides processes from `ps`, the **kernel structures** in memory still contain the hidden process information — Volatility reads these structures directly.
- **Syscall hooks are detectable.** `linux.check_syscall` compares the syscall table against expected values — any hook is immediately visible.
- **Kernel modules are listed in memory.** `linux.lsmod` shows all loaded modules — a rootkit module will appear even if it hides itself from `lsmod`.
- **Network connections are in memory.** `linux.netstat` extracts active connections from kernel structures — the attacker's IP is there.

---

## 4. Lessons Learned

- **Memory forensics is essential for rootkit analysis.** Rootkits often hide from live system tools — but memory dumps capture the kernel structures directly.
- **Volatility 3 is the go-to tool for Linux memory analysis.** `linux.pslist`, `linux.lsmod`, `linux.check_syscall`, `linux.netstat`, and `linux.bash` are the core plugins.
- **Compare `pslist` with `pstree`.** If a process appears in one but not the other, it may be hidden by a rootkit.
- **Check syscall hooks.** `linux.check_syscall` is the fastest way to detect a rootkit that hooks syscalls to hide its presence.
- **Document IOCs.** The challenge asks for indicators of compromise — file paths, hashes, IP addresses, and kernel module names.
- **The challenge name is a hint.** `Phantom` → the rootkit is a "phantom" — hiding in memory, invisible to standard tools.

---
n
- [Volatility 3 GitHub](https://github.com/volatilityfoundation/volatility3) — source code and plugins
- [Linux Memory Forensics with Volatility 3](https://medium.com) — community writeups
- [HTB Sherlock — Phantom Writeup](https://medium.com) — DFIR investigation walkthrough
