# fujifilm-x-pro3-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-PRO3** (`FWUP0021.DAT`, v2.00).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-PRO3** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0021.DAT` (v2.00, 50.09 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `30ca22af2e1341c65d8f0637cc5e3ec675628cee8f517de0f1275bb5725c9f39` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0xf21000` | `0x1162f14` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x580274.bin` | `0x580274` | 32-bit | `0x1ce3000` | `0x1cf2588` | 1 | `decompiled/stream_01_0x580274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0021.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0021.DAT
node open-camera-firmware.mjs unpack FWUP0021.DAT unpacked/
```
