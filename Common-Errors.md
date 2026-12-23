Here are some of the common errors you may experience with the plugin and how to resolve.

## Timeout Exceeded Error

Entries in the log may be displayed as:

* `[Device] sending update failed as a connection timeout occurred.` (v7.7.7 and earlier show `Task timed out after 9000ms` instead)
* `[Device] sending update failed as a connection timeout occurred (EHOSTUNREACH).`
* `[Device] http error (will be re-attempted).`

This error can appear when controlling an accessory through HomeKit and Homebridge cannot communicate with the device. The plugin searches the network again on every discovery run (every 30 seconds by default, set by **Discovery Interval**) until the device is found again.

If a device from a previous start has not been found yet, the log shows:

* `The following devices have still not been initially found: [Device].`

To resolve:

* Confirm that the device is powered on and connected to your local network

## EHOSTUNREACH Error

Entries in the log may be displayed as:

* `[Device] upnp error (will be re-attempted) [connect EHOSTUNREACH 192.168.1.2:49153].`

This error can appear when the plugin tries to renew the connection (UPNP subscription) with the device but the device cannot be found. The IP of the device may have changed. v7.7.7 and earlier do not show this line, even when the connection fails.

To resolve:

* Confirm that the device is powered on and connected to your local network
* Try restarting Homebridge in case the device has changed IP

## ECONNREFUSED Error

Entries in the log may be displayed as:

* `[Device] upnp error (will be re-attempted) [connect ECONNREFUSED 192.168.1.2:49154].`

This error can appear when the plugin tries to renew the connection (UPNP subscription) with the device but the necessary port has changed. v7.7.7 and earlier do not show this line, even when the connection fails.

* If you set a **Manual IP/URL** for the device, check that the IP and port in it are correct
* Try restarting Homebridge in case the necessary port has changed

## Status Notification Ignored

Entries in the log may be displayed as:

* `[Device] ignoring a status notification from [x] as it does not match the device address [y] - if your network rewrites addresses (docker/nat), enable the Disable Notify Source Check setting.`

The plugin only accepts updates that come from the device's own address. The message shows once per device after each restart.

To resolve:

* If you use Docker bridge networking or NAT, turn on **Disable Notify Source Check** in the plugin settings

## Numerical Errors

These only appear when **Homebridge Debug Mode** is on (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), for example `[urn:Belkin:service:basicevent:1] subscription error, retrying in 10 seconds [412].`

<table>
<tr><td align="center">400</td><td>UPnP connection not valid with devices in a different subnet to Homebridge</td></tr>
<tr><td align="center">412</td><td>UPnP resubscribe attempt after timeout has elapsed</td></tr>
</table>