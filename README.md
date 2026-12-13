<img src="https://meshmayhem.org/brand/notoryx/icons/notoryx-recon.png" width="128" alt="NOTORYX RECON icon">

# NOTORYX RECON releases

Downloads for NOTORYX RECON, an offline APRS toolkit. Paste raw APRS frames in TNC2 text form and RECON decodes them on your device. No radio, no account and no internet connection are needed, and RECON never transmits.

- **Paste and decode:** paste TNC2 frames, one per line, and tap Decode. RECON counts the frames and stations before you open the session.
- **The common packet types:** position (plain and compressed), message, status, weather, telemetry and object packets.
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

The screenshots are rendered from the real screens with made up sample frames (N0CALL).

## Latest

**[0.1.0 test 2](https://gitlab.com/notoryx1/notoryx-recon-releases/-/releases/v0.1.0-test.2)** (2026-12-13, test build): saved sessions, session backup and import, packet search and station profiles. It installs over test 1.

Earlier: [0.1.0 test 1](https://gitlab.com/notoryx1/notoryx-recon-releases/-/releases/v0.1.0-test.1) (2026-12-04), the first test build.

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

1. Open RECON and tap **+**.
2. Paste one or more TNC2 frames, one per line. For example: `N0CALL-9>APRS,WIDE1-1:=4903.50N/07201.75W>En route`
3. Tap **Decode**, then **Open Session**.
4. Tap any packet to see its fields, or open **Stations** to see who was heard.

## Status

An early test build. Test builds can have bugs.

- **Checked:** the Android build was installed over test 1 on one phone, and import, packet search, station profiles, session backup and import, and restoring a session were all tried there. The decoders and the session store are covered by automated tests.
- **Not checked yet:** the Linux build has not been run on a Linux computer.
- **Not built yet:** opening a saved log file (frames are pasted in for now) and live reception from a radio.

## Problems or ideas

Open an issue on this project.

## Licence

NOTORYX RECON is released under the MIT licence.

APRS is a registered trademark of Bob Bruninga. NOTORYX RECON is an independent app.

---
🛠️ AI-assisted: built with Anthropic's Claude, directed and reviewed by [BaconDisk22](https://github.com/BaconDisk22). Checked by automated tests and CI; review before relying on it.
