# claude-skills

A couple of skills for running long, unattended Claude Code campaigns — the kind of work that
needs to survive a 5-hour session cap, a reboot, or you just closing your laptop.

## Install

```bash
npx skills add lee-fuhr/claude-skills/keepalive
npx skills add lee-fuhr/claude-skills/weekend-burn
```

## What's here

- **`keepalive`** — the resilience mechanism. Stand up a self-relaying overnight worker: a stateless
  loop that survives session death and rate-limit caps by launching a fresh `claude -p` every ~15
  minutes instead of trying to resume a dead session. Owns the gates, the liveness check, dual-account
  failover, and the on-disk tasklist standard (`queue.md` + `done.md`) every campaign built on it uses.

- **`weekend-burn`** — a thin, opinionated layer on top of `keepalive` for a *recurring* cadence
  instead of a one-off run: fire automatically inside a repeating window (e.g. every weekend) and
  burn a weekly quota down with enough discipline to finish real things, not a pile of half-touched
  projects. Depends on `keepalive` for the actual mechanism — install both.

Read each skill's `SKILL.md` for the full detail; both are self-contained.
