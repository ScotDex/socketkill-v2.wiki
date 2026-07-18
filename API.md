# Socket.Kill Public API

**Version 2.0.0** · Base URL: `https://api.socketkill.com`

Originally an image proxy providing socketkill.com with local image caching, since
made public. As of July 2026 the proxy has been retired: image endpoints are now
**edge redirects** to EVE's official image server (`images.evetech.net`). Existing
integrations continue to work unchanged — responses are `301` redirects, which every
browser and HTTP client follows automatically.

Free to use for personal and third-party projects. If you integrate this API into
your tool or application, a credit link back to [socketkill.com](https://socketkill.com)
is appreciated.

**WebSocket access:** the live killmail stream powering the front end is publicly
accessible via WebSocket for those who would like to use it — currently whitelist
based, purely for the fact I like having money in my bank account. Get in touch.

---

## Image Endpoints

All image endpoints return **`301 Moved Permanently`** to the corresponding
`images.evetech.net` URL. The optional `?size=` query parameter is passed through —
valid values are powers of two from `32` to `1024`. Omitted, the image server
returns its default size.

### `GET /render/ship/{typeId}`

Ship render for the given type ID.

| Parameter | In | Type | Example |
|---|---|---|---|
| `typeId` | path | integer | `603` |
| `size` | query | integer (optional) | `256` |

Redirects to `https://images.evetech.net/types/{typeId}/render`

### `GET /render/corp/{corpId}`

Corporation logo.

| Parameter | In | Type | Example |
|---|---|---|---|
| `corpId` | path | integer | `98388312` |
| `size` | query | integer (optional) | `64` |

Redirects to `https://images.evetech.net/corporations/{corpId}/logo`

### `GET /render/alliance/{allianceId}`

Alliance logo. (ID `1` returns the default logo.)

| Parameter | In | Type | Example |
|---|---|---|---|
| `allianceId` | path | integer | `99003581` |
| `size` | query | integer (optional) | `64` |

Redirects to `https://images.evetech.net/alliances/{allianceId}/logo`

### `GET /render/market/{typeId}`

Inventory item icon (modules, ores, ammunition, etc.).

| Parameter | In | Type | Example |
|---|---|---|---|
| `typeId` | path | integer | `34` |
| `size` | query | integer (optional) | `64` |

Redirects to `https://images.evetech.net/types/{typeId}/icon`

Unknown paths and missing IDs return `404`.

---

## Retired Endpoints

### `GET /random` — discontinued (July 2026)

Previously returned a random EVE photography image by
[@RixxJavix](https://twitter.com/RixxJavix). Retired with the proxy server.