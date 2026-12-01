---
description: "MeshSat Bridge REST API reference: base URL, authentication, response formats and resource endpoints."
---

# API Reference

MeshSat Bridge exposes a REST API on port 6050 (configurable via `MESHSAT_PORT`).

## Base URL

```
http://<your-ip>:6050/api
```

## Authentication

By default the API has none: anyone who can reach port 6050 can use it, which suits a sealed kit
on its own network and nothing else. On any network you share, set a token.

Set `MESHSAT_API_TOKEN` to a long random string in the Bridge's environment and restart it.
Every request under `/api` then needs the token as a header:

```bash
curl -H "Authorization: Bearer $TOKEN" http://<your-ip>:6050/api/interfaces
```

The dashboard asks for it once and keeps a cookie. These need no token: `/health` and
`/metrics`; `GET /api/auth/status` and `POST /api/auth/login`; requests that reach the Bridge
through the Hub; and requests from the kit itself, unless you set
`MESHSAT_API_TRUST_LOOPBACK=false`, which is the right setting on a machine where other people
have accounts.

`MESHSAT_API_TOKEN_REQUIRED=true` is for a kit that goes onto other people's networks: until a
token is set the API is closed to the network instead of open, and the token cannot be cleared
again while it is on.

## Swagger

Interactive API docs: `http://<your-ip>:6050/swagger/index.html`

## Key Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/messages` | List messages |
| `POST` | `/api/messages/send` | Send a message |
| `GET` | `/api/interfaces` | List interfaces |
| `GET` | `/api/interfaces/health` | Health scores |
| `GET` | `/api/access-rules` | List access rules |
| `GET` | `/api/config/export` | Export config as YAML |
| `POST` | `/api/config/import` | Import config |
| `GET` | `/api/deliveries` | List deliveries |
| `GET` | `/api/topology` | Mesh topology |
| `GET` | `/api/iridium/modem` | Modem status |
| `GET/POST` | `/api/deadman` | Dead man's switch |
| `GET/POST` | `/api/geofences` | List or create geofences |
| `DELETE` | `/api/geofences/{id}` | Delete one geofence |
