## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Ecovacs` and install the `@homebridge-plugins/homebridge-ecovacs` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-ecovacs
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your Ecovacs (or Yeedi) credentials and the country your account is registered in.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

### Matter pairing tools

If you run the plugin in Matter mode (Homebridge v2 with Matter enabled), the **My Devices** tab of the plugin settings screen changes to a Matter view. For each vacuum it shows:

- the QR code and pairing code to add the vacuum to your smart home app
- a button to reset the vacuum's Matter commissioning, for when you need to pair it again from scratch

## 3. Restart

And voila, your Ecovacs devices *should* be added to your Homebridge instance.
