# HA-blueprints

Home Assistant automation blueprints.

## Philips Hue Dimmer Gen 1 — Zigbee2MQTT + DeviceSide

> [!WARNING]
> Experimental and untested. DeviceSide action names, target parameters and MQTT triggers may require adjustments. Single automation mode may ignore other button events during the double-click window.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwouterokkerse%2FHA-blueprints%2Fblob%2Fmaster%2Fblueprints%2Fhue_dimmer_deviceside.yaml)

### Requirements
- Home Assistant
- Zigbee2MQTT
- Philips Hue Dimmer Switch Gen 1
- [DeviceSide](https://github.com/DeviceSide/DeviceSide)

### Controls
| Button | Action |
| --- | --- |
| Top | Toggle lights |
| Up / down short press | Brightness step (default 10%) |
| Up / down hold | DeviceSide smooth dimming |
| Hold release | Stop dimming |
| Bottom single / double press | Configurable actions |

Import the blueprint, select the remote and lights, configure the bottom button actions and save. Verify DeviceSide actions in Developer Tools and check automation traces.

Feedback and contributions are welcome.

## Philips Hue Dimmer Gen 2 — Zigbee2MQTT + DeviceSide

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwouterokkerse%2FHA-blueprints%2Fblob%2Fmaster%2Fblueprints%2Fhue_dimmer_v2_deviceside.yaml)

Supports Zigbee2MQTT model 929002398602 (Hue dimmer switch gen 2). The same controls apply, with the bottom Hue button using the off_press_release event. See [Zigbee2MQTT device documentation](https://www.zigbee2mqtt.io/devices/929002398602.html).

> [!WARNING]
> Experimental and not tested on Gen 2 hardware. DeviceSide actions and the exact device selector may require adjustments. Single mode may ignore other button events during the double-click window.
