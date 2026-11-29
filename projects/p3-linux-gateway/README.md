# P3 — linux-gateway

C++20 CAN → SOME/IP gateway on a Raspberry Pi with a CAN-FD HAT. Receives P1's frames, publishes
the signals as SOME/IP events (vsomeip), and acts as a UDS tester towards P1.

**Status:** planned · Apr 19 – May 23, 2027 · spec: [Learning_Plan_C++.md → P3](../../Learning_Plan_C++.md#p3--linux-gateway-c20-can--someip-gateway-on-embedded-linux)

## Layout

Follows the Repo Template in the learning plan.

| Path | Contents |
| --- | --- |
| `include/linux_gateway/` | public headers |
| `src/` | gateway sources (SocketCAN wrapper, reader, queue, decoder, SOME/IP publisher, UDS tester) |
| `tests/` | unit tests (Catch2 / GoogleTest) |
| `cmake/` | cross-compile toolchain file |
| `examples/` | SOME/IP subscriber demo |
| `systemd/` | service unit |
| `docs/` | setup notes, test evidence |
