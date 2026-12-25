# Scalped Platform — HackTheBox Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Hardware%20%7C%20Forensics%20%7C%20I2C%20%7C%20U--Boot-red)
![Type](https://img.shields.io/badge/Type-Challenge-lightgrey)

---

## Overview

Scalped Platform is a **Very Easy** HackTheBox **Hardware / Forensics challenge** from the **Satellite Exploitation Track**. It is not a machine and not an exploitation challenge — it is a **hardware bus forensics exercise**.

The scenario: a satellite's onboard computer (OBC) exposes a **U-Boot serial console** over TCP, but all normal boot devices are missing. The flag is hidden in **I2C EEPROM** chips, split across two separate buses — the AES key/IV on one bus, and the encrypted flag on another.

The challenge tests whether you understand:

- **U-Boot** command-line interaction over a serial console
- **I2C bus enumeration** and EEPROM dumping (`i2c probe`, `i2c read`)
- **AT24 EEPROM** memory layout and redundant environment copies
- **AES-256-CBC** decryption using a key and IV recovered from separate sources

---

## Environment Variables

Set these once before running any command in this writeup:


## 1. Understanding the Challenge

### 1.1 — The Scenario

The service presents a **U-Boot serial console** over TCP. Normal boot devices are missing — the board drops to the U-Boot prompt instead of booting an OS.

The flag is not in a file. It is **encrypted** and stored in **I2C EEPROM** chips on the board. To recover it, you must:

1. Enumerate the **I2C buses** and probe for devices
2. Dump the **AT24 EEPROM** on **bus 0 at offset `0x100`** → recover the **AES key and IV**
3. Dump the **redundant environment copy** on **bus 1 at `env_offset=0x800`** → recover the **encrypted flag**
4. **Decrypt** with AES-256-CBC

### 1.2 — Why This Is a Forensics Challenge

The flag is not accessible via a vulnerability. It is **hidden in hardware** — the challenge is about knowing how to talk to I2C EEPROMs from U-Boot and how to reassemble the pieces.

---

## 2. The Solution — U-Boot + I2C EEPROM Forensics

### 2.1 — Connect to the U-Boot Console

```bash
nc "$TARGET_HOST" "$TARGET_PORT"
```

You should land at a U-Boot prompt:

```text
U-Boot>
```

### 2.2 — Enumerate I2C Buses

List the available I2C buses:

```text
U-Boot> i2c bus
```

Probe each bus for devices:

```text
U-Boot> i2c probe
```

Look for **AT24** EEPROM chips — they typically respond at addresses like `0x50`, `0x51`, `0x52`, `0x53`, `0x54`, `0x55`, `0x56`, `0x57`.

### 2.3 — Dump the Key/IV from Bus 0

Switch to **bus 0** and read the EEPROM at offset `0x100`:

```text
U-Boot> i2c dev 0
U-Boot> i2c read 0x50 0x100 0x100 0x40
```

The dump contains the **AES key and IV** — typically 32 bytes for the key and 16 bytes for the IV.

### 2.4 — Dump the Encrypted Flag from Bus 1

Switch to **bus 1** and read the **redundant environment copy** at `env_offset=0x800`:

```text
U-Boot> i2c dev 1
U-Boot> i2c read 0x50 0x800 0x100 0x40
```

The dump contains the **encrypted flag**.

### 2.5 — Decrypt with AES-256-CBC

Using the key and IV recovered from bus 0, decrypt the ciphertext from bus 1:

```python
from Crypto.Cipher import AES

key = bytes.fromhex("<KEY_HEX>")        # 32 bytes from bus 0 @ 0x100
iv  = bytes.fromhex("<IV_HEX>")         # 16 bytes from bus 0 @ 0x100
ct  = bytes.fromhex("<CT_HEX>")         # from bus 1 @ 0x800

cipher = AES.new(key, AES.MODE_CBC, iv)
pt = cipher.decrypt(ct)
print(pt.decode(errors="replace"))
```

```text
HTB{...}
```

---

## 3. Why This Works

- **U-Boot exposes I2C commands.** The `i2c` command family (`i2c bus`, `i2c probe`, `i2c dev`, `i2c read`) lets you talk directly to EEPROM chips from the bootloader.
- **AT24 EEPROMs are memory-mapped.** Once you know the bus and address, `i2c read` dumps raw bytes — no filesystem, no permissions, just memory.
- **The key and ciphertext are deliberately split.** The challenge forces you to enumerate **both** buses — the key is on bus 0, the ciphertext on bus 1.
- **The redundant environment copy is the hiding spot.** U-Boot stores environment variables in EEPROM; the "redundant" copy at `env_offset=0x800` holds the encrypted flag.

---

## 4. Lessons Learned

- **Hardware forensics starts at the bus level.** Before looking for files or vulnerabilities, enumerate the hardware interfaces — I2C, SPI, UART — and see what is attached.
- **U-Boot is a powerful debugging interface.** A U-Boot console gives you raw access to I2C, SPI, and memory. If a device drops to U-Boot, you have more access than the OS would give you.
- **EEPROMs are not secure storage.** AT24 chips are plain memory — anyone with bus access can read them. Never store secrets in EEPROM without encryption, and never store the key in the same EEPROM.
- **Split secrets require cross-bus correlation.** The challenge splits the key and ciphertext across two buses to force enumeration — a reminder that forensic artifacts are often distributed across multiple sources.
- **The challenge name is a hint.** `Scalped Platform` → the "scalped" board is stripped down to the bootloader — and the I2C bus is the only path to the flag.

---
