## Security System

Represents a [Google Home Security System](https://developers.home.google.com/cloud-to-cloud/guides/securitysystem) device.

Node attributes:
- [Common](../common.md)
- `If arm/disarm state doesn't change via voice, warn user` - if checked, the assistant will warn if the device is already armed/disarmed
- `Arm Levels` - optional list of security levels (leave empty if the system only has armed/disarmed):
  - `value` [left input] - the string used in `currentArmLevel` to identify this level
  - `name` [right input] - comma separated list of words in the selected language that Google Assistant will recognize for this level
- `Language` - language in which the arm level names are written

Input/output payload is an object with the following properties:
- `online` - boolean: true/false, default: true. Flag that indicates if a device is online.
- `isArmed` - boolean, default: false. Indicates if the device is currently armed.
- `currentArmLevel` - string, default: **first value from arm levels (if any)**. Required if the Arm Levels are specified. If multiple security levels exist, indicates the value of the current security level.
- `exitAllowance` - number, default: undefined. Indicates the time, in seconds, the user has to leave before currentArmLevel takes effect.

Example flow:
```
[{"id":"5ec0a1.inject.arm","type":"inject","name":"Arm (home)","props":[{"p":"payload"}],"payload":"{\"isArmed\":true,\"currentArmLevel\":\"L1\"}","payloadType":"json","x":150,"y":80,"wires":[["5ec0a1.security"]]},{"id":"5ec0a1.inject.disarm","type":"inject","name":"Disarm","props":[{"p":"payload"}],"payload":"{\"isArmed\":false}","payloadType":"json","x":150,"y":120,"wires":[["5ec0a1.security"]]},{"id":"5ec0a1.security","type":"noraf-security","devicename":"Security System","roomhint":"","name":"","passthru":false,"topic":"","twofactor":"off","twofactorpin":"","filter":false,"language":"en","armLevels":[{"v":"L1","n":"home and guarding,SL1"},{"v":"L2","n":"away and guarding,SL2"}],"asyncCmd":false,"outputs":1,"errorifstateunchaged":false,"nora":"5ec0a1.config","x":380,"y":100,"wires":[["5ec0a1.debug"]]},{"id":"5ec0a1.debug","type":"debug","name":"","active":true,"tosidebar":true,"complete":"false","x":590,"y":100,"wires":[]},{"id":"5ec0a1.config","type":"noraf-config","name":"nora config","group":"","twofactor":"off","twofactorpin":"","localexecution":true,"structure":""}]
```
