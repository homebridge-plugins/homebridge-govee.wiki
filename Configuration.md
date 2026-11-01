⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Govee",
   "username": "your-govee-email",
   "password": "your-govee-password",
   "platform": "Govee"
}
```

- ⚠️ The `"platform": "Govee"` line **must not** be changed
- Your Govee credentials are required for most device models and for the AWS/BLE connection methods. If you only use LAN-supported devices, the plugin can run without credentials - see the [[LAN Control|LAN-Control]] page.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `code` | `string` | - | The first time the plugin tries to login, it might send a code to your email address. The code is valid for 15 minutes. [Read more →](https://github.com/homebridge-plugins/homebridge-govee/wiki/AWS-Control) |
| `apiKey` | `string` | - | Optional. Used for Govee OpenAPI discovery/state/control when available. This is separate from the app login used for AWS/BLE connections. |
| `ignoreMatter` | `boolean` | - | If enabled, the plugin will not set up Matter-enabled models. |
| `httpRefreshTime` | `number` | - | An interval (in seconds) in which your HTTP devices will refresh with the plugin. Must be 30 or more. |
| `awsDisable` | `boolean` | - | If enabled, the plugin will not set up AWS discovery and control. |
| `bleDisable` | `boolean` | - | If enabled, the plugin will not set up BLE discovery and control. |
| `bleRefreshTime` | `number` | - | An interval (in seconds) in which your BLE devices will refresh with the plugin. Must be 60 or more. |
| `lanDisable` | `boolean` | - | If enabled, the plugin will not set up LAN discovery and control. |
| `lanRefreshTime` | `number` | - | An interval (in seconds) in which your LAN devices will refresh with the plugin. Must be 10 or more. |
| `lanScanInterval` | `number` | - | An interval (in seconds) in which a the plugin will scan your network for devices. Must be 30 or more. |
| `lanScanSubnets` | `string` | - | Optional. Only needed if your Govee devices are on a different subnet/VLAN from Homebridge. LAN discovery normally uses multicast, which routers do not pass between subnets. Enter one or more subnets in CIDR form (e.g. 192.168.20.0/24), separated by commas, and the plugin will also scan those directly. Requires the devices to have LAN control enabled. |
| `openApiDisable` | `boolean` | - | If enabled, the plugin will not set up OpenAPI discovery and control. |
| `openApiRefreshTime` | `number` | - | An interval (in seconds) in which your OpenAPI devices will refresh with the plugin. Must be 30 or more. Only applies to devices without an active AWS connection. |
| `bleControlInterval` | `number` | - | A minimum delay (in seconds) between device updates being sent. Increasing this may help if you find device updates are not working or if you use HomeKit scenes/groupings. Must be 5 or more. |
| `colourSafeMode` | `boolean` | - | If true then the plugin will not add colour temperature characteristic to lights. |
| `disableDeviceLogging` | `boolean` | - | Global logging setting for accessory status changes. If true then accessory status changes will not be logged. This can also be set per accessory later in the config. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### Light Devices (`lightDevices`)

Optional settings for Govee Light devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for naming LAN-only accessories and config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `showAs` | `string` | - | Show As |
| `customAddress` | `string` | - | The plugin may not be able to determine the bluetooth address of some older models. [Read more →](https://github.com/homebridge-plugins/homebridge-govee/wiki/Bluetooth-Control#finding-the-bluetooth-address) |
| `customIPAddress` | `string` | - | A fixed IP address for LAN mode, if the plugin cannot auto-discover this device. |
| `brightnessStep` | `number` | - | A minimum step for the brightness slider in the Home app. Must be 1 or more. |
| `awsBrightnessScale` | `boolean` | - | Only for a light that reaches full brightness at about 39% in Home: it counts to 254 over AWS rather than 100, so tick this to scale the value. |
| `awsBrightnessNoScale` | `boolean` | - | Only for a light the plugin scales to 254 by default but which drops to a few percent at full: tick this to send 0-100 as is. |
| `adaptiveLightingShift` | `number` | - | The mired for each Adaptive Lighting update will be increased by this value, making the light appear warmer. Set to -1 to remove Adaptive Lighting feature. Must be -1 or more. |
| `awsColourMode` | `string` | - | AWS Colour Mode |
| `scene` | `object` | - | Scene |
| `sceneTwo` | `object` | - | Scene 2 |
| `sceneThree` | `object` | - | Scene 3 |
| `sceneFour` | `object` | - | Scene 4 |
| `musicMode` | `object` | - | Music Mode |
| `musicModeTwo` | `object` | - | Music Mode 2 |
| `videoMode` | `object` | - | Video Mode |
| `videoModeTwo` | `object` | - | Video Mode 2 |
| `diyMode` | `object` | - | DIY Mode |
| `diyModeTwo` | `object` | - | DIY Mode 2 |
| `diyModeThree` | `object` | - | DIY Mode 3 |
| `diyModeFour` | `object` | - | DIY Mode 4 |
| `segmented` | `object` | - | Segmented |
| `segmentedTwo` | `object` | - | Segmented 2 |
| `segmentedThree` | `object` | - | Segmented 3 |
| `segmentedFour` | `object` | - | Segmented 4 |
| `sceneSelector` | `boolean` | - | Offer this device's preset scenes in a scene selector dropdown - a separate TV-style accessory added to HomeKit manually using the bridge's setup code. The accessory appears when any Scene Selector option is enabled. Needs a Govee API key. |
| `sceneSelectorSnapshots` | `boolean` | - | Offer this device's snapshots in the scene selector dropdown - can be enabled on its own, without the preset scenes. |
| `sceneSelectorDiy` | `boolean` | - | Offer this device's diy scenes in the scene selector dropdown - can be enabled on its own, without the preset scenes. |

### Outlet Devices (`switchDevices`)

Optional settings for Govee Outlet devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `showAs` | `string` | - | Show As |
| `temperatureSource` | `string` | - | Enter a Govee, eWeLink or Meross device ID which provides a current temperature reading. |

### Leak Sensor Devices (`leakDevices`)

Optional settings for Govee Leak Sensor devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 18 digit Govee Device ID to begin (e.g. 12AB34CD56EF78009F). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `lowBattThreshold` | `number` | - | HomeKit will set the low battery status for this device when the battery reaches this percentage level. Must be 1 or more. |

### Thermo Sensor Devices (`thermoDevices`)

Optional settings for Govee Thermo-Hygrometer devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23/26 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `lowBattThreshold` | `number` | - | HomeKit will set the low battery status for this device when the battery reaches this percentage level. Must be 1 or more. |
| `openApiTempUnit` | `string` | `auto` | Govee's OpenAPI reports the temperature in whatever unit your Govee app is set to, without saying which. Leave this on Auto and the plugin will work it out. Only set it manually if the reported temperature is wrong. |
| `showExtraSwitch` | `boolean` | - | If true, the temperature is shown as a thermostat, which gives it a full tile in the Home app rather than a small reading. Humidity and battery stay on the same accessory. |

### Fan Devices (`fanDevices`)

Optional settings for Govee Fan devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `hideLight` | `boolean` | - | Enable this to not expose the light service in Homebridge/Homekit if your fan has one. |

### Heater Devices (`heaterDevices`)

Optional settings for Govee Heater devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `tempReporting` | `boolean` | - | Only needed to override the plugin. It works out on its own whether this heater reports the room temperature, and picks the right tile. |

### Humidifier Devices (`humidifierDevices`)

Optional settings for Govee Humidifier devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |

### Dehumidifier Devices (`dehumidifierDevices`)

Optional settings for Govee Dehumidifier devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |

### Purifier Devices (`purifierDevices`)

Optional settings for Govee Purifier devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |

### Diffuser Devices (`diffuserDevices`)

Optional settings for Govee Diffuser devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |

### Kettle Devices (`kettleDevices`)

Optional settings for Govee Kettle devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `hideModeGreenTea` | `boolean` | - | If true, the Green Tea mode switch will be hidden in HomeKit. |
| `hideModeOolongTea` | `boolean` | - | If true, the Oolong Tea mode switch will be hidden in HomeKit. |
| `hideModeCoffee` | `boolean` | - | If true, the Coffee mode switch will be hidden in HomeKit. |
| `hideModeBlackTea` | `boolean` | - | If true, the Black Tea/Boil mode switch will be hidden in HomeKit. |
| `showCustomMode1` | `boolean` | - | Enable Custom Mode 1 |
| `showCustomMode2` | `boolean` | - | Enable Custom Mode 2 |

### Ice Maker Devices (`iceMakerDevices`)

Optional settings for Govee Ice Maker devices.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting is only used for config identification. |
| `deviceId` | `string` | - | Enter the 23 digit Govee Device ID to begin (e.g. 12:AB:A1:C5:A8:99:D2:17). |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `sceneSelector` | `boolean` | - | Offer this device's night light scenes in a scene selector dropdown - a separate TV-style accessory added to HomeKit manually using the bridge's setup code. The accessory appears when any Scene Selector option is enabled. Needs a Govee API key. |
| `sceneSelectorSnapshots` | `boolean` | - | Offer this device's snapshots in the scene selector dropdown - can be enabled on its own, without the night light scenes. |
| `sceneSelectorDiy` | `boolean` | - | Offer this device's diy scenes in the scene selector dropdown - can be enabled on its own, without the night light scenes. |
