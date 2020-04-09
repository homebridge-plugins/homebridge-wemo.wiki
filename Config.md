Note, in order for the wemo homebridge plugin to work alongside the wemo app in iOS 13, you must:

- Turn off wemo in the `Settings` app under `Privacy -> HomeKit`

The wemo app will still work, but doing this will allow control of wemo outlets via Siri.  Without doing this, Siri will respond to on/off commands with something like "Hmm, that feature is not available for...".

Configuration sample:

```javascript
{
    "bridge": {
        "name": "HomebridgePI",
        "username": "CD:22:3D:E3:CE:30",
        "port": 51826,
        "pin": "031-45-156"
    },
    
    "description": "The Onion!",

    "platforms": [],

    "accessories": [
        {
            "accessory": "WeMo",
            "name": "Lounge Lamp",
            "description": "The Lamp in the Loungeroom",
            "wemo_name": "Lounge Lamp"
        },
        {
            "accessory": "WeMo",
            "name": "Outside Lights",
            "description": "The Festoon Lights in the Back Yard.",
            "wemo_name": "Festoon Lights"
        },
        {
            "accessory": "WeMo",
            "name": "Bookcase Lamp",
            "description": "The Festoon Lights in the Back Yard.",
            "ip": "192.168.1.65",
            "port": 49153,
        }
    ]
}
```