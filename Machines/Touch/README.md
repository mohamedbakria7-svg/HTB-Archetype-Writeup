# Touch — HackTheBox Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![OS](https://img.shields.io/badge/OS-Windows-blue)
![Category](https://img.shields.io/badge/Category-Web%20%7C%20Kiosk%20Escape%20%7C%20RDP-red)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

---

## Overview

Touch is an **Easy** Windows machine from Season 12, part of the **HTB Airways** series. It simulates an airport self-check-in kiosk environment where the attack path relies on web enumeration, default credentials, and a classic **kiosk escape** technique.

The exploit chain:

```
Nexion DeviceHub on :8443 → /api/status leaks device serial (unauthenticated)
  └─► serial used as default password → DeviceHub login
        └─► dashboard discloses KioskUser credentials (show/hide toggle)
              └─► RDP as KioskUser into a locked-down kiosk
                    └─► disable scanner service → error dialog → clickable link
                          └─► Edge opens → Ctrl+O → cmd.exe → shell → user flag
                                └─► Privilege Escalation → root  ← (In Progress)
```

> **Note:** This writeup stops at the **User Flag**. The Privilege Escalation / Root Flag section is currently under study and marked as **In Progress** below.

---

## Environment Variables

Set these once before running any command in this writeup:

```bash
export TARGET_IP="<TARGET_IP>"        # victim host
export HOST="touch.htb"
export LHOST="<LHOST>"                # attacker host (tun0)
export LPORT="4444"                   # reverse shell port
```

---

## 1. Recon

```bash
echo "$TARGET_IP $HOST" | sudo tee -a /etc/hosts
nmap -Pn -sC -sV -p- --min-rate 2000 "$TARGET_IP"
```

```text
PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
3389/tcp open  ms-wbt-server Microsoft Terminal Services
5985/tcp open  http          Microsoft HTTPAPI httpd 2.0 (WinRM)
8443/tcp open  http          Microsoft HTTPAPI httpd 2.0
|_http-title: Nexion DeviceHub - Login
|_http-server-header: Microsoft-HTTPAPI/2.0
```

- **3389** — RDP (once we have credentials)
- **5985** — WinRM
- **8443** — the **Nexion DeviceHub** management console

> **Important:** Port 8443 is **plain HTTP**, not HTTPS. `https://` returns `SSL_ERROR_RX_RECORD_TOO_LONG`. Use `http://`.

---

## 2. DeviceHub Enumeration — Serial Leak

The login page at `http://$TARGET_IP:8443/login` is password-only and has a tooltip: *"The default password is the device serial number included in your DeviceHub packaging."*

Since we don't have the packaging, fuzz the API surface:

```bash
feroxbuster -u "http://$TARGET_IP:8443/" -k
```

```text
403 GET /api
200 GET /api/status
405 GET /api/scan
```

**`/api/status`** is unauthenticated and returns the device serial:

```bash
curl -s http://$TARGET_IP:8443/api/status | jq
```

```json
{
  "device": "Nexion DeviceHub DH-100",
  "serial": "NX-DH-2024-B7042",
  "firmware": "1.4.2",
  "status": "online",
  "uptime": 8376
}
```

The serial is **`NX-DH-2024-B7042`** — this is the **default password** for the DeviceHub login.

---

## 3. DeviceHub Login → KioskUser Credentials

Log in to the dashboard using the serial as the password. Inside, the panel exposes the **kiosk operator account** behind a "show" toggle:

```text
Username: KioskUser
Password: K!0sk2026#
```

> These are the credentials for the local Windows user that runs the kiosk.

---

## 4. Initial Access — RDP as KioskUser

Connect via RDP:

```bash
xfreerdp /v:"$TARGET_IP" /u:KioskUser /p:'K!0sk2026#' /dynamic-resolution
```

Once connected, you land in the **HTB Airways Self Check-In Kiosk** — a full-screen, locked-down application. No desktop, no taskbar, no file explorer.

---

## 5. Kiosk Escape — From Locked-Down UI to cmd.exe

### 5.1 — The Scanner Service

The kiosk workflow requires scanning a passport. The scanner is managed by DeviceHub. Returning to the **DeviceHub dashboard**, **power off the scanner** (change its state from `ONLINE` to `OFFLINE`).

### 5.2 — The Error Dialog

Back in the kiosk, attempt to scan a passport again. The scanner is now offline, and the kiosk displays an error dialog with error code **`SCN-ERR-4092`** and a **clickable troubleshooting link**:

```text
https://support.nexionsystems.com/docreader/troubleshoot
```

### 5.3 — Escape via Edge

Clicking the link launches **Microsoft Edge** — outside the kiosk sandbox. Although the support site may fail to load, the browser itself is now interactive.

Use **`Ctrl+O`** (Open File) in Edge to open a file picker:

```text
C:\Windows\System32\cmd.exe
```

Select `cmd.exe` and click **Open**. This spawns a **command prompt as KioskUser**, completely outside the kiosk application.

```powershell
C:\Users\KioskUser> whoami
kiosk-042\kioskuser
```

---

## 6. User Flag

```powershell
C:\Users\KioskUser> cd Desktop
C:\Users\KioskUser\Desktop> type user.txt
```

```text
<USER_FLAG>
```

---

## 7. Privilege Escalation — Root Flag

> 🚧 **In Progress** — this section is currently under study and will be added once fully verified.

---

## 8. Lessons Learned

- **Default credentials are still everywhere.** The DeviceHub login literally told us the password was the serial — and the serial was leaked by an unauthenticated API. One `GET /api/status` = full console access.
- **"Show password" toggles are a credential disclosure feature.** The dashboard hid `KioskUser`'s password behind a UI toggle — but the value was already in the page's HTML/JS, readable by anyone with console access.
- **Kiosk escapes come from error states.** The developer left the troubleshooting link enabled, and that link spawned a full browser. A single `Ctrl+O` later, the kiosk was gone.
- **Localhost-only services are still reachable.** The DeviceHub console was on `:8443` — exposed, but the kiosk escape used the **same console** to disable the scanner. The management plane and the kiosk are not isolated.
- **The machine name is a hint.** `Touch` → the kiosk is touch-screen based → the escape relies on **keyboard shortcuts** (`Ctrl+O`) in an unexpected context.

---



> 🚧 **In Progress** — Privilege Escalation / Root Flag section is currently under study.
