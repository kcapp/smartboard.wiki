Raw dump of board data from `bluetoothctl` can be found [here](https://github.com/kcapp/smartboard/wiki/docs/smartboard_v2_dump.txt)

## Board Info
**Model**: BD100

**P/N**: 79700

## Hardware
Front of a V2 board
[[/images/v2/v2_front.png|Smartboard Version 2]]

### Newer model
Close up of the internals of a V2 board
[[/images/v2/v2_internals_closeup_2.jpg|Board V2 Internals]]

### Older model
Close up of the internals of a (older) V2 board
[[/images/v2/v2_internals_closeup.jpg|Board V2 Internals]]

## Button
Button consist of a magnetizer to allow magnetizing the darts before throwing, a single green LED and the actual button
[[/images/v2/v2_button_closeup.jpg|Button Closeups]]

### LED
* Off
    * Board is off
* Rapid double blink
    * Board is in discovery mode, waiting to be connected
    [[/images/v2/v2_button_connecting.gif|Button Connecting]]
* Solid
    * Client is connected to the board
    [[/images/v2/v2_button_connected.jpg|Button Connected]]
* Slow long blink
    * Throw notifications are enabled
    [[/images/v2/v2_button_throw_enabled.gif|Button Connected]]

## Software
```
Device XX:XX:XX:XX:XX:XX (public)
    Name: joofunn Dartboard
    Alias: joofunn Dartboard
    Paired: no
    Trusted: no
    Blocked: no
    Connected: yes
    LegacyPairing: no
    UUID: Generic Access Profile    (00001800-0000-1000-8000-00805f9b34fb)
    UUID: Generic Attribute Profile (00001801-0000-1000-8000-00805f9b34fb)
    UUID: Device Information        (0000180a-0000-1000-8000-00805f9b34fb)
    UUID: Battery Service           (0000180f-0000-1000-8000-00805f9b34fb)
    UUID: Unknown                   (0000fff0-0000-1000-8000-00805f9b34fb)
    Modalias: bluetooth:v000Dp0000d0110
```

### Version
* Firmware Version: 2.0
* Hardware Version: 2.0
* Software Version: 2.0

## Attributes
| Name                                        | Type            | ID                            | GUID                                 |
|---------------------------------------------|-----------------|-------------------------------|--------------------------------------|
| Generic Attribute Profile                   | Primary Service | service0008                   | 00001801-0000-1000-8000-00805f9b34fb |
| Device Information                          | Primary Service | service0009                   | 0000180a-0000-1000-8000-00805f9b34fb |
| System ID                                   | Characteristic  | service0009/char000a          | 00002a23-0000-1000-8000-00805f9b34fb |
| Model Number String                         | Characteristic  | service0009/char000c          | 00002a24-0000-1000-8000-00805f9b34fb |
| Serial Number String                        | Characteristic  | service0009/char000e          | 00002a25-0000-1000-8000-00805f9b34fb |
| Firmware Revision String                    | Characteristic  | service0009/char0010          | 00002a26-0000-1000-8000-00805f9b34fb |
| Hardware Revision String                    | Characteristic  | service0009/char0012          | 00002a27-0000-1000-8000-00805f9b34fb |
| Software Revision String                    | Characteristic  | service0009/char0014          | 00002a28-0000-1000-8000-00805f9b34fb |
| Manufacturer Name String                    | Characteristic  | service0009/char0016          | 00002a29-0000-1000-8000-00805f9b34fb |
| IEEE 11073-20601 Regulatory Cert. Data List | Characteristic  | service0009/char0018          | 00002a2a-0000-1000-8000-00805f9b34fb |
| PnP ID                                      | Characteristic  | service0009/char001a          | 00002a50-0000-1000-8000-00805f9b34fb |
| Unknown                                     | Primary Service | service0022                   | 0000fff0-0000-1000-8000-00805f9b34fb |
| Unknown                                     | Characteristic  | service0022/char0023          | 0000fff1-0000-1000-8000-00805f9b34fb |
| Client Characteristic Configuration         | Descriptor      | service0022/char0023/desc0025 | 00002902-0000-1000-8000-00805f9b34fb |
| Unknown                                     | Characteristic  | service0022/char0026          | 0000fff2-0000-1000-8000-00805f9b34fb |
| Unknown                                     | Characteristic  | service0022/char0028          | 0000fff3-0000-1000-8000-00805f9b34fb |

## Characteristics
| Characteristic       | Flags        | Value          |
|----------------------|--------------|----------------|
| service0009/char000a | read         | -              |
| service0009/char000c | read         | Dartboard (Br) |
| service0009/char000e | read         | A0000000       |
| service0009/char0010 | read         | V2.00          |
| service0009/char0012 | read         | V2.00          |
| service0009/char0014 | read         | V2.00          |
| service0009/char0016 | read         | joofunn        |
| service0009/char0018 | read         | experimental   |
| service0009/char001a | read         | .......        |
| service0022/char0026 | write        |                |
| service0022/char0028 | read, write  | -              |
| service0022/char0023 | notify       |                |
