---
description: "MeshSat Android turns an ordinary Android phone into a MeshSat gateway."
---

# MeshSat Android

MeshSat Android turns an ordinary Android phone into a MeshSat gateway. Paired with a
[MeshSat node](/node/), a pocket-sized box with a Meshtastic LoRa radio and a RockBLOCK 9603
Iridium modem, one phone sends and receives over the mesh and by satellite. The full edition, from F-Droid or the APK, also sends and receives SMS;
the Google Play edition has no SMS. It reports to
the [MeshSat Hub](/hub/) whenever there is any link to it, and it keeps working when the mobile
network and the internet are gone.

It also works with any plain Meshtastic radio, for the mesh only.

::: danger Prototype
MeshSat Android is a prototype under active development. It has never been deployed to a real
user and has never been used in an actual emergency. Do not rely on it when lives are at risk.
:::

<div class="phone-shots">

![Home: "Messages can go out by satellite, mesh, SMS and the Hub", with a line for each way out and three messages on their way by satellite](/images/android/home.webp)
Home: every way out on one screen. Solid means it works, dotted means it is not available, and the orange dot is a message on its way.

</div>

The phone does the thinking and the node does the radio. The app reaches both of the node's
radios over one Bluetooth connection, so there is no special phone to buy and nothing to wire.

**Source:** [meshsat/meshsat-android](https://github.com/meshsat/meshsat-android), GPLv3.
**Download:** the full app is [on F-Droid](https://f-droid.org/packages/net.meshsat.android/) and, as a signed
APK, in the [latest release](https://github.com/meshsat/meshsat-android/releases/latest). The edition [on Google Play](https://play.google.com/store/apps/details?id=net.meshsat.android)
is the same app without SMS; [Set up](/android/setup#install) says how the two differ.

## Start here

| Page | What it covers |
|---|---|
| [Set up](/android/setup) | Install, pair the node, connect the Hub, allow SMS |
| [Satellite](/android/satellite) | The queue, what a message costs, pass prediction |
| [Safety](/android/safety) | SOS, the check-in timer and zones |

## What it does

- **Mesh.** Meshtastic over Bluetooth LE with the official protobufs: text, positions,
  telemetry, waypoints, node info and traceroute. A reply to a node goes to that node, not to the
  whole channel. People lists the nodes you hear, with a button to message one or show it on the
  map. Region, channels and transmit power are under Setup > Mesh radio settings.
- **Satellite.** Iridium SBD through the node's RockBLOCK 9603, up to 340 bytes out and 270
  bytes in. Messages wait in a queue until they go out. See [Satellite](/android/satellite).
- **SMS** through the phone's own SIM, optionally encrypted per conversation with AES-256-GCM.
  The carrier still sees the numbers and the time, only the text is encrypted. Not in the Google
  Play edition.
- **Hub.** The phone joins the Hub's fleet like a field kit over MQTT with a client certificate:
  it reports health and positions and takes remote commands. When a field kit cannot be reached
  directly, the app can reach it through the Hub.
- **APRS** through a KISS TNC over TCP (Direwolf, for example) or directly to APRS-IS.
- **TAK.** What the Hub delivers of your team's TAK picture appears on the map: the phones on
  your TAK server. With **Enable TAK** on, the phone also sends its own position (once a minute,
  moving or not), an SOS, a missed check-in and its chat to the Hub as TAK, and the Hub passes
  them on to your TAK server. The phone needs no TAK server address of its own. Since 2.19.6; see
  [Hub > TAK](/hub/tak).
- **Reticulum.** The phone runs as a Reticulum transport node and relays between the mesh, the
  Iridium modems, MQTT and TCP peers.
- **Routing rules** (Setup > Advanced > Routing rules) decide what is forwarded between links by
  itself, for example mesh messages out by satellite.

Mesh and SMS messages are compressed with MSVQ-SC by default. It is lossy: what arrives means the
same, but may not be word for word what was sent. The map works without internet down to country
level, from a world overview built into the app. The gateway runs as a foreground service, so
the phone keeps relaying with the screen off.

## What works, and what does not

| What | State |
|---|---|
| Mesh through a MeshSat node over Bluetooth | Verified 19 September 2026 on a Pixel 9a |
| Satellite messages out through the node, landing at the Hub | Verified 19 September 2026 |
| A satellite message in, picked up by the app | Verified 19 September 2026 |
| A message that arrives while the app is sending by satellite | Stored straight away since 2.12.0; in 2.11.1 it could be lost |
| Reconnecting to the node after an app restart | Verified 19 September 2026 |
| Pass prediction with no internet | Verified 19 September 2026 |
| The phone connected to the Hub as a bridge | Verified 19 September 2026 |
| Recovery when the node drops out mid-session | Verified 20 September 2026: after a node restart, the phone marked the link down and reclaimed the modem in 8 seconds |
| SOS: hold to send, SMS to an emergency contact, cancel, and the cancellation after it | Verified 19 September 2026 on the Android 11 emulator (2.13.0) |
| SOS by satellite to the Hub | The frame matches the kits' byte for byte in tests; not sent through the Hub yet, because it would page the on-call chain |
| SOS over the mesh and to the Hub online, and Test the alarm on the phone | Not exercised yet |
| SMS on Android 8 to 12 | Fixed in 2.13.0; verified on the Android 11 emulator |
| SMS on the Google Play edition | Not included, by Google Play's SMS policy. Setup, Home and the SOS screen say so; an SOS goes by satellite, the mesh and the Hub |
| Starting after a phone restart (option) | Verified on the Android 11 emulator |
| A second tick when the Hub confirms a satellite message arrived | Verified 20 September 2026 on four messages, with receipts back within seconds |
| Contact cards swapped by QR code | Shown, read and stored on one phone; not yet swapped between two phones |
| RockBLOCK 9704 behind a MeshSat node | Bench, 8 October 2026, on a T-Beam Supreme with a 9704: the app picked the 9704 from the node's own word, brought it up in under 2 seconds, had it back by itself 65 seconds after the node restarted, and handed it a message, which it cancelled cleanly when no satellite was in view. No message through a satellite yet |
| RockBLOCK 9704 over an HC-05/06 adapter | Not tested on hardware |
| Deployment to a real end user | Never |
| Use in an actual emergency | Never |

## What the app keeps on the phone

Everything below is in the app's own private storage on the phone. Nothing of it is in an Android
backup or a phone-to-phone transfer: the app switches both off, so a new phone starts empty.

| What | Where and for how long |
|---|---|
| Messages, with voice notes and photos | The app's database. Kept until you remove the app or clear its data in Android's settings; attachments are capped at 16 MB, oldest out first |
| Positions of nodes | The app's database, kept the same way |
| Messages waiting to go out by satellite, SMS or the mesh, and what happened to each | The app's database, kept the same way; Setup > Advanced > Message queue shows the latest 200 |
| Contact cards | The app's database, until you choose Forget on a card |
| Emergency contacts for SOS | The app's settings, up to ten names and numbers |
| Keys and passwords: encryption keys, the Hub password, the Hub client key, field-kit tokens | Encrypted settings, with the master key in the Android Keystore (the phone's secure hardware where it has it) |
| Signal history | 24 hours |
| Public warnings | 30 days |
| Crash and health readings | A small local log: 50 crashes, a day of health and memory samples, 1000 events. Setup > Diagnostics > Crash reports > Enable local telemetry switches it off |
| Map tiles you have looked at, and offline maps you import | Kept for offline use. Delete an offline map under Setup > Maps > Offline maps |

Three things to know before you rely on it:

- The message database is not encrypted by the app. It is protected by Android's own storage
  encryption and your screen lock, like any app's private data.
- Messages and positions are not deleted after a period, and the app has no button to clear or
  export them. To remove them, clear the app's data in Android's settings or uninstall it.
- The crash log leaves the phone only if you send it: the support mail in
  [Set up](/android/setup#when-something-does-not-work) can attach it, and you see the file first.

What the app sends to others, and to whom, is in the [privacy policy](https://meshsat.net/privacy).

## Hardware

| Kind | Device | Connection | State |
|---|---|---|---|
| Phone | Android 8.0 or later; tested on a Google Pixel 9a | | Main test phone |
| MeshSat node | v0: XIAO ESP32-S3, Wio-SX1262, RockBLOCK 9603 | Bluetooth LE | Tested, mesh and satellite |
| MeshSat node | v1: LILYGO T-Beam Supreme, RockBLOCK 9603 | Bluetooth LE | Being built |
| MeshSat node | compact v2 prototype: LILYGO T-Beam Supreme, RockBLOCK 9704 | Bluetooth LE | Bench tested, no satellite message yet |
| Meshtastic radio | Any Meshtastic device, for example a T-Echo, T-Deck or Heltec LoRa V4 | Bluetooth LE | Should work, mesh only |
| Satellite | RockBLOCK 9704 | HC-05/06 Bluetooth serial | Not tested |
| APRS | Any KISS TNC reachable over TCP | KISS over TCP | Should work |

Before 2.9 the app reached a RockBLOCK 9603 through an HC-05 Bluetooth serial adapter. Since
2.9.0 the 9603 goes through the node. Since 2.19.9 the node can carry a RockBLOCK 9704 instead,
and the app follows what the node says it has. A 9704 on an HC-05 or HC-06 adapter is still not
tested on hardware.
