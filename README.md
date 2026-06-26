# kenjo — Claude Code Skill

CLI wrapper for logging attendance in [Kenjo](https://www.kenjo.io/) from
the command line. No AI logic in the script — the agent decides what to
book, the script handles HTTP.

## What it does

- Log / update daily attendance (one entry per day)
- Auto-inserts § 4 ArbZG breaks (30 min > 6 h, 45 min > 9 h)
- List the entry for a given day
- List attendance categories
- Show token status

## Requirements

- `curl`, `jq`
- A signed-in Kenjo browser session (to copy a bearer token from DevTools)

## Installation

```bash
git clone <this-repo> skills/kenjo
chmod +x skills/kenjo/scripts/kenjo
skills/kenjo/scripts/kenjo auth <token>
```

## Bearer token & user ID

Kenjo has no API keys or PATs — you copy the JWT bearer token from your
running browser session.

1. Log in to **https://app.kenjo.io** in your browser.
2. Open **DevTools** (`F12` or right-click → "Inspect") → tab **Network**.
3. Click something in the Kenjo UI (e.g. open the Attendance tab, or just
   reload) to generate requests to `api.kenjo.io`.
4. In the Network tab, filter by `api.kenjo.io` and pick any request.
5. Under **Headers → Request Headers**, find the line
   `authorization: Bearer eyJ...`.
6. Copy the value **without** the leading `Bearer ` — i.e. only `eyJ...`.
7. Save it:
   ```bash
   ./scripts/kenjo auth eyJhbGci...
   ```
   `auth` validates the token against the API before writing
   `scripts/config`. Reject = bad token, no config change.

**You do not need to fetch the user ID separately.** `auth` decodes the
JWT's `sub` claim and stores it as `OWNER_ID` next to the token. Run
`./scripts/kenjo status` to see the stored user ID and the token's
remaining lifetime.

**Renew** every ~48 h: repeat the steps above. `status` warns near
expiry, every API command fails with a `Token expired` hint if you wait
too long.

## CLI usage

```bash
./scripts/kenjo auth eyJhbGci...
./scripts/kenjo status
./scripts/kenjo categories
./scripts/kenjo list --date 2026-06-08
./scripts/kenjo log 09:00 17:30 --date 2026-06-08
./scripts/kenjo log 09:00 17:30 --date 2026-06-08 --category Home-Office
./scripts/kenjo log 09:00 14:00 --date 2026-06-08 --no-break
```

All commands except `auth` and `help` output JSON with `"status": "ok"` or
`"error"`. Exit code `0` for success, `1` for error.

## Config

Stored next to the script at `scripts/config` (mode 600, gitignored):

```
TOKEN=eyJhbGci...
OWNER_ID=...
```

To refresh the token, just rerun `kenjo auth <new-token>`. Old configs at
`~/.config/kenjo/config` are auto-migrated on first run.

## Agent workflow

See `SKILL.md`. Typical prompt:

> "Buch mir heute von 9 bis 17:30 Home-Office in Kenjo."

The agent will check for an existing entry, resolve the category, insert
the legal break, and confirm what was booked.
