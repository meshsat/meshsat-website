---
description: "A direct link to a TAK server is connected on both kits. TAK through the Hub is not released on the Bridge yet."
---

# TAK

<ChannelStatus channel="tak">A direct link to a TAK server is connected on both kits. TAK through the Hub is not released on the Bridge yet.</ChannelStatus>

Team Awareness Kit integration: MeshSat positions appear on ATAK, iTAK and WinTAK as Cursor on
Target events, so a team already using TAK sees mesh and satellite devices alongside everything
else they are tracking.

::: warning Little field exposure
Works and is tested against OpenTAKServer; not much real deployment yet.
:::

## On the Hub

TAK is a per-tenant feature with a page of its own. **[Hub → TAK](/hub/tak)** covers it: a TAK
server the Hub runs for you, or your own server if you already have one.

This page used to say the settings lived "under Settings alongside the other integrations", which
described an older arrangement where one TAK connection was shared by the whole platform. That is
gone: a shared server meant one customer's positions could reach another customer's map, which is
not a thing to leave to configuration.

## On a bridge

A bridge can talk to a TAK server directly, without the Hub in the path, which is what you want
when the bridge is the thing on site and the link home is expensive or absent. Point it at the
server's address and credentials in the bridge's own configuration.

A bridge also receives CoT broadcast by the Hub, so a bridge behind a hosted TAK server relays
what arrives to whatever is on its local mesh.

### Without a TAK server: SA multicast on the local network

A bridge can also put the positions it would send to a TAK server straight onto its local
network as TAK SA multicast, the way TAK apps on one network see each other. ATAK or iTAK on the
same network as the bridge then shows them, with no TAK server anywhere.

1. Open the bridge's web interface (port 6050) and switch to Engineer Mode with the mode toggle
   in the top bar. **TAK** is one of the tabs under **Settings**.
2. Tick **Multicast SA (LAN)**. Leave **Interface** empty to send on every network interface that
   is up and has an IPv4 address, or name one, for example `wlan0`.
3. Leave **Host** empty if there is no TAK server. Fill it in to send to a server as well.
4. Tick **Enable TAK gateway** and choose **Save TAK Config**.

What to know:

- It is sent to `239.2.3.1`, UDP port `6969` ([ports](/reference/ports)), with a TTL of 1, so it
  stays on the network the bridge is on and never crosses a router. The phones have to be on that
  same network. The bridge's Wi-Fi joins an existing network; it does not make one
  ([Wi-Fi](/transports/wifi)).
- It only sends. What TAK apps on that network send is not read by the bridge.
- An interface that comes up later, such as Wi-Fi back in range, is joined without a restart.
- It is in the bridge's code and not yet tested on a kit in the field.

## Direction

Positions flow **out** to TAK from every kit, phone and device that reports to the Hub.

Since October 2026 the Hub also reads your TAK server. The people connected to it (to a TAK
server you run: TAK apps no longer connect to the Hub's hosted servers) appear on the map in
MeshSat Android (2.19.6 and later), and with **Enable TAK** on the app sends its own
position, an SOS, a missed check-in and its chat to TAK through the Hub. The app needs no TAK
server address: the Hub is the one thing that talks to the server.

Markers from TAK do not appear on the map in the Hub console. See [Hub → TAK](/hub/tak) for what
is and is not wired today.
