<p align="center"><img src="images/banner.png" alt="NOTORYX Ops" width="100%"></p>

# NOTORYX Ops releases

Downloads for NOTORYX Ops, a MeshCore network dashboard and infrastructure station for a Raspberry Pi, a Mac (as its own app window) or Docker.

![Live map with range rings and the live packet feed](images/screenshots/live-map-rings.png)

- **Live map:** packets from the station radio and MQTT observers drawn as routes as they arrive, a 24-hour replay, range rings, faded stale nodes and an ignore list. Plus a packet feed with a decoder, a node list, observer health and analytics with a prefix clash check.
- **Channels and SARNEG:** channel messages, with click-to-decode for SARNEG messages from the NOTORYX phone apps. The code word stays in your browser. Decoding only; SARNEG is not encryption. [What SARNEG is](https://meshmayhem.org/notoryx/#sarneg).
- **Fleet:** health, history and alerts (Discord or webhook) for the repeaters you own, plus bulk settings that show current values before anything is sent.
- **Coverage and planning:** measured coverage, terrain coverage around any spot, a link profile with line of sight and a signal budget, relay suggestions on high ground, and predictions tuned against links the station has actually heard. Elevation comes from free Copernicus data, downloaded once per area.
- **Field work:** hazard reports (flooded road, fallen tree, power line down and more) sent and received as plain channel messages any MeshCore app can read, teams on their own private channels with position tracks, and a phone survey mode that keeps working with no signal.
- **Integrations:** optional accounts with viewer, operator and admin roles, GeoJSON and GPX exports, Prometheus metrics, a read-only public map (off by default), Home Assistant sensors over MQTT and a PostgreSQL archive.
- **Reach:** test the mesh from the station radio: who can hear me, trace route through repeaters you pick, and find a route to any node, drawn on a map.
- **Offline maps and kiosk:** the station keeps the map tiles it shows and downloads whole areas ahead of time (MBTiles export and import), and `/kiosk` turns a Pi with a touchscreen into a desk or wall screen.
- **Privacy:** the Station page lists everything that can leave the station and whether it's on. Every build fails if code can reach the network without being on that list, or if anything that sends radio data is on by default.
- **Looks:** BLACKOUT, Aurora, Ember, Nebula, Graphite and Sandstone.

| | |
|---|---|
| ![Channels with SARNEG decoding](images/screenshots/channels-sarneg.png) **Channels** with SARNEG decoded | ![My fleet](images/screenshots/fleet.png) **My fleet** |
| ![Field work](images/screenshots/field-reports.png) **Field work** | ![Coverage](images/screenshots/coverage.png) **Coverage** |

Screenshots are from demo mode with made-up nodes, in the BLACKOUT look.

## Latest

- **[NOTORYX Ops 0.1.38 test 38](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.38-test.38)** (14 December 2026): the Channels page names hashtag channels the station hears but has no key for, from a built-in list of common names and from names you type. A name is shown only when it really unlocks a stored packet, and found channels get an Add button. Private channels cannot be named
- **[NOTORYX Ops 0.1.37 test 37](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.37-test.37)** (14 December 2026): when the station can read a channel but the station radio does not have it, the Channels page says so and shows an Add to radio button, so you can send there after one click. Not yet tried on a real radio
- **[NOTORYX Ops 0.1.36 test 36](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.36-test.36)** (14 December 2026): a MeshCore message you send shows straight away on the Channels page and says when it has been heard back, a dot marks channels with new messages, the Meshtastic chat updates one message at a time (add-on 0.1.7), and the Mac app keeps its log small. The "not heard back yet" state is not yet tried on real radios
- **[NOTORYX Ops 0.1.35 test 35](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.35-test.35)** (12 December 2026): on the Channels page the message list scrolls inside its own box and opens on the newest message, so the send box is always in view
- **[NOTORYX Ops 0.1.34 test 34](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.34-test.34)** (12 December 2026): alerts can go to phones through ntfy, each dashboard page loads when first opened, background checks pause while the tab is hidden, and a map pack fix for Windows
- **[NOTORYX Ops 0.1.33 test 33](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.33-test.33)** (4 December 2026): an Update available notice in the sidebar when a newer version or add-on update is out, and a fix for a Desktop folder prompt that some Macs showed when the app started
- **[NOTORYX Ops 0.1.32 test 32](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.32-test.32)** (4 December 2026): Plan a repeater on the Link map (click a spot and see which nodes gain a backup route), prefix clash alerts only for your own repeaters, a second login try on a fresh route when a repeater does not answer, the last real neighbour list with its age, Sync clock always shown for a repeater with a saved password, forecasts that say how many readings they rest on, and linked stations that show at once with a private key per station. The login retry and Sync clock are not yet tried on real radios
- **[NOTORYX Ops 0.1.31 test 31](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.31-test.31)** (4 December 2026): battery forecasts on My fleet (time left, whether a solar repeater recharges every day, and a warning 48 hours before a battery runs out or when one stops recharging), repeater clock checks read from adverts at no airtime cost with a Sync clock button, two new Mesh Doctor checks (Batteries and Repeater clocks), and Linked stations: stations that share a group code see one list of every repeater, so a repeater you can't reach shows the reading from a station that can. Shared data is encrypted with the group code before it leaves the computer. Forecasts are estimates from voltage. Sync clock and linked stations are not yet checked on real radios
- **[NOTORYX Ops 0.1.30 test 30](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.30-test.30)** (3 December 2026): Mesh Doctor (a grade for your mesh with what to fix first), a link map with single points of failure, a time machine on the Live map (replay up to a week), relay planner suggestions that check they can reach your repeaters, a setup guide for new stations, a station that restarts itself and tidies its own storage, a visual polish pass, and a Windows download. Not yet checked on real radios
- **[NOTORYX Ops 0.1.29 test 29](https://gitlab.com/notoryx1/notoryx-ops-releases/-/releases/v0.1.29-test.29)** (3 December 2026): the Update button now looks here on GitLab. Coming from 0.1.28 or older, install this or a newer version by hand once
- **[NOTORYX Ops 0.1.28 test 28](../../releases/tag/v0.1.28-test.28)** (28 November 2026): the two sharing cards in Settings are now one, "Share with meshmayhem.org", with two switches (Live activity and 7-day totals, both off until you turn them on) and a status line that says when a switch is ticked but not saved yet
- **[NOTORYX Ops 0.1.27 test 27](../../releases/tag/v0.1.27-test.27)** (28 November 2026): opt-in network activity summary (Settings › Sharing, off until you turn it on) that adds what the station radio hears to the "NOTORYX network" numbers on meshmayhem.org: packet count, best signal, most hops and short scrambled node IDs, never names, messages, keys or positions
- **[NOTORYX Ops 0.1.26 test 26](../../releases/tag/v0.1.26-test.26)** (28 November 2026): node telemetry history chart, reachability label on each node, Who Relays Me panel (which repeaters carry the station's traffic), relay attribution on received packets, battery % on nodes, RSSI and SNR on nodes and in the packet log, path trace map view, node clustering on the map, region labels on the map, and a contact-key change warning
- **[NOTORYX Ops 0.1.24 test 25](../../releases/tag/v0.1.24-test.25)** (27 November 2026): Help › User Guide opens the public guide
- **[NOTORYX Ops 0.1.23 test 24](../../releases/tag/v0.1.23-test.24)** (27 November 2026): Find a route lists the radio's contacts
- **Meshtastic add-on 0.1.7**, included with each of these

## User guide

The **[user guide](USER_GUIDE.md)** covers installing on a Pi, Mac or Docker, every page and setting, airtime and security. In the Mac app it's under **Help → NOTORYX Ops User Guide**.

## Which file

| File | For |
|---|---|
| `notoryx-ops-<version>-pi.tar.gz` | Raspberry Pi or other Debian-based Linux. Unpack, then `sudo ./install.sh` (and `./kiosk.sh` for a touchscreen) |
| `notoryx-ops-<version>-mac.zip` | Mac. Needs Python 3.10+ from python.org. Unsigned: right-click the app and choose Open the first time |
| `notoryx-ops-<version>-windows.zip` | Windows. Unzip and run `NOTORYX Ops.exe`; the dashboard opens in your browser. Unsigned, so Windows may ask you to confirm the first time. New in 0.1.30 and not yet tried on a real PC |
| `notoryx-ops-<version>-docker.zip` | Docker. Unzip, then `docker compose up -d` |
| `notoryx_ops-<version>-py3-none-any.whl` | Any computer with Python 3.10+: `pip install` it, then `notoryx-ops run --open` |
| `notoryx-ops-<version>-source.tar.gz` | Source code (MIT, except the Meshtastic add-on, which is GPL-3.0) |
| `SHA256SUMS` | Checksums for every file |

To try it without a radio: `notoryx-ops run --demo --open` fills the dashboard with made-up traffic.

The dashboard opens at `http://127.0.0.1:8484`. Settings live in a `config.toml` that's created with comments on first start.

## Meshtastic add-on (optional)

`notoryx_ops_meshtastic-<version>-py3-none-any.whl` is a separate download. It gives the station its own Meshtastic radio, remote admin of other Meshtastic nodes over the air (firmware 2.5+), settings templates with compliance checks, and an optional Meshtastic⇄MeshCore channel bridge. Install it into the station's Python environment, then restart the station:

```
pip install notoryx_ops_meshtastic-<version>-py3-none-any.whl
```

On the Mac app that environment is `~/Library/Application Support/NOTORYX Ops/venv`. The add-on is GPL-3.0 because it uses the Meshtastic Python library; NOTORYX Ops itself is MIT and works without it. Meshtastic® is a registered trademark of Meshtastic LLC; this add-on is not affiliated with Meshtastic LLC.

## Status

Test builds. What has been checked on real hardware:

- **Station:** a Mac station with a MeshCore companion radio over Bluetooth: live packets, the map, stale nodes, the ignore list and range rings.
- **Hazard reports:** a report and its all-clear sent on a test channel, the repeater echo heard once and not duplicated.
- **Meshtastic add-on:** connecting to the station's own Meshtastic radio, reading and changing settings on a second node over the air, renaming it, setting a favourite, rebooting it, and the channel bridge in both directions without echo loops.

- **Fleet:** logging in to a repeater you own and reading its battery, noise, uptime, firmware and neighbours on a schedule.
- **Reach:** who can hear the station and traces through one and two repeaters.
- **SARNEG decoding:** checked on the installed 0.1.8 Mac build with demo messages (not yet with messages heard over the air).

Not yet checked on hardware: Find a route, the kiosk script on a Pi, teams on the radio, and applying settings templates through the add-on.

## Problems or ideas

Open an issue on this repo.

---
🛠️ AI-assisted: built with Anthropic's Claude, directed and reviewed by [BaconDisk22](https://github.com/BaconDisk22). Checked by automated tests and CI; review before relying on it.
