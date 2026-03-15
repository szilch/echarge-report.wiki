# Using Docker

You can run `echarge-report` periodically as a cron job inside a lightweight Docker container. There are two ways to configure the container: using environment variables in the `docker-compose.yml` file, or by providing your existing [config.yml](Configuration.md#example-configyml) file via a volume mount.

## Option A: Using Environment Variables (Recommended for pure Docker)

Configure everything directly within your `docker-compose.yml`:

```yaml
version: "3.8"

services:
  echarge-report-cron:
    image: ghcr.io/szilch/echarge-report:latest
    container_name: echarge-report-cron
    restart: unless-stopped
    volumes:
      # Mount a local 'data' directory to attach existing PDFs
      - ./data:/home/echarge-report/.echarge-report
    environment:
      # CRON_EXPRESSION syntax: "min hour day month weekday"
      # Default "0 12 1 * *" generates the report on the 1st of every month at 12:00
      - CRON_EXPRESSION=0 12 1 * *

      # This is the CLI command executed periodically
      - CRON_COMMAND=/app/echarge-report report --pdf --attach-pdfs --send-mail

      # Define your configuration variables here:
      - ECHARGEREPORT_WALLBOX_GOE_CLOUD_SERIAL=your_serial_number
      - ECHARGEREPORT_WALLBOX_GOE_CLOUD_TOKEN=your_cloud_token
```

## Option B: Using a Configuration File

If you have already configured the tool locally, you can simply reuse your [config.yml](Configuration.md#example-configyml) file.
Place your [config.yml](Configuration.md#example-configyml) file inside the `./data` folder and mount it into the container. `echarge-report` will automatically read it. You only need to define the CRON variables in your `docker-compose.yml`:

```yaml
version: "3.8"

services:
  echarge-report-cron:
    image: ghcr.io/szilch/echarge-report:latest
    container_name: echarge-report-cron
    restart: unless-stopped
    volumes:
      # The container will read your ./data/config.yml file
      - ./data:/home/echarge-report/.echarge-report
    environment:
      - CRON_EXPRESSION=0 12 1 * *
      - CRON_COMMAND=/app/echarge-report report --pdf --attach-pdfs --send-mail
      # Everything else is read from the mounted config file
```

## Starting the Container

1. Create the `data` directory next to your `docker-compose.yml`: `mkdir data`
2. If using Option B, copy your config file: `cp ~/.echarge-report/config.yml ./data/`
3. **If using `--attach-pdfs`**: Place all PDF files you want to merge (e.g., your electricity contract) directly into the newly created `./data` directory. The container will automatically pick them up.
4. Start the container in the background:
   ```bash
   docker-compose up -d
   ```
5. Check the logs:
   ```bash
   docker-compose logs -f
   ```
