# Kenjo API — Attendance Reference

Base URL: `https://api.kenjo.io`

Kenjo does not publish an official API. These endpoints are reverse-engineered
from the browser session at `app.kenjo.io` — they may change without warning.

## Auth headers (all requests)

```
authorization: Bearer <JWT_TOKEN>
accept: application/json, text/plain, */*
content-type: application/json
origin: https://app.kenjo.io
referer: https://app.kenjo.io/
```

Tokens are JWTs with `sub` = ownerId and `exp` = expiry. Lifetime ~48 hours.

## Endpoints used

| Path                                                              | Method | Purpose                                |
|-------------------------------------------------------------------|--------|----------------------------------------|
| `/controller/user-attendance/limits-config/{ownerId}/{iso8601}`   | GET    | Categories + read-only token validation |
| `/user-attendance-db/find`                                        | POST   | Find entry for `(ownerId, date)`        |
| `/user-attendance-db`                                             | POST   | Create entry                            |
| `/user-attendance-db/{id}`                                        | PUT    | Update entry                            |

## Date / time representation

- `date` in API bodies: UTC midnight ISO 8601, e.g. `2026-06-08T00:00:00.000Z`
- `startTime`, `endTime`: integer minutes since midnight (e.g. `09:00` → `540`)
- `breakTime`: integer minutes (sum of all breaks)
- `breaks`: array of `{ start, end, autoDeducted, suggestedBreak, triggeredAfter }`

## POST /user-attendance-db (create)

```json
{
  "_userId": "<ownerId>",
  "ownerId": "<ownerId>",
  "date": "2026-06-08T00:00:00.000Z",
  "startTime": 540,
  "endTime": 1050,
  "breakTime": 30,
  "paidBreakTime": 0,
  "breaks": [{"start": 765, "end": 795, "autoDeducted": false, "suggestedBreak": 0, "triggeredAfter": 0}],
  "_changesTracking": [],
  "_deleted": false,
  "_approved": false,
  "interface": "attendance-tab",
  "attendanceCategoryId": "<optional>"
}
```

## PUT /user-attendance-db/{id} (update)

Same shape, but **without** `_userId`, `_changesTracking`, `_deleted`,
`_approved` — plus the `beforeAutoCreated` / `afterAutoCreated` flags:

```json
{
  "date": "2026-06-08T00:00:00.000Z",
  "startTime": 540,
  "endTime": 1050,
  "breakTime": 30,
  "paidBreakTime": 0,
  "beforeAutoCreated": false,
  "afterAutoCreated": false,
  "ownerId": "<ownerId>",
  "breaks": [...],
  "interface": "attendance-tab",
  "attendanceCategoryId": "<optional>"
}
```

## POST /user-attendance-db/find

```json
{ "ownerId": "<ownerId>", "date": "2026-06-08T00:00:00.000Z", "_deleted": false }
```

Returns one of: a single object, an array, or empty. The script normalises
all three shapes to "one entry or null".

## Locked / approved

Server-side approval marks the entry as `_approved: true` — further PUTs are
rejected (or silently ignored). The `list` command surfaces this so the agent
can refuse to modify.
