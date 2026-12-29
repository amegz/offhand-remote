# Task 001 — Direct LAN Companion control-plane MVP

**Agent:** Opus  
**Priority:** P0  
**Type:** implementation + focused architecture discovery  
**Status:** ready

## Outcome

A native Ubuntu client can pair with and connect directly to a Windows Offhand Host Service over the local network. It can read authoritative host/WoW/Companion status and Windows display inventory, receive state updates, and invoke one safe, typed Companion operation end-to-end where the existing Windows code supports it.

This task establishes the real network boundary. It must not turn the project into a remote-desktop or video-streaming product.

## Required first step: inspect before coding

Inspect the upstream Offhand repository, especially the Windows Companion and existing Linux Companion implementations. Produce a short source map:

- existing reusable Windows operations and their entry points;
- how the Windows Companion currently discovers WoW and displays;
- how it writes and validates the generated topology;
- existing Linux Companion stack and what can be reused independently;
- which current UI elements are native Companion UI versus WoW-rendered addon frames.

Do not copy upstream source, binaries, assets or generated files. Observe the upstream license/permission boundary and keep this repository independently authored.

## Implementation scope

### A. Windows Host Service
1. Create a Windows host process/service in the repository's chosen implementation stack.
2. Expose a direct LAN endpoint with an explicit protocol version.
3. Add first-time client pairing, host identity verification and client revocation.
4. Provide typed APIs for:
   - host info and protocol version;
   - host/WoW/Companion status;
   - Windows display inventory;
   - host capabilities;
   - one safe, bounded operation supported by the existing Companion (prefer a reversible layout test or restore path).
5. Reuse existing Windows Companion logic through a narrow adapter; do not duplicate window geometry/layout behavior.
6. Respect interactive Windows session boundaries. If a true Windows Service cannot safely control the logged-in desktop, use a clearly documented service + per-user agent arrangement rather than trying to manipulate Session 0.
7. Return operation IDs and verified results. Never report success before the host verifies the result.

### B. Ubuntu Linux Client
1. Create a native Linux client using the existing Linux Companion stack if it is suitable.
2. Support manually entered Windows host address and explicit pairing.
3. Display connection status, host identity/version, WoW/Companion status, display inventory and capabilities.
4. Invoke only the typed operation above and show its real result.
5. Reconnect safely and refresh authoritative state after disconnect.

### C. Shared protocol
1. Define and document the versioned request/response/event contract.
2. Use a single direct control connection. HTTPS + WebSocket is the default MVP choice; gRPC is acceptable if justified in an ADR.
3. Do not add a second media/data plane in this task.

### D. Workspace presentation discovery
Document, with source references, how the intended Offhand workspace can be presented/operated on Ubuntu without pretending the laptop is a Windows monitor.

Answer:
- what is currently rendered inside the WoW process;
- what is already native Companion UI;
- what data/events are needed for a Linux-native workspace view;
- what can be expressed as typed operations;
- what remains impossible or unproven without screen capture, virtual display or input forwarding.

Create an ADR with the conclusion and options. **Do not implement screen capture, video streaming, an IDD/virtual display driver or generic input forwarding in this task.** Any such expansion requires a separate task and explicit product decision.

## Acceptance criteria

- [ ] Windows host starts reliably in a developer environment and reports its version/protocol.
- [ ] Ubuntu client connects directly to the Windows host by LAN address; no cloud, relay or third-party intermediary is used.
- [ ] First-time pairing verifies the host identity; paired clients can be revoked.
- [ ] Client displays live host/WoW/Companion status and Windows display inventory.
- [ ] At least one real typed operation is executed by the Windows host and its result is verified against actual host state. If no operation can be safely reused yet, document the blocker and provide a tested read-only vertical slice instead.
- [ ] Connection loss/reconnect does not leave stale state presented as current.
- [ ] Protocol, authorization and state-machine tests pass.
- [ ] A two-machine LAN test is documented (Windows host + Ubuntu client).
- [ ] Workspace-presentation ADR answers the discovery questions above with concrete source references.
- [ ] README, architecture, protocol, security and roadmap are updated to match actual implementation.
- [ ] No upstream code/assets are copied without permission.

## Explicit non-goals

- No virtual display / IDD driver.
- No screen capture, video encode/decode or media streaming.
- No Moonlight, Vibeshine, Sunshine, remote desktop, relay or cloud.
- No arbitrary keyboard/mouse injection.
- No remote shell, arbitrary process/file/Lua access.
- No rewrite of the WoW Lua addon.
- No claim that the Ubuntu monitor is a Windows display.

## Deliverables

1. Working Windows host and Ubuntu client source.
2. Versioned protocol schema/documentation.
3. Tests and reproducible local/two-host test instructions.
4. Workspace-presentation ADR with evidence.
5. Updated setup and troubleshooting documentation.
6. A concise completion report: implemented, tested, not implemented, risks and recommended next task.

## Definition of done

The acceptance criteria are demonstrated, not merely represented by stubs or TODOs. Any criterion blocked by upstream behavior or Windows session constraints is reported with reproducible evidence; do not silently substitute a different architecture.
