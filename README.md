<img src="https://meshmayhem.org/brand/notoryx/icons/notoryx-recon.png" width="128" alt="NOTORYX RECON icon">

# NOTORYX RECON releases

Downloads for NOTORYX RECON, an APRS toolkit. Listen live to APRS packets from the internet, or paste raw APRS frames in TNC2 text form, and RECON decodes them on your device. No radio and no account are needed. RECON only listens: it never transmits and never sends your position.

- **Listen live:** give a place and a radius and tap Start listening. Packets from the APRS internet service (APRS-IS) appear as they arrive, newest first. You do not need a callsign: a listener name is filled in for you.
- **The connection state in plain words:** Not connected, Connecting, Receiving or Connection lost. A lost connection shows the reason and a countdown to the next try. RECON keeps trying by itself, and reconnects within seconds once the internet is back.
- **Nothing dropped without a word:** lines that could not be read are counted and shown with the reason, and a quiet area is explained.
- **Paste and decode:** paste TNC2 frames, one per line, and tap Decode. RECON counts the frames and stations before you open the session. This works with no internet connection.
- **The common packet types:** position (plain, compressed and Mic-E), message, status, weather, telemetry, object and station capability packets.
- **Packet inspector:** every packet opens into labelled fields, such as latitude, longitude, symbol and comment, or temperature, wind, humidity and pressure. The raw frame is shown underneath and can be copied.
- **Station list:** every station heard in the session with its packet count and main packet type. Sort by name, count or type, and tap a station to see only its packets.
- **Session summary:** totals for frames, stations, positions, messages and weather reports, with the full packet list below.
- **Packet search:** search the packet list by callsign, path or text, and filter it by packet type.
- **Saved sessions:** the session stays on the device when you close the app. You can restore the session from before your last import.
- **Move a session:** copy a session backup as text, then paste it into RECON on another device. The backup is checked in full before anything is saved.
- **Station profiles:** save your own callsigns with an SSID and a label, and choose which one is active.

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

The screenshots are rendered from the real screens with made up sample frames (N0CALL).

## Latest

**[0.1.0 test 4](https://gitlab.com/notoryx1/notoryx-recon-releases/-/releases/v0.1.0-test.4)** (2026-12-16, test build): listening live recovers within seconds when the internet comes back, says "No internet connection." in plain words, and shows a true packet rate. It installs over the earlier test builds.

Earlier: [0.1.0 test 3](https://gitlab.com/notoryx1/notoryx-recon-releases/-/releases/v0.1.0-test.3) (2026-12-14): listening live to APRS packets from the internet, the connection state in plain words and more packet types. [0.1.0 test 2](https://gitlab.com/notoryx1/notoryx-recon-releases/-/releases/v0.1.0-test.2) (2026-12-13): saved sessions, session backup and import, packet search and station profiles. [0.1.0 test 1](https://gitlab.com/notoryx1/notoryx-recon-releases/-/releases/v0.1.0-test.1) (2026-12-04), the first test build.

All releases: [Releases](https://gitlab.com/notoryx1/notoryx-recon-releases/-/releases).

## Which file

| File | For |
|---|---|
| `NOTORYX-RECON-<version>-android-arm64.apk` | Android phones (most people want this one) |
| `NOTORYX-RECON-<version>-android.apk` | Android, all processor types |
| `NOTORYX-RECON-<version>-linux-x64.tar.gz` | Linux on a PC. Unpack it and run `notoryx_recon` |
| `SHA256SUMS` | Checksums for every file |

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

## Status

An early test build. Test builds can have bugs.

- **Checked:** the Android build was installed on one phone on Wi-Fi, and listening live, a quiet area, a busy area, the packet inspector, Stop, Keep and restarting the app were all tried there on the real network. The network dropping was tried there too: with Wi-Fi switched off and on again, test 4 was receiving again about 8 seconds after it came back (about 52 seconds on test 3, one run each). The decoders, the connection handling and the session store are covered by automated tests.
- **Not checked yet:** switching between Wi-Fi and mobile data, listening for hours, and the Linux build, which has not been run on a Linux computer.
- **Good to know:** listening live needs an internet connection and runs while the Live screen is open. Test 2 cannot open a session that holds packets from internet only senders; it leaves the session alone, and test 3 opens it again.
- **Not built yet:** connecting to a radio or TNC, listening in the background, a map, and opening a saved log file (frames are pasted in for now). RECON does not transmit.

## Problems or ideas

Open an issue on this project.

## Licence

NOTORYX RECON is released under the MIT licence.

APRS is a registered trademark of Bob Bruninga. NOTORYX RECON is an independent app.

---
🛠️ AI-assisted: built with Anthropic's Claude, directed and reviewed by [BaconDisk22](https://github.com/BaconDisk22). Checked by automated tests and CI; review before relying on it.
