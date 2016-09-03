To keep control mappings clean, we opted for a centralized way to query for the values of your given gamepad control. This allows us to easily reconfigure control mappings by just changing a string. The structure is very simple:

`<Shift?><Control><Gamepad #>`

* `Shift` - an optional `^` character to add to the beginning to check for the set button assigned to `shift`.
* `Control` - the control we are querying for. Different controls detailed below.
* `Gamepad #` - in a standard FTC game, there are two gamepads. We want to query one of them. It can either be `1` or `2`.

##Example

To check whether both `Shift` and `A` are being pressed on `Gamepad 1`, your query would be:

`^A1`

##Controls

| Human | Legacy | CQL | Returns |
| ----- | ---- | ---- | ---- |
| button a | `a` | `A` | `bool` |
| button b | `b` | `B` | `bool` |
| button x | `x` | `X` | `bool` |
| button y | `y` | `Y` | `bool` |
| dpad down | `dpad_down` | `DD` | `bool` |
| dpad left | `dpad_left` | `DL` | `bool` |
| dpad right | `dpad_right` | `DR` | `bool` |
| dpad up | `dpad_up` | `DU` | `bool` |
| left bumper | `left_bumper` | `LB` | `bool` |
| right bumper | `right_bumper` | `RB` | `bool` |
| left trigger | `left_trigger` | `LT` | `ArrayList<float>` `[Float y]` |
| right trigger | `right_trigger` | `RT` | `ArrayList<float>` `[Float y]` |
| right stick button | `right_stick_button` | `RSB` | `bool` |
| left stick button | `left_stick_button` | `LSB` | `bool` |
| right stick x and y | `right_stick_x, right_stick_y` | `RS` | `ArrayList<float>` `[Float x, Float y]` |
| left stick x and y | `left_stick_x, left_stick_y` | `LS` | `ArrayList<float>` `[Float x, Float y]` |


##ControlParser

CQL's use is available as `ControlParser`, which is wired already to the controllers. For `float`-related controls, you call `ControlParser.range("MYQUERY")`. For `bool`-related controls, call `ControlParser.button("MYQUERY");`. The shift key is assigned in the ControlParser's constructor.