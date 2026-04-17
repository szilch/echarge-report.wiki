# Usage

The `echarge-report` command-line interface (CLI) provides several commands to interact with your wallbox, manage configuration, and generate charging reports. 

Below you will find a detailed explanation of all available commands and practical examples of how to use them.

## Basic Structure

The basic structure of an `echarge-report` command is:

```bash
echarge-report [command] [flags]
```

You can always use the `--help` flag with any command to see more information:

```bash
echarge-report --help
echarge-report report --help
```

---

## Commands

### `version`
Prints the current version of the `echarge-report` tool.

**Example:**
```bash
echarge-report version
```

### `status`
Fetches and displays the current status metrics from the configured wallbox (e.g., vehicle connection state, charging allowed, current power, total energy).

**Example:**
```bash
echarge-report status
```

### `config-set`
Sets a configuration value and persists it permanently.

**Usage:**
```bash
echarge-report config-set <key> <value>
```

**Examples:**
```bash
echarge-report config-set kwh.price 0.35
echarge-report config-set wallbox.goe.cloud.serial 123456
```

### `config-get`
Reads and outputs a stored configuration value.

**Usage:**
```bash
echarge-report config-get <key>
```

**Example:**
```bash
echarge-report config-get kwh.price
```

### `config-list`
Shows all stored configuration values (passwords and tokens will be masked).

**Example:**
```bash
echarge-report config-list
```

### `report`
Generates a charging report. By default, it prints a terminal-friendly summary. You can filter the report by specific months or a date range, export it as a PDF, attach additional PDFs, and send it via email.

**Flags:**
- `--month`: Generates a report for a specific month in `MM-YYYY` format. Defaults to the previous month if omitted.
- `--from-month` & `--to-month`: Start and end months for a multi-month report (e.g., `01-2026`). Both must be used together.
- `--pdf`: Exports the report as a `.pdf` file.
- `--attach-pdfs`: Appends all PDF files from your configuration directory to the newly generated report PDF. Requires `--pdf`.
- `--send-mail`: Sends the generated PDF via email using the configured SMTP settings. Requires `--pdf`.

**Examples:**

1. **Generate a terminal report for the previous month:**
   ```bash
   echarge-report report
   ```

2. **Generate a terminal report for a specific month (February 2026):**
   ```bash
   echarge-report report --month 02-2026
   ```

3. **Generate a multi-month report (January to March 2026):**
   ```bash
   echarge-report report --from-month 01-2026 --to-month 03-2026
   ```

4. **Generate a PDF report:**
   ```bash
   echarge-report report --month 02-2026 --pdf
   ```

5. **Generate a PDF report, attach existing PDFs, and send via email:**
   ```bash
   echarge-report report --month 02-2026 --pdf --attach-pdfs --send-mail
   ```

---

## Global Flags

- `--config`: Used to specify a custom configuration file path instead of the default.
  
  **Example:**
  ```bash
  echarge-report status --config /path/to/my/config.yaml
  ```
