# Home Assistant on Synology

I deployed Home Assistant Container on a Synology DS224+ using DSM Container Manager. Keeping it on the NAS lets my Raspberry Pi continue running [MagicMirror](https://github.com/jmsshin/raspberry-pi-magic-mirror) independently.

## Deploy

1. In DSM File Station, create `docker/homeassistant` and its `config` subfolder before creating the project.
2. In **Container Manager → Project → Create**, use `docker/homeassistant` as the project directory and upload [`compose.yaml`](compose.yaml). Replace the example timezone if needed. Leave the Web Station portal off.
3. Start the project and open `http://<nas-lan-address>:8123` from the local network. Do not forward the port on your router.

Host networking supports LAN device discovery. The `config` directory persists across container replacements. It may contain credentials and instance data, so back it up privately and keep it out of Git.

## What I verified

The first launch failed because DSM required the bind-mount source directory to exist. Creating `config` and rebuilding the existing project fixed it. The web UI and onboarding endpoint responded on the LAN, and initial account setup was completed.

Next milestone: add a noncritical device, verify it manually, and document one simple automation with example values.

To pause the deployment, stop the project in Container Manager. Keep the `config` directory so you can resume without repeating onboarding.
