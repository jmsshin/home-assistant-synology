# Integration planning

The Home Assistant mobile app can be used to access the instance without changing the container setup. Mobile sign-in does not give the server access to the phone's Bluetooth radio.

| Integration type | What to check first |
| --- | --- |
| Bluetooth temperature sensor | Check the model in the [Govee Bluetooth compatibility list](https://www.home-assistant.io/integrations/govee_ble/). For a NAS container without Bluetooth access, an [ESPHome Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/) can relay readings over the LAN. |
| Garage door | Home Assistant [removed its myQ cloud integration](https://www.home-assistant.io/blog/2023/11/06/removal-of-myq-integration/). Check the opener's own model against the [ratgdo feature matrix](https://paulwieland.github.io/ratgdo/01_features.html) before choosing a local controller. Start by verifying door status before enabling control or automation. |

Keep planning notes distinct from verified deployments. Keep device identifiers, camera URLs, and live configuration out of the public repository.

## Room climate relay

The Raspberry Pi running MagicMirror also receives Bluetooth LE advertisements from a Govee H5179 that advertises as `GV5179`. A small systemd-managed relay reads the sensor through BlueZ and publishes temperature, humidity, and battery to a password-protected Mosquitto broker. Home Assistant Container on the Synology subscribes over the LAN using MQTT discovery. The NAS does not need a Bluetooth adapter or access to the Pi's MagicMirror configuration.

- Use an allowlisted sensor and separate publisher and subscriber credentials. Publish discovery configuration as retained messages, but do not retain measurement values. Configure Home Assistant to mark the readings unavailable when fresh reports stop.
- Use a separate Home Assistant dashboard with current conditions and two 24-hour history graphs. Companion app notifications can link directly to the dashboard. Register each recipient's phone before adding it to the automation.
- Verified that decoded measurements reached Home Assistant and that its history contained recorded readings. No router port forwarding is required for the local setup. Keep broker credentials, Bluetooth addresses, local host addresses, and household schedules out of Git.

- Historical CSV exports can be aggregated into hourly minimum, mean, and maximum values and imported through the Recorder statistics API. Skip hours already recorded by Home Assistant. A Statistics Graph can display the imported history, and removing fixed temperature bounds lets the axis adapt as the time window changes.

## Siri and HomeKit

HA's HomeKit Bridge (Include mode, only the room temperature sensor) lets Siri read the room temperature after pairing in Apple Home. It runs inside the HA container and is LAN-only; remote Siri needs a home hub. The bridge may complain about an "uncertified accessory" during pairing, and pairing can briefly appear to time out; it is expected for non-certified bridges.

## One-tap dashboard shortcut

An iOS Shortcut using Home Assistant > Open Page can open a specific dashboard view from the Home Screen. If the app loops on connection or location prompts, grant Location "While Using the App" rather than "Allow Once". The Overview uses a large markdown card for temperature and humidity so the key numbers are readable at a glance.

## Smart plug scheduling (Tapo P110M)

Tapo P110M plugs are added through the TP-Link Smart Home integration. Newer firmware uses TPAP encryption; update the firmware and toggle Third-Party Compatibility in the Tapo app so HA can connect. If broadcast discovery from a host-network container does not find the plug, add it by IP. Credentials are entered in the HA UI and never stored in Git. One automation turns the plugs on at 07:00 and off at 23:00 local time, with a startup catch-up that sets the state to match the time of day. The plugs expose switch and energy-monitoring entities. Reserve the plugs' addresses in DHCP.
## Backlog

- **Garage door integration — deferred.** Revisit once the opener model is available. No controller has been selected and no garage automation has been configured.
