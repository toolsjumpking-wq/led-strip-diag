# LED strip Web Bluetooth diagnostic (read-only)

A single static page for checking Web Bluetooth discovery of LEDDMX-03 and MELK-OA10 BLE LED controllers, for
example in the Bluefy browser on iOS.

- It reads only: it lists GATT services and characteristics and reads values marked readable.
- It never writes, never enables notifications and makes no network requests.
- Reported stages: connection, discovery. Control is not tested by this page.