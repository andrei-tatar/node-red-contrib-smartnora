# Frequently asked questions

Answers to the things people run into most. New here? Start with the [setup guide](../setup/README.md).

> These answers are also on the website: https://smart-nora.eu/faq

- [Some devices show no status in the Google Home app and only work by voice](#some-devices-show-no-status-in-the-google-home-app-and-only-work-by-voice)
- [My garage door or lock doesn't show up in Google Home](#my-garage-door-or-lock-doesnt-show-up-in-google-home)
- [I have ghost or duplicate devices in Google Home](#i-have-ghost-or-duplicate-devices-in-google-home)
- [I can't link Google Home — it sends me back to the list of services](#i-cant-link-google-home--it-sends-me-back-to-the-list-of-services)
- [How does local execution work?](#how-does-local-execution-work)
- [How can I tell if local execution is working?](#how-can-i-tell-if-local-execution-is-working)
- [How do I move from the old NORA service?](#how-do-i-move-from-the-old-nora-service)

## Some devices show no status in the Google Home app and only work by voice

The controls the Google Home app shows for each device type are designed by Google, and we can't change them. Google publishes [which device types have touch controls](https://developers.google.com/assistant/smarthome/develop/touch-controls).

Devices with two-factor (secondary verification) enabled can't be controlled from the app's touch controls at all, only by voice. You can always control every device from the [Smart NORA dashboard](https://smart-nora.eu/my-nora).

## My garage door or lock doesn't show up in Google Home

Google requires a PIN for garage doors and locks, for security. Until you set one, the device isn't synced and the node shows an error underneath it:

<img src="./missing-2fa.png" width="283" alt="A Garage Door node with the status: Device must have 2FA pin">

Open the node's configuration, set **Two Factor** to **Pin**, enter a PIN and deploy. Google will ask for that PIN whenever you open or unlock the device by voice.

## I have ghost or duplicate devices in Google Home

Each Node-RED instance syncs its devices as a **group**, named by the **Group** setting of the Smart NORA configuration node — or, when that's empty, by the configuration node's id. If you change the group name, or replace the configuration node, the devices are synced again under a new group. Smart NORA can't tell whether the old group was removed or that Node-RED is just offline, so its devices stay.

To clean up, open [Groups](https://smart-nora.eu/my-nora/groups) in your account and delete the groups you no longer use. Google Home is resynced straight away.

<img src="./delete-group.png" width="620" alt="The Groups page showing a group with its device count, status and a Delete group button">

## I can't link Google Home — it sends me back to the list of services

This happens when your account has no devices yet. Add at least one Smart NORA node in Node-RED, deploy it, check it appears in your [dashboard](https://smart-nora.eu/my-nora), then link again.

## How does local execution work?

With local execution, Google speakers and displays on your network send commands straight to Node-RED, without going through the cloud. It's faster, and keeps working when the internet connection is slow.

It needs a [compatible Google device](https://developers.google.com/assistant/smarthome/concepts/local#supported-devices) on the same network as Node-RED, and **Local execution support** turned on in the Smart NORA configuration node (it's on by default). The Google device loads a small app that looks for Smart NORA on your network and sends commands to it. These ports must be reachable between them:

- **6988** (UDP) — discovery broadcast from the Google device
- **6989** (UDP) — Node-RED's reply to the discovery
- **6987** (TCP) — commands from the Google device to Node-RED

Garage doors, locks, sensors, security systems and any device with two-factor enabled always go through the cloud.

## How can I tell if local execution is working?

Look at the status dot under the node: it turns **blue** once the device has received a command over the local network since Node-RED started. Devices that only got commands through the cloud stay **green**.

<img src="./local-execution.png" width="400" alt="Smart NORA light nodes, some with a blue status dot (local) and some with a green one (cloud)">

Not every command goes local: Google decides, and after you set it up it can take a few hours before local execution starts.

For more detail, set Node-RED's log level to `trace` in its `settings.js` and look for lines like:

```
[nora][local-execution] Received discovery packet, sending reply
[nora][local-execution] Executing action.devices.commands.OnOff - device: <group>|<id>
```

## How do I move from the old NORA service?

Smart NORA is a separate service, so moving over is manual: install `node-red-contrib-smartnora` as described in the [setup guide](../setup/README.md) and copy the settings of each old node into the new one — the nodes work the same way.

There is no token to copy any more: the configuration node connects to your account with its **Login** button.
