⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Wemo",
   "platform": "Wemo"
}
```

- ⚠️ The `"platform": "Wemo"` line **must not** be changed
- No credentials are needed - the plugin discovers and controls your Wemo devices over your local network.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `mode` | `string` | `auto` | Device Detection |
| `hideConnectionErrors` | `boolean` | - | Hide Connection Errors |
| `discoveryInterval` | `number` | - | An interval (in seconds) in which the plugin will broadcast on your network to initally find devices and repair connection errors. Must be 15 or more. |
| `pollingInterval` | `number` | - | An interval (in seconds) in which the plugin will request status updates for devices that don't support UPnP or have it manually disabled. Must be 15 or more. |
| `upnpInterval` | `number` | - | An interval (in seconds) in which the plugin will resubscribe to UPnP notifications. Must be 60 or more. |
| `disableUPNP` | `boolean` | - | Global disable option for UPnP. HTTP polling will be used instead. This can also be overridden per accessory later in the config. |
| `disableDeviceLogging` | `boolean` | - | Global logging setting for accessory status changes. If true then accessory status changes will not be logged. This can also be set per accessory later in the config. |
| `disableNotifySourceCheck` | `boolean` | - | By default, a device status notification is only accepted when it comes from the address the device was discovered on. Enable this if your network rewrites addresses (for example Docker bridge networking or NAT) and the log shows notifications being ignored. |
| `removeByName` | `string` | - | Remove By Name |

## Discovery Settings (`wemoClient`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `callback_url` | `string` | - | Override the callback IP and port that is used for UPNP subscriptions. |
| `listen_interface` | `string` | - | This can be used to specify which network interface to listen on. If blank then by default the server will listen on all interfaces, however, Wemo subscription messages will only be sent to the first non-internal IPv4 address returned by os.networkInterfaces() after being sorted by compatible network which may or may not be what you want. |
| `port` | `number` | - | This can be used to specify a port to bind to for listening to UPnP events. If blank or 0 then the plugin will listen on any available randomly selected port. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### Wemo Makers (`makerTypes`)

Optional settings for Wemo Makers.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting has no effect except to help identify this device. |
| `serialNumber` | `string` | - | Serial Number |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `makerType` | `string` | - | Show As |
| `makerTimer` | `number` | - | The time in seconds for how long it takes the garage door to open/close. Must be 1 or more. |
| `reversePolarity` | `boolean` | - | If true, the plugin will reverse the 'Open' and 'Closed' HomeKit states. |
| `manualIP` | `string` | - | If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. http://192.168.1.1:49153/setup.xml. |
| `listenerType` | `string` | - | UPnP allows for real-time notifications when your device is controlled, but can be problematic if your device is on a different IP network/VLAN to Homebridge. In this case you should use HTTP polling. |

### Wemo Insights (`wemoInsights`)

Optional settings for Wemo Insights.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting has no effect except to help identify this device. |
| `serialNumber` | `string` | - | Serial Number |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `showTodayTC` | `boolean` | - | If true, today's consumption will show in the Eve app's Total Consumption field instead of the cumulative value. |
| `wattDiff` | `number` | - | The plugin will not log device wattage if the difference from the previous value is less than this number. Must be 1 or more. |
| `timeDiff` | `number` | - | The plugin will not log device wattage if the time difference (in seconds) from the previous value is less than this number. Must be 1 or more. |
| `showAs` | `string` | - | Show As |
| `outletInUseTrue` | `boolean` | - | When enabled, the plugin will always report the outlet as in use. |
| `manualIP` | `string` | - | If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. http://192.168.1.1:49153/setup.xml. |
| `listenerType` | `string` | - | UPnP allows for real-time notifications when your device is controlled, but can be problematic if your device is on a different IP network/VLAN to Homebridge. In this case you should use HTTP polling. |

### Wemo Lights (`wemoLights`)

Optional settings for Wemo Light Switches, Dimmers and Bulbs.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting has no effect except to help identify this device. |
| `serialNumber` | `string` | - | In the case of a Wemo Bulb (via Link) please use the device ID of the bulb, not the serial number of the Link. |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `brightnessStep` | `number` | - | A minimum step for the brightness slider in the Home app. Must be 1 or more. |
| `enableColourControl` | `boolean` | - | If true, colour control (separate from colour temperature control) will be enabled if the bulb supports it. |
| `adaptiveLightingShift` | `number` | - | The mired for each Adaptive Lighting update will be increased by this value, making the light appear warmer. Set to -1 to remove Adaptive Lighting feature. Must be -1 or more. |
| `transitionTime` | `number` | - | Transition time (in seconds?) for brightness and colour temperature changes. Applies to Wemo Bulb (not Dimmer). Must be 0 or more. |
| `manualIP` | `string` | - | If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. http://192.168.1.1:49153/setup.xml. |
| `listenerType` | `string` | - | UPnP allows for real-time notifications when your device is controlled, but can be problematic if your device is on a different IP network/VLAN to Homebridge. In this case you should use HTTP polling. |

### Wemo Links (`wemoLinks`)

Optional settings for Wemo Link hubs.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting has no effect except to help identify this device. |
| `serialNumber` | `string` | - | Serial Number |
| `ignoreDevice` | `boolean` | - | If true, this Link's subaccessories will be removed and ignored from HomeKit. |
| `manualIP` | `string` | - | If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. http://192.168.1.1:49153/setup.xml. |
| `listenerType` | `string` | - | UPnP allows for real-time notifications when your device is controlled, but can be problematic if your device is on a different IP network/VLAN to Homebridge. In this case you should use HTTP polling. |

### Wemo Motions (`wemoMotions`)

Optional settings for Wemo Motions.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting has no effect except to help identify this device. |
| `serialNumber` | `string` | - | Serial Number |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `noMotionTimer` | `number` | - | A timer (in seconds) for how long after motion is not detected that the state is changed. |
| `manualIP` | `string` | - | If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. http://192.168.1.1:49153/setup.xml. |

### Wemo Outlets (`wemoOutlets`)

Optional settings for Wemo WiFi Outlets and Outdoor Plugs.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting has no effect except to help identify this device. |
| `serialNumber` | `string` | - | Serial Number |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `showAs` | `string` | - | Show As |
| `manualIP` | `string` | - | If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. http://192.168.1.1:49153/setup.xml. |
| `listenerType` | `string` | - | UPnP allows for real-time notifications when your device is controlled, but can be problematic if your device is on a different IP network/VLAN to Homebridge. In this case you should use HTTP polling. |

### Wemo Others (`wemoOthers`)

Optional settings for Wemo Heater, Dehumidifier, Air Purifier, Crockpot and Coffee Maker.

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `label` | `string` | - | This setting has no effect except to help identify this device. |
| `serialNumber` | `string` | - | Serial Number |
| `ignoreDevice` | `boolean` | - | If true, this accessory will be removed and ignored from HomeKit. |
| `manualIP` | `string` | - | If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. http://192.168.1.1:49153/setup.xml. |
| `listenerType` | `string` | - | UPnP allows for real-time notifications when your device is controlled, but can be problematic if your device is on a different IP network/VLAN to Homebridge. In this case you should use HTTP polling. |
