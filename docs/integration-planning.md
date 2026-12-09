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

## Backlog

- **Garage door integration — deferred.** Revisit once the opener model is available. No controller has been selected and no garage automation has been configured.
