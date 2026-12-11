## Speaker

**Experimental.** Represents a simple [Google Home Speaker](https://developers.home.google.com/cloud-to-cloud/guides/speaker) with on/off and volume. For more control (mute, media state, inputs, apps, channels), use the [media](../media/README.md) node with `Device Type` set to `Speaker`.

Node attributes:
- [Common](../common.md)
- `Volume step` - the default step for relative volume commands like "volume up" (default 1)

Input/output payload is an object with the following properties:
- `on` - boolean: true/false, default: false. Indicates if the speaker is on
- `volume` - number: 0-100, default: 50. The current volume
- `online` - boolean: true/false, default: true. Flag that indicates if a device is online.
