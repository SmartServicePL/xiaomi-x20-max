<div align="center">

<img src="custom_components/xiaomi_x20_max/brand/icon@2x.png" alt="X20 Max (Smart Service)" width="160">

# X20 Max (Smart Service)

### Unofficial Home Assistant integration for the X20 Max robot vacuum (`xiaomi.vacuum.d109gl`) with the Omni station.

<br>

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SmartServicePL&repository=xiaomi-x20-max&category=integration)

[![Version](https://img.shields.io/github/v/release/SmartServicePL/xiaomi-x20-max?style=flat-square&label=version)](https://github.com/SmartServicePL/xiaomi-x20-max/releases)
[![HACS](https://img.shields.io/badge/HACS-Custom-41bdf5?style=flat-square)](https://hacs.xyz/)
![Home Assistant](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSmartServicePL%2Fxiaomi-x20-max%2Fmain%2Fhacs.json&query=%24.homeassistant&label=Home%20Assistant&color=41bdf5&style=flat-square&logo=homeassistant&logoColor=white)

[Polski](README.md) · **English**

</div>

---

> [!NOTE]
> Not affiliated with, endorsed by or sponsored by Xiaomi. The integration uses the OAuth client of the official Xiaomi Home integration and is distributed for personal, non-commercial use with Home Assistant only (see [LICENSE_XIAOMI.md](LICENSE_XIAOMI.md)). Product names are used only to identify the supported device.

## Features

- **Vacuum control:** start, pause, stop, locate, return to base; cleaning mode, suction, water level, 1–3 passes and route selection.
- **Room cleaning** by ID or name from the active map (`xiaomi_x20_max.clean_rooms`) and Home Assistant areas (`vacuum.clean_area`). The action waits for the start to be confirmed and reports an error when the robot does not start.
- **Omni station:** emptying, washing and drying mops, and the other station actions.
- **Robot status:** battery, history, faults, consumable life, current room sensor (when the robot exposes its position).
- **Settings:** carpets, obstacle avoidance, detergent, DND; buttons for mapping and resetting counters.
- **Maintenance notification blueprint** (station, faults, robot not responding, detergent, mops, filter, brushes, dust bag), in Polish or English.

## Requirements

- Home Assistant in the version shown on the badge above or newer;
- the X20 Max robot (`xiaomi.vacuum.d109gl`) added to the Xiaomi Home app;
- the official **Xiaomi Home** integration configured in Home Assistant with the same account and region (it supplies the initial OAuth grant);
- access from Home Assistant to `*.ha.api.io.mi.com` (the integration works through Xiaomi Cloud).

## Installation

### HACS

1. Click **Open in HACS** (button above) or add `https://github.com/SmartServicePL/xiaomi-x20-max` in HACS as a custom repository of type **Integration**.
2. Install **X20 Max (Smart Service)** and restart Home Assistant.

### Manual

Copy the `custom_components/xiaomi_x20_max` folder into the `custom_components` folder of your Home Assistant configuration and restart Home Assistant.

## Configuration

1. **Settings → Devices & services → Add integration** → **X20 Max (Smart Service)** → select the robot.
2. If setup reports an OAuth error, configure or reload the official Xiaomi Home integration first and retry.
3. When Xiaomi rejects the credentials, the integration first fetches newer ones from Xiaomi Home by itself. If that is not possible, Home Assistant shows **Re-authenticate**: sign in again in Xiaomi Home (same account and region), then submit the X20 Max re-authentication.

<details>
<summary>Example: cleaning rooms</summary>

```yaml
action: xiaomi_x20_max.clean_rooms
data:
  entity_id: vacuum.my_x20_max_control
  rooms:
    - Kitchen
    - 10
  mode: vacuum_and_mop
  suction: turbo
  water_level: medium
  passes: 2
  route: careful
```

- Room IDs and names are in the **Rooms** sensor and in the vacuum attributes. IDs are checked against the active map; without a loaded map the action fails.
- For up to 5 minutes the action checks whether cleaning started (when mopping, the robot first washes the mops in the station). The error gives the MIoT status and fault codes.
- The robot always starts with the room where the station is, so list that room first.
- `mode`, `suction`, `water_level`, `passes` and `route` change the robot's global settings and stay after cleaning. Set them explicitly in every automation.
- Home Assistant areas are assigned to the robot's rooms in the vacuum entity settings. After a map change Home Assistant shows a repair issue.

Station actions (`xiaomi_x20_max.station_action`): `empty`, `wash_mops`, `dry_mops`, `leave_station`, `stop_washing`, `stop_drying`, `return_to_wash`.

</details>

**Notification blueprint:** [Import blueprint](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fxiaomi-x20-max%2Fblob%2Fmain%2Fblueprints%2Fautomation%2FSmartServicePL%2Fx20_max_maintenance.yaml). Create one automation per robot and choose your own notification action. Notifications arrive only on real changes.

### Privacy

The integration imports the OAuth grant of the official Xiaomi Home integration once and then refreshes it on its own. It does not store the account password or local device tokens. Credentials stay in Home Assistant and are sent only to Xiaomi Cloud. Diagnostics hide the cloud device ID and room names.

### Limitations

- Communication through Xiaomi Cloud; one Xiaomi account and region per Home Assistant installation.
- The robot is unavailable when Xiaomi Cloud does not answer for 3 minutes or reports the robot offline (checked every 5 minutes).
- Current room only when the cloud returns the robot's position; otherwise `Unknown`.
- No map rendering; no clean/dirty water percentage.
- The **Clear map**, **Partition rooms automatically** and **Start quick mapping** buttons are disabled by default because they change the room IDs used by automations.
- Fault codes have no official list; only codes with a known meaning get a description. `fault_code` stays after the fault is gone (diagnostics only).
- Some MIoT properties are undocumented and may change with the robot's firmware.

> [!CAUTION]
> The `set_property` and `execute_action` services are for advanced users. Incorrect values may change maps or device settings.

## Support

- Bugs and ideas: [GitHub issues](https://github.com/SmartServicePL/xiaomi-x20-max/issues). Attach Home Assistant diagnostics; never attach `.storage` files or tokens.
- Security matters: see [SECURITY.md](SECURITY.md).
- Contact: [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

## License and disclaimer

Integration code under the MIT license, see [LICENSE](LICENSE). This project is not affiliated with Xiaomi. The Xiaomi Cloud interface is used only in personal, non-commercial Home Assistant installations under [LICENSE_XIAOMI.md](LICENSE_XIAOMI.md).

---

<div align="center">

**[smartservice.net.pl](https://smartservice.net.pl)** · [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

<sub>Code under the MIT license; Xiaomi interface under the Xiaomi Home license, personal and non-commercial use only. © Smart Service Tczew.</sub>

</div>
