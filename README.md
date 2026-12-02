# Nikon D5500 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (13750 functions)** for the **Nikon D5500** (`D5500_0102.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D5500_0102.bin` (21.35 MB)
- **SHA-256**: `53a0405beab974a08bcdf39c0e733f31a4aa41009d9e786f67a9598346ad4eb7`
- **Modules**: `a1120_010200.bin`, `_wma_ver01.00.00`, `b1120_102.bin`
- **Ghidra 12.2 Decompilation**: **13750 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (1 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D5500_0102.bin
node open-camera-firmware.mjs unpack D5500_0102.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D5500_0102_mod.bin --brand nikon
```
