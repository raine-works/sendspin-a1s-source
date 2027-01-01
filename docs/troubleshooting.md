# Troubleshooting

## Wrong codec on the board

If the I²C scan reports `0x1A` rather than `0x10`, the board has an AC101 codec and this configuration won't work. See [Hardware](hardware.md#check-the-codec).

## No audio, or noisy, inverted or swapped channels

The firmware writes ES8388 registers at boot to fix the I²S framing and gain. If you removed or changed the `on_boot` lambda, put it back. See [ES8388 registers](reference/registers.md).

If the audio is too quiet or clips, the ADC gain is 0 dB on purpose (`0x09` set to `0x00`). The previous +12 dB setting clipped hot line-level sources at 0 dBFS.

## The input is the wrong one

The `ADC Input` select is set to `LINE2` (the 3.5 mm jack) on every boot. Changing it in Home Assistant lasts until the next boot. `LINE1` is the onboard microphones.

## Drops or stutter

- Check the `WiFi Signal` entity and use 2.4 GHz. The example already disables Wi-Fi power saving.
- Match the time of a drop against the diagnostics: a `Wi-Fi disconnected` warning in the log is a lost link, a new `WiFi BSSID` is a roam to another access point, and an `Uptime` that starts again from zero is a reboot. If none of them changed, the link stalled without dropping: look at channel congestion and the access point.
- Raise the logger's level for the `sendspin` tags to see what the library reports while streaming.

## Pairing

- The `Pairing Token` entity only publishes when the token changes, so it shows one value and then stays quiet.
- After updating from v2 the device has a new identity: pair it again. See [Installation](installation.md#updating-from-v2).

## The build fails

- `min_version` errors: update ESPHome to 2026.11.0 or newer.
- `Platform not found` or a `sendspin` key that isn't recognised: remove the old `external_components` entry for this repository, which shadows ESPHome's built-in `sendspin`.
- After updating, run **Clean Build Files** (or `esphome clean`) before building.

## Autostart never fires

- Watch `Audio Peak Level` while the source plays. If it stays under the threshold (default -42 dBFS), lower the number in the `Audio Signal` lambda.
- Check `Audio Signal` turns on while the source plays.
- Check that **Automatically play line-in on** is set for the device in Music Assistant. See [Using it with Music Assistant](music-assistant.md#autostart-and-autostop).
