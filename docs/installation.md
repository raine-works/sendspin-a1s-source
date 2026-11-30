# Installation

## Before you start

- ESPHome 2026.11.0 or newer (the configuration sets `min_version: 2026.11.0`). It's the first release whose `sendspin` component has a source role.
- Wi-Fi credentials in your ESPHome `secrets.yaml`:

  ```yaml
  wifi_ssid: "YourNetworkSSID"
  wifi_password: "YourNetworkPassword"
  ```

- A board with the ES8388 codec. See [Hardware](hardware.md).

## Add the configuration

Copy `a1s-sendspin-source.yaml` from the [latest release](https://github.com/raine-works/sendspin-a1s-source/releases) into your ESPHome directory. It uses only ESPHome's own components, so nothing else is downloaded from this repository.

The device is named `a1s-sendspin-source`, with the friendly name “A1S Sendspin Source”. Change `name` and `friendly_name` under `esphome:` if you want something else; Music Assistant shows the friendly name.

## Compile and flash

### From the ESPHome dashboard

1. If you're updating from an earlier build, open the card's menu and choose **Clean Build Files**.
2. Choose **Install**, then **Wirelessly**, or connect over USB for the first flash.

### From the command line

```bash
esphome clean a1s-sendspin-source.yaml
esphome run a1s-sendspin-source.yaml
```

## After flashing

1. Open the device log and check the I²C scan reports `0x10`.
2. Copy the `Pairing Token` entity's value, then pair the device in Music Assistant. See [Using it with Music Assistant](music-assistant.md).

## Updating

Replace your copy of `a1s-sendspin-source.yaml` with the one from the new release, keeping any changes you made (name, threshold), then clean the build files and flash.

## Updating from v2

v2 used an external component from this repository; v3 uses ESPHome's built-in one.

1. Update ESPHome to 2026.11.0 or newer.
2. Replace your YAML with the v3 example. Remove the `external_components` entry for `raine-works/sendspin-a1s-source`.
3. If you changed the line sensing options, move them to the new places: `signal_threshold` is the number in the `Audio Signal` lambda, `debounce_duration` is `delayed_on` and `silence_timeout` is `delayed_off`. See [Configuration](configuration.md#line-sensing).
4. `codec`, `chunk_duration`, `capture_buffer`, `opus_bitrate` and `opus_complexity` no longer exist: the stream is PCM with the library's defaults.
5. Clean the build files, flash, and pair the device with Music Assistant again. v3 keeps its identity in ESPHome's preferences rather than v2's NVS namespace, so it starts with a new one.
