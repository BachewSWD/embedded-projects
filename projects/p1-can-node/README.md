# P1 — can-node

Zephyr CAN-FD sensor node with ISO-TP + UDS diagnostics. Upstream Zephyr on an STM32 Nucleo,
application in C++.

**Status:** planned · Feb 8 – Mar 14, 2027 · spec: [Learning_Plan_C++.md → P1](../../Learning_Plan_C++.md#p1--can-node-zephyr-can-fd-sensor-node-with-uds-diagnostics)

## Layout

| Path | Contents |
| --- | --- |
| `app/` | Zephyr application (`CMakeLists.txt`, `prj.conf`, `src/`, `boards/` devicetree overlays) |
| `tests/` | ztest / twister tests |
| `dbc/` | DBC describing the node's frames (decoded with `cantools`) |
| `host/` | Python test scripts run from Linux: `udsoncan` checks, frame decoding |
| `docs/` | wiring diagram, test evidence, demo recording link |
