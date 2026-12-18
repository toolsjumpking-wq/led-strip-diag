# LED strip Web Bluetooth diagnostic

A single static page for checking Web Bluetooth support of LEDDMX-03 and MELK-OA10 BLE LED controllers, for example
in the Bluefy browser on iOS. It makes no network requests.

- **Stage A, connection; stage B, discovery:** read-only. It lists GATT services and characteristics and reads
  values marked readable.
- **Stage C, control:** offered on a strip card that passed discovery, after the user selects which strip it is.
  - Each press sends one documented frame: power, colour, brightness, built-in effect or speed (public
    open-source protocol notes). The user then records what the strip did.
  - Setup frames (LED count, colour order, handshake) and frames reported to freeze lamps are never sent.
  - Notifications are never enabled.