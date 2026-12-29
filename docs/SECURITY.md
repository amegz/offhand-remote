# Security requirements

## Trust boundary

The LAN is not trusted by default. A paired client is not an administrator and does not receive arbitrary access to the Windows PC.

## Required controls

- Explicit first-time pairing with host fingerprint verification.
- Authenticated encrypted transport for all sessions.
- Per-client identity, least-privilege capabilities and revocation.
- Rate limits and temporary lockout for repeated failed pairing attempts.
- Typed request schemas with strict size/range validation.
- Operation IDs, idempotency rules and authoritative state checks.
- No credentials, pairing codes or private keys in logs.

## Forbidden interfaces

Never expose:
- remote shell or command execution;
- arbitrary process launch/termination;
- arbitrary filesystem read/write;
- arbitrary process memory access;
- DLL injection, hooks or generic window-message forwarding;
- arbitrary Lua execution or SavedVariables modification from the network;
- generic keyboard/mouse injection.

The API should expose named Offhand operations only.

## State-changing operations

- Require an authenticated paired client.
- Validate the current WoW session, display identities and window state on Windows.
- Return an operation ID and explicit result.
- Provide timeout/rollback/recovery behavior.
- Do not report success until the Windows host has verified the resulting state.

## Local recovery

The Windows user must retain a local way to stop the service and restore the game window/layout. Remote connectivity must never be required to recover a local desktop.
