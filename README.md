# BirdNET Panel

An ESPHome "now showing" panel for [BirdNET-Go](https://github.com/tphakala/birdnet-go). It polls the BirdNET-Go REST API and renders the latest bird detection on a small desk display: common name, scientific name, a confidence bar, a photo of the species, and a stats screen with today / all-time top-5 lists.

Built for a **Guition JC3248W535C** dev board (ESP32-S3-WROOM-1 N16R8, 3.5" 320×480 AXS15231 QSPI display with capacitive touch).

![Field-guide styled plate showing one detection at a time](docs/screenshot.png)
<!-- Add a photo of the running panel at docs/screenshot.png, or remove this line. -->

## Features

- **HTTP polling (Path B):** queries `/api/v2/detections/recent` every 10s, no MQTT or HA dependency required.
- **Detection plate:** large serif common name, Latin name, 1–5 confidence rating dots, confidence ribbon, and a per-species photo fetched from an image proxy.
- **Touch carousel:** tap to cycle through the last 5 above-floor detections, then a stats screen.
- **Stats screen:** top-5 species today and all-time, also shown when idle.
- **Idle state:** "Quiet since…" after 15 minutes with no detection.
- **Sleep schedule:** backlight off 22:00–07:00 to save power and screen life.
- **Mute toggle:** tap the top-right icon.
- **Home Assistant sensors:** confidence, last bird, species code, and uptime are exposed over the native API.

## Hardware

| Part | Detail |
|------|--------|
| Board | Guition JC3248W535C (ESP32-S3-WROOM-1 N16R8) |
| Display | 3.5" 320×480 AXS15231B, QSPI |
| Touch | AXS15231 capacitive |
| Audio | I2S via NS4168 (reserved for a future version) |

Display driver reference: [Home Assistant community thread](https://community.home-assistant.io/t/guition-3-5-320x480-jc3248w535en-lcd-dev-board-working-example/774022).

## Dependencies

This panel is a client. It expects two services reachable on your LAN (default `192.168.5.31`):

- **BirdNET-Go** on port `8080` — the detection API.
- An **image / stats proxy** on port `8081` — serves `/birdimg/<speciesCode>.jpg` and `/stats/...` endpoints used for the photo and top-5 lists.

Adjust the IP addresses in `birdnet_panel.yaml` (the `api_url` substitution and the hardcoded `192.168.5.31:8081` URLs) to match your setup.

## Setup

> **New to ESPHome or this board?** Follow the step-by-step [Getting Started guide](docs/GETTING_STARTED.md) instead — it covers everything below in more detail, plus troubleshooting.

1. **Install ESPHome** (2024.10.0 or newer):
   ```bash
   pip install esphome
   ```

2. **Create your secrets file** from the template:
   ```bash
   cp secrets.yaml.template secrets.yaml
   ```
   Then fill in `secrets.yaml`:
   - `wifi_ssid` / `wifi_password` — your network.
   - `api_encryption_key` — generate with `openssl rand -base64 32`.
   - `ota_password` — any string; reused for all OTA updates.
   - `fallback_ap_password` — password for the recovery AP.

   `secrets.yaml` is gitignored and must never be committed.

3. **First flash over USB.** Connect the board, hold BOOT and tap RESET to enter the bootloader, then:
   ```bash
   esphome run birdnet_panel.yaml
   ```

4. **Subsequent updates** happen over WiFi (OTA) automatically.

## Configuration

Key knobs live in the `substitutions:` block at the top of `birdnet_panel.yaml`:

| Key | Default | Meaning |
|-----|---------|---------|
| `api_url` | `http://192.168.5.31:8080/...` | BirdNET-Go recent-detections endpoint |
| `confidence_floor` | `0.50` | Minimum confidence to display |
| `idle_threshold_min` | `15` | Minutes of silence before the idle screen |
| `poll_interval` | `10s` | How often to poll the API |

Timezone is set to `Australia/Melbourne` in the `time:` block; change it for your locale.

## Status

Text and photo rendering are working. Audio playback is reserved for a future version. See the inline comments in `birdnet_panel.yaml` for the version history of the render and carousel logic.

## License

MIT — see [LICENSE](LICENSE).
