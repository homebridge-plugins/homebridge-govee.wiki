The plugin uses different connection methods to try and control any accessory, depending on your configuration and what the device supports. The plugin will try in the following order:

- [[LAN (local) Control|LAN-Control]]: if the device supports it, the device has it enabled, and the option has not been disabled in the config
- [[AWS (cloud) Control|AWS-Control]]: if you have entered your Govee username and password, the device supports it, and the option has not been disabled in the config
- [[OpenAPI (cloud) Control|OpenAPI-Control]]: if you have entered a Govee API key, the device supports it, and the option has not been disabled in the config
- [[BLE (bluetooth) Control|Bluetooth-Control]]: if you have entered your Govee username and password, the device supports it, BLE is set up on your platform correctly, and the option has not been disabled in the config (BLE is on by default)