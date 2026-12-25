# The Puppet Master — HackTheBox Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-OSINT%20%7C%20Reverse%20Image%20Search%20%7C%20Research-red)
![Type](https://img.shields.io/badge/Type-Challenge-lightgrey)

---

## Overview

The Puppet Master is a **Very Easy** HackTheBox **OSINT challenge** from the **Hack The Boo 2024** event. It is not a machine and not an exploitation challenge — it is an **open-source intelligence investigation exercise**.

The scenario: an anonymous source has shared a photograph of an unidentified military armored vehicle during field operations. Your mission is to conduct a comprehensive OSINT analysis to identify the vehicle and its specifications.

The challenge tests whether you understand:

- **Reverse image search** — Google Lens, TinEye, Yandex
- **Visual intelligence (VISINT)** — identifying vehicle characteristics
- **Cross-referencing public sources** — Wikipedia, defense publications, manufacturer data
- **Structured investigation** — answering questions in sequence to unlock the flag

---

## Environment Variables

Set these once before running any command in this writeup:



---

## 1. Understanding the Challenge

### 1.1 — The Scenario

The challenge spins up a **React-based investigation platform** at the provided IP and port. The website has two main sections:

- **Evidence** — contains the photograph of the military vehicle
- **Challenge** — contains **5 questions** that must be answered in sequence

The questions are:

| # | Question | Focus |
|---|---|---|
| 1 | **Vehicle Identification** | What type of military vehicle is shown? |
| 2 | **Manufacturer Identification** | Who designed and produces this vehicle? |
| 3 | **Service History** | When did it first enter military service? |
| 4 | **Country of Origin** | Where was it originally designed and manufactured? |
| 5 | **Vehicle Capacity** | How many passengers plus crew can it carry? |

### 1.2 — Why This Is an OSINT Challenge

The answer is **not** hidden in the application code or behind a vulnerability. It is **publicly available information** — the challenge is about knowing how to find it using open sources.

---

## 2. The Solution — Reverse Image Search + Research

### 2.1 — Extract the Evidence

Navigate to the **Evidence** page and download the photograph of the vehicle.

> **Tip:** The image URL can also be extracted from the React application's JavaScript source code via browser DevTools. The URL points to the **New Zealand Defence Force (NZDF)** website.

### 2.2 — Reverse Image Search

Upload the image to **Google Lens**, **TinEye**, or **Yandex**.

The search results identify the vehicle as the **Bushmaster Protected Mobility Vehicle (PMV)** — an Australian-designed armored personnel carrier used by the New Zealand Defence Force.

> **Tip:** The file metadata may contain the string **"NZDF"** — using this as a search anchor alongside the image increases result fidelity.

### 2.3 — Answer the Questions

Using the Wikipedia page for the **Bushmaster Protected Mobility Vehicle** and official NZDF documentation:

| Question | Answer |
|---|---|
| **Vehicle Identification** | `Bushmaster` |
| **Manufacturer Identification** | `Thales Australia` |
| **Service History** | `1997` |
| **Country of Origin** | `Australia` |
| **Vehicle Capacity** | `9 passengers and 1 driver` |

### 2.4 — Submit and Get the Flag

Enter the five answers in the Challenge form. The final flag is:

```text
HTB{c0mb1n1ng_r34l_w0rld_4nd_s3lf_c0nt41n3d_OSINT!}
```

---

## 3. Why This Works

- **Reverse image search is the primary OSINT tool.** Google Lens, TinEye, and Yandex index billions of images — a military vehicle photograph is almost certainly indexed somewhere.
- **Wikipedia is a reliable secondary source.** The Bushmaster page contains all five answers — manufacturer, service entry year, country of origin, and capacity.
- **Official defense publications corroborate findings.** The NZDF website and Ministry of Defence documents confirm the vehicle variant and specifications.
- **The challenge is about methodology, not exploitation.** No vulnerability, no code execution — just structured open-source research.

---

## 4. Lessons Learned

- **Reverse image search is the first tool for any visual OSINT challenge.** Google Lens, TinEye, and Yandex should be in every OSINT analyst's toolkit.
- **Metadata can provide search anchors.** The "NZDF" string in the file metadata narrowed the search and increased result fidelity.
- **Wikipedia is often the fastest path to specifications.** For military vehicles, the Wikipedia infobox contains manufacturer, service history, origin, and capacity.
- **Cross-reference multiple sources.** The NZDF website, Ministry of Defence documents, and Wikipedia all corroborated the same answers.
- **The challenge name is a hint.** `The Puppet Master` → the "puppet" is the vehicle — you need to pull the strings (sources) to identify it.

---
