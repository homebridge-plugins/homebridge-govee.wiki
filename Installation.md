## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Govee` and install the `@homebridge-plugins/homebridge-govee` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-govee
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your Govee credentials (the email and password you use for the Govee Home app).

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your supported Govee devices *should* be added to your Homebridge instance.
