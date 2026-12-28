# Campfire-2 — HackTheBox Sherlock Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-DFIR%20%7C%20Log%20Analysis%20%7C%20AS--REP%20Roasting-red)
![Type](https://img.shields.io/badge/Type-Sherlock-lightgrey)

---

## Overview

Campfire-2 is a **Very Easy** HackTheBox **Sherlock** challenge in the **DFIR (Digital Forensics and Incident Response)** category. It is the second entry in the Campfire series, shifting focus from Kerberoasting to **AS-REP Roasting**.

The scenario: Forela's network is constantly under attack. The security system raised an alert about an **old admin account** requesting a ticket from the KDC on a domain controller. Inventory shows this user account is not currently in use, so you are tasked to investigate. This may be an **AS-REP Roasting attack**, as anyone can request any user's ticket which has preauthentication disabled .

You are provided with **only one artifact**: the **Domain Controller Security log** (`Security.evtx`). No triage from the source workstation is available — you must reconstruct the entire attack from DC logs alone .

The challenge tests whether you understand:

- **AS-REP Roasting** — requesting a TGT for an account with **Kerberos pre-authentication disabled** (`UF_DONT_REQUIRE_PREAUTH`), then cracking the encrypted AS-REP offline
- **Event ID 4768** — Kerberos authentication ticket (TGT) requested — the primary detection signal
- **Pre-Authentication Type `0`** — the critical field that separates a roastable account from a normal logon
- **Ticket Encryption Type `0x17`** — RC4, weak encryption chosen by the attacker for faster cracking
- **Correlating logons** — pivoting on the source IP to identify the compromised account that launched the attack

---

## Environment Variables

Set these once before running any command in this writeup:

```bash
export WORKDIR="<WORKDIR>"              # directory for extracted challenge files
export EVIDENCE="<EVIDENCE_DIR>"        # path to the triage collection
```

---

## 1. Understanding the Challenge

### 1.1 — What Is AS-REP Roasting?

In normal Kerberos authentication, the client must prove its identity **before** the KDC issues a ticket. This is called **pre-authentication** — the client encrypts a timestamp with its password hash and sends it to the KDC, which verifies it .

Some accounts are configured with **"Do not require Kerberos pre-authentication"** (`UF_DONT_REQUIRE_PREAUTH`). For these accounts, anyone can request an **AS-REP** (Authentication Server Response) without providing any credentials. The AS-REP contains material encrypted with the user's password key — which can be **cracked offline** .

**Key difference from Kerberoasting:**

| | **AS-REP Roasting** | **Kerberoasting** |
|---|---|---|
| **Event ID** | 4768 (TGT request) | 4769 (TGS request) |
| **Pre-auth** | Type `0` (disabled) | N/A |
| **Prior credentials needed?** | **No** | Yes (any domain user) |
| **Ticket type** | AS-REP | TGS-REP |

### 1.2 — Detection Signals

| Signal | Meaning |
|---|---|
| **Event ID 4768** | Kerberos authentication ticket (TGT) requested [citation:3] |
| **Pre-Authentication Type `0`** | Account has pre-authentication disabled — roastable [citation:3] |
| **Ticket Encryption Type `0x17`** | RC4 — weak encryption, chosen by attacker [citation:3] |
| **Service Name `krbtgt`** | The standard AD authentication service [citation:3] |

---

## 2. The Solution — Log Analysis

### 2.1 — Extract the Challenge Files

```bash
unzip campfire-2.zip -d "$WORKDIR"
cd "$WORKDIR"
ls -la
```

The archive contains a single file:

- **`Security.evtx`** — Domain Controller Security log [citation:14]

### 2.2 — Parse the Event Log

Using `python-evtx` to dump the log to JSON [citation:5]:

```bash
python3 ~/resources/python-evtx/scripts/evtx_dump_json.py \
  "$EVIDENCE/Security.evtx" > security.json
```

Or using `EvtxECmd.exe` on Windows [citation:6]:

```powershell
EvtxECmd.exe -f Security.evtx --csv . --csvf security-log.csv
```

### 2.3 — Task 1: AS-REP Roasting Timestamp

**Question:** When did the ASREP Roasting attack occur, and when did the attacker request the Kerberos ticket for the vulnerable user?

**Method:** Filter for **Event ID 4768** where:

- **Pre-Authentication Type is `0`** (disabled)
- **Ticket Encryption Type is `0x17`** (RC4)
- **Service Name is `krbtgt`**

Look for the event with `TicketOptions` = `0x40800010` — this indicates no pre-authentication and a request for an encrypted ticket [citation:5][citation:6].

**Answer:**

```text
2024-05-29 06:36:40
```

Confirmed across multiple independent writeups [citation:5][citation:6][citation:12].

### 2.4 — Task 2: Targeted User Account

**Question:** Please confirm the User Account that was targeted by the attacker.

**Method:** In the matching Event ID 4768, look at the `Account Name` field [citation:6].

**Answer:**

```text
arthur.kyle
```

Confirmed across multiple writeups [citation:5][citation:6][citation:13].

### 2.5 — Task 3: Account SID

**Question:** What was the SID of the account?

**Method:** In the same Event ID 4768, look at the `TargetSid` field in the Payload [citation:6].

> **Important:** Use `TargetSid`, not `ServiceSid`. `TargetSid` is the SID of the user the TGT was requested for (`arthur.kyle`). `ServiceSid` is the SID of the service account (`krbtgt`) [citation:6].

**Answer:**

```text
S-1-5-21-3239415629-1862073780-2394361899-1601
```

Confirmed across multiple writeups [citation:6][citation:12].

### 2.6 — Task 4: Compromised Workstation IP

**Question:** It is crucial to identify the compromised user account and the workstation responsible for this attack. Please list the internal IP address of the compromised asset to assist our threat-hunting team.

**Method:** In the same Event ID 4768, look at the `IpAddress` / `Remote Host` field [citation:6].

**Answer:**

```text
172.17.79.129
```

Confirmed across multiple writeups [citation:5][citation:6][citation:13].

### 2.7 — Task 5: Account Used to Perform the Attack

**Question:** We do not have any artifacts from the source machine yet. Using the same DC Security logs, can you confirm the user account used to perform the ASREP Roasting attack so we can contain the compromised account/s?

**Method:** Pivot on the source IP (`172.17.79.129`) and search for other events from the same machine [citation:5]:

```bash
jq '.[] | select(.IpAddress=="::ffff:172.17.79.129")' security.json
```

Look for **Event ID 4769** (Kerberos service ticket requested) and **Event ID 5140** (network share object accessed) from the same IP [citation:6].

The account **`happy.grunwald`** appears in these events — confirming it was the compromised account used to launch the AS-REP Roasting attack [citation:6][citation:7].

**Answer:**

```text
happy.grunwald
```

Confirmed across multiple writeups [citation:5][citation:6][citation:13].

---

## 3. Why This Works

- **Event ID 4768 with Pre-Auth Type 0 is the definitive AS-REP Roasting signal.** Every TGT request is logged on the DC — filtering by pre-authentication type and encryption type isolates the malicious request [citation:3].
- **`0x17` (RC4) is the attacker's choice.** RC4 cracks far faster than AES — attackers force it when requesting the AS-REP [citation:3].
- **`TargetSid` vs `ServiceSid` matters.** `TargetSid` identifies the roasted user; `ServiceSid` identifies `krbtgt`. Using the wrong one gives the wrong answer [citation:6].
- **The source IP bridges the roast to the attacker.** The same IP that requested the TGT for `arthur.kyle` also generated 4769 and 5140 events for `happy.grunwald` — proving that account was compromised and used to launch the attack [citation:6][citation:7].
- **DC logs alone tell the full story.** Even without source-host artifacts, correlating logons by IP reconstructs the attack chain [citation:14].

---

## 4. Lessons Learned

- **AS-REP Roasting requires no prior credentials.** Any account with pre-authentication disabled is roastable by anyone who can reach the KDC [citation:3].
- **Event ID 4768 is the starting point.** Filter by `Pre-Authentication Type = 0` and `Ticket Encryption Type = 0x17` — this narrows thousands of events to the malicious one [citation:3].
- **`TargetSid` is the user's SID, `ServiceSid` is krbtgt's.** Always read the correct field [citation:6].
- **Pivot on the source IP.** The IP that performed the roast also reveals the compromised account that launched it — `happy.grunwald` [citation:6].
- **DC logs are enough to contain the incident.** You can identify the roasted user, its SID, the source workstation, and the attacker account — all from `Security.evtx` alone [citation:14].
- **The challenge name is a hint.** `Campfire-2` → the second AD attack in the series — AS-REP Roasting is the "fire" that starts with a single 4768 event.
