# Ether Tag — HackTheBox Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![OS](https://img.shields.io/badge/OS-ICS%20%2F%20PLC-blue)
![Category](https://img.shields.io/badge/Category-EtherNet%2FIP%20%7C%20CIP%20%7C%20OT-red)

---

## Overview

Ether Tag is a **Very Easy** HackTheBox **Industrial Control Systems (ICS)** challenge. Unlike the machines covered in previous writeups, this is **not an exploitation challenge** — it is a protocol interaction exercise. The goal is to speak **EtherNet/IP** to a simulated **Allen-Bradley PLC** and read the value of a tag named `FLAG` [citation:1][citation:2].

The challenge tests whether you understand:

- The **EtherNet/IP** encapsulation protocol (TCP port **44818**)
- The **CIP (Common Industrial Protocol)** object model
- How to build a **CIP `Get_Attribute_Single`** request and parse the response

There is no vulnerability to exploit — the PLC is simply configured to expose a tag, and you need to ask for it correctly.

---

## Environment Variables

Set these once before running any command in this writeup:

```bash
export TARGET_IP="<TARGET_IP>"        # victim PLC / challenge host
export TARGET_PORT="44818"            # EtherNet/IP encapsulation port
```

---

## 1. Recon

```bash
nmap -sV -p- "$TARGET_IP"
```

The port profile is immediately recognisable:

```text
PORT      STATE SERVICE
44818/tcp open  EtherNet/IP
```

**Port 44818** is the standard **EtherNet/IP encapsulation** port — the TCP port used to send CIP requests to Allen-Bradley (and other CIP-compliant) PLCs [citation:1].

> **Note:** EtherNet/IP also uses **UDP 2222** for I/O messaging, but for tag read/write over TCP, **44818** is the port you need.

---

## 2. Understanding EtherNet/IP and CIP

### 2.1 — EtherNet/IP Encapsulation

EtherNet/IP wraps CIP messages inside a simple **encapsulation header**. The flow is:

1. **`RegisterSession`** (command `0x65`) — establish a session with the PLC and receive a **session handle**.
2. **`SendRRData`** (command `0x6F`) — send a CIP request and receive a CIP response.

Every encapsulation packet has the same 24-byte header:

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Command (`0x65` = RegisterSession, `0x6F` = SendRRData) |
| 2 | 2 | Length of the data that follows |
| 4 | 4 | Session handle (returned by RegisterSession) |
| 8 | 4 | Status (0 = success) |
| 12 | 8 | Sender context (echoed back) |
| 20 | 4 | Options (always 0) |

### 2.2 — The CIP Object Model

CIP is **object-oriented**. Every piece of data is accessed through a **Class → Instance → Attribute** path [citation:2]:

| Segment | Encoding | Meaning |
|---|---|---|
| Class | `0x20` + 1 byte | The object class ID |
| Instance | `0x24` + 1 byte | The instance ID |
| Attribute | `0x30` + 1 byte | The attribute ID |

The **Message Router Object** (Class **`0x02`**, Instance **`0x01`**) is present on every CIP device and provides a mechanism for external devices to access objects in the PLC [citation:2].

For the `FLAG` tag, the challenge expects you to read the **Message Router** attribute that holds the tag value — the writeups point to **Class `0x02`, Instance `0x01`, Attribute `0x01`** as the target path [citation:2].

### 2.3 — CIP `Get_Attribute_Single`

The CIP service code for **`Get_Attribute_Single`** is **`0x0E`** [citation:2]. The CIP request payload is:

```text
[0x0E] [path size in words] [path segments...]
```

For Class `0x02`, Instance `0x01`, Attribute `0x01`, the path is:

```text
0x20 0x02   0x24 0x01   0x30 0x01
```

So the full CIP request is:

```text
0x0E 0x03 0x20 0x02 0x24 0x01 0x30 0x01
```

---

## 3. Building the Request — Pure Python

You do **not** need `pycomm3` for this challenge — a raw socket script is enough, and it makes the protocol mechanics explicit [citation:2].

### 3.1 — RegisterSession

```python
import socket
import struct

TARGET_IP = "<TARGET_IP>"
TARGET_PORT = 44818

def enip_header(command, length, session=0, status=0, context=b"\x00"*8, options=0):
    return struct.pack("<HHII", command, length, session, status) + context + struct.pack("<I", options)

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.settimeout(5)
s.connect((TARGET_IP, TARGET_PORT))

# RegisterSession: command 0x65, payload = protocol version (1) + options (0)
payload = struct.pack("<HH", 1, 0)
pkt = enip_header(0x65, len(payload)) + payload
s.sendall(pkt)

r = s.recv(1024)
cmd, length, session, status = struct.unpack_from("<HHII", r, 0)
print(f"[+] Session handle: 0x{session:08x}")
```

### 3.2 — SendRRData with the CIP Request

```python
# Build the CIP Get_Attribute_Single request
# Class 0x02, Instance 0x01, Attribute 0x01
path = bytes([0x20, 0x02, 0x24, 0x01, 0x30, 0x01])
cip = bytes([0x0E, len(path)//2]) + path

# CPF (Common Packet Format) wrapper for SendRRData
# Interface handle (4) + timeout (2) + item count (2)
cpf = struct.pack("<IHH", 0, 0, 2)
# Item 0: Null Address, length 0
cpf += struct.pack("<HH", 0x0000, 0)
# Item 1: Unconnected Data Item (0x00B2), length = len(cip)
cpf += struct.pack("<HH", 0x00B2, len(cip)) + cip

pkt = enip_header(0x6F, len(cpf), session=session) + cpf
s.sendall(pkt)

r = s.recv(2048)

# Parse the CPF response and extract the data item
# ... (see full script below)
```

### 3.3 — Full Working Script

```python
#!/usr/bin/env python3
# ether_tag.py — read the FLAG tag from an EtherNet/IP PLC

import socket
import struct
import sys

TARGET_IP = sys.argv[1] if len(sys.argv) > 1 else "<TARGET_IP>"
TARGET_PORT = 44818

def enip_header(command, length, session=0, status=0, context=b"\x00"*8, options=0):
    return struct.pack("<HHII", command, length, session, status) + context + struct.pack("<I", options)

def parse_cpf_response(data):
    """Extract the CIP response payload from a SendRRData reply."""
    # Skip the 24-byte encapsulation header
    cpf = data[24:]
    item_count = struct.unpack_from("<H", cpf, 6)[0]
    off = 8
    for _ in range(item_count):
        item_type, item_len = struct.unpack_from("<HH", cpf, off)
        off += 4
        if item_type == 0x00B2:  # Unconnected Data Item
            return cpf[off:off+item_len]
        off += item_len
    return None

def main():
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.settimeout(5)
    s.connect((TARGET_IP, TARGET_PORT))

    # --- RegisterSession ---
    payload = struct.pack("<HH", 1, 0)
    s.sendall(enip_header(0x65, len(payload)) + payload)
    r = s.recv(1024)
    _, _, session, status = struct.unpack_from("<HHII", r, 0)
    print(f"[+] Session handle: 0x{session:08x} (status={status})")

    # --- CIP Get_Attribute_Single for Class 0x02 / Instance 0x01 / Attribute 0x01 ---
    path = bytes([0x20, 0x02, 0x24, 0x01, 0x30, 0x01])
    cip = bytes([0x0E, len(path)//2]) + path

    cpf  = struct.pack("<IHH", 0, 0, 2)
    cpf += struct.pack("<HH", 0x0000, 0)
    cpf += struct.pack("<HH", 0x00B2, len(cip)) + cip

    s.sendall(enip_header(0x6F, len(cpf), session=session) + cpf)
    r = s.recv(2048)

    cip_resp = parse_cpf_response(r)
    if cip_resp is None:
        print("[-] No CIP response found")
        return

    # CIP response: status byte at offset 0, then data
    cip_status = cip_resp[0]
    print(f"[*] CIP status: 0x{cip_status:02x}")
    if cip_status != 0:
        print("[-] CIP request failed")
        return

    # The data starts at offset 2 (after status + additional status size)
    data = cip_resp[2:]
    print(f"[+] Raw data: {data.hex()}")
    print(f"[+] FLAG: {data.decode(errors='replace')}")

    s.close()

if __name__ == "__main__":
    main()
```

Run it:

```bash
python3 ether_tag.py "$TARGET_IP"
```

```text
[+] Session handle: 0x00000001 (status=0)
[*] CIP status: 0x00
[+] Raw data: 4854427b...
[+] FLAG: HTB{...}
```

---

## 4. Alternative — Using `pycomm3`

`pycomm3` is a Python library specifically built for Allen-Bradley PLCs over EtherNet/IP. It handles the encapsulation and CIP layers for you [citation:1].

```bash
pip install pycomm3
```

```python
from pycomm3 import LogixDriver

with LogixDriver(TARGET_IP) as plc:
    # List all tags
    tags = plc.get_tag_list()
    for tag in tags:
        print(tag['tag_name'], tag['data_type'])

    # Read the FLAG tag directly
    result = plc.read('FLAG')
    print(result.value)
```

> **Note:** `pycomm3` uses the **CIP tag service** (`Read Tag` / `Read Tag Fragmented`) rather than the Message Router `Get_Attribute_Single` path. Both approaches work — the raw script is more educational, `pycomm3` is faster.

---

## 5. Why This Works

- **EtherNet/IP has no authentication by default.** The PLC accepts `RegisterSession` from anyone and answers CIP requests without credentials. This is by design in OT environments — the protocol assumes a trusted network.
- **The `FLAG` tag is just a named variable.** In Allen-Bradley PLCs, tags are named memory locations. Reading a tag over EtherNet/IP is a normal operation — the challenge simply asks you to do it [citation:1].
- **The Message Router Object is the entry point.** Every CIP device exposes Class `0x02` / Instance `0x01`, which lets external clients access other objects. Reading its attribute returns the configured value — here, the flag [citation:2].

---

## 6. Lessons Learned

- **OT protocols are not web protocols.** There is no HTTP, no JSON, no REST — just binary encapsulation headers and CIP object paths. Understanding the **Class → Instance → Attribute** model is the key to interacting with any CIP device.
- **`RegisterSession` is mandatory.** Every EtherNet/IP session starts with a `RegisterSession` request that returns a **session handle**. Without it, `SendRRData` requests are rejected.
- **The `Get_Attribute_Single` service (`0x0E`) is the universal read primitive.** Once you know the Class/Instance/Attribute path, you can read any exposed attribute — not just tags.
- **Tools like `pycomm3` abstract the protocol, but don't hide it.** Reading the library's source or using a raw socket script teaches you what the tool is actually doing.
- **The challenge name is a hint.** `Ether Tag` → **EtherNet/IP** + **Tag** — the entire challenge is about reading a named tag over the EtherNet/IP protocol.

---
