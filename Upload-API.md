# Upload API

This page documents the two HTTP endpoints an external application needs to push telemetry data into RedBox Telemetry:

- [`POST /api/token`](#authentication--apitoken) — obtain or rotate a bearer token
- [`/api/upload`](#uploading-data--apiupload) — push one or many telemetry records

---

## Overview

A typical integration looks like this:

```
1. POST /api/token                        →  <token>
2. GET  /api/upload?servertime=1   (opt)  →  <server_time_ms>
3. POST /api/upload  (session start)      →  OK!
4. POST /api/upload  (data points)        →  OK!   ← repeated as data arrives
```

Rules to know up front:

- **One token per user.** Calling `/api/token` again generates a **new** token and immediately invalidates the previous one. Two app instances sharing the same user credentials will kick each other out.
- **`session`, `time`, `timeend` are millisecond timestamps** (Unix epoch, ms). The UI formats `session` as a date, so it must be a valid ms epoch value.
- **Every session should begin with a "session start" record** that carries `profileName`. Data-point records without a preceding session start are still accepted, but the session will have no profile and no "new session" notification will fire.
- **The `id` field affects unit conversion.** See [Notes on the `id` field](#notes-on-the-id-field).
- **If Redis is enabled (default in Docker), `OK!` means "queued", not "stored".** The upload is pushed to a Redis Stream and returned immediately; the actual DB write happens asynchronously in the worker. Any downstream failure will not be visible to the client.

---

## Authentication — `POST /api/token`

### Request

| Property | Value |
|---|---|
| Method | `POST` (plus `OPTIONS` for CORS preflight) |
| Path | `/api/token` |
| Content-Type | `application/x-www-form-urlencoded` or `multipart/form-data` |
| Auth | **none** — credentials go in the body |

**Body fields:**

| Field | Required | Description |
|---|---|---|
| `user` | **yes** | Login |
| `pass` | **yes** | Password |
| `lang` | no | Language for error messages: `en`, `ru`, `es`, `de`. Default `en`. |

### Success response

- HTTP `200`
- Body: **the plain-text token** (64 hex characters). No JSON wrapper, no quotes.

This is the value you put in the `Authorization: Bearer …` header on every upload request.

### Error responses

| Status | Body (translated) | Cause |
|---|---|---|
| `400` | `No data provided` | Empty POST body |
| `400` | `Username and password are required` | `user` or `pass` empty |
| `401` | `Wrong login or password!` | Wrong credentials |
| `403` | `User disabled` | Account disabled by admin |
| `403` | `Blocked by 5 minutes` | 5 consecutive failed logins within 5 minutes |
| `423` | `Server under maintenance` | Maintenance mode is on |
| `405` | `Method not allowed` | Not `POST` / `OPTIONS` |
| `500` | `Something went wrong. Try again.` | Server-side error generating the token |

> Every failed attempt increments a login-attempt counter. After **5 failures within 5 minutes** the user is blocked for **5 minutes**. A successful `/api/token` resets the counter.

### Renewal

Call the **same endpoint again**. The server:

1. Deletes the previous token.
2. Generates and stores a new one.
3. Returns it in the body.

> The old token stops working **immediately**. Any other client still using it will get `403 Access denied` on its next upload.

### Example

```bash
TOKEN=$(curl -sS -X POST "https://your.site/api/token" \
  -d "user=myuser" \
  -d "pass=mypassword")

echo "$TOKEN"
# 7c9a8f6b1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f89
```

---

## Uploading data — `/api/upload`

### Endpoint

| Property | Value |
|---|---|
| Method | `GET`, `POST`, `OPTIONS` |
| Path | `/api/upload` (legacy alias: `/upload`) |
| Auth | `Authorization: Bearer <token>` |
| CORS | `Access-Control-Allow-Origin: *` |
| CORS headers | `X-Requested-With, Authorization, Content-Type` |

### Authentication

Pass the token obtained from `/api/token`:

```
Authorization: Bearer <token>
```

No `user` / `pass` in upload requests — the token alone identifies the user.

If the token is missing, malformed, was rotated, or the user is disabled → `403 Access denied`.

### Two payload formats

The server picks the format by `Content-Type`:

| `Content-Type` | Format | Records per request |
|---|---|---|
| `application/json` | **Bulk** — JSON array of records | 1 – 100 |
| `application/x-www-form-urlencoded` / `multipart/form-data` | **Single** — one record as form fields | exactly 1 |

> A `GET /api/upload?…` with query-string parameters also counts as **single**.

### Record types

The server accepts two kinds of records: **session start** and **data point**.

#### Session start

Sent when a session begins. Marks the session as started, sets its profile name and type, and (optionally) fires the user's Telegram "new session" notification.

| Field | Required | Type | Description |
|---|---|---|---|
| `session` | **yes** | int (ms timestamp) | Session identifier. Typically the first sample's `time`. Must be a valid ms epoch. |
| `time` | **yes** | int (ms timestamp) | Session start time. |
| `id` | **yes** | string, ≤ 32 chars | Session type. Recommended values: `"RedManage"`, `"TorqueLog"`. Affects unit conversion — see [notes](#notes-on-the-id-field). |
| `profileName` | **yes** | string, ≤ 128 chars | Profile name. Any record containing `profileName` is treated as a session start. |
| `lang` | no | string | Language for the Telegram message. |

> Session start is **idempotent**: re-sending it for the same `session` does not create a duplicate; `profileName` and `id` are updated and `timeend` becomes `max(old, new)`.

#### Data point

A single telemetry sample for an existing (or auto-created) session.

| Field | Required | Type | Description |
|---|---|---|---|
| `session` | **yes** | int | Session identifier. Must match a session start **or** the server will auto-create a session with the default profile `Not Specified`. |
| `time` | **yes** | int (ms) | Timestamp of this sample. Must be unique per user — see [note](#note-on-time-uniqueness). |
| `id` | no | string | Session type. Only used if the session is being auto-created. Recommended to always send. See [notes](#notes-on-the-id-field). |
| `k…` | **yes** (≥ 1) | number or `"Infinity"` | PID key/value pairs. Keys start with `k` followed by 1–15 hex digits (e.g. `k5`, `kc`, `kff1001`). See [Appendix](#appendix-common-pid-keys). |

#### Note on `time` uniqueness

The `logs` table is declared `PRIMARY KEY (user_id, time)`. **Two data points from the same user cannot share the same `time`** — even across sessions. The second one is **silently dropped** (`INSERT IGNORE`). In practice sessions don't overlap in time, so this rarely matters — but if your app batches aggressively, make sure timestamps are strictly increasing.

### Bulk JSON

`Content-Type: application/json`. Body = array of records (max 100).

```bash
curl -sS -X POST "https://your.site/api/upload" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '[
    {"session":1720767600011,"time":1720767600011,"id":"RedManage","profileName":"My car"},
    {"session":1720767600011,"time":1720767601000,"id":"RedManage","k5":87.3,"kc":24.5,"kd":60},
    {"session":1720767600011,"time":1720767602000,"id":"RedManage","k5":87.6,"kc":25.0,"kd":63}
  ]'
```

- Records may be mixed — session starts and data points in one array.
- Order is not important: the server processes all session starts **after** all data points.
- **The whole batch runs in one DB transaction.** If any single record triggers a DB error, the entire batch is rolled back. Keep batches small enough to keep failure scope tight.
- Limit: **100 records per request**. More → `400 Too many records`.

### Single form (`POST`)

`Content-Type: application/x-www-form-urlencoded`. Fields are the record fields.

Data point:

```bash
curl -sS -X POST "https://your.site/api/upload" \
  -H "Authorization: Bearer $TOKEN" \
  -d "session=1720767600011" \
  -d "time=1720767603000" \
  -d "id=RedManage" \
  -d "k5=88.0" \
  -d "kc=26.0" \
  -d "kd=65"
```

Session start:

```bash
curl -sS -X POST "https://your.site/api/upload" \
  -H "Authorization: Bearer $TOKEN" \
  -d "session=1720767600011" \
  -d "time=1720767600011" \
  -d "id=RedManage" \
  -d "profileName=My car"
```

Each single request is its own transaction.

### Single query (`GET`)

Same as single form, but fields go in the query string:

```bash
curl -sS "https://your.site/api/upload?session=1720767600011&time=1720767604000&id=RedManage&k5=88.2&kc=26.1&kd=67" \
  -H "Authorization: Bearer $TOKEN"
```

> `GET` with many PIDs will hit URL-length limits fast. Prefer `POST` or bulk JSON.

### Response codes

| Status | Body | Meaning |
|---|---|---|
| `200` | `OK!` | Accepted (queued or processed — see [async note](#async-processing)) |
| `400` | `Invalid JSON` | `Content-Type: application/json` but body didn't parse as a non-empty array |
| `400` | `Too many records` | Bulk request with > 100 records |
| `403` | `Access denied` | Token missing, invalid, rotated, or user disabled |
| `423` | `Server under maintenance` | Maintenance mode is on |
| `429` | `Too many requests` | Upload rate limit exceeded |
| `503` | `Server overloaded` | Server load average above configured threshold |
| `507` | `Session limit reached` | User has hit their session quota |
| `405` | `Method not allowed` | Not `GET`, `POST`, or `OPTIONS` |

On success the response body is literally `OK!` — the exclamation mark included.

### Rate limits

Per-user upload rate limit. Default **100 requests per second**, configurable via `$max_upload_requests_per_second` in `src/creds.php`.

- The counter is stored in Redis under `rate_limit_<username>` and has a **1-second TTL**.
- It counts **requests**, not records. A bulk request with 100 records counts as 1.
- Exceeding the limit returns `429` with `Too many requests`.

> The rate limit is enforced **before** the payload is validated. Hammering the endpoint with malformed JSON still consumes rate-limit budget.

### Session quota

Every user has a session quota (`users.s` in the DB). `-1` means unlimited.

- If `session_count >= limit` → `507 Session limit reached`.
- The count is **cached for 60 seconds** in Redis (`session_count_<user_id>`). Brief overshoot after the last cached refresh is possible — don't rely on the server rejecting the very first record after crossing the limit.

### Session start trigger

A record is treated as a session start when **either**:

- It contains a `profileName` key, **or**
- It contains any key beginning with `profile` (e.g. `profileFoo`).

Session starts must include `session`, `time`, `id`, and `profileName` — otherwise the record is silently skipped.

The **first** time a session start sets a non-`Not Specified` `profileName` for a session, the server:

- Updates `sessions.profileName`, `sessions.ip`, and `sessions.timeend = max(old, now_ms)`.
- Sets a short-lived Redis flag used by the web UI to show a "new session" badge.
- If the user has Telegram configured, queues a notification message with the IP, profile name, and — if the start is delayed by more than 30 s — the session's original start time.

### Value handling

Values sent under a `k…` key are stored in a JSON column. Accepted types:

| Sent value | Stored as |
|---|---|
| number | number |
| numeric string | number |
| `"Infinity"` | `-1` |
| non-numeric string | stored as-is in the JSON, but most UI pages coerce to float and display `0` |

> Zero is a **valid** value and is stored (`k2124 = 0` = gear neutral, `k21fa = 0` = no rollback, etc.). Don't omit zero values thinking they're "no data" — that's what `"Infinity"` / missing keys are for.

### Clock sync (`servertime`)

Send `servertime` (any value) as a query or body parameter to get the server's current epoch time in **milliseconds**, as a plain number:

```bash
curl -sS "https://your.site/api/upload?servertime=1" \
  -H "Authorization: Bearer $TOKEN"
# 1720767612345
```

Use this to keep the app clock in sync with the server before sending `time`/`session` fields. The `servertime` request is excluded from quota and rate-limit checks but **is** authenticated.

### Async processing

In Docker deployments (Redis enabled by default):

1. `ul.php` authenticates, validates the payload, and pushes it to the `telemetry:uploads` Redis Stream.
2. The endpoint returns `OK!` immediately.
3. One or more `worker.php` processes consume the stream and write to MariaDB.

In this mode the client **cannot observe DB-level failures** — records that break the DB are sent to a dead-letter stream on the server side, and the upload endpoint still returned `OK!`. If you need end-to-end confirmation, query your own data after upload or check the admin Redis dashboard at `/admin/redis`.

When Redis is disabled, the endpoint processes the payload inline and DB errors surface as a `500` response.

---

## Notes on the `id` field

The `id` field (stored as `sessions.id`) is used at render time to decide which unit conversions to apply. The relevant logic (from `src/helpers.php`):

| Conversion setting (user) | `id == "RedManage"` | `id != "RedManage"` |
|---|---|---|
| Pressure: `Psi to Bar` | unchanged | `÷ 14.504` |
| Pressure: `Bar to Psi` | `× 14.504` | `× 14.504` |
| Temperature: `C → F` | `× 9/5 + 32` | `× 9/5 + 32` |
| Temperature: `F → C` | unchanged | `(x − 32) × 5/9` |
| Speed: `km → miles` | `× 0.621371` | `× 0.621371` |
| Speed: `miles → km` | unchanged | `× 1.609344` |

**Rule of thumb:**

- If your device sends raw, un-converted values → use `id = "TorqueLog"` (or any string other than `"RedManage"`).
- If your device has **already applied** the user's conversion settings → use `id = "RedManage"`.

Use the same `id` value in both session start and data points to keep behavior consistent across the session.

---

## Complete working example

End-to-end shell script showing a session start plus two data points, then verifying that the session exists:

```bash
HOST="https://your.site"
USER="myuser"
PASS="mypassword"

# 1. Get token
TOKEN=$(curl -sS -X POST "$HOST/api/token" \
  -d "user=$USER" -d "pass=$PASS")
echo "token = $TOKEN"

# 2. (optional) clock sync
SERVER_MS=$(curl -sS "$HOST/api/upload?servertime=1" \
  -H "Authorization: Bearer $TOKEN")
echo "server time = $SERVER_MS ms"

# 3. Session start
SESSION_ID="$SERVER_MS"
curl -sS -X POST "$HOST/api/upload" \
  -H "Authorization: Bearer $TOKEN" \
  -d "session=$SESSION_ID" \
  -d "time=$SERVER_MS" \
  -d "id=RedManage" \
  -d "profileName=My car"

# 4. Data points — one per second
for i in 1 2 3 4 5; do
  T=$((SERVER_MS + i * 1000))
  curl -sS -X POST "$HOST/api/upload" \
    -H "Authorization: Bearer $TOKEN" \
    -d "session=$SESSION_ID" \
    -d "time=$T" \
    -d "id=RedManage" \
    -d "k5=87.3" \
    -d "kc=$((2500 + i * 50))" \
    -d "kd=$((60 + i))" \
    -d "kff1005=37.6176" \
    -d "kff1006=55.7558"
done

# 5. Bulk upload of three more points in a single request
curl -sS -X POST "$HOST/api/upload" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "[
    {\"session\":$SESSION_ID,\"time\":$((SERVER_MS + 6000)),\"id\":\"RedManage\",\"k5\":87.4,\"kc\":2600,\"kd\":66},
    {\"session\":$SESSION_ID,\"time\":$((SERVER_MS + 7000)),\"id\":\"RedManage\",\"k5\":87.5,\"kc\":2650,\"kd\":67},
    {\"session\":$SESSION_ID,\"time\":$((SERVER_MS + 8000)),\"id\":\"RedManage\",\"k5\":87.6,\"kc\":2700,\"kd\":68}
  ]"

# 6. Verify (open in browser or via /api/stream)
echo "Open: $HOST/?id=$SESSION_ID"
```

---

## Error reference

Consolidated lookup for debugging upload failures:

| Symptom | Likely cause |
|---|---|
| `403 Access denied` on every request | Token rotated by another client; re-fetch via `/api/token` |
| `403 Access denied` right after token issue | Token contains stray whitespace; the server does not trim it beyond `Bearer ` removal |
| `400 Invalid JSON` | Body is not a valid non-empty JSON array |
| `400 Too many records` | Bulk array length > 100 |
| `429 Too many requests` | > 100 requests / second / user |
| `507 Session limit reached` | User quota exhausted — check the admin panel |
| `503 Server overloaded` | `sys_getloadavg()[1]` above `$max_load_avg` |
| `423 Server under maintenance` | `_maintenance` flag file exists |
| `200 OK!` but data missing | Async worker didn't run, or `time` collided with an existing record; see `/admin/redis` for DLQ |
| Session shows `Not Specified` profile | Session start was never sent or was missing `profileName` |

---

## Appendix: common PID keys

The server does not require a specific set of PID keys — any `k…` value is stored, and unknown keys are auto-registered in the `pids` table with `populated=1, stream=1, favorite=0`. However, the default UI ships with a curated set. Common keys you're likely to send:

| Key | Description | Unit |
|---|---|---|
| `k5` | Engine coolant temperature | °C |
| `k5c` | Engine oil temperature | °C |
| `kf` | Intake air temperature | °C |
| `k46` | Ambient air temperature | °C |
| `kb4` | Transmission temperature | °C |
| `k78` | EGT | °C |
| `kd` | Vehicle speed (OBD) | km/h |
| `kc` | Engine RPM × 100 | rpm |
| `kb` | Intake manifold pressure | kPa |
| `kff1202` | Boost | Bar |
| `k2119` | Fuel pressure | Bar |
| `k2111` | Engine oil pressure | Bar |
| `k10` | Mass air flow | g/sec |
| `k11` | Throttle position | % |
| `ke` | Ignition advance | ° |
| `k2112` | Injection time | ms |
| `k2100` | Injector duty | % |
| `k2113` | Idle air control | % |
| `k2120` | Boost solenoid duty | % |
| `k2122` | Fan status | % |
| `k2124` | Gear | — |
| `k21cc` | Air/fuel ratio | — |
| `k21fa` | Rollback code (bitfield) | ⚠ |
| `k1f` | Engine run time | s |
| `k2118` | Motor hours | h |
| `kff1238` | OBD adapter voltage | V |
| `kff1001` | GPS speed | km/h |
| `kff1005` | GPS longitude | ° |
| `kff1006` | GPS latitude | ° |
| `kff1007` | GPS bearing | ° |

> Custom keys with a `k` prefix are accepted and stored. Only hex characters (`0-9`, `a-f`) are allowed in the suffix, and total length including the `k` is limited to 16 characters.