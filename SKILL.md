---
name: kenjo
version: "1.0.0"
description: "Log and manage attendance entries in Kenjo from the command line. One entry per (user, date) with automatic § 4 ArbZG break insertion (>6h→30min, >9h→45min). Designed to be driven by a Claude Code agent."
argument-hint: 'log attendance 9-17:30 today, check Kenjo entries for May'
allowed-tools: Bash, Read
author: dazz
license: MIT
user-invocable: true
---

# Kenjo Attendance Skill

You have access to `kenjo` — a CLI wrapper for the Kenjo attendance API.
Use it to log, view, and update daily attendance entries on behalf of the user.

## Setup

On first use: check whether `config` exists in the same directory as the
`kenjo` script. If not, ask the user to run `kenjo auth <token>` — they need
to copy a bearer token from their browser (DevTools on app.kenjo.io, any
request to api.kenjo.io, `Authorization` header value without `Bearer `).
Tokens are valid for ~48 hours, so this step repeats roughly every other day.

## Commands

```bash
# Save / refresh token (validates against the API before writing)
./scripts/kenjo auth <jwt-token>

# Show token validity + expiry
./scripts/kenjo status

# List attendance categories (Home-Office, Office, etc.)
./scripts/kenjo categories

# Show the entry (or null) for a date
./scripts/kenjo list --date YYYY-MM-DD

# Create or update the entry for a date (Kenjo allows one entry per day)
./scripts/kenjo log <start HH:MM> <end HH:MM> --date YYYY-MM-DD \
    [--category NAME] [--no-break]
```

All commands except `auth` and `help` return JSON. Always check `"status"`:
`"ok"` or `"error"`.

## One entry per day

Kenjo allows exactly one attendance entry per (user, date). `log` finds the
existing entry and `PUT`s it if present, otherwise `POST`s a new one. The
result JSON contains `"action": "created"` or `"action": "updated"` — surface
this to the user so they know whether they overwrote something.

## § 4 ArbZG breaks

`log` adds the legally required break automatically:
- shift > 6 h → 30 min break inserted mid-shift
- shift > 9 h → 45 min break inserted mid-shift

The result includes `"break": { "minutes": N, "auto": true, "reason": "..." }`.
When `auto` is true, **explicitly tell the user** that you inserted the
break and why — e.g. "Ich habe 30 Min Pause automatisch eingefügt (§ 4 ArbZG,
Schicht > 6 h). Übergehen mit `--no-break`."

Pass `--no-break` only if the user explicitly asks for it.

## Categories

If the user names a category (e.g. "Home-Office"): pass `--category Home-Office`
to `log` — the script resolves the name to an ID. Names are case-insensitive
but must match exactly otherwise. Run `categories` first if you're unsure
what's available.

## Locked / approved entries

If `list` returns `"locked": true` or `"approved": true`, the entry cannot
be modified. Tell the user and do not attempt `log` on that date.

## Single-day workflow

1. `list --date DATE` — see whether an entry already exists.
2. If the user names a category and you don't know the ID: `categories`.
3. `log <start> <end> --date DATE [--category NAME]`.
4. Confirm to the user: action (created/updated), start/end, net minutes,
   and the break reason if `break.auto` is true.

## Multi-day workflow (e.g. a screenshot of a week)

1. For each day the user wants booked: `list --date DATE` to check current state.
2. Skip days that are already booked with the same times (idempotent).
3. Run `log` per day.
4. Summarize at the end: which dates booked, totals, any auto-breaks inserted.

## Rules

- Always pass `--date` explicitly — never default to today.
- Never guess start/end times — ask the user.
- On `status: "error"` with a token hint, ask the user for a fresh token.
- Cache `categories` output within the session — don't re-fetch repeatedly.
