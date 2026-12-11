## Config

Represents a NORA configuration node: the connection between Node-RED and your [Smart NORA](https://smart-nora.eu/) account.

Node attributes:
- `Name` - identifier for the config node
- `Email` - read only; the email of the Smart NORA account this node is linked to
- `Login` - opens a Smart NORA window where you sign in (if needed) and confirm linking this Node-RED instance to your account. When it closes, `Email` shows the linked account. See the [setup guide](../../setup/README.md#3-add-devices-to-a-flow)
- `Home name` - suggested name for the structure (`structureHint`) where this device is installed. Google attempts to use this value during user setup
- `Group` - group name to identify multiple instances of node-red connecting with the same account. **If left blank** it will default to the configuration node id (so replacing the configuration node creates a new group, see the [FAQ](../../faq/README.md#i-have-ghost-or-duplicate-devices-in-google-home))
- `Two Factor` - same as the *node specific* `Two Factor` attribute described [here](../common.md) but will override the `Two Factor` for any node that uses this configuration
- `Local execution support` - if checked will enable local execution support for devices that use this configuration. Note that not all devices support local execution path, see the [FAQ](../../faq/README.md#how-does-local-execution-work).
- `Store state in node context` - if checked, the node state will be saved in the node context so that it can be persisted (depending on node-red config) between node changes/flow restarts/node-red restart.
- `Disable validation warnings` - if checked, the message validation warnings in node-red logs will be disabled
- `Send name and location on the output` - if checked, the device name and room are attached to output messages `msg` as properties `device` and `location`
