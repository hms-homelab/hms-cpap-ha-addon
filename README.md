# CpapDash add-on repository for Home Assistant

Add this repository to Home Assistant to install CpapDash as an app:

[![Add this repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fhms-homelab%2Fhms-cpap-ha-addon)

Or by hand: **Settings → Apps → ⋮ → Repositories**, then add

```
https://github.com/hms-homelab/hms-cpap-ha-addon
```

## Add-ons in this repository

### [CpapDash](./cpapdash)

Reads your CPAP machine's SD card over WiFi and keeps the whole night on your own
hardware: charts, events, oximetry, PDF reports and native Home Assistant
sensors, with no cloud account anywhere in the path.

Supported architectures: `amd64`, `aarch64`.

## Why this is not in the Marketplace

The Home Assistant Marketplace (HACS, built into Home Assistant since 2026.11)
distributes integrations, dashboard cards, themes and templates. It does not
host apps. A repository URL added under Settings → Apps is the only way an app
reaches a Home Assistant install, which is what this repository is for.

CpapDash needs no custom integration: it publishes MQTT discovery, so Home
Assistant creates the entities itself.

## Source

The service lives at [hms-homelab/hms-cpap](https://github.com/hms-homelab/hms-cpap).
This repository is packaging only.
