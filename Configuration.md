⚠️ It is recommended (and easier) to use the Homebridge/HOOBS UI plugin settings screen to configure the plugin

## Required Settings
Add the following to your configuration file in the appropriate place. The following are the basic required fields.
```json
{
   "name": "Govee",
   "username": "your-govee-username",
   "password": "your-govee-password",
   "apiKey": "your-govee-api-key",
   "platform": "Govee"
}
```
* ⚠️ The `"platform": "Govee"` line **must not** be changed
* both `username` and `password` are required for most device models and AWS/BLE connections
* `apiKey` is required for certain light models
* See [[Supported Devices]] to see what is required for your device model

### Obtaining Your API Key
You will need to retrieve an API key which you can obtain through the Govee mobile app.
* Go to your account tab → "About us" → "Apply for API key"
* Fill out your name and your reason - I'm sure "Control through Homebridge" would be sufficient
* You'll receive your API key to your Govee registered email address normally within minutes

## Optional Settings

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>refreshTime</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>15</code></td>
<td>An interval (in seconds) in which your cloud devices will refresh with Govee. Must be <code>15</code> or more.</td>
</tr>
<tr>
<td><code>controlInterval</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>500</code></td>
<td>A minimum delay (in milliseconds) between cloud device updates being sent. Increasing this may help if you find device updates are not working or if you use HomeKit scenes/groupings. Must be <code>500</code> or more.</td>
</tr>
<tr>
<td><code>disableDeviceLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Global logging setting for accessory status changes. If <code>true</code> then accessory status changes will not be logged. This can also be set per accessory later in the config.</td>
</tr>
<tr>
<td><code>debug</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Global logging setting for the plugin. If <code>true</code> then debug information will be added to the log. This can also be set per accessory later in the config.</td>
</tr>
<tr>
<td><code>debugFakegato</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the included Fakegato library will debug to the log.</td>
</tr>
<tr>
<td><code>disablePlugin</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the plugin will remove all accessories and not load the plugin on restart.</td>
</tr>
<tr>
<td><code>lightDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Govee light devices.
* `label` - This setting has no effect except to help identify this device
* `deviceId` - Govee Device ID
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `enableAWS` - If <code>true</code>, the plugin will try and control this device via AWS connection
* `enableBT` - If <code>true</code>, the plugin will try and control this device via bluetooth connection
* `brightnessStep` - A minimum step for the brightness slider in the Home app. Must be <code>1</code> or more
* `adaptiveLightingShift` - The mired for each Adaptive Lighting update will be increased by this value, making the light appear warmer. Set to <code>-1</code> to remove Adaptive Lighting feature. Must be <code>-1</code> or more
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"lightDevices": [
   {
      "label": "TV LED Strip",
      "deviceId": "12:AB:A1:C5:A8:99:D2:17",
      "ignoreDevice": false,
      "enableBT": true,
      "brightnessStep": 10,
      "adaptiveLightingShift": 15,
      "overrideLogging": "default"
   }
]
```

</td>
</tr>
<tr>
<td><code>switchDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Govee switch devices.
* `label` - This setting has no effect except to help identify this device
* `deviceId` - Govee Device ID
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `showAs` - Expose this device as an 'Outlet' (<code>default</code>), 'Switch' (<code>switch</code>) or 'Air Purifier' (<code>purifier</code>)
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"switchDevices": [
   {
      "label": "Kitchen Lights",
      "deviceId": "12:AB:A1:C5:A8:99:D2:17",
      "ignoreDevice": false,
      "showAsType": "outlet",
      "overrideLogging": "debug"
   }
]
```

</td>
</tr>
<tr>
<td><code>leakDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Govee leak sensor devices.
* `label` - This setting has no effect except to help identify this device
* `deviceId` - Govee Device ID
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `lowBattThreshold` - HomeKit will set the low battery status for this device when the battery reaches this percentage level. Must be `1` or more
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"leakDevices": [
   {
      "label": "Bathroom Sensor",
      "deviceId": "12AB34CD56EF78009F",
      "ignoreDevice": false,
      "lowBattThreshold": 15,
      "overrideLogging": "default"
   }
]
```

</td>
</tr>
<tr>
<td><code>thermoDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Govee thermo-hygrometer devices.
* `label` - This setting has no effect except to help identify this device
* `deviceId` - Govee Device ID
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `lowBattThreshold` - HomeKit will set the low battery status for this device when the battery reaches this percentage level. Must be `1` or more
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"thermoDevices": [
   {
      "label": "Garden Sensor",
      "deviceId": "12:AB:A1:C5:A8:99:D2:17",
      "ignoreDevice": false,
      "lowBattThreshold": 20,
      "overrideLogging": "standard"
   }
]
```

</td>
</tr>
</table>