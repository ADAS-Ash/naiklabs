# HA House Bible — Job to be done

> **Executive summary.** A Home Assistant setup accumulates years of automations, dashboards and
> integrations, and the reasoning behind them lives only in one person's head. When a device dies,
> an update breaks something or the SD card fails, rebuilding it means starting from memory. HA
> House Bible keeps the configuration under version control with the reasoning written down
> alongside, so the house can be understood, changed and recovered.

This JTBD lives in the hub because the `ha-house-bible` repo is empty; move it to that repo's
`docs/JTBD.md` once the configuration is committed there.

| | |
|---|---|
| **Status** | Private; repo created, configuration not yet committed |
| **Last reviewed** | 2026-12-17 |
| **PR/FAQ** | Not needed: small project |

## The job

**When** something in the smart home breaks, needs changing or the hardware dies, **I want to**
know exactly how it was set up and why, **so I can** fix or rebuild it in an evening instead of
starting from scratch.

## Who hires it

- **Primary:** the person who runs the household's Home Assistant.
- **Also:** anyone else in the house who has to live with it, or fix it, when that person is away.
- **Not for:** sharing a public Home Assistant showcase. The repo stays private.

## What they do today

| Today they… | Why it falls short |
|---|---|
| Rely on Home Assistant's own backups | Restores the state, not the reasons; useless if the backup is old or corrupt |
| Remember how it works | Config rots quietly; nobody else can fix it |
| Keep notes in a separate app | Drifts from the actual configuration |

## What "done" looks like

- **Functional:** every automation, dashboard and integration in git, with a short note on why it
  exists and what it depends on.
- **Emotional:** "If it all died tonight, I could have it back by tomorrow."
- **Signal:** a successful rebuild from the repo; changes made without breaking anything.

## Marketing kit

Private project; kept for the portfolio card.

| | |
|---|---|
| **Tagline** | The smart home, written down |
| **One-liner** | Home Assistant configuration, versioned and documented so the house can be rebuilt. |
| **Problem line** | "Your smart home works. Do you remember why?" |
