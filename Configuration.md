⚠️ It is recommended (and easier) to use the Homebridge/HOOBS UI plugin settings screen to configure the plugin

## Required Settings
Add the following to your configuration file in the appropriate place. The following are the basic required fields.
```json
{
   "name": "Wemo",
   "platform": "Wemo"
}
```
* ⚠️ The `"platform": "Wemo"` line **must not** be changed

## Optional Settings

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>mode</code></td>
<td align="center"><code>str</code></td>
<td align="center"><code>"auto"</code></td>
<td>

This setting defines how the plugin finds your devices.
* <code>"auto"</code> - the plugin will discover all devices and manual devices
* <code>"semi"</code> - the plugin will discover configured devices and manual devices
* <code>"manual"</code> - the plugin will discover manual devices

</td>
</tr>
<tr>
<td><code>discoveryInterval</code></td>
<td align="center"><code>int</code></td>
<td align="center"><code>30</code></td>
<td>An interval (in seconds) in which the plugin will broadcast on your network to initally find devices and repair connection errors. Must be <code>15</code> or more.</td>
</tr>
<tr>
<td><code>pollingInterval</code></td>
<td align="center"><code>int</code></td>
<td align="center"><code>30</code></td>
<td>An interval (in seconds) in which the plugin will request status updates for devices that don't support UPnP or have it manually disabled. Must be <code>15</code> or more.</td>
</tr>
<tr>
<td><code>disableUPNP</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Global disable option for UPnP. HTTP polling will be used instead. This can also be overridden per accessory later in the config.</td>
</tr>
<tr>
<td><code>wemoClient</code></td>
<td align="center"><code>object</code></td>
<td align="center"><code>{}</code></td>
<td>

Example below gives default values.

```json
"wemoClient": {
   "listen_interface": "",
   "port": 0,
   "discover_opts": {
      "interfaces": "",
      "explicitSocketBind": true
   }
}
```

Where:
* `listen_interface`
  * the network interface to listen on
* `port`
  * a port to bind to for listening to UPnP events (if 0 then a random port is used)
* `discover_opts.interfaces`
  * a list of interfaces to explicitly bind (if empty then bind to all)
* `discover_opts.explicitSocketBind`
  * if true then bind sockets to each discovered interface explicitly instead of relying on the system

</td>
</tr>
<tr>
<td><code>disableDeviceLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, updates for all devices will not be added to the log when they are controlled.</td>
</tr>
<tr>
<td><code>debug</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, more information will be added to the log.</td>
</tr>
<tr>
<td><code>debugFakegato</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the included Fakegato library will debug to the log.</td>
</tr>
<tr>
<td><code>debugNodeSSDP</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the included node-ssdp library will debug to the log.</td>
</tr>
<tr>
<td><code>removeByName</code></td>
<td align="center"><code>str</code></td>
<td align="center"><code>""</code></td>
<td>Define an accessory by Homebridge name to remove from the cache. For example <code>"My Lights"</code>. This can be useful for removing orphan accessories that you no longer have access to.</td>
</tr>
<tr>
<td><code>disablePlugin</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the plugin will remove all accessories and not load the plugin on restart.</td>
</tr>
<tr>
<td><code>makerTypes</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Wemo Maker devices.
* `label` - This setting has no effect except to help identify this device
* `serialNumber` - Serial number of your device
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `makerType` - How to expose in HomeKit, can be `switch` or `garageDoor`
* `makerTimer` - The number of seconds it takes to open/close this garage (only used if `makerType:garageDoor`)
* `reversePolarity` - If <code>true</code>, the plugin will reverse the 'Open' and 'Closed' HomeKit states (only used if `makerType:switch`)
* `manualIP` - If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. <code>http://192.168.1.1:49153/setup.xml</code>
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"makerTypes": [
   {
      "serialNumber": "22************",
      "label": "Front Garage",
      "makerType": "garageDoor",
      "makerTimer": 20,
      "overrideLogging": "default"
   }
]
```

</td>
</tr>
<tr>
<td><code>wemoInsights</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Wemo Insight devices.
* `label` - This setting has no effect except to help identify this device
* `serialNumber` - Serial number of your device
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `showTodayTC` - If `true`, today's consumption will show in the Eve app's Total Consumption field instead of the cumulative value
* `wattDiff` - The plugin will not log device wattage if the difference from the previous value is less than this number (must be <code>1</code> or more)
* `timeDiff` - The plugin will not log device wattage if the time difference (in seconds) from the previous value is less than this number. Must be <code>1</code> or more
* `showAs` - Expose this device as an 'Outlet' (<code>default</code>), 'Switch' (<code>switch</code>) or 'Air Purifier' (<code>purifier</code>)
* `manualIP` - If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. <code>http://192.168.1.1:49153/setup.xml</code>
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"wemoInsights": [
   {
      "serialNumber": "22************",
      "label": "Washing Machine Outlet",
      "showTodayTC": false,
      "wattDiff": 3,
      "showAs": "default",
      "overrideLogging": "debug"
   }
]
```

</td>
</tr>
<tr>
<td><code>wemoLights</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Wemo Light Switch, Dimmer and Bulb devices.
* `label` - This setting has no effect except to help identify this device
* `serialNumber` - Serial number of your device, in the case of a Wemo Bulb (via Link) then use the device ID of the bulb, not the serial number of the Link
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `brightnessStep` - A minimum step for the brightness slider in the Home app. Must be <code>1</code> or more.
* `adaptiveLightingShift` - The mired for each Adaptive Lighting update will be increased by this value, making the light appear warmer. Set to <code>-1</code> to remove Adaptive Lighting feature. Must be <code>-1</code> or more
* `transitionTime` - Transition time (in seconds?) for brightness and colour temperature changes. Applies to Wemo Bulb (not Dimmer). Must be `0` or more
* `manualIP` - If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. <code>http://192.168.1.1:49153/setup.xml</code>
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"wemoLights": [
   {
      "serialNumber": "22************",
      "label": "Bedroom Lamp",
      "brightnessStep": 10,
      "adaptiveLightingShift": 15,
      "transitionTime": 0,
      "overrideLogging": "standard"
   }
]
```

</td>
</tr>
<tr>
<td><code>wemoLinks</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Wemo Link hubs.
* `label` - This setting has no effect except to help identify this device
* `serialNumber` - Serial number of the link
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `manualIP` - If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. <code>http://192.168.1.1:49153/setup.xml</code>

Example:

```json
"wemoLinks": [
   {
      "label": "Wemo Link",
      "serialNumber": "22************",
      "manualIP": "192.168.1.18"
   }
]
```

</td>
</tr>
<tr>
<td><code>wemoMotions</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Wemo Motion devices (Motion Sensor/NetCam).
* `label` - This setting has no effect except to help identify this device
* `serialNumber` - Serial number of your device
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `noMotionTimer` - A timer (in seconds) for how long after motion is not detected that the state is changed
* `manualIP` - If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. <code>http://192.168.1.1:49153/setup.xml</code>
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"wemoMotions": [
   {
      "serialNumber": "22************",
      "label": "Kitchen Sensor",
      "noMotionTimer": 60,
      "overrideLogging": "disable"
   }
]
```

</td>
</tr>
<tr>
<td><code>wemoOthers</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Wemo Heater, Dehumidifier, Air Purifier and Crockpot devices.
* `label` - This setting has no effect except to help identify this device
* `serialNumber` - serial number of your device
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `manualIP` - If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. <code>http://192.168.1.1:49153/setup.xml</code>
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"wemoOthers": [
   {
      "serialNumber": "22************",
      "label": "Bathroom Heater",
      "overrideLogging": "default"
   }
]
```

</td>
</tr>
<tr>
<td><code>wemoOutlets</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your Wemo Outlet devices.
* `label` - This setting has no effect except to help identify this device
* `serialNumber` - Serial number of your device
* `ignoreDevice` - If <code>true</code>, this accessory will be removed and ignored from HomeKit
* `showAs` - Expose this device as an 'Outlet' (<code>default</code>), 'Switch' (<code>switch</code>) or 'Air Purifier' (<code>purifier</code>)
* `manualIP` - If the plugin cannot discover this device you can specify its IP and the plugin will try to determine the correct port. You can also specify a full address to specify both the IP and the port, e.g. <code>http://192.168.1.1:49153/setup.xml</code>
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
"wemoOutlets": [
   {
      "serialNumber": "22************",
      "label": "Hall Light",
      "showAsType": "outlet",
      "overrideLogging": "debug"
   }
]
```

</td>
</tr>
</table>