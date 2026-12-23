## Bluetooth Requirements

See the `Bluetooth Plugins` wiki article in the Homebridge wiki for more information about setting up BLE control on your system:

- https://github.com/homebridge/homebridge/wiki/Bluetooth-Plugins

### Adapter reported as `poweredOff` or `unauthorized` on Linux

This is the most common Bluetooth problem on a Raspberry Pi. The log names the
state the adapter is in, at the end of the line, and gives advice for it:

```
[BLE] failed to power on adapter: the bluetooth adapter is switched off or blocked - check `rfkill list`, and `sudo rfkill unblock bluetooth` if it is blocked [poweredOff].
[BLE] failed to power on adapter: not allowed to use the bluetooth adapter - node needs raw network access, which a node upgrade wipes: `sudo setcap cap_net_raw+eip $(readlink -f $(which node))`, then fully restart homebridge [unauthorized].
```

It usually does **not** mean the Bluetooth service is broken. Checking the
service will often show everything as healthy:

```
systemctl status bluetooth      # active (running)
```

There are two common causes. Check them in this order.

**1. The Bluetooth radio is blocked**

Run:

```
rfkill list
bluetoothctl show
```

If `rfkill list` shows `Soft blocked: yes` for Bluetooth, or `bluetoothctl show`
shows `PowerState: off-blocked`, the radio is blocked. Unblock it and restart:

```
sudo rfkill unblock bluetooth
sudo hb-service restart
```

**2. Node is not allowed to use the adapter**

The plugin has to open a *raw* Bluetooth socket as the user Homebridge runs
as - `homebridge` on the Raspberry Pi image, which is not root. That needs a
privilege ordinary users do not have, and without it the Bluetooth library
cannot use the adapter.

Grant the Node binary that privilege:

```
sudo setcap cap_net_raw+eip $(eval readlink -f $(which node))
sudo hb-service restart
```

> [!IMPORTANT]
> The privilege is attached to the Node binary, so it is **lost whenever Node is
> updated**. If Bluetooth stops working after a Node upgrade, re-run the same
> command - that is almost always the reason.

Moving the device closer to the Pi will not help with either of these, as they
happen before any device is contacted.

### Adapter reported as `unauthorized` on macOS

macOS support is new, and its own permission system gets in the way first. The
log for it looks like this:

```
[BLE] failed to power on adapter: not allowed to use the bluetooth adapter - allow bluetooth for the app that runs homebridge in System Settings → Privacy & Security → Bluetooth, then fully restart homebridge [unauthorized].
[Light 1] could not be updated as BLE adapter not in correct state [unauthorized]
```

Before v11.40.0 this line gave `setcap` advice instead, which is for Linux only.
macOS requires each application to be granted Bluetooth access, and for
Homebridge the application it asks about is the **Node binary**, not Homebridge
itself. Running as a background service, nothing is on screen to click, so the
request is refused silently and the adapter reads as `unauthorized`.

Grant it under **System Settings → Privacy & Security → Bluetooth**, then
restart Homebridge. If `node` is not listed, starting Homebridge in the
foreground once will usually make macOS raise the prompt.

> [!NOTE]
> macOS never reveals the Bluetooth address of a device - Apple hides it behind
> a per-machine identifier. The plugin therefore finds your device by the name
> it advertises (`Govee_HXXXX_XXXX` / `ihoment_HXXXX_XXXX`), whose last four
> characters are the end of its address. This happens automatically and needs no
> configuration, but it does mean the steps below for finding a Bluetooth
> address by hand do not apply on a Mac - the log there shows empty addresses.

## Plugin Setup

* You need to enter your Govee username and password into the configuration
* BLE control is used automatically for devices that support it, unless 'Disable BLE' is ticked in the plugin settings

### Finding the Bluetooth Address

In most cases, the plugin is able to determine the BLE address of your device from the configured device ID. However if you are having issues with the plugin not connecting to the lights, you may need to find and configure the BLE address manually.

⚠️ Note the Device ID is **not** the same as the BLE address of your device

* The following steps assume that the light was set up following the guide on GitHub and shows up in the Homebridge interface and the Home app.
* Use a Bluetooth scanner to list the Bluetooth devices in range. For example:
  * a Bluetooth scanner app on your phone (close the Govee app first), or
  * on the Homebridge machine, run `bluetoothctl`, then type `scan on` (type `scan off` and `exit` when done)
* The tricky part is finding the right entry - the light should show up with a name like `ihoment_HXXXX_XXXX`, `Govee_HXXXX_XXXX` or `Minger_HXXXX_XXXX`. The last four characters of the name are the end of its address.
* Copy the bluetooth address and paste it into the 'Custom Bluetooth Address' field for the light in the plugin settings.
* After that restart Homebridge and everything should work!

### Limitations

* Since bluetooth modules on a raspberry pi can only connect to a small number of devices at the same time, the plugin has been designed to make as 'little' use of the module as possible. Each time a device is updated in HomeKit, the plugin will attempt to connect via bluetooth to the device, apply the update, and disconnect again. The plugin does not maintain a long term bluetooth connection with a device.
* Bluetooth control can be temperamental - sometimes the connection can be ended before any update is applied.
  * Bluetooth is only used when LAN, AWS and OpenAPI control are not available for the device or have failed - see [[Connection Methods]].
  * The plugin tries once to control the device via bluetooth, and if that attempt fails, a 'No Response' message will be shown in HomeKit.
* Bluetooth control seems more likely to fail when multiple commands are sent in a short space of time.
  * For example, setting a HomeKit scene involving 2 devices means sending 6 commands in a short space of time (state/brightness/colour for both devices)
* The plugin cannot determine the current state of your device via the bluetooth connection
  * If your model also allows for cloud control then the state of the device will be refreshed this way
  * If your model **only** allows for bluetooth control then any changes to the state made outside of HomeKit will not be reflected in HomeKit
* The plugin will be unable to control your device via bluetooth whilst you have the device connected to a phone via bluetooth (i.e. using the Govee app)