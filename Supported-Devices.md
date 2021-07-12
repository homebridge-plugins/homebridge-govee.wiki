## Supported Models (via Bluetooth)

This plugin allows you to control the on/off state, brightness and colour for the following Govee RGB strips/bulbs:

* `H6159` `H6181` `H6199`

This is an incomplete list of confirmed models that work via bluetooth connection. If you own a model that isn't on this list, let me know so the model can be tested and added to this list.

## Supported Models (via Cloud API)

This plugin allows you to control the on/off state for the following Govee switches:

* `H5001` `H5080` `H5081` `H7014`

This plugin allows you to control the on/off state, brightness and colour for the following Govee RGB strips/bulbs:

* `H6002` `H6003` `H6050` `H6052` `H6054` `H6062` `H6072` `H6083` `H6085` `H6086` `H6089`
* `H6104` `H6109` `H611A` `H611B` `H611C` `H611Z` `H6110` `H614C` `H614D` `H6117` `H6121` `H6135` `H6137` `H6141` `H6142` `H6143` `H6144` `H6148` `H615A` `H615B` `H615C` `H615D` `H6154` `H6159` `H6160` `H6163` `H6182` `H6188` `H6195` `H6199`
* `H7005` `H7021` `H7022`

Your devices will need have a stable connection to your Wi-Fi as this plugin uses the internet to control your devices.

There are some light modes in which the plugin is unable to determine the current state and/or control your device. If you experience any issues then enable "Debug Logging" from the plugin settings and useful information will be added to the Homebridge logs.

## Other Models
There are a number of Govee plugins that state support for other models.

* [homebridge-plugin-govee](https://www.npmjs.com/package/homebridge-plugin-govee) for Thermometer/Hygrometer devices
  * `H5072` `H5074` `H5075` `H5101` `H5102` `H5179`
* [homebridge-govee-water-detectors](https://www.npmjs.com/package/homebridge-govee-water-detectors) for Water Detector devices
  * `H5054` 