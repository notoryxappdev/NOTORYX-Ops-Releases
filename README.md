<p align="center"><img src="images/banner.png" alt="NOTORYX Ops" width="100%"></p>

# NOTORYX Ops releases

Downloads for NOTORYX Ops, a MeshCore network dashboard and infrastructure station for a Raspberry Pi, a Linux PC, a Mac (as its own app window), Windows or Docker.

![Live map with range rings and the live packet feed](images/screenshots/live-map-rings.png)

- **Live map:** packets from the station radio and MQTT observers drawn as routes as they arrive, a 24-hour replay, range rings, faded stale nodes and an ignore list. Plus a packet feed with a decoder, a node list, observer health and analytics with a prefix clash check.
- **Channels and SARNEG:** channel messages, with click-to-decode for SARNEG messages from the NOTORYX phone apps. The code word stays in your browser. Decoding only; SARNEG is not encryption. [What SARNEG is](https://meshmayhem.org/notoryx/#sarneg).
- **Fleet:** health, history and alerts (Discord, ntfy or webhook) for the repeaters you own, plus bulk settings that show current values before anything is sent.
- **Coverage and planning:** measured coverage, terrain coverage around any spot, a link profile with line of sight and a signal budget, relay suggestions on high ground, and predictions tuned against links the station has actually heard. Elevation comes from free Copernicus data, downloaded once per area.
- **SOS alarm and team status:** an SOS, Need help or Pick me up from the NOTORYX phone apps fills every open dashboard page until an operator acknowledges it. The Field work page shows each team member's latest check-in and who is overdue.
- **Messages:** direct messages on MeshCore, and on Meshtastic and Reticulum with the optional add-ons, in one inbox.
- **Go dark:** one switch stops the station transmitting and cuts every outgoing connection. It keeps receiving.
- **Field work:** hazard reports (flooded road, fallen tree, power line down and more) sent and received as plain channel messages any MeshCore app can read, teams on their own private channels with position tracks, and a phone survey mode that keeps working with no signal.
- **Integrations:** optional accounts with viewer, operator and admin roles, GeoJSON and GPX exports, Prometheus metrics, a read-only public map (off by default), Home Assistant sensors over MQTT and a PostgreSQL archive.
- **Reach:** test the mesh from the station radio: who can hear me, trace route through repeaters you pick, and find a route to any node, drawn on a map.
- **Offline maps and kiosk:** the station keeps the map tiles it shows and downloads whole areas ahead of time (MBTiles export and import), and `/kiosk` turns a Pi with a touchscreen into a desk or wall screen.
- **Privacy:** the Station page lists everything that can leave the station and whether it's on. Every build fails if code can reach the network without being on that list, or if anything that sends radio data is on by default.
- **Looks:** BLACKOUT, Aurora, Ember, Nebula, Graphite, Sandstone and Holiday.

| | |
|---|---|
| ![Channels with SARNEG decoding](images/screenshots/channels-sarneg.png) **Channels** with SARNEG decoded | ![My fleet](images/screenshots/fleet.png) **My fleet** |
| ![Field work](images/screenshots/field-reports.png) **Field work** | ![Coverage](images/screenshots/coverage.png) **Coverage** |

Screenshots are from demo mode with made-up nodes, in the BLACKOUT look.

## Latest

**On 0.1.29 to 0.1.38? Install the newest version by hand once.** Those versions look for updates in an old place that stops at 0.1.38, so they say they are up to date when they aren't. From 0.1.40 on, updates come from this page.

- **[NOTORYX Ops 0.1.55 test 55](../../releases/tag/v0.1.55-test.55)** (2 January 2027): Reticulum add-on 0.1.3, which no longer fills the station log on a Mac with VPNs or other virtual connections. If you use the add-on, update it too. Checked with real Reticulum on a Mac, not yet by exchanging messages with another Reticulum user
- **[NOTORYX Ops 0.1.54 test 54](../../releases/tag/v0.1.54-test.54)** (1 January 2027): Mesh Doctor counts only repeaters your station has heard when it looks for shared repeater IDs, and the prefix clash alert no longer lists your own repeater among the others. Checked on a copy of a busy station's data, not yet with a live radio
- **[NOTORYX Ops 0.1.53 test 53](../../releases/tag/v0.1.53-test.53)** (1 January 2027): a Clear all button for alerts, and fixes for stations with a busy CoreScope server. The Link map draws its links again, the activity chart shows the right hours, the Nodes page no longer freezes, Channels loads quickly, and other people's observers no longer raise alerts. Checked on a copy of a busy station's data, not yet with a live radio
- **[NOTORYX Ops 0.1.52 test 52](../../releases/tag/v0.1.52-test.52)** (1 January 2027): shorter pauses while statistics are made. Every 15 minutes the station could stop answering for up to 5 seconds. Measured on a copy of a station's database, not yet tried for long in the real app
- **[NOTORYX Ops 0.1.51 test 51](../../releases/tag/v0.1.51-test.51)** (1 January 2027): fixes the Mac app restarting a station that was only slow because the Mac was busy. Packets are saved in groups, and big statistics no longer hold up the rest of the station. Not yet tried for long on an overloaded Mac
- **[NOTORYX Ops 0.1.50 test 50](../../releases/tag/v0.1.50-test.50)** (1 January 2027): public servers from around the world to pick from a list, 37 CoreScope servers for MeshCore and, new, 33 Meshview and Malla servers for Meshtastic, whose nodes show on the map without a Meshtastic radio. Needs the Meshtastic add-on 0.2.0. Not yet tried with a real Meshtastic radio or on a Raspberry Pi
- **[NOTORYX Ops 0.1.49 test 49](../../releases/tag/v0.1.49-test.49)** (31 December 2026): bulk repeater settings say Confirmed, Rejected or Unknown, and alerts that can't be sent are kept and tried again for a day. Not yet tried with a real repeater
- **[NOTORYX Ops 0.1.48 test 48](../../releases/tag/v0.1.48-test.48)** (30 December 2026): the new optional Community add-on, with forums and a group chat on the station for people you invite by link. Members see only the community, never the station's pages. Live updates also stop within about 25 seconds for an account that is turned off. The Community add-on is not yet tested with several people over a network, or on a Raspberry Pi
- **[NOTORYX Ops 0.1.47 test 47](../../releases/tag/v0.1.47-test.47)** (28 December 2026): Settings shows whether each MQTT broker and CoreScope server is connected, with a Test button to try one before saving it, MQTT over WebSockets, and three more known CoreScope servers (CT Mesh, Long Island Mesh and CNJ Mesh). It also brings everything from 0.1.46, which was never published on its own: new stations only transmit when asked to, an airtime budget (existing stations get it too), a frequency hopping (FHSS) switch, and radio sharing that no longer signs data for the connected app. The hopping, sharing and airtime changes are not yet tested with real radios, and neither is a real MeshCore MQTT broker
- **[NOTORYX Ops 0.1.45 test 45](../../releases/tag/v0.1.45-test.45)** (21 December 2026): a Holiday theme, picked with the other looks in Settings
- **[NOTORYX Ops 0.1.44 test 44](../../releases/tag/v0.1.44-test.44)** (21 December 2026): Need help and Pick me up check-ins and the coded SOS beacon from NOTORYX PRO now raise the SOS alarm (earlier versions missed them), and SOS drills are marked as drills. Radio sharing asks before letting a device in and no longer gives out the radio's private key. If you already use sharing, your app is refused once after updating: allow it in Settings › Radio, then connect again. Also a resilience trend on the Link map, and Stop station shuts down cleanly on Windows. The SOS and sharing changes are not yet tested on real radios
- **[NOTORYX Ops 0.1.43 test 43](../../releases/tag/v0.1.43-test.43)** (19 December 2026): Reticulum add-on 0.1.1, whose tab says when the station's address stamp is ready
- **[NOTORYX Ops 0.1.42 test 42](../../releases/tag/v0.1.42-test.42)** (19 December 2026): the sidebar lists every loaded add-on, and Settings shows the whole list of USB radios
- **[NOTORYX Ops 0.1.41 test 41](../../releases/tag/v0.1.41-test.41)** (19 December 2026): Linux desktop packages, Meshtastic direct messages with delivery receipts, the new Reticulum add-on, one inbox for every network, a status for each source that tells down from quiet, and optional NOAA weather radar (US only, off by default). Meshtastic direct messages and the Reticulum add-on are not yet tested on real radios
- **[NOTORYX Ops 0.1.40 test 40](../../releases/tag/v0.1.40-test.40)** (17 December 2026): the SOS alarm, the team status board, the Go dark switch, and packet details with the path drawn on the live map. Updates now come from this page. Not yet tested on real radios
- **[NOTORYX Ops 0.1.38 test 38](../../releases/tag/v0.1.38-test.38)** (14 December 2026): the Channels page names hashtag channels the station hears but has no key for, from a built-in list of common names and from names you type. A name is shown only when it really unlocks a stored packet, and found channels get an Add button. Private channels cannot be named
- **[NOTORYX Ops 0.1.37 test 37](../../releases/tag/v0.1.37-test.37)** (14 December 2026): when the station can read a channel but the station radio does not have it, the Channels page says so and shows an Add to radio button, so you can send there after one click. Not yet tried on a real radio
- **[NOTORYX Ops 0.1.36 test 36](../../releases/tag/v0.1.36-test.36)** (14 December 2026): a MeshCore message you send shows straight away on the Channels page and says when it has been heard back, a dot marks channels with new messages, the Meshtastic chat updates one message at a time (add-on 0.1.7), and the Mac app keeps its log small. The "not heard back yet" state is not yet tried on real radios
- **[NOTORYX Ops 0.1.35 test 35](../../releases/tag/v0.1.35-test.35)** (12 December 2026): on the Channels page the message list scrolls inside its own box and opens on the newest message, so the send box is always in view
- **[NOTORYX Ops 0.1.34 test 34](../../releases/tag/v0.1.34-test.34)** (12 December 2026): alerts can go to phones through ntfy, each dashboard page loads when first opened, background checks pause while the tab is hidden, and a map pack fix for Windows
- **[NOTORYX Ops 0.1.33 test 33](../../releases/tag/v0.1.33-test.33)** (4 December 2026): an Update available notice in the sidebar when a newer version or add-on update is out, and a fix for a Desktop folder prompt that some Macs showed when the app started
- **[NOTORYX Ops 0.1.32 test 32](../../releases/tag/v0.1.32-test.32)** (4 December 2026): Plan a repeater on the Link map (click a spot and see which nodes gain a backup route), prefix clash alerts only for your own repeaters, a second login try on a fresh route when a repeater does not answer, the last real neighbour list with its age, Sync clock always shown for a repeater with a saved password, forecasts that say how many readings they rest on, and linked stations that show at once with a private key per station. The login retry and Sync clock are not yet tried on real radios
- **[NOTORYX Ops 0.1.31 test 31](../../releases/tag/v0.1.31-test.31)** (4 December 2026): battery forecasts on My fleet (time left, whether a solar repeater recharges every day, and a warning 48 hours before a battery runs out or when one stops recharging), repeater clock checks read from adverts at no airtime cost with a Sync clock button, two new Mesh Doctor checks (Batteries and Repeater clocks), and Linked stations: stations that share a group code see one list of every repeater, so a repeater you can't reach shows the reading from a station that can. Shared data is encrypted with the group code before it leaves the computer. Forecasts are estimates from voltage. Sync clock and linked stations are not yet checked on real radios
- **[NOTORYX Ops 0.1.30 test 30](../../releases/tag/v0.1.30-test.30)** (3 December 2026): Mesh Doctor (a grade for your mesh with what to fix first), a link map with single points of failure, a time machine on the Live map (replay up to a week), relay planner suggestions that check they can reach your repeaters, a setup guide for new stations, a station that restarts itself and tidies its own storage, a visual polish pass, and a Windows download. Not yet checked on real radios
- **[NOTORYX Ops 0.1.29 test 29](../../releases/tag/v0.1.29-test.29)** (3 December 2026): updates came from a different place from this version until 0.1.38 (see the note at the top of this list)
- **[NOTORYX Ops 0.1.28 test 28](../../releases/tag/v0.1.28-test.28)** (28 November 2026): the two sharing cards in Settings are now one, "Share with meshmayhem.org", with two switches (Live activity and 7-day totals, both off until you turn them on) and a status line that says when a switch is ticked but not saved yet
- **[NOTORYX Ops 0.1.27 test 27](../../releases/tag/v0.1.27-test.27)** (28 November 2026): opt-in network activity summary (Settings › Sharing, off until you turn it on) that adds what the station radio hears to the "NOTORYX network" numbers on meshmayhem.org: packet count, best signal, most hops and short scrambled node IDs, never names, messages, keys or positions
- **[NOTORYX Ops 0.1.26 test 26](../../releases/tag/v0.1.26-test.26)** (28 November 2026): node telemetry history chart, reachability label on each node, Who Relays Me panel (which repeaters carry the station's traffic), relay attribution on received packets, battery % on nodes, RSSI and SNR on nodes and in the packet log, path trace map view, node clustering on the map, region labels on the map, and a contact-key change warning
- **[NOTORYX Ops 0.1.24 test 25](../../releases/tag/v0.1.24-test.25)** (27 November 2026): Help › User Guide opens the public guide
- **[NOTORYX Ops 0.1.23 test 24](../../releases/tag/v0.1.23-test.24)** (27 November 2026): Find a route lists the radio's contacts
- **Add-ons with 0.1.55:** Community 0.1.0, Meshtastic 0.2.0 and Reticulum 0.1.3

## User guide

The **[user guide](USER_GUIDE.md)** covers installing on a Pi, Linux, Mac, Windows or Docker, every page and setting, airtime and security. In the Mac app it's under **Help → NOTORYX Ops User Guide**.

## Which file

| File | For |
|---|---|
| `notoryx-ops-<version>-pi.tar.gz` | Raspberry Pi or other Debian-based Linux. Unpack, then `sudo ./install.sh` (and `./kiosk.sh` for a touchscreen) |
| `notoryx-ops-<version>-linux.deb` | Debian, Ubuntu, Mint or Raspberry Pi OS with a desktop. Install it, then open NOTORYX Ops from the applications menu |
| `notoryx-ops-<version>-linux.tar.gz` | Any other Linux desktop. Unpack, then run `./install.sh` (no sudo) |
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

## Reticulum add-on (optional)

`notoryx_ops_reticulum-<version>-py3-none-any.whl` gives the station a Reticulum address and end-to-end encrypted LXMF direct messages. It stays off until an admin turns it on. The easiest way to install any add-on is **Settings → Updates and add-ons** in the dashboard. The add-on's own code is MIT. It installs Reticulum and LXMF, which are under the Reticulum License.

## Community add-on (optional)

`notoryx_ops_community-<version>-py3-none-any.whl` adds forums and a group chat to the station, for people you invite. It needs NOTORYX Ops 0.1.48 or newer. Install it under **Settings → Updates and add-ons**, turn accounts on under **Settings → Accounts**, then open **Community** and make an invite link.

- Nothing is transmitted on a radio or sent to the internet. People reach it in a browser, over the station's own network.
- Posts aren't encrypted: whoever runs the station computer can read them, including private boards.
- Use HTTPS if people join over a network you don't trust.
- Make invite links from the address your members will use. A link made at `localhost` works only on that computer.
- Chat messages are erased after 7 days. **Go dark** doesn't close the community.

## Status

Test builds. What has been checked on real hardware:

- **Station:** a Mac station with a MeshCore companion radio over Bluetooth: live packets, the map, stale nodes, the ignore list and range rings.
- **Hazard reports:** a report and its all-clear sent on a test channel, the repeater echo heard once and not duplicated.
- **Meshtastic add-on:** connecting to the station's own Meshtastic radio, reading and changing settings on a second node over the air, renaming it, setting a favourite, rebooting it, and the channel bridge in both directions without echo loops.

- **Fleet:** logging in to a repeater you own and reading its battery, noise, uptime, firmware and neighbours on a schedule.
- **Reach:** who can hear the station and traces through one and two repeaters.
- **SARNEG decoding:** checked on the installed 0.1.8 Mac build with demo messages (not yet with messages heard over the air).

Not yet checked on hardware: the SOS alarm with messages from the phone apps, radio sharing with device approval, Meshtastic direct messages, the Reticulum add-on, Find a route, the kiosk script on a Pi, teams on the radio, and applying settings templates through the add-on.

## Problems or ideas

Open an issue on this repo.

---
🛠️ AI-assisted: built with Anthropic's Claude, directed and reviewed by [BaconDisk22](https://github.com/BaconDisk22). Checked by automated tests and CI; review before relying on it.

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

NOTORYX Ops is software that controls a radio. It doesn't certify a transmitter, grant a license or decide whether a setting is legal. You are responsible for what your radio transmits. Before you transmit, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you. A region, a preset or a channel name in the app, or a frequency such as 915 MHz, is not proof of compliance.

- **United States, license-free use (FCC Part 15):** check the equipment authorization for your device and follow its conditions on antenna, power, installation and RF exposure. Being inside 902–928 MHz doesn't make every radio, antenna, power level, bandwidth or operating mode legal. Part 15 devices must not cause harmful interference and must accept any they receive. If the FCC tells you to stop because of harmful interference, stop until it is fixed.
- **Amateur radio (FCC Part 97):** if you operate under amateur rules instead, you need the right license and must follow the rules on bands, station identification and permitted traffic. Messages encoded to obscure their meaning are restricted, so don't assume that mesh encryption is allowed on amateur bands. SARNEG code words hide meaning too, so don't use them on amateur bands.
- **Outside the United States:** follow your own regulator. Frequencies, power, antenna limits, permitted modes and duty-cycle limits differ, so don't copy settings from another country without checking.
- **Automatic transmissions:** timed repeater checks and the Meshtastic bridge transmit by themselves once you turn them on. Only manage repeaters you own or have permission to manage.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247) and [§ 97.113 (prohibited amateur transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Off-grid doesn't mean anonymous.** The map, packet feed and messages can show other people's names, positions and traffic. Before you share an export, log or screenshot, take out private messages, node IDs, addresses, locations and keys.
- **Your data.** Settings and station data are stored on the computer that runs the station. Map tiles, CoreScope servers, MQTT brokers, alerts and live network stats contact outside services when you use them. Don't put the dashboard on the public internet without protecting it.
- **Estimates only.** Coverage, line of sight and relay suggestions are predictions, not measurements.
- **Testing is limited.** These are test builds. The SOS alarm with messages from the phone apps and the fleet tools on real repeaters haven't been checked on hardware.
- **Not for emergencies or life safety.** SOS, check-ins and alerts only reach people on the mesh who are in range. They don't contact 911 or any emergency service, and delivery is never guaranteed. Carry another way to call for help, such as a phone, a satellite messenger or a locator beacon.
<!-- disclaimer:end -->
