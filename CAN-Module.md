### 3D Renderings
<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/can-module/top-3d.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/can-module/top-3d.png" alt="Top View"/></a>
<br/>
<em>Top View</em>
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/can-module/bottom-3d.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/can-module/bottom-3d.png" alt="Bottom View"/></a>
<br/>
<em>Bottom View</em>
</p>

### Schematics
Schematics can be found [here](https://github.com/hampussandberg/HexConnect/blob/master/Documentation/version-2/schematics/Serial%20Monitor%20CAN%20Module%20Project.PDF).

### Introduction and specification
* Module ID: 3
* Fully isolated power and signals
* Outputs can be disconnected with a relay
* Termination resistor can be connected with a SSR relay

### Inputs
* IN_A+: _nc_
* IN_A-: _nc_
* IN_B: **SWITCH** - a HIGH signal switches the output relay ON and connects the outputs to the connector
* IN_C: **ID** - Used to set the module ID
* IN_D+: _nc_
* IN_D-: **TERMINATION** - a HIGH signal enables the termination resistor between CAN High and CAN Low
* IN_E+: **CAN_TX** - Non-isolated TX pin for the CAN transceiver
* IN_E-: **CAN_RX** - Non-isolated RX pin for the CAN transceiver

### Outputs
* OUT_A: 5V isolated
* OUT_B: GND isolated
* OUT_C: CAN High (CAN +)
* OUT_D: CAN Low (CAN -)

### Software Modes
* CAN

### Mechanical
The board is 4 layer, 23.5x28 mm.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/can-module/mechanical-drawing.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/can-module/mechanical-drawing.png" alt="Mechanical Drawing"/></a>
<br/>
<em>Mechanical Drawing</em>
</p>