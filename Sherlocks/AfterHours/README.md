# AfterHours — HackTheBox Sherlock Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Category](https://img.shields.io/badge/Category-DFIR%20%7C%20Network%20Forensics%20%7C%20Web%20Logs-red)
![Type](https://img.shields.io/badge/Type-Sherlock-lightgrey)

---

## Overview

AfterHours is an **Easy** HackTheBox **Sherlock** challenge (rating 5.0, 9 reviews) in the **DFIR (Digital Forensics and Incident Response)** category. It is not a machine and not an exploitation challenge — it is a **network and host forensics investigation**.

The scenario: **Rookline Freight** is a regional carrier based in Gdańsk, Poland. Its partners rely on the company portal to track shipments and check dispatch updates. Late in a dispatch shift, unusual traffic on the portal caught the attention of Rookline's IT team. You are asked to review a **network capture** and a **forensic collection from WEB-01** to piece together what happened during the shift.

The challenge tests whether you understand:

- **Network forensics** — PCAP analysis, HTTP/HTTPS traffic, DNS queries
- **Web log analysis** — access logs, error logs, request patterns
- **Host forensics** — filesystem artifacts, process execution, persistence
- **Timeline reconstruction** — correlating network and host evidence in UTC

---

## Environment Variables

Set these once before running any command in this writeup:

```bash
export WORKDIR="<WORKDIR>"              # directory for extracted challenge files
export PCAP="<PCAP_FILE>"               # path to the network capture
export FORENSIC="<FORENSIC_COLLECTION>" # path to the WEB-01 collection
```

---

## 1. Understanding the Challenge

### 1.1 — The Scenario

A network capture and a forensic collection from **WEB-01** (the company portal server) are provided. The IT team noticed **unusual traffic** late in a dispatch shift. Your task is to reconstruct what happened — who did what, when, and how.

**All timestamps must be reported in UTC.**

### 1.2 — Why This Is a DFIR Challenge

The answers are **not** hidden behind a vulnerability. They are in the **network capture** and the **host collection** — the challenge is about correlating evidence from multiple sources to build a timeline.

---

## 2. The Solution — Network + Host Forensics

### 2.1 — Extract the Challenge Files

```bash
unzip AfterHours.zip -d "$WORKDIR"
cd "$WORKDIR"
ls -la
```

The archive typically contains:

- A **PCAP file** (network capture)
- A **forensic collection** from WEB-01 (filesystem, logs, memory, or registry artifacts)

### 2.2 — Identify the Evidence

```bash
file "$PCAP"
file "$FORENSIC"
```

Confirm the PCAP format (typically `pcapng` or `pcap`) and the forensic collection format (directory, tar, zip, or disk image).

### 2.3 — Network Analysis

#### 2.3.1 — Protocol Hierarchy

```bash
tshark -r "$PCAP" -q -z io,phs
```

This gives an overview of protocols in the capture — look for **HTTP**, **HTTPS**, **DNS**, **SMB**, or any unusual protocols.

#### 2.3.2 — Conversations

```bash
tshark -r "$PCAP" -q -z conv,tcp
tshark -r "$PCAP" -q -z conv,udp
```

Identify the **top talkers** — which IPs are communicating, and how much data is being transferred.

#### 2.3.3 — HTTP Requests

```bash
tshark -r "$PCAP" -Y "http.request" -T fields \
  -e frame.time_utc -e ip.src -e http.request.method -e http.request.uri -e http.host
```

Look for **suspicious requests** — unusual URIs, POST requests with data, or requests to unknown hosts.

#### 2.3.4 — DNS Queries

```bash
tshark -r "$PCAP" -Y "dns.qry.name" -T fields \
  -e frame.time_utc -e ip.src -e dns.qry.name
```

Look for **unusual DNS queries** — domains that don't belong to the company, or queries to known malicious infrastructure.

#### 2.3.5 — Extract Files from PCAP

```bash
mkdir -p extracted
tshark -r "$PCAP" --export-objects http,extracted
```

This extracts HTTP objects (files, images, documents) from the capture — inspect them for malicious content.

### 2.4 — Host Forensics (WEB-01)

#### 2.4.1 — Filesystem Analysis

```bash
ls -la "$FORENSIC"
```

Look for:

- **Web server logs** (`access.log`, `error.log`)
- **Application logs**
- **System logs** (`syslog`, `auth.log`)
- **Suspicious files** — webshells, scripts, binaries

#### 2.4.2 — Web Server Logs

```bash
grep -iE "POST|GET|PUT|DELETE" "$FORENSIC"/var/log/nginx/access.log | less
```

Look for:

- **Unusual HTTP methods** — PUT, DELETE, or unusual POST requests
- **Suspicious URIs** — paths that don't belong to the application
- **High-frequency requests** — brute-force or scanning activity
- **Requests from unusual IPs** — external IPs that shouldn't be accessing the portal

#### 2.4.3 — Error Logs

```bash
grep -iE "error|warning|crit" "$FORENSIC"/var/log/nginx/error.log | less
```

Error logs often reveal **failed exploitation attempts** or **application crashes** caused by malicious input.

#### 2.4.4 — Authentication Logs

```bash
grep -iE "Accepted|Failed|Invalid" "$FORENSIC"/var/log/auth.log | less
```

Look for:

- **Successful logins** from unusual IPs
- **Failed login attempts** — brute-force
- **Privilege escalation** — `sudo` usage

#### 2.4.5 — Persistence Mechanisms

```bash
find "$FORENSIC" -name "*.service" -o -name "*.timer" -o -name "crontab*" -o -name "*.desktop"
```

Look for **persistence** — malicious systemd services, cron jobs, or desktop entries.

#### 2.4.6 — Suspicious Files

```bash
find "$FORENSIC" -type f -name "*.php" -o -name "*.jsp" -o -name "*.sh" -o -name "*.py" | less
```

Look for **webshells** or **malicious scripts** in the webroot.

### 2.5 — Timeline Reconstruction

Correlate the network and host evidence:

1. **Identify the initial access** — which request in the PCAP corresponds to the first suspicious activity in the access log?
2. **Trace the attacker's actions** — what did they do after gaining access? (webshell upload, command execution, data exfiltration)
3. **Identify the exfiltration** — which network connection corresponds to the data leaving the server?
4. **Document IOCs** — IP addresses, URIs, file paths, hashes

### 2.6 — Answer the Questions

The challenge asks a series of questions about:

- **The attacker's IP address**
- **The vulnerable endpoint** or **initial access vector**
- **The webshell** or **malicious file** uploaded
- **The commands** executed by the attacker
- **The data exfiltrated**
- **The persistence mechanism**
- **The timeline** of events (in UTC)

Use the evidence from the PCAP and the host collection to answer each question.

### 2.7 — Submit and Get the Flag

Enter the answers in the challenge form. The final flag is:

```text
HTB{...}
```

---

## 3. Why This Works

- **PCAP captures all network traffic.** Every HTTP request, DNS query, and data transfer is recorded — you can reconstruct the attacker's actions from the network alone.
- **Web server logs complement the PCAP.** The access log shows which requests reached the application — the PCAP shows what was sent and received.
- **Host artifacts reveal persistence and execution.** Systemd services, cron jobs, and webshells are all visible in the forensic collection.
- **Correlating sources builds a timeline.** The PCAP gives network timestamps, the logs give application timestamps, and the host artifacts give filesystem timestamps — together they form a complete picture.
- **UTC is the common denominator.** All timestamps must be converted to UTC to correlate across sources.

---

## 4. Lessons Learned

- **Start with protocol hierarchy.** `tshark -q -z io,phs` gives an overview of the capture — it tells you what to focus on.
- **HTTP objects can be extracted from PCAP.** `tshark --export-objects http` extracts files — inspect them for webshells or malicious content.
- **Web server logs are the first host artifact to check.** Access logs show every request — look for unusual methods, URIs, and IPs.
- **Correlate network and host evidence.** The PCAP shows the attack from the network perspective — the logs show it from the application perspective.
- **Document IOCs.** The challenge asks for indicators of compromise — IP addresses, URIs, file paths, and hashes.
- **The challenge name is a hint.** `AfterHours` → the attack happened late in a dispatch shift — the timeline is key.

---
ce
- [Network Forensics with Wireshark](https://medium.com) — community writeups
- [HTB Sherlock — AfterHours Writeup](https://medium.com) — DFIR investigation walkthrough
