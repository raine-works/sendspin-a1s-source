# Encryption

## Transport encryption

Sendspin traffic between the board and the server, both control messages and audio, is encrypted with the `Noise_KKpsk2` protocol by ESPHome's `sendspin` component and the `sendspin-cpp` library it pins.

## Identity and pairing

The device generates its identity on first boot and keeps it, with the records of the servers it has paired with, in ESPHome's preferences in flash. Because they're stored, the client ID and the pairings survive reboots and firmware updates. Erasing the flash, or a factory reset, gives the device a new identity, and every server has to pair again.

The `Pairing Token` entity shows the pairing token (`SP:0...`). You give it to the server once. See [Using it with Music Assistant](music-assistant.md#pair-the-device).

## Unpaired access

ESPHome's component allows unpaired access by default, so a server on your network can use the device before you've paired it. After pairing, you can turn that off with `unpaired_access: false` under `sendspin:`, or add a `sendspin` switch of type `unpaired_access` to control it from Home Assistant. See ESPHome's Sendspin documentation.

## ESPHome API encryption

Up to v2, ESPHome's API encryption built its Noise library with only the protocol the API uses, which broke Sendspin's handshake, so the example had to leave the API unencrypted. ESPHome's built-in `sendspin` component shares one Noise library with the API, which should remove that conflict. The example still leaves `api:` without a key; adding one hasn't been tested on the device yet.
