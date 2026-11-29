# embedded-projects

Hardware-based embedded projects in modern C++: Zephyr RTOS on MCUs, CAN-FD and UDS
diagnostics, bootloaders and secure flashing, and a C++ gateway on embedded Linux.

The learning path, schedule and full project specs are in
[Learning_Plan_C++.md](Learning_Plan_C++.md).

| Project | What | Status |
| --- | --- | --- |
| [P1 can-node](projects/p1-can-node/) | Zephyr CAN-FD sensor node with ISO-TP + UDS diagnostics (STM32) | planned |
| [P2 can-bootloader](projects/p2-can-bootloader/) | Bootloaders end to end on STM32: a bare-metal mini bootloader, MCUboot secure boot, and UDS flash programming over CAN | planned |
| [P3 linux-gateway](projects/p3-linux-gateway/) | C++20 CAN → SOME/IP gateway on a Raspberry Pi, with a UDS tester | planned |

## Layout

| Path | Contents |
| --- | --- |
| `projects/` | one folder per project, each with its own README |
| `common/` | code shared by two or more projects |
| `tools/` | shared host-side scripts |

## License

MIT
