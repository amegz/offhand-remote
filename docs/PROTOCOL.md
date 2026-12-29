# Protocol

## 1. Transport

The first implementation should use a single direct, authenticated connection from the Ubuntu client to the Windows host.

Preferred MVP shape:
- HTTPS for request/response operations;
- WebSocket for server-originated state and operation events;
- JSON payloads with an explicit protocol version.

If the implementation chooses gRPC instead, record why in an ADR and keep the same semantic contract. No relay, broker or external signaling service.

## 2. Initial operations

| Operation | Direction | Effect |
|---|---|---|
| `GetHostInfo` | client → host | Read host identity and protocol version |
| `GetStatus` | client → host | Read WoW/Companion/session status |
| `ListDisplays` | client → host | Read Windows display inventory |
| `GetCapabilities` | client → host | Read supported host operations |
| `Pair` | client → host | Establish a trusted client identity |
| `RevokeClient` | client → host | Revoke a paired client |
| `TestLayout` | client → host | Start a bounded, reversible layout test, if supported |
| `RestoreLayout` | client → host | Restore the saved pre-operation state |
| `WatchEvents` | client ↔ host | Receive status and operation changes |

A future task may add additional typed operations after the relevant behavior is understood in the upstream Companion.

## 3. Request envelope

Every request includes:
- `protocolMajor`;
- `protocolMinor`;
- `requestId` (unique per request);
- `clientId` after pairing;
- operation-specific typed payload.

Do not accept arbitrary command strings or arbitrary JSON blobs as instructions.

## 4. Response envelope

Every response includes:
- `requestId`;
- `status` (success, rejected, failed, or outcome-unknown);
- a stable machine-readable `errorCode` when unsuccessful;
- a human-readable diagnostic safe to show in the UI;
- the authoritative host-state generation.

## 5. Authentication and pairing

- The user explicitly pairs a client with a Windows host.
- The first connection validates a host identity/fingerprint.
- Pairing credentials are unique per client and revocable.
- Subsequent connections use authenticated encryption.
- Never put a reusable secret in the URL or logs.

## 6. Events

The event stream reports:
- host availability and version;
- WoW process/window state;
- display inventory changes;
- Companion/session state;
- operation started/completed/failed;
- diagnostics and recovery state.

Events carry a monotonically increasing sequence or generation so the client can detect gaps and refresh authoritative state.

## 7. Compatibility

A major-version mismatch rejects the session with a clear error. Minor versions may add optional fields or capabilities. The client must discover capabilities rather than assume every Windows host supports every operation.
