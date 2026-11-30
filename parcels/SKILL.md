---
name: parcels
description: User says /parcels, "parcels", "refresh" on parcels, or asks what packages to pick up. Scans the Gmail inbox for relay-point and locker pickup emails and shows swipeable cards, one per pickup location.
---

# Parcels to pick up

Build a pickup list from the user's Gmail and render it as swipeable cards, one per pickup location, grouped by receiver. Read-only on Gmail: never archive, label or reply.

## 0. Config

Read `config.md` in this skill's folder. It lists the receivers (name + the email addresses that identify them) and the user's usual relay points. If it is missing, use `config.example.md` as the format, ask the user for their receivers once, and treat everything sent straight to the inbox as the user's own parcel.

## 1. Search (inbox only)

Only emails still in the inbox count. Archived = already collected.

`mcp__Gmail__search_threads` with view `THREAD_VIEW_SUMMARY`, pageSize 50:

```
in:inbox newer_than:21d (colis OR parcel OR "point relais" OR "code de retrait" OR "à retirer" OR disponible OR locker OR Pickup OR "Mondial Relay" OR Chronopost OR Colissimo OR "Relais Colis" OR InPost OR DPD OR UPS OR Vinted)
```

Ignore threads that are not about a parcel (job, finance, newsletters).

## 2. Read each parcel thread

`mcp__Gmail__get_thread` with `PLAIN_TEXT` (large outputs get saved to a file; extract with a short python script). For each parcel capture: carrier/sender, tracking number, pickup code, relay name + address, opening hours if given, deadline, receiver.

Where things live in each email type (French carriers):
- Mondial Relay: "CODE DE RETRAIT", "POINT RELAIS" or "LOCKER" + address, "RETRAIT JUSQU'AU dd/mm", tracking in subject "Votre colis NNNNNNNN".
- Chronopost / DPD Pickup: "code de retrait suivant au commerçant : NNNNNN", "Numéro de colis", "Récupérez votre colis jusqu'au …", "Détails du relais Pickup" + hours.
- "Changement de votre point Pickup": the parcel was rerouted. If several notices exist for the same tracking number, keep the most recent one (location and code can change).
- Vinted forwards with QR codes in attachments: download images with `mcp__Gmail__download_gmail_attachment` and read the fallback code under the QR. If you can't tell which parcel a code belongs to, say so on the card.
- Mondial Relay reminder emails ("Le temps file…") duplicate an existing parcel: merge, optionally tag "reminder sent".
- Colissimo / UPS home-delivery or incident emails (address incomplete, presence required) are not pickups: show them on a separate "action needed" card for the receiver, with the fix.

## 3. Receiver

Use the receivers in `config.md`:
- Emails forwarded by another receiver, where the original "To" is their address → that receiver.
- Emails sent directly to the user's own addresses → the user.

## 4. Render

Use the Visualizer (`mcp__visualize__read_me` with the interactive module first, silently), one `show_widget` call:
- Horizontal scroll-snap track, one card per location (flex 0 0 88%), dot indicator updated on scroll.
- Card header: icon, relay name, address · carrier, hours if known.
- Inside each card, one group per receiver, the user first: "<name> · n" (show "No parcels" when n = 0).
- Each row: label (carrier/sender) + pickup code (mono, 18px, weight 500) on line 1; tracking (mono, muted) + "by dd/mm" on line 2.
- Deadline today or tomorrow, or falling on a Sunday → `var(--text-danger)`.
- Flag gotchas in a muted line: different stores with similar names (see the known relays in `config.md`), rerouted parcels.
- Action-needed card last, warning icon.

## 5. Reply

One short line before the widget saying what changed versus the previous refresh (archived = picked up, new arrivals). After it, one or two sentences max: the most urgent deadline and anything needing action. No recap of the cards. Reply in the user's language.
