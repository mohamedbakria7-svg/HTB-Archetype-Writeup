# Global Hyperlink Zone — HackTheBox Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Quantum%20Computing%20%7C%20Qiskit%20%7C%20Circuit%20Design-red)
![Type](https://img.shields.io/badge/Type-Challenge-lightgrey)

---

## Overview

Global Hyperlink Zone is a **Very Easy** HackTheBox **Quantum Computing challenge**. It is not a machine and not an exploitation challenge — it is a **quantum circuit construction exercise**.

The scenario: a prototype "Global Hyperlink" authentication system builds a **5-qubit quantum circuit** from user-supplied gate instructions, runs it on `qasm_simulator` for **256 shots**, and extracts a "share" string from each qubit's measurement outcomes. The service validates a specific correlation pattern between those shares [citation:1][citation:3].

The challenge tests whether you understand:

- **Hadamard (H) gate** — creates superposition (random measurement outcomes)
- **CNOT (CX) gate** — entangles qubits so the target copies the control's measurement
- How to **combine randomness and copying** to satisfy a set of equality/inequality constraints

---

## Environment Variables

Set these once before running any command in this writeup:



---

## 1. Understanding the Challenge

### 1.1 — The Validation Logic

The server extracts a **share** string from each of the 5 qubits — the concatenation of all measured bits across the 256 shots. It then checks three conditions [citation:1][citation:3][citation:5]:

```python
if (
    shares[0] == shares[1] and
    shares[1] == shares[3] and
    shares[2] == shares[4] and
    shares[4] != shares[0]
):
    return True
```

In other words:

| Constraint | Meaning |
|---|---|
| `q0 = q1 = q3` | Qubits 0, 1, and 3 must have **identical** measurement patterns |
| `q2 = q4` | Qubits 2 and 4 must have **identical** measurement patterns |
| `q4 != q0` | The two groups must be **different** from each other |

There is also a sanity check that rejects shares that are all-zero or all-one (`{0}` or `{255}`) .

### 1.2 — Supported Gates

The server accepts instructions in the format `GATE:QUBIT[,QUBIT];...` [citation:1][citation:5]:

| Gate | Type | Effect |
|---|---|---|
| `H` | Single-qubit | Hadamard — creates superposition (random 0/1) |
| `S` | Single-qubit | Phase gate |
| `T` | Single-qubit | T gate |
| `X` | Single-qubit | Pauli-X (bit flip) |
| `CX` | Two-qubit | CNOT — target copies control |
| `CY` | Two-qubit | Controlled-Y |
| `CZ` | Two-qubit | Controlled-Z |

---

## 2. The Solution — H + CX Entanglement

### 2.1 — Core Idea

The exploit leverages two quantum properties [citation:3][citation:5]:

1. **H gate creates independent randomness.** Applying `H` to a qubit puts it in superposition — each shot measures 0 or 1 with 50% probability. Two separate H gates on different qubits produce **statistically independent** random bit-strings.

2. **CX gate copies measurement outcomes.** Applying `CX:control,target` entangles the two qubits — every time the control measures 0, the target measures 0; every time the control measures 1, the target measures 1. The target's share becomes **identical** to the control's share [citation:3].

### 2.2 — The Instruction Sequence

| Step | Gate | Effect |
|---|---|---|
| 1 | `H:0` | Qubit 0 becomes random (independent source A) |
| 2 | `CX:0,1` | Qubit 1 copies Qubit 0 |
| 3 | `CX:0,3` | Qubit 3 copies Qubit 0 |
| 4 | `H:2` | Qubit 2 becomes random (independent source B) |
| 5 | `CX:2,4` | Qubit 4 copies Qubit 2 |

**Result:**

- `q0 = q1 = q3` — all copied from the same random source A [citation:3]
- `q2 = q4` — both copied from the same random source B [citation:3]
- `q4 != q0` — sources A and B are independent, so their bit-strings differ with overwhelming probability [citation:3]

### 2.3 — The Payload

```text
H:0;CX:0,1;CX:0,3;H:2;CX:2,4
```

---

## 3. Sending the Payload

### 3.1 — Using Netcat (Recommended)

```bash
(echo 'H:0;CX:0,1;CX:0,3;H:2;CX:2,4'; sleep 1) | nc "$TARGET_HOST" "$TARGET_PORT"
```

### 3.2 — Using Python + pwntools

```python
#!/usr/bin/env python3
# global_hyperlink_zone.py

from pwn import remote, context

context.log_level = "info"

TARGET_HOST = "<TARGET_HOST>"
TARGET_PORT = <TARGET_PORT>

r = remote(TARGET_HOST, TARGET_PORT)
r.recvuntil(b"instructions : ")
r.sendline(b"H:0;CX:0,1;CX:0,3;H:2;CX:2,4")
r.interactive()
```

Run it:

```bash
python3 global_hyperlink_zone.py
```

### 3.3 — Expected Output

```text
Hyperlink initialized successfully! Connection ID: HTB{...}
```

---

## 4. Why This Works

- **H creates a fair coin flip.** A qubit in superposition measures 0 or 1 with equal probability. Across 256 shots, the share is a random 256-bit string [citation:3].
- **CX copies without collapsing.** CNOT entangles the control and target so that their measurement outcomes are perfectly correlated — the target's share is bit-for-bit identical to the control's [citation:3][citation:5].
- **Two independent sources guarantee inequality.** Since `H:0` and `H:2` operate on different qubits with no entanglement between them, their shares are independent random strings. The probability that they are equal is negligible [citation:3].
- **The constraint structure maps perfectly to two entangled groups.** The validation requires `{0,1,3}` to be identical and `{2,4}` to be identical but different from the first group — exactly what the payload produces [citation:3][citation:5].

---

## 5. Lessons Learned

- **Quantum gates are not magic — they are linear algebra.** The H gate creates a superposition (`|0⟩ → (|0⟩+|1⟩)/√2`), and the CX gate flips the target conditional on the control. Understanding these two primitives is enough to solve this challenge [citation:5].
- **Entanglement = perfect correlation.** After `CX:0,1`, measuring qubit 0 and qubit 1 always yields the same bit. This is the quantum equivalent of "copying" — but it works only because the qubits are entangled, not because a value was cloned [citation:3][citation:5].
- **Randomness is a resource.** The H gate is a hardware random number generator. Two independent H gates give you two independent random strings — and the inequality constraint (`q4 != q0`) is satisfied almost automatically [citation:3].
- **Read the validation code first.** The challenge is trivially solvable once you see the three constraints. The "quantum" part is just figuring out which gates produce equality and inequality [citation:1].
- **The challenge name is a hint.** `Global Hyperlink` → the "hyperlink" is the entanglement between qubits — the CX gate is the link that connects them.

---
