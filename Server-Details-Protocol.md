## Introduction
Starting with ViaVersion 5.7.1, the server details protocol is an optional feature that allows servers to communicate the native version of the server to players on join.
This enables more accurate version-specific handling for client-side installed mods. The current implementation runs when ViaVersion is installed on Paper or Velocity.

## Payload structure
**Channel**: `vv:server_details`

**Payload structure**:
```json
{
  "version": 760,
  "versionName": "1.19.4"
}
```

**version**: The numeric protocol version of the server.

**versionName**: The readable version name of the server.
