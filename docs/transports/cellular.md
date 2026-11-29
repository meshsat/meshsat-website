---
description: "SMS in both directions, working on hardware on both kits."
---

# Cellular

<ChannelStatus channel="cellular">SMS in both directions, working on hardware on both kits.</ChannelStatus>

SMS and data over a USB cellular modem: Huawei E220, SIM7600, Quectel EC25 and similar sticks.

## Why SMS and not just data

SMS survives conditions data does not. A single bar of signal that cannot hold a TCP connection
will often still carry a text. On a bearer chosen for when things have gone wrong, that matters
more than throughput.

## How the bridge talks to it

One goroutine owns the serial port exclusively and runs an I/O loop, reading unsolicited result
codes (`+CMTI` for an arriving message, `+CBM` for cell broadcast) between short read timeouts
while processing queued AT commands. Everything else in the bridge, including signal polling, the
API and outbound sends, submits through that loop rather than touching the port.

The design is deliberate: two writers on one AT modem interleave their commands and responses and
produce answers that belong to the other caller's question.

## Signal

The bridge polls signal strength and reports it as bars alongside the raw value, so a degrading
link is visible before it fails rather than after.

## Where an SMS is kept, and how it is protected

On the air an SMS is carried by your mobile operator and is not end-to-end encrypted: the
operator can read it, as with any SMS. The bridge can encrypt the content itself with AES-256-GCM
before it goes out, set per channel and per contact as a [transform](/guide/features/transforms)
with a key from the [keystore](/guide/features/security). That only helps when the other end is a
MeshSat device holding the same key; a text to an ordinary phone has to stay readable.

On the bridge, every text sent or received is stored in its own SQLite database with the phone
number, the text and the time. The words are stored readable, also for a message that went over
the air encrypted, so the SMS view can show them. The database file itself is not encrypted:
whoever has the kit's storage has the texts. Rows older than `MESHSAT_RETENTION_DAYS`, 30 by
default, are deleted daily; see [Database](/reference/database#retention).

A received text is deleted from the modem and its SIM once the bridge has read it. What your
operator keeps is in your contract with them. A bridge that is not connected to a Hub sends a text
to nobody but your operator.

## SIM and cost

Your own SIM, your own bill. The Hub does not resell SMS. If you use Twilio for outbound SMS from
the Hub rather than from a modem, those are your Twilio credentials too, added under
[Provider accounts](/hub/provider-accounts).
