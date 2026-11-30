# How it works

## The parts

The configuration has no code of its own. Each job is done by one of ESPHome's components:

- **`sendspin`** (with `source:`) runs the Sendspin client and server through the `sendspin-cpp` library, keeps the device's identity and pairing records in ESPHome's preferences, and streams the microphone while the server has a stream open. ESPHome pins the library version.
- **`i2s_audio` microphone** reads the ES8388's ADC and stamps each block with its DMA capture time, which the source role sends with the audio.
- **`sound_level`**, a template binary sensor and the `sendspin.source.set_signal` action do the line sensing. See [Configuration](configuration.md#line-sensing).
- **`es8388`** sets up the codec, and the `on_boot` lambda corrects four of its registers for line-level capture. See [ES8388 registers](reference/registers.md).

## Half-duplex capture

ESPHome's `i2s_audio` doesn't support full duplex. The configuration therefore only captures, and no speaker or media player should share the bus. Any output on the same bus would hold the I²S lock the microphone needs.

## When the microphone runs

The source starts the microphone when the server opens a stream and stops it when the stream closes. The `sound_level` sensor holds it open as well (`passive: false`), so with line sensing the microphone runs all the time and the level is always known. Both read the same capture.

## Memory

The hub's and the source's task stacks are in PSRAM (`task_stack_in_psram`), and the library puts the capture buffer in PSRAM by default. That's why `psram` is required.

## History

Up to v2, this repository shipped its own `sendspin` external component, built on a fork of `sendspin-cpp`, because ESPHome had no Sendspin source. ESPHome 2026.11 added one, so v3 uses it and keeps only the configuration. Line sensing, which the old component did in C++, is now built from ESPHome's own sensors.
