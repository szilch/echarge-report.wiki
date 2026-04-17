# Configuration

Settings are stored in `~/.echarge-report/config.yml` in YAML format. They can also be set using the CLI `config-set` commands (which support nested keys using dot-notation, e.g., `wallbox.goe.cloud.serial`).

## Environment Variables

All configuration keys can also be set via environment variables. The mapping follows these rules:

1. Prefix with `ECHARGEREPORT_`
2. Convert all dots (`.`) to underscores (`_`)
3. Convert to uppercase

**Example:** `wallbox.goe.cloud.token` becomes `ECHARGEREPORT_WALLBOX_GOE_CLOUD_TOKEN`.

## General Settings

| Parameter / Key | Requirement | Description                                                     |
| --------------- | ----------- | --------------------------------------------------------------- |
| `licenseplate`  | Optional    | License plate to show on the report                             |
| `driver`        | Optional    | Name of the driver to show on the report                        |
| `kwhprice`      | Optional    | Price per kWh (e.g., `0.38`)                                    |

## go-e Charger Settings (Nested under `wallbox.goe`)

**Important:** For go-e chargers, you must configure either the **Cloud API** (`wallbox.goe.cloud.token` and `wallbox.goe.cloud.serial`) OR the **Local API** (`wallbox.goe.local.apiUrl`).
| Parameter / Key | Requirement | Description |
| ------------------------- | -------------------- | --------------------------------------------------------------- |
| `wallbox.goe.cloud.token` | **Required (Cloud)** | Your Wallbox Cloud API Token |
| `wallbox.goe.cloud.serial`| **Required (Cloud)** | Your wallbox serial number |
| `wallbox.goe.local.apiUrl`| **Required (Local)** | The URL to your local Wallbox API (e.g., `http://192.168.1.50`) |
| `wallbox.goe.chipIds`     | Optional             | Comma-separated list of RFID chips to filter (e.g., `1,MyChip`) |

## Home Assistant Settings (Nested under `smarthome.homeassistant`)

| Parameter / Key                           | Requirement | Description                                                  |
| ----------------------------------------- | ----------- | ------------------------------------------------------------ |
| `smarthome.homeassistant.wsHost`           | Optional    | Home Assistant URL (e.g., `ws://homeassistant.local:8123`) |
| `smarthome.homeassistant.token`           | Optional    | Home Assistant Long-Lived Access Token                       |
| `smarthome.homeassistant.milageSensorId` | Optional    | HA Sensor ID for mileage (e.g., `sensor.car_mileage`)        |

## Mail Settings (Nested under `mail`)

| Parameter / Key | Requirement | Description                  |
| --------------- | ----------- | ---------------------------- |
| `mail.host`     | Optional    | SMTP Mail Host               |
| `mail.port`     | Optional    | SMTP Mail Port (e.g., `587`) |
| `mail.username` | Optional    | SMTP Username                |
| `mail.password` | Optional    | SMTP Password                |
| `mail.from`     | Optional    | Sender Email                 |

## PDF Attachments (Stromvertrag, etc.)

Any `.pdf` files placed directly in the configuration directory (e.g., `~/.echarge-report/`) will be automatically discovered and can be attached to the report. This is particularly useful for attaching your electricity contract (*Stromvertrag*) or other relevant documentation to your charging reports.

To actively attach these files, you must run the `report` command with the `--attach-pdfs` flag (which also requires the `--pdf` flag).

**Example:**
```bash
echarge-report report --pdf --attach-pdfs
```

## Example `config.yml`

Below is a complete example of a `config.yml` file with all available options. You can use this as a template for your own configuration.

```yaml
# General settings
licenseplate: "W-XY-123" # Shown in the report
driver: "Max Mustermann" # Name of the driver
kwhprice: 0.35 # Price per kWh in EUR (e.g. 0.35)

# Wallbox configuration
wallbox:
  goe:
    # --- Option 1: Cloud API (requires serial and token) ---
    cloud:
      serial: "123456" # Your wallbox serial number
      token: "your-token" # Your go-e Cloud API token
    # --- Option 2: Local API (requires local URL, ignores cloud if set) ---
    local:
      apiUrl: "http://192.168.1.50"
    chipIds: "12345,MyRFID" # Optional: Comma-separated list of RFID tags to filter for

# Smart Home / Mileage tracking
smarthome:
  homeassistant:
    wsHost: "ws://homeassistant.local:8123" # Your HA URL
    token: "your-long-lived-access-token" # Your HA Access Token
    milageSensorId: "sensor.car_mileage" # The entity ID of your mileage sensor

# Email reporting settings
mail:
  host: "smtp.example.com" # SMTP Server host
  port: 587 # SMTP Port (usually 587 or 465)
  username: "user@example.com"
  password: "secure-password"
  from: "sender@example.com" # Sender address
  to: "recipient@example.com, second@example.com" # Recipients (comma-separated)
```
