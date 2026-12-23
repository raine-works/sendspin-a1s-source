# Using it with Music Assistant

The firmware is a Sendspin source. Music Assistant (or another Sendspin server) connects to it, pairs with it and asks it to start and stop streaming.

This page describes Music Assistant 2.11 and newer, where its built-in Sendspin provider plays line-ins. Before 2.11, a separate Sendspin Source provider did, with its own settings.

## Pair the device

1. Power the board and open its page in Home Assistant, or the ESPHome dashboard's log.
2. Copy the `SP:0...` value of the `Pairing Token` entity.
3. In Music Assistant, go to **Settings → Players**, find **A1S Sendspin Source** (it shows **Needs setup**) and set it up. When it asks how to connect, choose **Pair device**.
4. When it asks for the **Pairing token**, paste it and continue.
5. Under **Automatically play line-in on**, choose a speaker or group, or leave it **Off**. See [Autostart and autostop](#autostart-and-autostop).

The pairing is stored on the device and survives reboots. If you're updating from v2, pair again: v3 keeps its identity somewhere else, so the device starts with a new one. See [Installation](installation.md#updating-from-v2).

## Play it from a dashboard

Music Assistant plays the source as `sendspin://audio_source/<client ID>` (`sendspin_source://…` before 2.11). The `Sendspin Client ID` entity shows the ID. It changes whenever the device gets a new identity (updating from v2, a flash erase), so point a dashboard at the entity rather than copying the ID. In Raineworks Dashboards, open the integration's **Configure → Live input** and pick the `Sendspin Client ID` sensor.

## Stream

The server decides when audio flows: it opens a stream, the source starts the microphone and sends audio until the server closes it. The stream is 24 kHz, 16-bit stereo PCM.

## Autostart and autostop

The source reports to the server when a signal is present on the line-in, so Music Assistant can start playback by itself, for example when a stylus touches the record.

You choose where it plays when you pair the device. To change it later:

1. In Music Assistant, go to **Settings → Players** and open **A1S Sendspin Source**.
2. Under **Automatically play line-in on**, choose the speaker or group to play to.

The firmware then does the following:

- When the peak level stays at or above the threshold (default -42 dBFS) for 200 ms, it reports the signal as present.
- When the level stays below the threshold for 20 s, it reports the signal as absent.
- From boot until it first sees a signal, it reports absent.

What Music Assistant does with those reports is Music Assistant's behaviour: it starts playback once the signal has been present for 2 seconds, and stops it once the signal has been absent for a minute, so about 80 seconds after the sound ends. It acts only on a change, so a record that was already playing when the device connected starts nothing. Tune the threshold, debounce and timeout in [Configuration](configuration.md#line-sensing), and watch the `Audio Peak Level` entity to choose a threshold for your source.
