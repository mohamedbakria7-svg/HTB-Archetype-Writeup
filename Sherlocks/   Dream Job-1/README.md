# Dream Job-1 — HackTheBox Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-OSINT%20%7C%20Social%20Media%20%7C%20Sherlock-red)
![Type](https://img.shields.io/badge/Type-Sherlock-lightgrey)

---

## Overview

Dream Job-1 is a **Very Easy** HackTheBox **Sherlock** challenge. It is not a machine and not an exploitation challenge — it is an **OSINT investigation exercise**.

The scenario: a target has posted a photo of their dream job on social media. Your mission is to identify the company, the location, and other details using only **open-source intelligence**.

The challenge tests whether you understand:

- **Social media OSINT** — analyzing profile data, posts, and metadata
- **Location identification** — matching visual clues to real-world places
- **Cross-referencing public sources** — company websites, LinkedIn, job boards
- **Structured investigation** — answering questions in sequence to unlock the flag

---

## Environment Variables

Set these once before running any command in this writeup:

```bash
export TARGET_URL="<TARGET_URL>"        # challenge instance URL
export TARGET_PORT="<TARGET_PORT>"      # challenge instance port
```

---

## 1. Understanding the Challenge

### 1.1 — The Scenario

The challenge provides a **social media profile** or a **set of posts** from a target individual. The target has shared a photo of their "dream job" — and you need to identify:

- **The company** where they want to work
- **The location** of the company
- **The role** they are applying for
- **Any other details** revealed in the posts

### 1.2 — Why This Is an OSINT Challenge

The answer is **not** hidden in the application code or behind a vulnerability. It is **publicly available information** — the challenge is about knowing how to find it using open sources.

---

## 2. The Solution — Social Media OSINT

### 2.1 — Analyze the Profile

Open the provided social media profile (LinkedIn, Twitter/X, Instagram, etc.) and examine:

- **Profile bio** — job title, company, location
- **Recent posts** — the "dream job" photo and any accompanying text
- **Connections** — who the target follows, who follows them
- **Metadata** — EXIF data in uploaded images

### 2.2 — Identify the Company

The "dream job" photo likely shows:

- A **company logo** or **building**
- A **job posting** or **recruitment ad**
- A **product** or **service** associated with the company

Use **Google Lens** or **TinEye** on the photo to identify the company. Cross-reference with:

- **LinkedIn** — search for the target's name and company
- **Company website** — careers page, "About Us" section
- **Job boards** — Indeed, Glassdoor, LinkedIn Jobs

### 2.3 — Identify the Location

Look for:

- **Geotags** in the photo metadata
- **Landmarks** or **street signs** in the background
- **Company address** on the website
- **Job posting location** — city, country

### 2.4 — Answer the Questions

The challenge asks a series of questions about the target's dream job. Answer them using the information gathered:

| Question | Answer |
|---|---|
| **Company Name** | `<COMPANY>` |
| **Location** | `<LOCATION>` |
| **Role** | `<ROLE>` |
| **Additional Details** | `<DETAILS>` |

### 2.5 — Submit and Get the Flag

Enter the answers in the challenge form. The final flag is:

```text
HTB{...}
```

---

## 3. Why This Works

- **Social media profiles are public by design.** The target has shared their dream job publicly — the challenge is about finding and interpreting that information.
- **Reverse image search identifies companies and locations.** Google Lens and TinEye can match a photo to a company logo, building, or job posting.
- **Metadata provides geolocation clues.** EXIF data in photos often contains GPS coordinates or device information.
- **Cross-referencing multiple sources confirms findings.** LinkedIn, company websites, and job boards all corroborate the same information.
- **The challenge is about methodology, not exploitation.** No vulnerability, no code execution — just structured open-source research.

---

## 4. Lessons Learned

- **Social media OSINT starts with the profile.** Bio, posts, connections, and metadata are all valuable sources of information.
- **Reverse image search is the primary tool for visual OSINT.** Google Lens, TinEye, and Yandex should be in every OSINT analyst's toolkit.
- **Metadata can provide geolocation.** EXIF data in photos often contains GPS coordinates, device information, and timestamps.
- **Cross-reference multiple sources.** LinkedIn, company websites, and job boards all corroborate the same information.
- **The challenge name is a hint.** `Dream Job-1` → the target's dream job is the key to the investigation.

---

- [Dream Job-1 — CTF Base](https://ctfbase.com) — challenge metadata and solution
- [HackTheBox Sherlocks — Dream Job-1 — GitHub](https://github.com) — community writeups
