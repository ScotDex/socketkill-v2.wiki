# Socket.Kill Public Stream - Offline

Real-time EVE Online killmail stream via WebSocket. Free, public, no API key required.

> **Status: Beta.** Schema may evolve with notice, recently I discovered this concept so I am still learning whats potentially possible, I would invite you to my discord server for further discussions.  Service is best-effort with no SLA. Sustainability of free access is under active evaluation. See [Beta Disclosure](#beta-disclosure) below.

---

## What This Is

Socket.Kill publishes every killmail it processes as a real-time JSON message over WebSocket. Consumers connect once and receive kills as they happen — typically within a few hundred milliseconds of zKillboard's R2Z2 feed making them available.

Both services consume the same underlying killmail data from zKillboard. Socket.Kill is an additive layer on top of the EVE third-party ecosystem, not a replacement for any existing service.

---

## Endpoint

```
wss://stream.socketkill.com/v1/kills
```

The path version (`/v1/`) reflects the schema version. Future schema versions will be available at `/v2/`, `/v3/`, etc. The current schema version is also embedded in each message as `schema: 1`.

---

## Message Schema

Every message is a JSON object with this structure:

```json
{
  "schema": 1,
  "status": "beta",
  "broadcastedAt": "2026-05-22T17:42:18.000Z",
  "data": {
    "killmailId": 127434922,
    "killmailTime": "2026-05-22T17:42:00.000Z",
    "totalValue": 5500000000,

    "victim": {
      "characterId": 95282689,
      "characterName": "SomePilot",
      "corporationId": 98000001,
      "corporationName": "Test Corp",
      "allianceId": 99000001,
      "allianceName": "Test Alliance",
      "shipTypeId": 23913,
      "shipName": "Nyx"
    },

    "finalBlow": {
      "corporationName": "Killer Corp"
    },

    "location": {
      "systemId": 30000142,
      "systemName": "Jita",
      "regionName": "The Forge",
      "isTriglavian": false
    },

    "attackerCount": 47,

    "links": {
      "socketkill": "https://socketkill.com/kill/127434922",
      "zkillboard": "https://zkillboard.com/kill/127434922/",
      "evekill": "https://eve-kill.net/kill/127434922",
      "esi": "https://esi.evetech.net/latest/killmails/127434922/abc123def/"
    },

    "images": {
      "ship": "https://api.socketkill.com/render/ship/23913",
      "corporation": "https://api.socketkill.com/render/corp/98000001",
      "alliance": "https://api.socketkill.com/render/alliance/99000001"
    }
  }
}
```

### Field Reference

**Envelope:**

| Field | Type | Description |
|---|---|---|
| `schema` | integer | Schema version. Currently `1`. |
| `status` | string | Stability commitment. Currently `"beta"`. |
| `broadcastedAt` | ISO 8601 string | Timestamp when this message was sent from the stream. |
| `data` | object | The killmail payload. |

**`data` object:**

| Field | Type | Description |
|---|---|---|
| `killmailId` | integer | EVE Online killmail ID. |
| `killmailTime` | ISO 8601 string | Time the kill occurred (from ESI). |
| `totalValue` | number | Total ISK value of the kill, from zKillboard's calculation. |
| `attackerCount` | integer | Number of attackers on the killmail. |

**`data.victim` object:**

| Field | Type | Description |
|---|---|---|
| `characterId` | integer\|null | EVE character ID. May be null for NPC losses. |
| `characterName` | string | Character name. For NPC losses, falls back to corporation name. |
| `corporationId` | integer\|null | EVE corporation ID. |
| `corporationName` | string | Corporation name. |
| `allianceId` | integer\|null | EVE alliance ID. May be null. |
| `allianceName` | string\|null | Alliance name. May be null. |
| `shipTypeId` | integer | EVE ship type ID. |
| `shipName` | string | Ship name. |

**`data.finalBlow` object:**

| Field | Type | Description |
|---|---|---|
| `corporationName` | string | Corporation of the attacker who landed the killing blow. |

**`data.location` object:**

| Field | Type | Description |
|---|---|---|
| `systemId` | integer | Solar system ID. |
| `systemName` | string | Solar system name. |
| `regionName` | string | Region name. `"K-Space"` for systems without standard region data. |
| `isTriglavian` | boolean | `true` if the system is in Pochven. |

**`data.links` object:**

Pre-constructed URLs for common destinations. Consumers may use these directly or construct their own.

| Field | Description |
|---|---|
| `socketkill` | Socket.Kill detail page for this killmail. |
| `zkillboard` | zKillboard detail page. |
| `evekill` | EVE-Kill detail page. |
| `esi` | Raw ESI killmail endpoint (requires no authentication for public killmails). |

**`data.images` object:**

Image URLs served from Socket.Kill's edge image proxy (cached on Cloudflare's CDN).

| Field | Description |
|---|---|
| `ship` | Ship render image. |
| `corporation` | Corporation logo. |
| `alliance` | Alliance logo. May resolve to a default if the victim has no alliance. |


---

## Service Status

Real-time service status is available at:

```
https://stream.socketkill.com/stats
```

Returns JSON with current connection counts, broadcast totals, and uptime since the last service restart. Useful for health checks and debugging integration issues.

```bash
curl https://stream.socketkill.com/stats
```

---

## Beta Disclosure

The Socket.Kill public stream is currently in beta. This is an honest disclosure of what that means.

**Schema may evolve.** Field additions and non-breaking refinements may occur during beta. Breaking changes will be communicated via a deprecation period; the new schema will be made available at `/v2/` or similar before `/v1/` is retired.

**Service is best-effort.** No SLA. Outages may occur — Cloudflare infrastructure issues, Socket.Kill backend restarts, or operational maintenance. The service runs on a single-developer solo project; do not build mission-critical systems on top of this without fallback logic (R2Z2 polling is a sensible fallback).

**Rate limiting may be adjusted.** Currently there is no per-IP connection limit. This may change if abuse patterns emerge. If you operate a tool that opens many connections (e.g., load testing), please coordinate via the contact information below.

**Sustainability of free access is under active evaluation.** The architecture (Cloudflare Durable Objects with hibernation) is structurally cost-efficient and remains free at current scale. Should usage patterns or Cloudflare pricing change in ways that affect this, the operator reserves the right to introduce reasonable measures (rate limits, optional authentication for high-volume consumers) to keep the service viable for the broader community. No paywall is currently planned or will ever be planned.

**Beta will graduate to stable** once these commitments are firm. Iterations will occur to expand and refine the current setup, conditional on stable operation. The `status` field in each message will change to `"stable"` at that point.

---

## Relationship To Other Services

**zKillboard.** Socket.Kill consumes zKillboard's R2Z2 feed as its source of killmail data. We are grateful for zKillboard's continued operation of this infrastructure. The public stream is an additive layer providing a different delivery model — not a replacement or competitor.

**EVE-Kill.** Included in the `links.evekill` field as part of an inclusive ecosystem stance. Socket.Kill takes no position on which killboard consumers should use; the schema provides all three.

**ESI.** The `links.esi` field provides a direct link to CCP's official ESI killmail endpoint. Consumers requiring authoritative data verification can fetch from ESI using the link provided.

---

## Implementation Notes

**No authentication.** The stream is fully public. Anyone can connect.

**One-way data flow.** The stream broadcasts kills. Consumers do not send messages to the stream. Any messages sent from the client are silently discarded.

**Browser-standard WebSocket.** The protocol is plain WebSocket (RFC 6455), not Socket.io or any custom framing. Any standards-compliant WebSocket client in any language can consume the stream.

**Permessage-deflate compression** is supported by Cloudflare's WebSocket implementation and will be negotiated automatically if your client supports it.

**Message ordering.** Messages are delivered in the order Socket.Kill's backend processes them, which is generally the order zKillboard's R2Z2 feed makes them available. Order is not strictly guaranteed across reconnections.

---


## Contact & Issues

Socket.Kill is operated by **Dexomus Viliana** (EVE in-game) / @ScottishDex on GitHub.

- **Website:** [https://socketkill.com](https://socketkill.com)
- **GitHub Sponsors:** [Support Socket.Kill](https://github.com/sponsors/ScotDex)
- **Bug reports & schema feedback:** open an issue on the [Socket.Kill GitHub repository](https://github.com/ScotDex/socketkill-v2)

Keeping in mind this is a test whether the concept is sustainable or useful to the community, if its not useful or interesting please let me know.

---

## License & Attribution

The Socket.Kill public stream is provided free for any use. Attribution is appreciated but not required. Isk is the main form of appreciation i suppose

If you build a tool on top of this stream, "Powered by Socket.Kill" credit is welcome but not mandatory.

EVE Online and the EVE logo are the registered trademarks of CCP hf. All rights are reserved worldwide. CCP hf. has granted permission to Socket.Kill to use EVE Online and all associated logos and designs for promotional and information purposes on its website, but does not endorse, and is not in any way affiliated with, Socket.Kill.
