The plugin supports the following Wemo device types. Devices are discovered automatically on your local network - no credentials needed.

## Switches and Outlets

| Device | Exposed As | Notes |
| --- | --- | --- |
| Wemo Switch / Mini Smart Plug / Outdoor Plug | Outlet | Can be shown as a switch or an air purifier via the plugin settings |
| Wemo Insight | Outlet | Includes power monitoring (wattage and energy readings visible in the Eve app). Can be shown as a switch or an air purifier via the plugin settings |
| Wemo Light Switch | Switch | |
| Wemo Dimmer | Lightbulb | On/off and brightness |

## Wemo Maker

The Wemo Maker can be exposed in two ways, chosen in the plugin settings:

- **Switch** (default) - with a contact sensor added automatically if a sensor is wired to the Maker
- **Garage Door Opener** - using the Maker's sensor to report open/closed state. The Maker must be set to momentary mode in the Wemo app

## Sensors

| Device | Exposed As |
| --- | --- |
| Wemo Motion / NetCam motion | Motion Sensor |

## Wemo Link and Bulbs

- The Wemo Link hub is supported, exposing its paired LED bulbs individually
- Bulbs support on/off, brightness and (where the bulb supports it) colour temperature with Adaptive Lighting
- Colour control is also available on bulbs that support it - turn on **Enable Colour Control** in the Wemo Lights section of the plugin settings

## Wemo-Enabled Appliances

| Device | Exposed As |
| --- | --- |
| Mr. Coffee (Wemo-enabled) | Switch |
| Crock-Pot (Wemo-enabled) | Heater (the temperature slider sets the cooking time in hours, the speed slider sets the mode) |
| Holmes Heater (Wemo-enabled) | Heater |
| Holmes Humidifier (Wemo-enabled) | Humidifier |
| Holmes Air Purifier (Wemo-enabled) | Air Purifier (with air quality sensor and an Ionizer switch) |

## Show As Options

Wemo Outlets (Switch, Mini Smart Plug, Outdoor Plug) and Wemo Insights can be shown in HomeKit as an **Outlet (Default)**, a **Switch** or an **Air Purifier** via the 'Show As' option in the Wemo Outlets and Wemo Insights sections of the plugin settings. Insight energy readings are kept in all three. The Wemo Light Switch is always shown as a switch.

## A note on newer Wemo devices

Some newer Wemo models (for example the Wemo Smart Plug with Thread) are HomeKit native and do not use the local protocol this plugin relies on - those devices should be added to HomeKit directly and do not need this plugin.

If you have a Wemo device which is not supported, please [create an issue](https://github.com/homebridge-plugins/homebridge-wemo/issues/new/choose) with the details.
