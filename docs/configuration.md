# Configuration

The example `a1s-sendspin-source.yaml` is a complete configuration built only from ESPHome's own components: there is no external component to install. This page explains each part and what you can tune.

## Streaming: the `sendspin` component

```yaml
sendspin:
  id: sendspin_hub
  task_stack_in_psram: true
  source:
    task_stack_in_psram: true
    microphone:
      microphone: a1s_adc
      channels: [0, 1]
```

This is ESPHome's built-in [Sendspin component](https://esphome.io/components/sendspin/) with its source role. It runs only on ESP32 with ESP-IDF.

| Option | What it does |
| :--- | :--- |
| `id` | The hub's ID. The `Pairing Token` and `Sendspin Client ID` entities refer to `sendspin_hub`. |
| `task_stack_in_psram` | Puts the hub's task stack in PSRAM. |
| `source.microphone` | The microphone to stream: the `a1s_adc` I²S microphone, left and right (`channels: [0, 1]`). |
| `source.task_stack_in_psram` | Puts the source task's stack in PSRAM. |

The stream takes the microphone's format as it is, because the source can't resample: 24 kHz, 16-bit stereo PCM, 768 kbps. To change the rate, change `sample_rate` on the microphone.

ESPHome's component also has pairing options (`static_pairing_code`, `unpaired_access`), automations (`on_pairing_succeeded`, `source.on_streaming_started`, …) and its own entities. See its documentation; the example doesn't use them.

## Line sensing

Music Assistant can start playback by itself when the source reports that a signal is present, for example when a stylus touches a record (see [Using it with Music Assistant](music-assistant.md#autostart-and-autostop)). Three entries in the example do this:

1. A `sound_level` sensor on the same microphone measures the peak level every 100 ms. `passive: false` keeps the microphone running between streams, so the level is known before anything plays. Silence measures `-inf` dB, which the filter clamps to -96.
2. The `Audio Signal` template binary sensor is on while the peak is at or above the threshold. Its filters debounce it.
3. Its `on_state` runs `sendspin.source.set_signal`, which reports present or absent to the server.

| Setting | Where | Default in the example | What it does |
| :--- | :--- | :--- | :--- |
| Threshold | `Audio Signal` → `lambda` | `-42.0f` dBFS | The peak level that counts as a signal. |
| Debounce | `Audio Signal` → `delayed_on` | `200ms` | How long the level must stay at or above the threshold before the signal is reported present. |
| Silence timeout | `Audio Signal` → `delayed_off` | `20s` | How long the level must stay below the threshold before the signal is reported absent. |
| Measurement window | `sound_level` → `measurement_duration` | `100ms` | How often the peak is measured. |

Watch the `Audio Peak Level` entity while your source plays and while it's silent, then set the threshold between the two. The source reports absent from boot until it first sees a signal.

To stream only when Music Assistant asks and never report a signal, remove the `sound_level` sensor, the `copy` sensor and the `Audio Signal` binary sensor. The microphone then runs only while a stream is open.

## The rest of the example

| Block | What it does |
| :--- | :--- |
| `esphome` | Name, friendly name, `min_version: 2026.11.0`, and the boot step that selects `LINE2` and writes the codec registers. See [ES8388 registers](reference/registers.md). |
| `esp32` | `esp-wrover-kit`, ESP-IDF, minimum chip revision 3.1, 240 MHz and `-O2` compiler optimisation. |
| `psram` | `speed: 80MHz`. |
| `logger`, `api`, `ota`, `captive_portal` | Defaults. See [Encryption](encryption.md) about the API. |
| `wifi` | Credentials from secrets, `power_save_mode: none`, `fast_connect: true`, a fallback `ap`, and a log line on every connect and disconnect. |
| `i2c` | `GPIO33` and `GPIO32`, with a scan at boot. |
| `audio_dac` and `select` | The ES8388 driver and the `ADC Input` select. |
| `i2s_audio` | The I²S bus: LRCLK `GPIO25`, BCLK `GPIO27`, MCLK `GPIO0`. |
| `microphone` | The external ADC on `GPIO35`: not PDM, 24000 Hz, 16 bit, stereo. |
| `binary_sensor`, `sensor`, `text_sensor` | Line sensing, the `Audio Signal`, `Audio Peak Level`, `Pairing Token` and `Sendspin Client ID` entities, and the link diagnostics (`WiFi Signal`, `WiFi BSSID`, `Uptime`). See [Entities and logs](reference/entities.md). |
