Here are some of the common errors you may experience with the plugin and how to resolve.

## Control Error

Entries in the log may display as:

* `[Device] could not be updated as device cannot currently be controlled`
* `[Device] could not be updated as device is reported offline, see http://bit.ly/hb-govee-errors for info`

This message will appear in the log when you try to control a device but Govee has reported it as offline. You should verify the device is connected to wifi, you can check this via the Govee app on the device list page. If you see a red icon as below, then the device is not connected to wifi and so will not be able to receive updates from this plugin.

![no wifi pic](https://user-images.githubusercontent.com/43026681/114700750-cc2a4e80-9d19-11eb-9c01-60e400904376.png)

In some circumstances, Govee is incorrectly reporting devices as offline. You can enable the `forceUpdates` configuration setting which will 'force' the plugin to send updates to the device even if it has been reported as offline.

## Refresh Error

Entries in the log may display as:

* `[Device] could not be refreshed as a problem occurred with the Govee server, will try again.`

This message appears in the log when the plugin (i.e. your Homebridge instance) has difficulty communicating with the Govee servers for the device sync that occurs in the background every 15 seconds (unless configured differently). It is very normal to see this message every now and then in the log, and is of no concern, since the plugin will try the connection and device sync on the next 'run'.

If you see this message appear multiple times in a short period of time it could be due to:

* Your internet connection being down or for some reason not being able to access the Govee server
* The Govee server having an temporary issue

## 401 Error

Entries in the log may display as:

* `Request failed with status code 401`
* `Invalid Govee API key`

This error is due to an invalid Govee API key. To resolve, you should verify you have entered the correct API key from your email from Govee, and if you no longer have this email you can use the Govee app to request a new API key at any time.