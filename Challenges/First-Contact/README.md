# First Contact — HackTheBox Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![OS](https://img.shields.io/badge/OS-Satellite%20%2F%20Orbital-blue)
![Category](https://img.shields.io/badge/Category-SGP4%20%7C%20TLE%20%7C%20Orbital%20Mechanics-red)
![Type](https://img.shields.io/badge/Type-Challenge-lightgrey)

---

## Overview

First Contact is a **Very Easy** HackTheBox **Satellite Exploitation Track** challenge built with **VisionSpace** [citation:1]. It is not a machine and not an exploitation challenge — it is an **orbital mechanics automation exercise**.

The scenario: a ground station's automated pass prediction system is offline, and you must manually calculate when a satellite will be visible above **30° elevation** for the next **24 hours**, using only its **TLE** (Two-Line Element set) and the station's coordinates [citation:1][citation:6].

The challenge is a **stateful multi-round TCP service**. Each connection hands you a fresh TLE and ground-station coordinates, asks for the rise/set timestamps, and rotates to a new satellite after each correct answer — until the final flag is returned [citation:1][citation:4][citation:5].

---



## 1. Understanding the Challenge

### 1.1 — The Protocol

Connecting with `nc` presents a prompt with:

- **Ground station coordinates** — latitude, longitude, elevation [citation:10]
- **TLE lines** — `Line 1` and `Line 2` describing the satellite's orbit [citation:4][citation:5]
- A question: *"When will it be visible next?"* [citation:6]

The expected response is a **space-separated list of ISO timestamps**, starting with the first rise, alternating rise and set [citation:1][citation:4]:

```text
2026-11-13T03:43:53Z 2026-11-13T03:46:22Z ...
```

### 1.2 — The Rules

- **Window:** 24 hours from the moment of connection [citation:1]
- **Visibility threshold:** satellite must be **above 30° elevation** [citation:1][citation:4]
- **In-progress pass:** if the satellite is already above 30° when the round starts, that pass is **skipped** — its rise happened before the window began [citation:1][citation:4]
- **Multi-round:** after a correct answer, the service rotates to a new satellite [citation:1][citation:5]

### 1.3 — Why Manual Calculation Fails

Satellites do not follow linear paths. Earth's oblateness and shifting orbital speed mean a simple Keplerian propagator drifts by **minutes** over 24 hours. **SGP4** is the correct model for TLE data — it matches the service's reference times to within a second [citation:1][citation:10].

---

## 2. The Solution — SGP4 + Skyfield

### 2.1 — Install Dependencies

```bash
pip install skyfield numpy pwntools
```

### 2.2 — Core Logic

The workflow [citation:4][citation:5]:

1. **Connect** via raw TCP socket
2. **Parse** the TLE lines and ground-station coordinates
3. **Propagate** the TLE with SGP4 using `skyfield`
4. **Compute elevation** every second for 24 hours
5. **Find crossings** where elevation crosses 30° (rise) and drops below (set)
6. **Skip** any pass already in progress
7. **Submit** the timestamps and repeat until the flag is returned

### 2.3 — Full Solver Script

```python
#!/usr/bin/env python3
# first_contact.py — automated solver for HTB First Contact

import re
import sys
from datetime import datetime, timedelta, timezone

from pwn import remote
from skyfield.api import EarthSatellite, load, wgs84

TARGET_HOST = sys.argv[1] if len(sys.argv) > 1 else "<TARGET_HOST>"
TARGET_PORT = int(sys.argv[2]) if len(sys.argv) > 2 else 0
MIN_ELEV = 30.0
WINDOW_HOURS = 24

def parse_tle(text):
    """Extract TLE lines and ground station coordinates from the prompt."""
    lines = text.splitlines()
    tle1 = tle2 = None
    lat = lon = None

    for i, line in enumerate(lines):
        if line.startswith("1 ") and "U " in line:
            tle1 = line.strip()
            if i + 1 < len(lines):
                tle2 = lines[i + 1].strip()
        m = re.search(r"Lat(?:itude)?[:\s]+([-+]?\d+\.?\d*)", line, re.I)
        if m:
            lat = float(m.group(1))
        m = re.search(r"Lon(?:gitude)?[:\s]+([-+]?\d+\.?\d*)", line, re.I)
        if m:
            lon = float(m.group(1))

    return tle1, tle2, lat, lon

def find_windows(tle1, tle2, lat, lon):
    """Compute rise/set timestamps above MIN_ELEV for the next WINDOW_HOURS."""
    ts = load.timescale()
    sat = EarthSatellite(tle1, tle2, ts=ts)
    station = wgs84.latlon(lat, lon)

    now = datetime.now(timezone.utc)
    end = now + timedelta(hours=WINDOW_HOURS)

    t0 = ts.from_datetime(now)
    t1 = ts.from_datetime(end)
    times = ts.linspace(t0, t1, int(WINDOW_HOURS * 3600) + 1)

    alt, _, _ = (sat - station).at(times).altaz()
    elev = alt.degrees

    windows = []
    in_pass = elev[0] >= MIN_ELEV  # skip pass already in progress
    rise_idx = None

    for i, e in enumerate(elev):
        if not in_pass and e >= MIN_ELEV:
            rise_idx = i
            in_pass = True
        elif in_pass and e < MIN_ELEV:
            if rise_idx is not None:
                rise_t = times[rise_idx].utc_datetime()
                set_t = times[i].utc_datetime()
                windows.append((rise_t, set_t))
            in_pass = False
            rise_idx = None

    windows.sort()
    stamps = []
    for r, s in windows:
        stamps.append(r.strftime("%Y-%m-%dT%H:%M:%SZ"))
        stamps.append(s.strftime("%Y-%m-%dT%H:%M:%SZ"))
    return " ".join(stamps)

def main():
    r = remote(TARGET_HOST, TARGET_PORT)
    r.recvuntil(b"visible next?")

    while True:
        data = r.recv(timeout=2).decode(errors="replace")
        tle1, tle2, lat, lon = parse_tle(data)
        if not all([tle1, tle2, lat, lon]):
            print("[!] Parse failed — dumping prompt:")
            print(data)
            break

        answer = find_windows(tle1, tle2, lat, lon)
        print(f"[*] Submitting: {answer[:80]}...")
        r.sendline(answer.encode())

        resp = r.recv(timeout=3).decode(errors="replace")
        if "HTB{" in resp:
            print(f"[+] FLAG: {re.search(r'HTB{[^}]+}', resp).group()}")
            break
        if "Correct" in resp or "correct" in resp:
            continue
        print(f"[!] Unexpected response: {resp}")
        break

    r.close()

if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 first_contact.py "$TARGET_HOST" "$TARGET_PORT"
```

```text
[*] Submitting: 2026-11-13T03:43:53Z 2026-11-13T03:46:22Z ...
[*] Submitting: 2026-11-13T07:12:01Z 2026-11-13T07:15:44Z ...
[+] FLAG: HTB{...}
```

---

## 3. Key Technical Details

### 3.1 — The In-Progress Pass Bug

A subtle issue that trips up most solvers: when the satellite is **already above 30°** at the moment the round starts, the pass is in progress and its rise happened **before** the window. Using the start time as a clipped rise produces errors of nearly **2 minutes** [citation:1].

**The fix:** check `elev[0] >= MIN_ELEV` and skip the first partial pass entirely [citation:1][citation:4].

### 3.2 — Integer-Second Alignment

Some instances require the rise timestamp to be aligned to the **integer UTC second grid** — use `ceil` of the exact 30° crossing time and sample 60 consecutive whole seconds [citation:1].

### 3.3 — The "Unsolvable" Satellite

One satellite in the chain may have a **maximum elevation of 29.64°** over 24 hours — just **0.36° below** the threshold. No valid window exists, so the only option is to **abort that connection and try a new one** [citation:1].

### 3.4 — The Input-Handling Bypass (Non-Intended)

Some players discovered that the service does **not strictly validate** submitted timestamps. Submitting empty input or invalid ISO strings (e.g., `ada`) can cause the service to proceed through the interaction and return the flag without any orbital calculation [citation:6].

> **Note:** This is an **unintended bypass**. The intended solution is SGP4 pass prediction.

---

## 4. Why This Works

- **SGP4 is the correct propagator for TLE data.** A simple Keplerian propagator without J2 perturbations drifts by minutes over 24 hours. SGP4 matches the service's reference to within a second [citation:1][citation:10].
- **The geometry is exact, not approximate.** GMST with the standard formula, WGS84 for the station, and bisection for threshold crossings leave timestamps within **< 1 second** of the reference [citation:1].
- **The challenge is a protocol automation problem.** The orbital math is the hard part, but the multi-round TCP exchange requires a persistent loop — each correct answer rotates to a new satellite [citation:1][citation:5].

---

## 5. Lessons Learned

- **TLE + SGP4 is the standard satellite tracking stack.** TLE gives mean orbital elements; SGP4 propagates them to a position at any instant. This is the foundation of every real satellite pass prediction system [citation:4][citation:10].
- **Elevation is relative to the ground station, not the Earth's center.** The topocentric altitude angle determines visibility — 30° is a common minimum for clear line-of-sight [citation:4].
- **Stateful multi-round services need persistent automation.** A one-shot script fails — the solver must loop, parse fresh data each round, and detect the final flag [citation:1][citation:5].
- **Edge cases break naive solvers.** The in-progress pass, integer-second alignment, and the "unsolvable" 29.64° satellite are all traps that require explicit handling [citation:1].
- **Input validation is often the weakest link.** The non-intended bypass (empty/invalid timestamps) is a reminder that CTF services sometimes fail open — but the intended solution is always the more reliable path [citation:6].
