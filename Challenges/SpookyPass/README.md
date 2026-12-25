# SpookyPass — HackTheBox Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Reverse%20Engineering%20%7C%20ELF%20%7C%20Static%20Analysis-red)
![Type](https://img.shields.io/badge/Type-Challenge-lightgrey)

---

## Overview

SpookyPass is a **Very Easy** HackTheBox **Reverse Engineering challenge** from the **Hack The Boo 2024** event. It is not a machine and not an exploitation challenge — it is a **static binary analysis exercise**.

The scenario: a compiled Linux ELF binary asks for a password. If the input matches a hardcoded string embedded in the executable, it prints the flag. The challenge tests whether you understand:

- **ELF binary inspection** — `file`, `strings`, `ltrace`
- **Static analysis** — reading disassembly / decompiled code
- **Hardcoded credential discovery** — finding secrets embedded in binaries

There is no vulnerability to exploit — the password is stored in **plaintext** inside the binary, and the flag is printed when the correct password is supplied.

---

## Environment Variables

Set these once before running any command in this writeup:

---

## 1. Understanding the Challenge

### 1.1 — The Scenario

The challenge provides a single file named `pass` inside a `rev_spookypass/` directory. When executed, it prints a spooky message and prompts for a password:

```text
Welcome to the SPOOKIEST party of the year.
Before we let you in, you'll need to give us the password:
```

Submitting an incorrect password results in rejection. The correct password unlocks the flag.

### 1.2 — Why This Is a Reverse Engineering Challenge

The password is **not** hidden behind a vulnerability or a network service. It is **embedded directly in the binary** as a string literal. The challenge is about knowing how to inspect a compiled executable and extract that string without running it.

---

## 2. The Solution — Static Analysis with `strings`

### 2.1 — Extract the Challenge Files

```bash
unzip SpookyPass.zip -d "$WORKDIR"
cd "$WORKDIR/rev_spookypass"
ls -la
```

```text
-rwxr-xr-x 1 user user 15912 Oct  4  2024 pass
```

> **Note:** The zip archive password is `hackthebox`.

### 2.2 — Identify the Binary

```bash
file pass
```

```text
pass: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 4.4.0, not stripped
```

Key observations:

- **ELF 64-bit PIE** — standard Linux executable
- **x86-64** — Intel/AMD architecture
- **not stripped** — symbol information is still present, making analysis easier

### 2.3 — Extract Strings

```bash
strings pass | less
```

Look for the password prompt and the string that follows it. The hardcoded password is:

```text
s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5
```

This string appears right after the password prompt and before the success message — it is the **authentication key**.

### 2.4 — Run the Binary with the Password

```bash
./pass
```

```text
Welcome to the SPOOKIEST party of the year.
Before we let you in, you'll need to give us the password: s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5
Welcome inside!
```

```text
HTB{un0bfu5c4t3d_5tr1ng5}
```

The flag is confirmed across multiple independent writeups.

---

## 3. Alternative — Disassembly Analysis (Deeper Dive)

If you want to understand **how** the validation works under the hood, load the binary into a disassembler (Cutter, Ghidra, IDA, Binary Ninja).

### 3.1 — The `main` Function

The disassembly shows:

1. **Stack frame setup** — `push rbp`, `mov rbp, rsp`, `sub rsp, 0xC0`
2. **Stack canary** — `mov rax, qword fs:[0x28]` (reads the canary)
3. **Prompt** — `puts` for the welcome message, `printf` for the password prompt
4. **Input** — `fgets(s1, 0x80, stdin)` reads up to 128 bytes into a stack buffer
5. **Newline removal** — `strchr(s1, '\n')` finds the newline and replaces it with `\0`
6. **Comparison** — `strcmp(s1, "s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5")`

```asm
lea    rax, [s1]
lea    rdx, [str.s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5]
mov    rdi, rax
mov    rsi, rdx
call   strcmp
test   eax, eax
jne    .incorrect
```

When `strcmp` returns zero, execution flows into the **success branch** and prints `Welcome inside!`.

### 3.2 — How the Flag Is Built

The flag is **not** stored as a plain string. It is dynamically constructed inside a `for` loop from a `parts` array in the `.data` section:

```c
for (i = 0; i < ...; i++) {
    *(char *)((long)&flag + i) = (char)*(undefined4 *)(parts + i * 4);
}
puts((char *)&flag);
```

The `parts` array contains 4-byte integers corresponding to ASCII values. Removing the null bytes yields the flag in hex:

```text
48 54 42 7b 75 6e 30 62 66 75 35 63 34 74 33 64 5f 35 74 72 31 6e 67 35 7d
```

Decoded as ASCII:

```text
HTB{un0bfu5c4t3d_5tr1ng5}
```

### 3.3 — Why `strings` Is Enough

The binary is **not stripped**, and the password is a **plain string literal** in the `.rodata` section. `strings` extracts all printable character sequences from the binary — the password appears verbatim. No disassembly is required to solve the challenge.

---

## 4. Why This Works

- **Hardcoded secrets are visible in compiled binaries.** String literals are stored in the `.rodata` section of ELF binaries — `strings` dumps them directly.
- **`not stripped` means symbols are present.** Function names like `main` and variable names like `s1` are preserved, making disassembly easier to read.
- **`strcmp` is the authentication check.** The binary compares the user input against the embedded string — the string itself is the password.
- **The flag is obfuscated but not encrypted.** The `parts` array uses 4-byte integers to hide the ASCII characters — trivially reversible.
- **The challenge is about inspection, not exploitation.** No buffer overflow, no format string — just reading what the compiler left behind.

---

## 5. Lessons Learned

- **Always run `strings` first on a binary.** It is the fastest way to find hardcoded credentials, debug paths, and error messages. In this challenge, `strings` solves the entire problem in seconds.
- **`not stripped` binaries leak everything.** Symbol names and string literals remain in the executable — stripping removes symbol names but **not** string literals. Even a stripped binary still leaks the password via `strings`.
- **Hardcoded passwords are a real-world anti-pattern.** Embedding credentials in compiled binaries is insecure — anyone with the binary can extract them. Use external configuration, secrets management, or environment variables instead.
- **`strcmp` is not a secure comparison.** It leaks timing information and, in this case, the password is literally in the binary. Never store secrets in code that ships to users.
- **Obfuscation is not security.** The `parts` array hides the flag as integers, but the mapping to ASCII is trivial — security through obscurity fails.
- **The challenge name is a hint.** `SpookyPass` → the "spooky" password is hiding in plain sight — inside the binary's strings.

---

- [SpookyPass Challenge — Dented Feels (Medium)](https://medium.com) — x86-64 assembly walkthrough
- [SpookyPass — 0x42697262.github.io](https://0x42697262.github.io) — challenge metadata and solution
- [SpookyPass — josiah.gitbook.io](https://josiah.gitbook.io) — pwndbg breakpoint solution
