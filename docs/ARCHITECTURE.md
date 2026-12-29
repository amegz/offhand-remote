# Architecture

## 1. Product intent

Run WoW and the existing Offhand Lua addon on a Windows gaming PC. Run an Offhand client on an Ubuntu laptop. The Ubuntu client connects directly to a service on Windows, without a cloud broker, relay, third-party streaming application or intermediary PC.

This first architecture is a **remote Companion control plane**. It is not a remote-desktop implementation.

## 2. Component ownership

### Windows Host Service

The Windows host is authoritative for everything that depends on the local Windows session:

- WoW process and window discovery;
- physical display enumeration and stable display identities;
- the existing Companion's supported layout/span/restore operations;
- validation of requested operations against live host state;
- generation and atomic replacement of the topology file consumed by the in-game addon;
- client pairing, authorization and network sessions;
- status and event reporting.

The service should reuse or extract the existing Windows Companion functionality behind an adapter. Avoid duplicating geometry/window logic in a new implementation. The service must not assume a PID, HWND, path or display identity supplied by the Linux client is trustworthy.

### Ubuntu Offhand Client

The Ubuntu application is a native remote frontend:

- stores trusted Windows hosts;
- pairs with a host and establishes an authenticated connection;
- displays host, WoW, Companion and display state;
- exposes only operations supported by the Windows host;
- displays operation progress, success and failure;
- reconnects safely after network interruptions.

Prefer inspecting and reusing the existing Linux Companion implementation where technically and legally appropriate. Do not run the Windows executable under Wine.

### WoW Lua addon

The addon continues to execute inside WoW on Windows. WoW addon Lua is not the network client and must not be expected to open arbitrary TCP/HTTP connections.

The Windows Host Service remains responsible for creating any generated topology/configuration artifact that the addon already consumes.

## 3. Network boundary

Use one direct connection from Ubuntu to the Windows host.

The initial protocol should support:
- host identity and protocol version negotiation;
- client pairing and revocation;
- host/WoW/Companion status;
- display inventory;
- supported capabilities;
- typed, explicitly authorized Companion operations;
- a server-to-client event stream for state changes and operation results.

Choose the least complex transport that fits the existing project stacks. HTTP(S) with JSON and WebSocket is a reasonable starting point; gRPC is also acceptable if justified. Record the choice in an ADR. Do not add a second media/data plane in the first milestone.

## 4. Local Windows integration

The service must call a narrow in-process adapter around existing Companion capabilities. If the current GUI application cannot safely be hosted as a service, first extract reusable logic into a library or use a per-user host process with a service-like lifecycle. Do not make a Windows Session 0 service manipulate an interactive desktop blindly.

The implementation must respect Windows interactive-session boundaries. WoW window operations should execute in the logged-in user's interactive session, with a clear ownership model between the service and per-user agent if needed.

## 5. Remote workspace presentation: unresolved

A network control API alone does not make the Ubuntu laptop a Windows display and does not automatically move WoW-rendered frames to Linux.

Before implementing any remote workspace surface, inspect the real Offhand addon and Companion and answer:

1. Which UI elements are actually rendered by WoW, and which are already native Companion UI?
2. Which elements need to exist on Ubuntu, and which can remain on Windows?
3. What data/state must cross the network for an independently rendered Linux UI?
4. Which interactions can be represented as typed Companion operations without forwarding arbitrary input?
5. Is a Linux-native panel implementation feasible without screen capture or a virtual display?

Document the evidence and recommendation in an ADR. Do not introduce virtual display drivers, capture, video streaming or generic input forwarding without a separate approved task.

## 6. Failure and recovery

- A dropped connection must not corrupt the generated topology.
- Every state-changing request has an operation ID and a queryable final result.
- The client must treat a timeout as an unknown outcome until it queries host state.
- Span/test operations, where supported, must be reversible and have a local Windows recovery path.
- Reconnect must re-read authoritative host state rather than assume the last client view is current.

## 7. First milestone boundary

Task 001 delivers a direct, authenticated control-plane vertical slice: pairing, host status, display inventory, capability negotiation and a minimal typed operation path. It also documents the remote workspace presentation question. It does not deliver remote pixels, a virtual monitor or input injection.
