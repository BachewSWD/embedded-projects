# P2 — can-bootloader

Bootloaders end to end on the P1 STM32: a bare-metal mini bootloader, MCUboot secure boot, and
UDS flash programming over CAN.

**Status:** planned · Mar 15 – Apr 18, 2027 · spec: [Learning_Plan_C++.md → P2](../../Learning_Plan_C++.md#p2--can-bootloader-from-a-bare-metal-bootloader-to-secure-flashing-over-can)

## Layout

| Path | Contents |
| --- | --- |
| `mini-bootloader/` | Part A: bare-metal bootloader (image header + CRC, vector table, jump to app) |
| `app/` | Parts B–C: Zephyr application built with MCUboot (sysbuild), UDS programming services |
| `keys/` | signing-key handling notes; private keys are never committed (see `keys/README.md`) |
| `flasher/` | Python UDS flasher (programming session, download, reset) |
| `tests/` | failure-injection and full-cycle scripts |
| `docs/` | flash layout, threat model, test evidence |
