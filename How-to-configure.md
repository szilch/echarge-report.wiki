# How to configure

Settings are stored in `~/.echarge-report/config.yml` in YAML format. They can also be set using the CLI `config-set` commands (which support nested keys using dot-notation, e.g., `wallbox.goe.cloud.serial`).

## Environment Variables

All configuration keys can also be set via environment variables. The mapping follows these rules:

1. Prefix with `ECHARGEREPORT_`
2. Convert all dots (`.`) to underscores (`_`)
3. Convert to uppercase

**Example:** `wallbox.goe.cloud.token` becomes `ECHARGEREPORT_WALLBOX_GOE_CLOUD_TOKEN`.

## Wallbox Type Auto-Detection

You no longer need to explicitly set `wallbox_type`. The tool automatically identifies the wallbox type based on the presence of configuration keys (e.g., if any `wallbox.goe.*` keys are set, it defaults to `goe`).

**Important:** For go-e chargers, you must configure either the **Cloud API** (`wallbox.goe.cloud.token` and `wallbox.goe.cloud.serial`) OR the **Local API** (`wallbox.goe.local.apiUrl`).

## General Settings

| Parameter / Key | Requirement | Description                                                     |
| --------------- | ----------- | --------------------------------------------------------------- |
| `chipIds`       | Optional    | Comma-separated list of RFID chips to filter (e.g., `1,MyChip`) |
| `licenseplate`  | Optional    | License plate to show on the report                             |
| `kwhprice`      | Optional    | Price per kWh (e.g., `0.38`)                                    |

## go-e Charger Settings (Nested under `wallbox.goe`)

| Parameter / Key           | Requirement          | Description                                                     |
| ------------------------- | -------------------- | --------------------------------------------------------------- |
| `wallbox.goe.cloud.token` | **Required (Cloud)** | Your Wallbox Cloud API Token                                    |
| `wallbox.goe.cloud.serial`| **Required (Cloud)** | Your wallbox serial number                                      |
| `wallbox.goe.local.apiUrl`| **Required (Local)** | The URL to your local Wallbox API (e.g., `http://192.168.1.50`) |

## Home Assistant Settings (Nested under `smarthome.homeassistant`)

| Parameter / Key                            | Requirement | Description                                                  |
| ------------------------------------------ | ----------- | ------------------------------------------------------------ |
| `smarthome.homeassistant.api`              | Optional    | Home Assistant URL (e.g., `http://homeassistant.local:8123`) |
| `smarthome.homeassistant.token`            | Optional    | Home Assistant Long-Lived Access Token                       |
| `smarthome.homeassistant.milage_sensorid`  | Optional    | HA Sensor ID for mileage (e.g., `sensor.car_mileage`)        |

## Mail Settings (Nested under `mail`)

| Parameter / Key | Requirement | Description                      |
| --------------- | ----------- | -------------------------------- |
| `mail.host`     | Optional    | SMTP Mail Host                   |
| `mail.port`     | Optional    | SMTP Mail Port (e.g., `587`)     |
| `mail.username` | Optional    | SMTP Username                    |
| `mail.password` | Optional    | SMTP Password                    |
| `mail.from`     | Optional    | Sender Email                     |
| `mail.to`       | Optional    | Comma-separated recipient emails |
