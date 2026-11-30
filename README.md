# ESP32-A1S Encrypted Sendspin Audio Source

[![ESPHome Version](https://img.shields.io/badge/ESPHome-2026.11%2B-blue.svg)](https://esphome.io/)
[![Framework](https://img.shields.io/badge/Framework-ESP--IDF-red.svg)](https://docs.espressif.com/projects/esp-idf/)
[![Security](https://img.shields.io/badge/Security-Noise_KKpsk2_Encrypted-green.svg)](https://noiseprotocol.org/)
[![Server](https://img.shields.io/badge/Compatible-Music_Assistant-orange.svg)](https://music-assistant.io/)
[![License](https://img.shields.io/badge/License-GPLv3%20%2F%20MIT-lightgrey.svg)](LICENSE)

<br>

[![Buy Me A Coffee](https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/raineworks)

<br>

High-fidelity ESPHome firmware that transforms the **Ai-Thinker ESP32-A1S Audio Kit** (Everest ES8388 variant) into a dedicated, encrypted **Sendspin Audio Source**. 

Stream pristine line-in audio from turntables, CD players, TV optical/aux outputs, or analog preamps directly into [Music Assistant](https://music-assistant.io/) and synchronized multi-room Sendspin speaker groups with microsecond timing accuracy.

Full guides are in the [documentation](docs/README.md): hardware, installation, configuration, Music Assistant, encryption and troubleshooting.

---

## 🌟 Overview

This repository provides complete, production-ready ESPHome firmware for the Ai-Thinker ESP32-A1S Audio Kit, implementing the official `source@v1` audio capture specification. It features end-to-end `Noise_KKpsk2` transport encryption, persistent cryptographic identity in NVS, low-latency DMA streaming, and hardware-tuned ES8388 codec register configurations for pristine, uncompressed analog audio streaming.

---

## ✨ Features

- **🔐 End-to-End Transport Encryption:** Native `Noise_KKpsk2` handshake with Curve25519 key exchange, ChaCha20-Poly1305 authenticated ciphers, and SHA-256 hash states for all WebSocket control messages and audio chunks.
- **💎 Hi-Fi Line Capture (No Voice Compression):** Custom `on_boot` register overrides configure the ES8388 ADC for transparent line-level audio:
  - Philips I²S framing (`0x0C`) to eliminate Left-Justified bit-shift distortion and channel inversion.
  - Automatic Level Control (ALC) disabled (`0x12` $\rightarrow$ `0x22`) to prevent volume pumping.
  - Voice noise gate disabled (`0x16` $\rightarrow$ `0x00`) to preserve delicate musical decays and quiet passages.
- **🚀 Ultra-Low Latency DMA Engine with Opus & PCM Support:** Supports both broadcast-grade Opus compression (128 kbps, 16 KB/s) and uncompressed 48 kHz / 16-bit stereo PCM streaming (1.536 Mbps). Utilizing ESP32 I²S DMA buffers and a 2,000 ms external PSRAM lock-free SPSC ring buffer to absorb Wi-Fi jitter.
- **⚡ 12× Bandwidth Reduction via Opus:** Highly optimized fixed-point `micro-opus` encoding with working memory in fast internal SRAM reduces Wi-Fi bandwidth by ~92%, packing 40ms chunks into compact single-packet payloads (< 640 B) to eliminate packet fragmentation and dropouts on 2.4 GHz Wi-Fi.
- **⏱️ Sample-Clock Timestamping:** Capture times are derived from a running sample count against a single `esp_timer_get_time()` anchor, so I²S/task-scheduling jitter never reaches the wire (which listeners would hear as speed wobble). Residual drift is corrected with a dead-banded slew capped at 100 ppm, and the timeline only re-anchors after sustained disagreement (i.e. real sample loss).
- **💾 Durable Cryptographic Identity:** Persistent Curve25519 identity keypair and server trust records stored in ESP32 Non-Volatile Storage (NVS). Your `client_id` remains stable across reboots.
- **🔑 Clean Out-of-Band Pairing:** Automatically logs and surfaces the 107-character `SP:0...` pairing token once on boot and exposes it as a deduplicated Home Assistant sensor entity (zero recurring log spam).
- **🎵 Needle-Drop & Signal Autostart (`line_sense`):** Continuous idle listening on the ES8388 ADC detects the needle drop and groove noise in real time. Features lock-free peak amplitude tracking that natively triggers Music Assistant's **Autostart** (to begin streaming to target speakers when the stylus touches down) and **Autostop** (after configurable silence when the record ends).
- **📊 Real-Time Streaming Telemetry:** Active streaming metrics logged periodically in the background (elapsed duration, total KB sent, and write drop count).
- **🎛️ Dual Input Multiplexing:** Easily toggle between the 3.5 mm Aux Line-In jack (`LINE2`, default) and the onboard stereo electret microphones (`LINE1`) via Home Assistant or ESPHome dashboard.

---

## 🛠️ Hardware Requirements & Pinout

This configuration is tailored for the **ESP32-A1S Audio Kit v2.2** equipped with the Everest Semi **ES8388** audio codec.

| Signal | ESP32 GPIO | ES8388 Pin / Function | Notes |
| :--- | :--- | :--- | :--- |
| **I²C SDA** | `GPIO33` | SDA | Codec communication at address `0x10` |
| **I²C SCL** | `GPIO32` | SCL | Clock rate: 50 kHz |
| **I²S MCLK** | `GPIO0` | MCLK | Master clock (256 $\times f_s$) |
| **I²S BCLK** | `GPIO27` | BCLK / SCLK | Bit clock |
| **I²S LRCK** | `GPIO25` | LRCK / DSRCLK | Frame sync / Word select |
| **I²S DIN** | `GPIO35` | ASDOUT (ADC Data Out) | Input-only GPIO (ideal for ADC data) |

> [!IMPORTANT]
> **Codec Variant Verification:**
> Verify that your board mounts the **ES8388** codec. On initial boot, the ESPHome I²C scan must report:
> ```text
> [C][i2c:119]: Found device at address 0x10
> ```
> *(Boards with address `0x1A` mount the AC101 codec, which is incompatible with this driver).*

---

## 🚀 Getting Started

### 1. Configure Wi-Fi Secrets
Ensure your ESPHome `secrets.yaml` contains your Wi-Fi credentials:
```yaml
wifi_ssid: "YourNetworkSSID"
wifi_password: "YourNetworkPassword"
```

### 2. Add Configuration to ESPHome
Copy [`a1s-sendspin-source.yaml`](a1s-sendspin-source.yaml) into your ESPHome directory.

The configuration references this repository as an external component, pinned to a release tag:
```yaml
external_components:
  - source: github://raine-works/sendspin-a1s-source@v2.0.1
    components: [sendspin]
```

To update, change the tag to a newer [release](https://github.com/raine-works/sendspin-a1s-source/releases).

### 3. Compile & Flash

#### Option A: Via Home Assistant ESPHome Dashboard
1. Open the **ESPHome Dashboard** in Home Assistant.
2. If updating from a previous build, click the **three dots (⋮)** on the **A1S Sendspin Source** card and select **Clean Build Files**.
3. Click **Install** → **Wirelessly** (or connect via USB for first flash).

#### Option B: Via ESPHome Command Line
```bash
esphome clean a1s-sendspin-source.yaml
esphome run a1s-sendspin-source.yaml
```

---

## 📱 Pairing with Music Assistant

1. **Power On:** Power the ESP32-A1S board and open the device log.
2. **Retrieve Pairing Token:** 
   * On boot, the log will output your device's unique token:
     ```text
     [I][sendspin.hub]: Pairing Token: SP:0...
     ```
   * Alternatively, view the **`Pairing Token`** entity on the device page in Home Assistant.
3. **Authorize in Music Assistant:**
   * Open **Music Assistant** → **Settings** → **Players / Sources**.
   * Locate **`A1S Sendspin Source`** and click **Setup / Pair**.
   * When prompted for `pairing_token`, paste the `SP:0...` token and click **Next**.
4. **Verified Connection & Streaming:**
   * The log will confirm pairing:
     ```text
     [sendspin.noise_handshake]: Noise handshake complete: server_id=... psk_category=2
     [sendspin.connection]: Noise transport active
     [sendspin.hub]: Connection trust level: USER (Paired)
     ```
   * Once playback or capture is initiated from Music Assistant, streaming starts and logs real-time telemetry every 5 seconds:
      ```text
      [sendspin.source]: Server started stream (codec: PCM, 24000 Hz, 2 ch, 16 bit); internal free: 141224 B, max block: 110592 B; starting microphone
      [sendspin.source]: Streaming: 5s active | 469 KB sent | 0 drops | 0 re-anchors
      [sendspin.source]: Streaming: 10s active | 938 KB sent | 0 drops | 0 re-anchors
      [sendspin.source]: Server stopped stream; duration: 45s, sent: 720 KB, drops: 0; stopping microphone
      ```

---

## ⚙️ Configuration Options

Streaming parameters in [`a1s-sendspin-source.yaml`](file:///Users/rainepetersen/Projects/raineworks/sendspin-a1s-source/a1s-sendspin-source.yaml) are tuned out-of-the-box for optimal 2.4 GHz Wi-Fi reliability:

```yaml
esp32:
  board: esp-wrover-kit
  framework:
    type: esp-idf
    advanced:
      minimum_chip_revision: "3.1"
    sdkconfig_options:
      CONFIG_COMPILER_OPTIMIZATION_PERF: y # Enables -O2 compiler optimization for real-time DSP
  cpu_frequency: 240MHz

microphone:
  - platform: i2s_audio
    id: a1s_adc
    adc_type: external
    i2s_din_pin: GPIO35
    pdm: false
    sample_rate: 24000        # 24 kHz Superwideband stereo (recommended for real-time Opus on ESP32 LX6)
    bits_per_sample: 16bit
    channel: stereo

sendspin:
  id: sendspin_hub
  task_stack_in_psram: true   # Moves HTTP/WebSocket task stack into 8 MB PSRAM
  source:
    id: sendspin_source
    task_stack_in_psram: true # Moves audio capture task stack into PSRAM
    microphone:
      microphone: a1s_adc
      channels: [0, 1]        # 0: Left, 1: Right
    
    # Streaming parameters:
    codec: pcm                # 'pcm' (default here, 768 kbps at 24 kHz stereo) or 'opus' (see Opus note below)
    # opus_bitrate: 128000    # Opus only: 128 kbps transparent stereo audio
    # opus_complexity: 0      # Opus only: fixed-point complexity 0 (fastest on ESP32 LX6)
    chunk_duration: 40ms      # 40ms frames = 25 packets/s (eliminates queue congestion)
    capture_buffer: 2000ms    # 2-second PSRAM ring buffer to absorb Wi-Fi latency jitter

    # Automatic needle-drop & audio signal sensing:
    line_sense: true          # Enables continuous idle listening & Sendspin line_sense
    signal_threshold: -42dB   # Threshold in dBFS (-42dB), %, or amplitude (300)
    silence_timeout: 20s      # Silence duration before reporting ABSENT (stops stream)
    debounce_duration: 200ms  # Sustained signal required before reporting PRESENT

binary_sensor:
  - platform: template
    name: "Audio Signal"
    id: sendspin_audio_signal
    icon: "mdi:waveform"
    device_class: sound
    lambda: |-
      return id(sendspin_source)->is_signal_present();

sensor:
  - platform: template
    name: "Audio Peak Level"
    id: sendspin_audio_peak
    icon: "mdi:volume-high"
    unit_of_measurement: "dBFS"
    accuracy_decimals: 1
    entity_category: diagnostic
    lambda: |-
      int16_t peak = id(sendspin_source)->get_last_peak();
      if (peak <= 0) return -96.0f;
      return 20.0f * log10f(static_cast<float>(peak) / 32767.0f);
    update_interval: 1s

text_sensor:
  - platform: template
    name: "Pairing Token"
    id: sendspin_pairing_token
    icon: "mdi:key-variant"
    entity_category: diagnostic
    lambda: |-
      auto token = id(sendspin_hub)->get_pairing_token();
      if (!token.empty() && id(sendspin_pairing_token).state != token) {
        return token;
      }
      return {};
    update_interval: 10s
```

### ⚙️ Enabling Music Assistant Autostart / Autostop
When `line_sense: true` is enabled, the source role advertises signal sensing to Music Assistant:
1. In **Music Assistant**, go to **Settings** → **Providers** → **Sendspin Source**.
2. Locate **A1S Sendspin Source** in your sources list.
3. Under **Autostart Target Player**, select the speaker or player group you want to automatically play to.
4. When the turntable needle drops, the ESP32 detects the signal transition (`ABSENT` $\rightarrow$ `PRESENT`), and Music Assistant immediately starts playback on your selected speakers. When the record ends and silence exceeds `silence_timeout` (default 20s), Music Assistant automatically stops the stream.

---

## 🔍 Technical Details & Quirks

### Real-Time Opus Optimization (ESP32 Xtensa LX6 Dual-Core Architecture)
Encoding real-time stereo audio in Opus on an original ESP32 (Xtensa LX6 @ 240 MHz without vector DSP extensions) requires careful task isolation and memory management:
- **Internal SRAM for DSP Scratch Buffers:** The `micro-opus` pseudostack (`CONFIG_OPUS_PSEUDOSTACK_SIZE = 60000`), encoder state, and chunk staging buffers reside in fast internal SRAM. Allocating them in external PSRAM incurs a severe SPI bus latency penalty that slows encoding by ~2×.
- **Dedicated Core 1 Execution:** The source streaming task (`SsSrc`) is pinned to **Core 1** at priority 6. This isolates encoding from Core 0, which handles Wi-Fi PHY/MAC interrupts, the LwIP TCP/IP stack, flash writes, and the main ESPHome loop.
- **Inter-Frame Prediction Disabled:** Setting `OPUS_SET_PREDICTION_DISABLED(1)` eliminates redundant inter-frame correlation calculations in CELT, saving ~1–2 ms per chunk while ensuring each network packet is independently decodable without frame dependencies.
- **24 kHz Superwideband Stereo:** Sizing the capture rate to 24 kHz provides high-fidelity audio (up to 12 kHz frequency response) while taking only ~15 ms to encode a 40 ms chunk (~37% CPU load on Core 1), leaving ~25 ms of idle headroom per chunk to guarantee zero buffer overruns or drops even during complex musical passages. Uncompressed 48 kHz stereo is also supported via `codec: pcm`.
- **⚠️ Opus currently disabled by default:** On hardware, encodes have been observed at 35–58 ms per 40 ms chunk (slower than real time), overflowing the capture ring at ~5 drops/s and causing audible stutter. The shipped config uses `codec: pcm` until this is resolved; watch the `drops` counter if you switch back to Opus.

### ES8388 Codec Framing
ESPHome's upstream `es8388` driver initializes the ADC in Left-Justified mode (`0x0D`). However, ESPHome's `i2s_audio` component reads Philips I²S standard (1-bit clock delay). This mismatch results in inverted polarity, lost sign bits, and swapped stereo channels. This firmware forcibly overrides register `0x0C` (`ADCCONTROL4`) to `0x0C` on boot, establishing bit-perfect Philips I²S alignment.

### Half-Duplex Operation
ESPHome's `i2s_audio` bus does not support simultaneous full-duplex operation. To guarantee zero audio dropouts, this firmware configures the ESP32-A1S strictly as an audio **source**. Output speakers on the same bus are disabled to eliminate bus contention.

### Native API Encryption Conflict
Do **not** enable native API encryption (`api: encryption: key: ...`) or OTA encryption in ESPHome with this firmware. ESPHome's internal native API encryption component enforces an aggressive binary size optimization (`NOISE_USE_PROTOCOL_NAME_TABLE=0`) that strips all Noise protocol patterns except `Noise_NNpsk0`, colliding with and breaking Sendspin's required `Noise_KKpsk2` handshake (`error 0x4503: 17667`). Sendspin natively handles its own end-to-end `Noise_KKpsk2` transport encryption for all streaming audio and control traffic.

---

## 🏷️ Releases & Versioning

Every push to `master` runs the [Release workflow](.github/workflows/release.yml), which reads the [Conventional Commits](https://www.conventionalcommits.org/) since the last `vX.Y.Z` tag and publishes a tagged GitHub release:

| Commits since last tag | Bump |
|---|---|
| `feat!:` / `fix!:` / a `BREAKING CHANGE:` footer line | major |
| `feat:` | minor |
| `fix:` / `perf:` | patch |
| only `docs:`, `chore:`, `refactor:`, `ci:`, … | no release |

A bump can also be forced from **Actions → Release → Run workflow**. The example configuration pins the component to a release (`github://raine-works/sendspin-a1s-source@vX.Y.Z` in `external_components`); after a release that changes the component, move that tag in `a1s-sendspin-source.yaml` and the docs in a follow-up pull request.

---

## ☕ Support

If you find this project helpful, consider buying me a coffee to support continued maintenance and development:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/raineworks)

---

## 📄 License & Credits

- Core firmware and component modifications by [Raine Petersen](https://github.com/raine-works).
- Underlying component architecture derived from [ESPHome](https://github.com/esphome/esphome) (licensed under MIT and GPLv3).
- C++ cryptographic and protocol layer powered by [`raine-works/sendspin-cpp`](https://github.com/raine-works/sendspin-cpp) (Apache 2.0).
- Compatible with the open [Sendspin Specification](https://sendspin.io) and [Music Assistant](https://music-assistant.io).
