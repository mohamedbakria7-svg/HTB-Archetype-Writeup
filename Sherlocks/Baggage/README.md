# Baggage — HackTheBox Sherlock Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-DFIR%20%7C%20Windows%20Forensics%20%7C%20Shellbags-red)
![Type](https://img.shields.io/badge/Type-Sherlock-lightgrey)

---

## Overview

Baggage is a **Very Easy** HackTheBox **Sherlock** challenge (rating 4.1, 108 reviews) in the **DFIR (Digital Forensics and Incident Response)** category. It is not a machine and not an exploitation challenge — it is a **Windows registry forensics investigation**.

The scenario: an employee workstation was compromised, and the attacker used the victim's own Windows profile to search for sensitive data, browse local work folders, access a production network share, stage collected files, and prepare the collection for exfiltration. The available evidence is a **focused KAPE collection** rather than a full disk image, so the investigation depends heavily on **user registry hives and Explorer artifacts**.

The challenge tests whether you understand:

- **ShellBag artifacts** — `BagMRU` and `Bags` registry keys that record folder navigation through Windows Explorer
- **`UsrClass.dat` vs `NTUSER.DAT`** — where ShellBag data lives on modern Windows
- **Registry analysis tools** — ShellBags Explorer, SBECmd, Registry Explorer
- **Timeline reconstruction** — correlating ShellBag timestamps with other registry artifacts

---

## Environment Variables

Set these once before running any command in this writeup:

```bash
export WORKDIR="<WORKDIR>"              # directory for extracted challenge files
export EVIDENCE="<EVIDENCE_DIR>"        # path to the KAPE collection
```

---

## 1. Understanding the Challenge

### 1.1 — The Scenario

A workstation was compromised, and the attacker used **Steve's Windows profile** to:

1. Download an archive
2. Extract a search tool
3. Look for sensitive local data
4. Open VPN and password folders
5. Browse a production network share
6. Access dam-construction archives
7. Stage data under `Pictures`
8. Create an exfiltration ZIP

The evidence is a **KAPE collection** containing user registry hives for both `admin` and `steve`. The activity of interest is preserved primarily in **Steve's hives**.

### 1.2 — Why This Is a ShellBag Forensics Challenge

ShellBags are **Windows registry artifacts** created when a user interacts with folders through **Windows Explorer** (including Open/Save dialogs). They record:

- **Folder paths** — including deleted folders, network shares, ZIP archives, and removable media
- **View settings** — icon size, window position, sort order, view mode
- **Timestamps** — creation, modification, access, and last interaction

The critical forensic value: **ShellBags persist even after the folder is deleted, the drive is disconnected, or the network share is taken offline**.

> **Important limitation:** ShellBags are **only** created through Windows Explorer or Open/Save dialogs. Command-line navigation (`cd` in cmd.exe or PowerShell) and programmatic file access do **not** generate ShellBag entries.

---

## 2. The Solution — ShellBag Analysis

### 2.1 — Extract the Challenge Files

```bash
unzip Baggage.zip -d "$WORKDIR"
cd "$WORKDIR"
ls -la
```

The archive contains the **KAPE output** — typically a directory structure with user registry hives:

```text
C/Users/admin/NTUSER.DAT
C/Users/admin/AppData/Local/Microsoft/Windows/UsrClass.dat
C/Users/steve/NTUSER.DAT
C/Users/steve/AppData/Local/Microsoft/Windows/UsrClass.dat
```

### 2.2 — Identify the Relevant Hives

Review the available user profiles first. The activity of interest is in **Steve's hives**:

- **`NTUSER.DAT`** — contains ShellBags under `Software\Microsoft\Windows\Shell\BagMRU` and `Bags`
- **`UsrClass.dat`** — contains ShellBags under `Local Settings\Software\Microsoft\Windows\Shell\BagMRU` and `Bags`

> **Critical:** On Windows 10/11, the **bulk of folder activity lives in `UsrClass.dat`**, not `NTUSER.DAT`. Parsing only `NTUSER.DAT` drops the majority of evidence.

### 2.3 — Load the Hives into ShellBags Explorer

**ShellBags Explorer** by Eric Zimmerman is the gold standard for this analysis:

```bash
# Launch the GUI tool
ShellBagsExplorer.exe
```

1. **File → Load Hive**
2. Load **Steve's `UsrClass.dat`** first (most evidence)
3. Load **Steve's `NTUSER.DAT`** second (additional context)

The tool displays for each ShellBag entry:

| Column | Meaning |
|---|---|
| **Name** | Folder name |
| **Absolute Path** | Full reconstructed path |
| **Shell Type** | Directory, Drive, Network, ZIP, etc. |
| **MRU Position** | Order in the Most Recently Used list |
| **Registry Last Write Time** | When the entry was last updated |
| **Created Time** | Folder creation timestamp |
| **Modified Time** | Folder modification timestamp |
| **Accessed Time** | Folder access timestamp |
| **First Interacted** | First Explorer interaction |
| **Last Interacted** | Last Explorer interaction |

### 2.4 — Alternative: SBECmd (Command Line)

For scripted analysis or CSV export:

```bash
# Parse all hives in a directory
SBECmd.exe -d "$EVIDENCE/C/Users/steve" --csv "$WORKDIR/output" --csvf shellbags.csv
```

Key output columns:

- **`AbsolutePath`** — Full reconstructed path
- **`CreatedOn`** — When the folder was first browsed
- **`ModifiedOn`** — When view settings were last changed
- **`AccessedOn`** — Last access timestamp
- **`ShellType`** — Type of shell item (Directory, Drive, Network, etc.)

### 2.5 — Reconstruct the Attacker's Activity

Using ShellBags Explorer, examine the paths and timestamps to reconstruct the attacker's workflow:

| Activity | Evidence in ShellBags |
|---|---|
| **Downloaded archive** | Path to the downloaded archive file |
| **Extracted search tool** | Path to the extracted tool (e.g., `everything.exe`) |
| **Searched sensitive data** | Navigation into sensitive directories |
| **Opened VPN/password folders** | Paths to VPN config and password vault folders |
| **Accessed network share** | UNC path (`\\Prod-ns-2\prodshare`) |
| **Accessed dam-construction archives** | Paths to archive contents |
| **Staged data** | Path to staging directory (`C:\Users\steve\Pictures\a`) |
| **Prepared exfiltration ZIP** | Path to the final ZIP archive |

> **Tip:** ShellBag entries for **ZIP archives** get their own distinct entries, tagged with a type byte specific to the shell's ZIP handling. Network shares generate entries recording the **server name, share name, and subfolder path**.

### 2.6 — Correlate with Other Registry Artifacts

ShellBags alone tell you **which folders** were browsed. Corroborate with:

- **`RecentDocs`** — confirms names of recently accessed files and shortcuts
- **`MuiCache`** — identifies the search utility brought in by the attacker (e.g., `everything.exe`)
- **`NTUSER.DAT` transaction logs** — if the hives were acquired live via KAPE, uncommitted keys may be in `.LOG1`/`.LOG2` files. Replay them with `regipy` to recover recent interactions

### 2.7 — Answer the Questions

The challenge asks a series of questions about:

- **Which archive was downloaded** by the compromised account?
- **Which utility** was brought onto the host to search for sensitive data?
- **When** were sensitive directories accessed?
- **Which directory** contained password-related information?
- **Which network share** was accessed?
- **What data** was discovered on the network share?
- **Which archive** existed on the network share?
- **When** was the network archive accessed?
- **Where** did the attacker create a staging directory?
- **When** was the final archive prepared for exfiltration accessed?

Use the ShellBag paths and timestamps to answer each question.

### 2.8 — Submit and Get the Flag

Enter the answers in the challenge form. The final flag is:

```text
HTB{...}
```

---

## 3. Why This Works

- **ShellBags persist after deletion.** Even if the attacker deleted the staging directory or disconnected the network share, the ShellBag entries remain in the registry.
- **`UsrClass.dat` holds the bulk of evidence.** On Windows 10/11, parsing only `NTUSER.DAT` misses most folder navigation activity.
- **ShellBags record network shares and ZIP archives.** UNC paths and archive contents get their own entries — proving access to remote resources and compressed files.
- **Timestamps enable timeline reconstruction.** Registry Last Write Time and shell-item timestamps provide the sequence of events.
- **Correlation with RecentDocs and MuiCache completes the picture.** ShellBags show folders — RecentDocs and MuiCache show files and tools.

---

## 4. Lessons Learned

- **ShellBags are the definitive record of Explorer folder access.** They prove a user navigated to a specific directory, even if the folder no longer exists.
- **Command-line access leaves no ShellBag entry.** If the attacker used `cd` in cmd.exe or PowerShell, ShellBags won't show it — absence of evidence is not evidence of absence.
- **`UsrClass.dat` is the primary ShellBag hive on modern Windows.** Always parse both `UsrClass.dat` and `NTUSER.DAT`.
- **ShellBags record ZIP archives and network shares.** This makes them invaluable for tracking data staging and exfiltration preparation.
- **Replay transaction logs on live-acquired hives.** KAPE collections may have uncommitted keys in `.LOG1`/`.LOG2` — replaying them recovers recent activity.
- **The challenge name is a hint.** `Baggage` → **ShellBags** — the forensic artifact that holds the attacker's "baggage" (browsing history).

