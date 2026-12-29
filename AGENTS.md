# Repository instructions for coding agents

1. Read `README.md`, `docs/ARCHITECTURE.md`, `docs/PROTOCOL.md`, `docs/SECURITY.md` and the assigned task before coding.
2. Follow the user's clarified product boundary: Windows Host Service + Ubuntu Offhand Client, connected directly over LAN.
3. Do not add a virtual display driver, screen capture, video streaming, input forwarding, cloud service, relay, Moonlight, Vibeshine or remote-desktop dependency unless a later task explicitly authorizes it.
4. Do not assume the Ubuntu screen automatically becomes a Windows display. Treat remote workspace rendering/presentation as an open design question and document evidence before proposing a mechanism.
5. Keep WoW and the existing Lua addon on Windows. Do not try to make WoW Lua open arbitrary network sockets.
6. Do not copy upstream Offhand source, binaries, assets, branding or generated files without written permission/license. Read upstream code for research only where permitted; implement independent code.
7. Every network operation must be typed, authenticated, authorized and validated against current host state.
8. Never expose a remote shell, arbitrary process execution, arbitrary file access, memory access, DLL injection, hooks, generic window messages or arbitrary Lua execution.
9. Keep Windows-specific operations on Windows. The Linux client is a network client, not a second Windows Companion running under Wine.
10. Make all state-changing operations explicit, report their result, and provide safe rollback/recovery.
11. Add tests for protocol validation, authorization, state transitions and disconnect/reconnect behavior.
12. Update protocol documentation and relevant ADRs whenever architecture or API contracts change.
13. Distinguish implemented and tested functionality from plans, stubs and assumptions in all documentation.
