## Board

There exists multiple versions of the smartboard, see
* [Smartboard V1 (B100)](https://github.com/kcapp/smartboard/wiki/Smartboard-V1)
* [Smartboard V2 (BD100)](https://github.com/kcapp/smartboard/wiki/Smartboard-V2)

### Teardown (all models)
Backside of the board can easily be removed by unscrewing the screws along the edge of the board, as well as three screws in the middle of the board.

For `V1` make sure to also remove the main unit by loosening the two clips on each side and popping it out.


This will expose the electronics of the board, as well as connectors for the batteries and button.

### Bluetooth Chip (CC2541)
All boards seems to use the same [Texas Instruments CC2541 Bluetooth LE](https://www.ti.com/product/CC2541) chip.

#### Smartboard V1
In the original version of the smartboard this chip can be found inside the "main" component of the board attached on the back.

Here you can see the location of the chip on a V1 board, marked in red:
[[/images/v1/v1_internals_cc2541.jpg|CC2541 Chip]]

#### Smartboard V2
In the second version of the board, the "main" component available in `V1` no longer exist, and there are less visible electronics. But the same chip is used

Here you can see the location of the chip on a V2 board, marked in red:
[[/images/v2/v2_internals_cc2541.jpg|CC2541 Chip]]