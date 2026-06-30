# Getting Started

This guide takes you from an unflashed board to a working BirdNET Panel, assuming you have **not** used ESPHome before. If you're already comfortable with ESPHome, the short version in the [README](../README.md#setup) is enough.

Plan for about an hour the first time, most of it waiting on downloads and the first compile.

---

## 1. What you need

**Hardware**

- A **Guition JC3248W535C** board (ESP32-S3-WROOM-1 N16R8, 3.5" 320×480 display). This config is written specifically for it.
- A **USB-C cable that carries data** (not a charge-only cable). This trips people up — if the board never shows up as a serial port, suspect the cable first.
- A computer running Windows, macOS, or Linux.

**Services already running on your network**

This panel is only a display. It does not detect birds itself — it shows what another machine has already detected. Before the panel is useful you need:

1. **[BirdNET-Go](https://github.com/tphakala/birdnet-go)** running somewhere on your LAN, with its web API reachable on port `8080`. That machine has the microphone and does the actual bird identification.
2. **An image / stats proxy** on port `8081` that serves bird photos (`/birdimg/<speciesCode>.jpg`) and the top-5 stats endpoints. This is a small companion service; if you don't run one yet, the panel still works but shows a placeholder silhouette instead of photos and blank stats.

Write down the **IP address** of the machine running these. The config assumes `192.168.5.31` — you will almost certainly need to change it. A static IP or DHCP reservation for that machine is strongly recommended so the address doesn't change later.

---

## 2. Install ESPHome

ESPHome is the tool that compiles this config and flashes it onto the board. It's a Python program.

1. Install **Python 3.9+** if you don't have it: <https://www.python.org/downloads/>. On Windows, tick "Add Python to PATH" in the installer.
2. Open a terminal (PowerShell on Windows) and install ESPHome:
   ```bash
   pip install esphome
   ```
3. Check it worked:
   ```bash
   esphome version
   ```
   You need **2024.10.0 or newer**.

> Prefer not to install Python? ESPHome also ships as a Home Assistant add-on and a Docker image. Those work too, but USB flashing is easiest from a plain `pip` install on the computer the board is plugged into.

---

## 3. Get this project onto your computer

```bash
git clone https://github.com/joshnz/esphome-birdnet.git
cd esphome-birdnet
```

(No git? Download the ZIP from the GitHub page's green **Code** button and unzip it.)

---

## 4. Create your secrets file

Your WiFi password and a few keys live in a separate file that is **never** committed to git. Make yours from the template:

```bash
cp secrets.yaml.template secrets.yaml
```

Open `secrets.yaml` in a text editor and fill in every value:

| Field | What to put |
|-------|-------------|
| `wifi_ssid` | Your WiFi network name |
| `wifi_password` | Your WiFi password |
| `fallback_ap_password` | Any password (≥8 chars). Used for a recovery hotspot if WiFi fails. |
| `api_encryption_key` | Run `openssl rand -base64 32` and paste the output. Lets Home Assistant talk to the panel. |
| `ota_password` | Any string you'll remember. Needed for every wireless update. |

> No `openssl`? Any random 32-byte base64 string works. On Windows you can also generate one at the ESPHome dashboard, or use an online "base64 random key" generator for a personal device.

Save the file. Because it matches `secrets.yaml` in `.gitignore`, git will ignore it automatically.

---

## 5. Point the panel at your services

Open `birdnet_panel.yaml`. Near the top is a `substitutions:` block:

```yaml
substitutions:
  api_url: "http://192.168.5.31:8080/api/v2/detections/recent?numResults=5"
  confidence_floor: "0.50"
  idle_threshold_min: "15"
  poll_interval: "10s"
```

Change `192.168.5.31` to the IP you wrote down in step 1.

The image/stats proxy IP (`192.168.5.31:8081`) is also referenced in a few places lower in the file. Search the file for `192.168.5.31` and update every occurrence to your IP. (If the proxy and BirdNET-Go run on the same machine, that's the same address with a different port.)

While you're here you can tweak the timezone — search for `timezone:` and set it to your locale (e.g. `Europe/London`).

---

## 6. First flash (over USB)

The very first flash must happen over a cable. After that, updates go wirelessly.

1. Plug the board into your computer with the data USB-C cable.
2. Put the board into bootloader mode: **hold the BOOT button, tap RESET, then release BOOT.**
3. Run:
   ```bash
   esphome run birdnet_panel.yaml
   ```
4. The first time, ESPHome downloads a toolchain and compiles — this can take **5–15 minutes**. Later builds are much faster.
5. When prompted, pick the **serial / USB port** (on Windows it looks like `COM3`).

When it finishes, the panel reboots and you should see the header strip and either a detection or "AWAITING FIRST SIGHTING".

---

## 7. After the first flash: wireless updates

Once the panel is on your WiFi, you no longer need the cable. Edit the YAML, then run the same command — ESPHome will offer the device **over the network (OTA)**:

```bash
esphome run birdnet_panel.yaml
```

Choose the wireless option when prompted. (This is where the `ota_password` from step 4 is used.)

---

## 8. Using the panel

- **Tap anywhere** to cycle through the last 5 detections, then a stats screen, then back to the newest.
- **Tap the top-right icon** to toggle mute.
- The backlight turns **off 22:00–07:00** automatically to save the screen. Change those hours in the `time:` → `on_time:` block.
- After 15 minutes with no new bird, it shows the **idle / stats** screen.

---

## Troubleshooting

**The board doesn't appear as a serial port.**
Use a different USB-C cable (many are charge-only). Try a different port. Make sure you entered bootloader mode (hold BOOT, tap RESET).

**Compile fails complaining about the ESPHome version.**
Run `pip install --upgrade esphome`. This config needs 2024.10.0+.

**Panel boots but always says "STATION QUIET" / no detections.**
The panel can't reach BirdNET-Go. Check the IP in `api_url`, that BirdNET-Go is running, and that you can open `http://<that-ip>:8080/api/v2/detections/recent?numResults=5` in a browser on the same network.

**Detections show but photos are a grey silhouette.**
The image proxy on port `8081` isn't reachable. The panel works fine without it; photos just fall back to a placeholder.

**It connects but the screen is blank or garbled.**
This config is tuned for the specific Guition JC3248W535C board. A different revision or display can need different pins — check the [display driver reference thread](https://community.home-assistant.io/t/guition-3-5-320x480-jc3248w535en-lcd-dev-board-working-example/774022).

**Lost the OTA password / can't update wirelessly.**
Reflash once over USB (step 6) with the password set in `secrets.yaml`.

---

## Where to go next

- ESPHome documentation: <https://esphome.io/>
- BirdNET-Go: <https://github.com/tphakala/birdnet-go>
- The inline comments in `birdnet_panel.yaml` explain how the rendering and touch carousel work, version by version.
