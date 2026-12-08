# Integration planning

The Home Assistant mobile app can be used to access the instance without changing the container setup. Mobile sign-in does not give the server access to the phone's Bluetooth radio.

| Integration type | What to check first |
| --- | --- |
| Bluetooth temperature sensor | Check the model in the [Govee Bluetooth compatibility list](https://www.home-assistant.io/integrations/govee_ble/). For a NAS container without Bluetooth access, an [ESPHome Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/) can relay readings over the LAN. |
| Garage door | Home Assistant [removed its myQ cloud integration](https://www.home-assistant.io/blog/2023/11/06/removal-of-myq-integration/). Check the opener's own model against the [ratgdo feature matrix](https://paulwieland.github.io/ratgdo/01_features.html) before choosing a local controller. Start by verifying door status before enabling control or automation. |

These are compatibility notes, not a record of installed integrations. Keep device identifiers, camera URLs, and live configuration out of the public repository.

## Backlog

- **Garage door integration — deferred.** Revisit once the opener model is available. No controller has been selected and no garage automation has been configured.
