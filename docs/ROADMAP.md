# Roadmap

## Phase 0 — inspect and decide
- Inspect the real upstream Windows Companion and existing Linux Companion.
- Map existing operations, state models and generated topology handoff.
- Decide whether the Windows Companion logic can be hosted behind a service adapter without duplicating it.
- Document the Linux workspace presentation boundary and avoid assuming the Ubuntu monitor is a Windows display.

## Phase 1 — direct LAN control plane (Task 001)
- Windows host endpoint and service/interactive-session ownership.
- Ubuntu client connection and pairing.
- Host info, status, capabilities and Windows display inventory.
- Typed operation request/result and event stream.
- Unit, protocol and two-machine LAN tests.

## Phase 2 — Companion operation integration
- Integrate the existing Windows Companion operations behind the host API.
- Add explicitly confirmed and reversible operations supported by the existing behavior.
- Verify recovery after service/client restart and LAN loss.

## Phase 3 — Linux Offhand workspace experience
- Implement the workspace UI only after the presentation/data model is established from source inspection.
- Prefer a Linux-native UI driven by explicit state/data contracts.
- No screen streaming, virtual display or input forwarding by default. Each would require separate evidence and approval.

## Release hardening
- Signed Windows installer and Linux package.
- Version compatibility and migrations.
- Security review, logs/diagnostics and recovery tests.
- Upstream permission/license review before any source reuse or distribution.
