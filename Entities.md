Below is a list of all entities that the integration creates:

| Entity ID                                         | Name        | Enabled | Description                                                                                                   |
|---------------------------------------------------|-------------|:-------:|---------------------------------------------------------------------------------------------------------------|
| binary_sensor.ledfx\_{ip_address}\_state          | State       |    +    | Connection status to LedFx                                                                                    |
| light.ledfx\_{ip_address}\_{device_code}          | -           |    +    | Control of a device linked to LedFx (Enable, Disable, Select an effect, Adjust the brightness of the effect). |
| sensor.ledfx\_{ip_address}\_{name}                | -           |    -    | LedFx settings sensors                                                                                        |
| select.ledfx\_{ip_address}\_audio\_input          | Audio input |    +    | Setting the input audio device                                                                                |
| select.ledfx\_{ip_address}\_{device_code}\_{name} | -           |    -    | Settings for the selected effect (string, enum)                                                               |
| number.ledfx\_{ip_address}\_{device_code}\_{name} | -           |    -    | Settings for the selected effect (number, integer)                                                            |
| switch.ledfx\_{ip_address}\_{device_code}\_{name} | -           |    -    | Settings for the selected effect (boolean)                                                                    |
| button.ledfx\_{ip_address}\_{scene_name}          | -           |    +    | Scene launch button                                                                                           |