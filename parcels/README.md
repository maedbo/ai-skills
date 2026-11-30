# parcels

A Claude skill that reads your Gmail inbox and tells you which relay points to visit, with which pickup codes, before which deadline.

![Before: 12 pickup emails. After: one card per relay point.](example.png)

## Why

Around Christmas, pickup emails pile up: Mondial Relay, Chronopost Pickup, Colissimo, Vinted. Every carrier formats them differently, the pickup code sits somewhere new each time, and some arrive as forwards because the parcel is under someone else's name.

Type `parcels` and you get one card per relay point, grouped by receiver, with codes and deadlines on top. Incidents that aren't pickups (incomplete address, presence required) get their own "action needed" card.

## How it decides what's still to collect

Only emails still in the inbox count. Archive the email once you've picked the parcel up, and it drops off the next refresh. There's no tracker to maintain.

## Setup

1. Copy `config.example.md` to `config.md` and add your receivers and usual relay points.
2. Install the folder as a skill:
   - Claude Code: copy `parcels/` to `~/.claude/skills/`.
   - Claude app: upload the folder as a skill.
3. Make sure the Gmail connector is enabled. The skill is read-only: it never archives, labels or replies.

## Limits

- Tuned for French carriers and French email wording. Other carriers work if their emails state a code and a deadline, but expect misses.
- Rendering uses Claude's inline visual widget. Where that isn't available, ask for a table instead.
- Archive-as-status works because one person archives. In a shared inbox, the signal gets noisy.
