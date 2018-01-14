# Axis Zone Mapping

## Deadzone

A deadzone represents the region of an axis that should be considered as having zero output.
Having a deadzone in place will better ensure that there is no accidental output value generated
by having your finger at rest on an analog stick or trigger and no accidental output value is generated
from an axis that does not return to the absolute resting position.

```
LS: 0.09
RS: 0.09
L2: 0.30
R2: 0.30
```

## Anti-Deadzone

An anti-deadzone acts as an offset for use with an axis to denote the minimum output value generated after
an axis has left its assigned deadzone. This is mainly meant to help with mapping an axis to the assigned deadzone value used for an axis in a video game. For example, the typical assigned deadzone for XInput LS in a video game
is around 8000 (25%). With no anti-deadzone assigned, an axis would have to move past the assigned deadzone
in DS4Windows along with the game's assigned axis deadzone.

```
LS: 0.25
RS: 0.25
L2: 0.00
R2: 0.00
```

## Maxzone

A maxzone denotes how far an axis will have to travel before the maximum output value will be generated.
This setting mainly helps with older controllers as an axis might not be able to reach its maximum output value
as an axis gets worn out with use. This setting can also help if you would like to reduce the amount of travel
required to reach the maximum axis value.

```
LS: 1.00
RS: 1.00
L2: 1.00
R2: 1.00
```

## Rotation

The rotation setting is meant to help correct the orientation of an analog stick if your thumb is slightly
shifted when moving an analog stick. For example, your thumb might be slightly shifted from center when the
analog stick is moved fully north. My thumbs shift slightly to the right when moving an analog stick fully north
due to the way my hands grip the DS4. The value used denotes the number of degrees used to adjust the
final axis output value.

```
LS: -4
RS: 4
```

## Output Curve

Assigning an output curve is mainly useful for RS when emulating a mouse. When emulating a mouse with RS, I would recommend using the **Enhanced Precision** setting. Otherwise, using the **Linear** setting and tweaking the other mapping settings will be what you will probably want.

# Sensitivity

```
LS: 1.00
RS: 1.00
L2: 1.00
R2: 1.00
Sixaxis X: 1.00
Sixaxis Z: 1.00
```

# Gyro As Mouse

One new way to control the camera in a game is to use the gyroscope built into the DS4 as opposed to the traditional
approach of using the right analog stick. You would tilt the controller in the direction you want the camera
to move and the camera would stop panning once you stop moving the controller. This allows the DS4 to behave like
a typical relative mouse and it allows for faster mouse movement than emulating a relative mouse with an analog stick.
The main problem is that the orientation of your hands matters and you will occasionally have to move your hands
back to a comfortable resting position; this is similar to picking up your mouse to move it back to a center position.

```
Triggers: L1
Trigger Behavior - Turns Gyro: Off
Gyro Sensitivity: 100
Vertical Scale: 100%
X Axis: Yaw
Invert X: Off
Invert Y: Off
Smoothing: On
Smooth Weight: 0.500
```

# Other settings

## Mouse Sensitivity

This setting is only useful when using an analog stick to emulate a mouse. This can be used in a fully KB+M profile or in a mixed XInput + Mouse profile.

```
Mouse sensitivity: 34
```

## Use DInput only

When using a fully KB+M configuration in a profile, it would be better to enable **Use DInput only**. Otherwise, the setting should be disabled.

# Steering Wheel

Using the accelerometer built into the DS4, it is possible to play racing and other driving games by holding the DS4 so the lightbar is pointing up towards the ceiling and tilting the DS4 to each side like it were a steering wheel. Although it is possible, I do not think that it is better than the old standby method of using an analog stick for controlling steering. Settings have been found that get the experience pretty close though. These settings have been tested in the game DiRT Showdown.

```
Sixaxis X Deadzone: 0.03
Sixaxis X Anti-Deadzone: 0.41
Sixaxis X Max Zone: 0.72
```