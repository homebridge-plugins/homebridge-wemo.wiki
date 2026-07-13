## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Wemo` and install the `@homebridge-plugins/homebridge-wemo` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-wemo
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin. No credentials are needed - just click 'Save'.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your Wemo devices *should* be discovered on your local network and added to your Homebridge instance.
