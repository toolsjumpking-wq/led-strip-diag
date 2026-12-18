# LED strip Web Bluetooth diagnostic

A single static page for checking Web Bluetooth support of LEDDMX-03 and MELK-OA10 BLE LED controllers, for example
in the Bluefy browser on iOS. It makes no network requests.

- **Stage A, connection; stage B, discovery:** read-only. It lists GATT services and characteristics and reads
  values marked readable.
- **Stage C, control:** offered only on a MELK-OA10 card that passed discovery, after the user confirms the strip.
  - It sends one documented colour frame per button press (`7E 07 05 03 RR GG BB 10 EF`: red, green, blue) and
    asks the user to record what the strip did.
  - No other commands are sent, and notifications are never enabled.