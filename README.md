# Offhand Remote

A direct LAN client/server companion for a World of Warcraft installation running on a Windows PC.

- **Windows PC:** runs WoW, the existing Offhand Lua addon, and an Offhand Host Service that exposes a narrow, authenticated network API.
- **Ubuntu laptop:** runs a native Offhand Linux Client that connects directly to the Windows service.
- **No cloud, relay, broker, Moonlight, Vibeshine or other third-party intermediary.**

The Windows host remains authoritative for Windows-specific operations: WoW process/window discovery, display enumeration, span/restore, and generation of the topology consumed by the in-game addon. The Linux client is the remote companion frontend.

> **Status:** architecture and task scaffold only. There is no working network service or Linux client yet.

## Scope discipline

This project is about adding a direct network boundary to Offhand. Do not silently turn it into a remote-desktop/streaming product.

The following are **not** part of the initial implementation:
- a Windows virtual display driver / IDD;
- screen capture, video encoding or video streaming;
- remote desktop protocols or third-party relay/streaming software;
- arbitrary remote shell, file access, process execution or Lua execution;
- gameplay automation.

A network connection does not make the Ubuntu monitor a Windows monitor. The exact mechanism for presenting and operating any Offhand workspace panels outside the WoW process is an explicit design question, not an assumption. Investigate it against the real Offhand code and document a decision before implementing it.

## Architecture at a glance

```text
┌──────────────────── Windows gaming PC ────────────────────┐
│  World of Warcraft + existing Offhand Lua addon            │
│                         │                                  │
│                         ▼                                  │
│  Offhand Windows Host Service                              │
│   ├─ Local adapter to Windows Companion functionality     │
│   ├─ WoW / display status                                  │
│   ├─ typed span / restore operations                       │
│   ├─ topology handoff                                      │
│   ├─ pairing and authorization                             │
│   └─ HTTPS API + WebSocket events                          │
└──────────────────────────┬─────────────────────────────────┘
                           │ Direct LAN, authenticated
┌──────────────────────────▼─────────────────────────────────┐
│  Ubuntu laptop                                              │
│  Offhand Linux Client                                       │
│   ├─ connect / pair / trust host                            │
│   ├─ show host, WoW and display state                       │
│   ├─ present supported Offhand companion UI                 │
│   └─ invoke explicit typed operations                       │
└────────────────────────────────────────────────────────────┘
```

## Repository layout

- `docs/ARCHITECTURE.md` — responsibilities, data flows and open design questions.
- `docs/PROTOCOL.md` — initial network contract.
- `docs/SECURITY.md` — trust model and safety boundaries.
- `docs/ROADMAP.md` — implementation sequence.
- `tasks/` — outcome-oriented task contracts for coding agents.
- `src/windows-host/` — Windows service.
- `src/linux-client/` — Ubuntu client.
- `protocol/` — shared API schema and versioning.

## First task

See [Task 001: Direct LAN Companion control-plane MVP](tasks/001-lan-companion-client.md) and its linked GitHub Issue.

## Upstream relationship

This repository contains no copied Offhand source, assets or binaries. Do not copy, modify, package or redistribute upstream code until the copyright holder has granted written permission or an appropriate license. See [NOTICE.md](NOTICE.md).
