<img src="https://meshmayhem.org/brand/notoryx/icons/notoryx-recon.png" width="128" alt="NOTORYX RECON icon">

# NOTORYX RECON releases

Downloads for NOTORYX RECON, an APRS toolkit. Listen live to APRS packets from the internet, or paste raw APRS frames in TNC2 text form, and RECON decodes them on your device. No radio and no account are needed for that. RECON only listens: it never transmits and never sends your position.

- **Listen live:** give a place and a radius and tap Start listening. Packets from the APRS internet service (APRS-IS) appear as they arrive, newest first. You do not need a callsign: a listener name is filled in for you.
- **The connection state in plain words:** Not connected, Connecting, Receiving or Connection lost. A lost connection shows the reason and a countdown to the next try. RECON keeps trying by itself, and reconnects within seconds once the internet is back.
- **Nothing dropped without a word:** lines that could not be read are counted and shown with the reason, and a quiet area is explained.
- **Paste and decode:** paste TNC2 frames, one per line, and tap Decode. RECON counts the frames and stations before you open the session. This works with no internet connection.
- **The common packet types:** position (plain, compressed and Mic-E), message, status, weather, telemetry, object and station capability packets.
- **Packet inspector:** every packet opens into labelled fields, such as latitude, longitude, symbol and comment, or temperature, wind, humidity and pressure. The raw frame is shown underneath and can be copied.
- **Station list:** every station heard in the session with its packet count and main packet type. Sort by name, count or type, and tap a station to see only its packets.
- **Session summary:** totals for frames, stations, positions, messages and weather reports, with the full packet list below.
- **Packet search:** search the packet list by callsign, path or text, and filter it by packet type.
- **Replay:** play back the positions in a session on a plain drawing, with no map or internet needed. Play, pause, step, change the speed or drag to any point.
- **What stood out:** RECON points out stations worth a closer look, such as ones heard far more often than the rest or positions that jump further than a station could travel, and says why in plain words. A flag is a pointer to look closer, not proof of anything.
- **My stations:** mark your own callsigns as yours and they are left out of reviews.
- **A demo session:** try every screen with made up stations before you have packets of your own.
- **Saved sessions:** the session stays on the device when you close the app. You can restore the session from before your last import.
- **Move a session:** copy a session backup as text, then paste it into RECON on another device. The backup is checked in full before anything is saved.
- **Station profiles:** save your own callsigns with an SSID and a label, and choose which one is active.
- **Wardrive (new in test 6, not yet tried with a real tracker):** drive around with your LoRa APRS tracker and see where its beacons were heard. The tracker sends its own beacons. RECON listens to it over Bluetooth and to the internet for iGates, and never sends anything to the tracker. Drives are saved on the device, can carry a note, can be copied as CSV or GPX, and two drives can be compared.

## Screenshots

| | | |
|---|---|---|
| <img src="https://meshmayhem.org/shots/notoryx-recon/session.jpg" width="240" alt="A decoded session with totals and the packet list"> | <img src="https://meshmayhem.org/shots/notoryx-recon/import.jpg" width="240" alt="Pasting TNC2 frames and decoding them"> | <img src="https://meshmayhem.org/shots/notoryx-recon/packets.jpg" width="240" alt="Every packet with its type and a summary"> |
| A decoded session | Paste frames and decode | All packets |
| <img src="https://meshmayhem.org/shots/notoryx-recon/position.jpg" width="240" alt="A position packet with its fields"> | <img src="https://meshmayhem.org/shots/notoryx-recon/weather.jpg" width="240" alt="A weather packet with its fields"> | <img src="https://meshmayhem.org/shots/notoryx-recon/stations.jpg" width="240" alt="The station list with packet counts"> |
| A position packet | A weather packet | Stations heard |
| <img src="https://meshmayhem.org/shots/notoryx-recon/search.jpg" width="240" alt="Searching the packet list for a word"> | <img src="https://meshmayhem.org/shots/notoryx-recon/saved-session.jpg" width="240" alt="The saved session screen with backup and import"> | <img src="https://meshmayhem.org/shots/notoryx-recon/profiles.jpg" width="240" alt="Station profiles with one active callsign"> |
| Packet search | Saved session and backups | Station profiles |
| <img src="https://meshmayhem.org/shots/notoryx-recon/live.jpg" width="240" alt="Live packets arriving, with counts and the connection state"> | <img src="https://meshmayhem.org/shots/notoryx-recon/live-setup.jpg" width="240" alt="The Live setup form with a listener name and an area"> | <img src="https://meshmayhem.org/shots/notoryx-recon/live-lost.jpg" width="240" alt="A lost connection with the reason and the next try"> |
| Listening live | Live setup | A lost connection |
| <img src="https://meshmayhem.org/shots/notoryx-recon/replay.jpg" width="240" alt="Replay of a demo session: coloured dots and lines for each station, with play controls below"> | <img src="https://meshmayhem.org/shots/notoryx-recon/what-stood-out.jpg" width="240" alt="What stood out: stations from a demo session, each with the reason it was flagged"> | <img src="https://meshmayhem.org/shots/notoryx-recon/wardrive-setup.jpg" width="240" alt="The Wardrive screen with its notice, a tracker callsign and a found tracker"> |
| Replay | What stood out | Wardrive setup |
| <img src="https://meshmayhem.org/shots/notoryx-recon/wardrive-drive.jpg" width="240" alt="A drive under way: beacons as green, red and yellow dots, with heard, not heard and waiting in a list"> | <img src="https://meshmayhem.org/shots/notoryx-recon/wardrive-saved-drive.jpg" width="240" alt="A saved drive with a note, totals, farthest heard and every beacon"> | <img src="https://meshmayhem.org/shots/notoryx-recon/wardrive-compare.jpg" width="240" alt="Two drives compared by distance from one station"> |
| A drive under way | A saved drive | Compare two drives |

The screenshots are rendered from the real screens with made up data, not taken on a phone. Replay and What stood out show the app's demo session. The Wardrive pictures show a made up drive fed in by hand (MYCALL-9): no tracker, GPS or network was used, and wardriving has not been tried with a real tracker yet.

## Latest

**[0.1.0 test 6](https://github.com/notoryxappdev/Notoryx-Recon-Releases/releases/tag/v0.1.0-test.6)** (2026-12-24, test build): wardriving for LoRa APRS trackers, with saved drives, drive notes, farthest heard and comparing two drives. Wardriving has not been tried with a real tracker yet. It installs over the earlier test builds and keeps your data.

Earlier:

- [0.1.0 test 5](https://github.com/notoryxappdev/Notoryx-Recon-Releases/releases/tag/v0.1.0-test.5) (2026-12-21): replay, What stood out, My stations and a demo session.
- [0.1.0 test 4](https://github.com/notoryxappdev/Notoryx-Recon-Releases/releases/tag/v0.1.0-test.4) (2026-12-16): listening live recovers within seconds when the internet comes back.
- [0.1.0 test 3](https://github.com/notoryxappdev/Notoryx-Recon-Releases/releases/tag/v0.1.0-test.3) (2026-12-14): listening live to APRS packets from the internet, the connection state in plain words and more packet types.
- [0.1.0 test 2](https://github.com/notoryxappdev/Notoryx-Recon-Releases/releases/tag/v0.1.0-test.2) (2026-12-13): saved sessions, session backup and import, packet search and station profiles.
- [0.1.0 test 1](https://github.com/notoryxappdev/Notoryx-Recon-Releases/releases/tag/v0.1.0-test.1) (2026-12-04): the first test build.

All releases: [Releases](https://github.com/notoryxappdev/Notoryx-Recon-Releases/releases).

## Which file

| File | For |
|---|---|
| `NOTORYX-RECON-<version>-android-arm64.apk` | Android phones (most people want this one) |
| `NOTORYX-RECON-<version>-android.apk` | Android, all processor types |
| `NOTORYX-RECON-<version>-linux-x64.tar.gz` | Linux on a PC. Unpack it and run `notoryx_recon` |
| `NOTORYX-RECON-<version>-ios-unsigned.ipa` | iPhone, iOS 14 or later. It is not signed, so you sign and install it yourself: see the [iPhone install guide](https://meshmayhem.org/install/#iphone). Test 6 has not been opened on an iPhone yet |
| `SHA256SUMS` | Checksums for the Android and Linux files |
| `SHA256SUMS-iOS.txt` | Checksum for the iPhone file |

On Android you install the APK yourself (sideloading). The [install guide](https://meshmayhem.org/install/#android) walks through it and shows how to check the SHA-256 first.

## How to try it

To listen live:

1. Open RECON and tap the **Listen live** button at the top.
2. Type a latitude, a longitude and a radius in km. West and south are negative.
3. Tap **Start listening**. Tap any packet to see its fields.
4. Tap **Stop**, then **Keep** to add what you heard to your session.

To paste frames:

1. Open RECON and tap **+**.
2. Paste one or more TNC2 frames, one per line. For example: `N0CALL-9>APRS,WIDE1-1:=4903.50N/07201.75W>En route`
3. Tap **Decode**, then **Open Session**.
4. Tap any packet to see its fields, or open **Stations** to see who was heard.

To record a drive (Android, needs a LoRa APRS tracker and an amateur radio licence):

1. On the tracker, turn Bluetooth on in BLE mode with KISS, and turn its own APRS-IS off. Close any other app connected to it.
2. Open RECON, open the menu at the top right and pick **Wardrive**.
3. Type your tracker's callsign exactly as the tracker sends it, with its SSID, such as `MYCALL-9`.
4. Tap **Find my tracker**, then tap the tracker to start the drive. Keep RECON open: it does not record in the background.
5. Do not use the phone while driving. Tap **End drive** when you are parked. The drive is under the saved drives button at the top of the Wardrive screen.

## Status

An early test build. Test builds can have bugs.

- **Checked:** the Android build was installed on one phone on Wi-Fi, and listening live, a quiet area, a busy area, the packet inspector, Stop, Keep and restarting the app were all tried there on the real network. The network dropping was tried there too: with Wi-Fi switched off and on again, test 4 was receiving again about 8 seconds after it came back (about 52 seconds on test 3, one run each). Replay, What stood out, My stations and the demo session were tried on the same phone with a saved session of 83 packets. Test 6 installs over the earlier builds there, keeps the saved session and shows the Wardrive screen. The decoders, the connection handling, the session store, the review rules and the wardriving rules are covered by automated tests.
- **Not checked yet:** a drive with a real tracker, switching between Wi-Fi and mobile data, listening for hours, and the Linux build, which has not been run on a Linux computer.
- **Good to know about wardriving:** the tracker has to pass its own beacons to the phone over Bluetooth, and not every tracker firmware does that. If a drive shows no beacons at all, that is the likely reason. A beacon that reaches an iGate shows your callsign and position on public APRS sites. iGate results that arrive while the phone has no internet are not filled in later; those beacons show as not known, never as not heard.
- **Good to know:** listening live needs an internet connection and runs while the Live screen is open. Test 2 cannot open a session that holds packets from internet only senders; it leaves the session alone, and test 3 and later open it again.
- **Not built yet:** connecting to other radios or TNCs, listening or recording in the background, a street map, and opening a saved log file (frames are pasted in for now). RECON does not transmit.

## Problems or ideas

Open an issue on this project.

<!-- disclaimer:start -->
## Disclaimer

### Radio and monitoring rules

NOTORYX RECON receives and displays signals or data. It only listens: it never transmits and never sends your position. It doesn't grant any right to listen to, record or share what it finds.

- **Listening has rules too:** some countries, and some US federal and state laws, limit intercepting certain transmissions or sharing what you hear. Check the law where you are.
- **Your tracker does transmit:** in Wardrive, your LoRa APRS tracker sends its own beacons. You need the right license and your own call sign for that.

This is general information, not legal advice.

### Privacy and limits

- **APRS is public, but people are still people.** Packets can show call signs, homes and movements. Don't use RECON to follow or harass anyone, and take personal details out before you share a session.
- **Your data.** Sessions, station profiles and drives are saved on your device. Listening live connects to an APRS-IS server, which sees your IP address and the area you ask for.
- **Flags aren't proof.** "What stood out" points at things to look at more closely. Positions and reports can be wrong, old or faked.
- **Not for emergencies, navigation or life safety.** These are test builds, and wardriving hasn't been tried with a real tracker yet.
<!-- disclaimer:end -->

## Licence

NOTORYX RECON is released under the MIT licence.

Wardrive is based on LoRa APRS Wardriver, MIT License, Copyright (c) 2026 K2GIA and LoRaAPRSWarDriver contributors: https://github.com/charlessomogyi-eng/loraaprs-wardriver

APRS is a registered trademark of Bob Bruninga. NOTORYX RECON is an independent app.

---
🛠️ AI-assisted: built with Anthropic's Claude, directed and reviewed by a human maintainer. Checked by automated tests and CI; review before relying on it.
