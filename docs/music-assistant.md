# Using it with Music Assistant

The firmware is a Sendspin source. Music Assistant (or another Sendspin server) connects to it, pairs with it and asks it to start and stop streaming.

## Pair the device

1. Power the board and open its page in Home Assistant, or the ESPHome dashboard's log.
2. Copy the `SP:0...` value of the `Pairing Token` entity.
3. In Music Assistant, go to **Settings → Players / Sources**, find **A1S Sendspin Source** and choose **Setup / Pair**.
4. When it asks for `pairing_token`, paste the token and continue.

The pairing is stored on the device and survives reboots. If you're updating from v2, pair again: v3 keeps its identity somewhere else, so the device starts with a new one. See [Installation](installation.md#updating-from-v2).

## Play it from a dashboard

Music Assistant plays the source as `sendspin_source://audio_source/<client ID>`. The `Sendspin Client ID` entity shows the ID. It changes whenever the device gets a new identity (updating from v2, a flash erase), so point a dashboard at the entity rather than copying the ID. In Raineworks Dashboards, open the integration's **Configure → Live input** and pick the `Sendspin Client ID` sensor.

## Stream

The server decides when audio flows: it opens a stream, the source starts the microphone and sends audio until the server closes it. The stream is 24 kHz, 16-bit stereo PCM.

## Autostart and autostop

The source reports to the server when a signal is present on the line-in, so Music Assistant can start playback by itself, for example when a stylus touches the record.

1. In Music Assistant, open **Settings → Providers → Sendspin Source**.
2. Find **A1S Sendspin Source** in the list of sources.
3. Under **Autostart Target Player**, choose the speaker or group to play to.

The firmware then does the following:

- When the peak level stays at or above the threshold (default -42 dBFS) for 200 ms, it reports the signal as present.
- When the level stays below the threshold for 20 s, it reports the signal as absent.
- From boot until it first sees a signal, it reports absent.

What Music Assistant does with those reports (starting and stopping playback on the target player) is Music Assistant's behaviour. Tune the threshold, debounce and timeout in [Configuration](configuration.md#line-sensing), and watch the `Audio Peak Level` entity to choose a threshold for your source.
