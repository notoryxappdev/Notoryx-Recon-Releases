<img src="https://meshmayhem.org/brand/notoryx/icons/notoryx-recon.png" width="128" alt="NOTORYX RECON icon">

# NOTORYX RECON releases

Downloads for NOTORYX RECON, an offline APRS toolkit. Paste raw APRS frames in TNC2 text form and RECON decodes them on your device. No radio, no account and no internet connection are needed, and RECON never transmits.

- **Paste and decode:** paste TNC2 frames, one per line, and tap Decode. RECON counts the frames and stations before you open the session.
- **The common packet types:** position (plain and compressed), message, status, weather, telemetry and object packets.
- **Packet inspector:** every packet opens into labelled fields, such as latitude, longitude, symbol and comment, or temperature, wind, humidity and pressure. The raw frame is shown underneath and can be copied.
- **Station list:** every station heard in the session with its packet count and main packet type. Sort by name, count or type, and tap a station to see only its packets.
- **Session summary:** totals for frames, stations, positions, messages and weather reports, with the full packet list below.

## Screenshots

| | | |
|---|---|---|
| <img src="https://meshmayhem.org/shots/notoryx-recon/session.jpg" width="240" alt="A decoded session with totals and the packet list"> | <img src="https://meshmayhem.org/shots/notoryx-recon/import.jpg" width="240" alt="Pasting TNC2 frames and decoding them"> | <img src="https://meshmayhem.org/shots/notoryx-recon/packets.jpg" width="240" alt="Every packet with its type and a summary"> |
| A decoded session | Paste frames and decode | All packets |
| <img src="https://meshmayhem.org/shots/notoryx-recon/position.jpg" width="240" alt="A position packet with its fields"> | <img src="https://meshmayhem.org/shots/notoryx-recon/weather.jpg" width="240" alt="A weather packet with its fields"> | <img src="https://meshmayhem.org/shots/notoryx-recon/stations.jpg" width="240" alt="The station list with packet counts"> |
| A position packet | A weather packet | Stations heard |

The screenshots are rendered from the real screens with made up sample frames (N0CALL).

## Latest

**[0.1.0 test 1](https://gitlab.com/notoryx1/notoryx-recon-releases/-/releases/v0.1.0-test.1)** (2026-12-04, test build): the first test build.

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

A first test build. Test builds can have bugs.

- **Checked:** the Android build was installed and opened on one phone. The decoders are covered by automated tests.
- **Not checked yet:** the Linux build has not been run on a Linux computer.
- **Not built yet:** opening a saved log file (frames are pasted in for now), and saving a session. A session is gone when you close the app.

## Problems or ideas

Open an issue on this project.

## Licence

NOTORYX RECON is released under the MIT licence.

APRS is a registered trademark of Bob Bruninga. NOTORYX RECON is an independent app.

---
🛠️ AI-assisted: built with Anthropic's Claude, directed and reviewed by [BaconDisk22](https://github.com/BaconDisk22). Checked by automated tests and CI; review before relying on it.
