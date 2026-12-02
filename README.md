# Fujifilm X-PRO3 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-PRO3** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0021.DAT` (v2.00, 50.09 MB)
- **SHA-256**: `30ca22af2e1341c65d8f0637cc5e3ec675628cee8f517de0f1275bb5725c9f39`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0xf21000` | `0x1162f14` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x580274.bin` | `0x580274` | 32-bit | `0x1ce3000` | `0x1cf2588` | 1 | `decompiled/stream_01_0x580274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0021.DAT
node open-camera-firmware.mjs unpack FWUP0021.DAT unpacked/
```
