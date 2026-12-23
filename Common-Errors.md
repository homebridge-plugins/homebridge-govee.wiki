Here are some of the common errors you may experience with the plugin and how to resolve.

## Brightness Issues

For some Govee light models, there may be a scaling issue with the brightness when it is sent via AWS. To fix:

- In the plugin settings in the 'Light Devices' section, enter the device ID and label for the device (this can be found in the Homebridge log when the plugin starts) - skip this step if you already have an entry for your light configured
- Choose the option that matches what you see (note these options will not appear until the step above has been completed):
  - If 100% in the Home app only gets the light to about 39%, check the 'AWS Brightness Scale To 254' option (needs v11.40.0 or later)
  - If 100% in the Home app makes the light drop to a few percent, check the 'AWS Brightness No Scale' option
- Restart the plugin (or Homebridge)

## Colour Issues

Different Govee light models use different commands to send colour updates. The plugin default is a command called `colorwc` which seems to be used by most newer models. Some older models use a different command. You need to use the plugin settings to change which mode is used per device.

- In the plugin settings in the 'Light Devices' section, enter the device ID and label for the device (this can be found in the Homebridge log when the plugin starts (skip this step if you already have an entry for your light configured)
- Find the 'AWS Colour Mode' option and choose the `{r, g, b}` option
- Restart the plugin (or Homebridge)
- Try and control colour from the Home app - if this works then great!
- If the above step still does not control colour properly, return to the settings and try the `{red, green, blue}` option
- Restart the plugin (or Homebridge)
- Try and control colour from the Home app - if this works then great!
- If after trying all the options and colour control still does not work, please create an issue on this repository

## No Connection Method

Entry in the log may display as:

```
[Govee] [Device] could not be updated as no connection method available, see https://shorturl.at/eCN04 for more info.
```

The plugin uses different connection methods to try and control any accessory, depending on your configuration and what the device supports. The plugin will try in the following order:

- [[LAN (local) Control|LAN-Control]]: if the device supports it, the device has it enabled, and the option has not been disabled in the config
- [[AWS (cloud) Control|AWS-Control]]: if you have entered your Govee username and password, the device supports it, and the option has not been disabled in the config
- [[OpenAPI (cloud) Control|OpenAPI-Control]]: if you have entered a Govee API key, the device supports it, and the option has not been disabled in the config
- [[BLE (bluetooth) Control|Bluetooth-Control]]: if you have entered your Govee username and password, the device supports it, BLE is set up on your platform correctly, and the option has not been disabled in the config (BLE is on by default)

Receiving this message means that no connection method was available for that command. If a method was available and was tried but failed, the log shows the real reason for that failure instead.

The best way to debug this is to restart the plugin and watch the plugin setup logs, especially around these entries:

```
[Govee] [LAN] client enabled and found X device(s).
[Govee] [OPENAPI] client enabled and found X device(s).
[Govee] [HTTP] client enabled and found X device(s).
[Govee] [AWS] client enabled.
[Govee] [BLE] client enabled.
```

You will likely see some sort of error here instead, which will most likely be the reason why controlling devices is not working.

## Bluetooth Module Not Found Error

Entry in the log may display as:

```
[Govee] [BLE] disabling client as Cannot find package '@stoprocent/bluetooth-hci-socket' imported from /.../platform.js
```

The Bluetooth packages are optional parts of the plugin. They are built when the plugin is installed, and this error means that build did not work.

Solution:

* Reinstall the plugin from the Homebridge UI, then restart Homebridge
* If the error comes back, your system may be missing the packages needed to build Bluetooth support - see the [Bluetooth Plugins](https://github.com/homebridge/homebridge/wiki/Bluetooth-Plugins) article in the Homebridge wiki, then reinstall the plugin again

## OpenSSL Errors

From v11.39.1 the plugin no longer needs OpenSSL - see [[OpenSSL]].

## No Devices Error

Entries in the log may display as:

* `[Govee] [HTTP] disabling client as timeout of 30000ms exceeded ...`
* `[Govee] ***** Disabling plugin [vX.X.X]. *****`
* `[Govee] ***** No devices found to initialise. *****`

It has been reported that simply changing your Govee password in the Govee app, then updating your password in the plugin configuration can solve this error. It is unknown why this happens.
