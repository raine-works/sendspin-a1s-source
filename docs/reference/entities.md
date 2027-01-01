# Entities and logs

## Home Assistant entities

The example configuration defines these entities, plus the `ADC Input` select from the `es8388` platform.

| Entity | Type | What it shows |
| :--- | :--- | :--- |
| ADC Input | Select | The codec input: `LINE2` (3.5 mm jack, set at every boot) or `LINE1` (onboard microphones) |
| Audio Signal | Binary sensor (`sound`) | Whether a line-in signal is present: on after 200 ms at or above the threshold, off after 20 s below it. Each change is reported to the server |
| Audio Peak Level | Sensor, dBFS, diagnostic | The loudest 100 ms peak in each second. Silence reads -96.0 |
| Pairing Token | Text sensor, diagnostic | The `SP:0...` pairing token, checked every 10 seconds and published only when it changes |
| Sendspin Client ID | Text sensor, diagnostic | The device's Sendspin client ID, derived from its identity key. Music Assistant plays this source as `sendspin://audio_source/<client ID>`. Checked every 10 seconds and published only when it changes |

| WiFi Signal | Sensor, dBm, diagnostic | The Wi-Fi signal strength, measured every 60 seconds |
| WiFi BSSID | Text sensor, diagnostic | The access point the device is connected to. A change means it roamed |
| Uptime | Sensor, seconds, diagnostic | Time since boot, published every 60 seconds. It starts again from zero after a reboot |

## Logs

The `sendspin` hub prints its settings in the device configuration dump at boot: client ID, MAC address, unpaired access, the pairing code method, and the source's sample rate, channels and bit depth. The library logs pairing, connections and streams under its own `sendspin.*` tags.

Each Wi-Fi connect and disconnect logs one warning under the `wifi.link` tag (`Wi-Fi connected`, `Wi-Fi disconnected`).
