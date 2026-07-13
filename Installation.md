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

## 3. Restart

And voila, your Ecovacs devices *should* be added to your Homebridge instance.
