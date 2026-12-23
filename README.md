# ESP32-A1S Encrypted Sendspin Audio Source

[![ESPHome Version](https://img.shields.io/badge/ESPHome-2026.11%2B-blue.svg)](https://esphome.io/)
[![Framework](https://img.shields.io/badge/Framework-ESP--IDF-red.svg)](https://docs.espressif.com/projects/esp-idf/)
[![Security](https://img.shields.io/badge/Security-Noise_KKpsk2_Encrypted-green.svg)](https://noiseprotocol.org/)
[![Server](https://img.shields.io/badge/Compatible-Music_Assistant-orange.svg)](https://music-assistant.io/)
[![License](https://img.shields.io/badge/License-GPLv3%20%2F%20MIT-lightgrey.svg)](LICENSE)

<br>

[![Buy Me A Coffee](https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/raineworks)

<br>

An ESPHome configuration that turns the **Ai-Thinker ESP32-A1S Audio Kit** (Everest ES8388 variant) into an encrypted **Sendspin audio source**. Play a turntable, CD player or any other line-level source through [Music Assistant](https://music-assistant.io/) and synchronized Sendspin speakers.

Full guides are in the [documentation](docs/README.md): hardware, installation, configuration, Music Assistant, encryption and troubleshooting.

## Features

- **Built on ESPHome's own components.** ESPHome's `sendspin` source role streams the ADC, so there is no external component to install or keep up to date.
- **Encrypted.** Sendspin traffic, control and audio, uses `Noise_KKpsk2`, and the device keeps its identity and pairings across reboots.
- **Clean line-level capture.** The boot step corrects the ES8388's framing, gain, automatic level control and noise gate for music rather than voice. See [ES8388 registers](docs/reference/registers.md).
- **Turntable autostart.** A level sensor reports to Music Assistant when a signal appears and when it has been silent for 20 seconds, so playback can start when the stylus drops and stop when the record ends.
- **Two inputs.** The 3.5 mm line-in jack (`LINE2`, the default) or the onboard microphones (`LINE1`), from Home Assistant.

## Getting started

1. Use ESPHome 2026.11.0 or newer, and put your Wi-Fi credentials in `secrets.yaml` (`wifi_ssid`, `wifi_password`).
2. Copy [`a1s-sendspin-source.yaml`](a1s-sendspin-source.yaml) into your ESPHome directory, then compile and flash it.
3. Check the boot log's I²C scan finds `0x10` (the ES8388).
4. Copy the `Pairing Token` entity's value, and pair **A1S Sendspin Source** with it in Music Assistant (2.11 or newer) under **Settings → Players**.

Step by step: [Installation](docs/installation.md) and [Using it with Music Assistant](docs/music-assistant.md). Updating from v2 means editing your YAML and pairing again; see [Updating from v2](docs/installation.md#updating-from-v2).

## Hardware

| Signal | ESP32 GPIO | Notes |
| :--- | :--- | :--- |
| I²C SDA | `GPIO33` | Codec control, ES8388 at `0x10` |
| I²C SCL | `GPIO32` | Codec control |
| I²S MCLK | `GPIO0` | Master clock |
| I²S BCLK | `GPIO27` | Bit clock |
| I²S LRCLK | `GPIO25` | Word select |
| I²S DIN | `GPIO35` | ADC data from the codec |

Boards whose scan reports `0x1A` have the AC101 codec and aren't supported. The firmware is capture-only: ESPHome's `i2s_audio` has no full-duplex mode, so don't add a speaker on the same bus. See [Hardware](docs/hardware.md).

## Releases

Every push to `master` runs the [Release workflow](.github/workflows/release.yml), which reads the [Conventional Commits](https://www.conventionalcommits.org/) since the last `vX.Y.Z` tag and publishes a GitHub release when one of them calls for it. See [Development](docs/development.md#releases).

## License and credits

- Configuration by [Raine Petersen](https://github.com/raine-works).
- Built on [ESPHome](https://github.com/esphome/esphome) (MIT and GPLv3) and its `sendspin` component, which uses [`sendspin-cpp`](https://github.com/Sendspin/sendspin-cpp) (Apache 2.0).
- Implements the open [Sendspin specification](https://sendspin.io) and works with [Music Assistant](https://music-assistant.io).
