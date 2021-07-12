The plugin uses the [noble](https://github.com/abandonware/noble) bluetooth package which may require extra packages to be installed on your system for it to work.

If you **already** have the plugin installed, follow the instructions below then reinstall the plugin via the Homebridge/HOOBS UI.

### Homebridge RPi Image

Run these commands in the Homebridge terminal:

```bash
sudo apt-get install bluetooth bluez libbluetooth-dev libudev-dev
```

```bash
sudo setcap cap_net_raw+eip $(eval readlink -f `which node`)
```

Then restart Homebridge.

### Other Systems

See the [noble documentation](https://github.com/abandonware/noble#installation) for instructions specific to your system.
