---
description: "Working on hardware: both kits carry a VHF APRS radio on 144.800 MHz."
---

# APRS

<ChannelStatus channel="aprs">Working on hardware: both kits carry a VHF APRS radio on 144.800 MHz.</ChannelStatus>

Automatic Packet Reporting System, over APRS-IS. Position and telemetry reporting into the
amateur radio network.

::: warning Little field exposure
Works and is tested; not much real deployment yet.
:::

## You need a licence

APRS is an amateur radio service. Transmitting on it requires an amateur licence and a callsign,
and the callsign you configure must be yours. This is a legal requirement, not a configuration
detail.

## What it carries

Positions and telemetry outbound. It is a reporting bearer rather than a conversational one: use
it to make a track visible to the wider APRS network, not as a message path you depend on.

## It is public

What goes out on APRS is meant to be seen. Every packet can be heard by any receiver in range,
stations that hear it pass it on to APRS-IS, and public websites archive and show it, under
their operators' own terms and for as long as they choose. MeshSat has no part in those servers.

It is not encrypted either. The Bridge can encrypt what it sends on a link, but amateur radio
rules commonly prohibit hiding a transmission's content, and on a frequency inside an amateur
allocation (the European 144.800 MHz is one) the Bridge logs a warning to check that your
licence permits it. Do not send on APRS what you need to keep private.

## Rate

APRS-IS expects conservative reporting intervals and the bridge defaults accordingly. Sending
positions faster than the network expects is antisocial and will get a callsign filtered.

## The link

The Bridge reaches APRS in one of three ways:

- **A radio through the bundled Direwolf.** The image carries Direwolf, the software modem, and
  talks KISS to it over TCP (`127.0.0.1:8001` by default). This is what the kits use, with a VHF
  radio on a USB audio interface.
- **A hardware KISS TNC on a serial port.** Set `MESHSAT_APRS_KISS_DEVICE` to the port
  (`MESHSAT_APRS_KISS_BAUD`, 115200 by default) and the Bridge opens it instead of Direwolf. Any
  TNC that speaks plain KISS should work; the kits have only been run with Direwolf, so a
  hardware TNC is untested hardware.
- **APRS-IS directly, over the internet.** No radio and no Direwolf: the Bridge logs in to an
  APRS-IS server with your callsign and passcode.

## What it is not

The Bridge is not a digipeater: it sends its own packets and listens, and it does not
retransmit packets it hears from other stations. A packet's path is shown for what was heard,
not acted on. If you need a digipeater, run one beside the Bridge.
