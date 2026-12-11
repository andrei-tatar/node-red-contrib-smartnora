## Air Purifier

Represents a [Google Home Air Purifier](https://developers.home.google.com/cloud-to-cloud/guides/airpurifier) device. It works like the [fan](../fan/README.md) node: on/off plus a fan speed.

Node attributes:
- [Common](../common.md)
- `Control speed using percentage` - if checked, then the fan speed will be controlled using a percentage (0 - 100), otherwise speed modes need to be defined.
- `Language` - [if not using percentage] - language in which the speed modes are defined.
- `Speeds` - [if not using percentage] - list of predefined speed modes the air purifier will use:
  - `value` [left input] - the string value used in payload to identify this speed mode
  - `name` [right input] - comma separated list of words in the selected language that will help Google Assistant identify this speed mode

Input/output payload is an object with the following properties:
- `on` - boolean: true/false, default: false. Indicates if the air purifier is on
- `online` - boolean: true/false, default: true. Flag that indicates if a device is online.
- `speed`:
  - number - 0 to 100 - if `Control speed using percentage` is checked
  - string - if `Control speed using percentage` is **not** checked, represents the value used to identify the speed mode.

To report air quality or filter life, add a [sensor](../sensor/README.md) node with the matching sensor type.
