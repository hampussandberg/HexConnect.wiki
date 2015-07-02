### 3D Renderings
<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/gpio-module/top-3d.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/gpio-module/top-3d.png" alt="Top View"/></a>
<br/>
<em>Top View</em>
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/gpio-module/bottom-3d.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/gpio-module/bottom-3d.png" alt="Bottom View"/></a>
<br/>
<em>Bottom View</em>
</p>

### Schematics
Schematics can be found [here](https://github.com/hampussandberg/HexConnect/blob/master/Documentation/version-2/schematics/Serial%20Monitor%20GPIO%20Module%20Project.PDF).


### Introduction and specification
The GPIO module can be used for any signal that is 3.3V/5V, i.e. UART serial channels, I2C or just as inputs or outputs.  
* Module ID: 1
* Fully isolated power and signals
* Outputs can be disconnected with a relay
* Two channels that can be set to TX/OUTPUT or RX/INPUT independently with CTRL pins

### Inputs
* IN_A+: **OUT_A** - Outgoing data on channel A
* IN_A-: **IN_A** - Incoming data on channel A
* IN_B: **SWITCH** - a HIGH signal switches the output relay ON and connects the outputs to the connector
* IN_C: **ID** - Used to set the module ID
* IN_D+: **CTRL_B** - A HIGH signal sets channel B to an output and a LOW signal sets it to an input
* IN_D-: **CTRL_A** - A HIGH signal sets channel A to an output and a LOW signal sets it to an input
* IN_E+: **OUT_B** - Outgoing data on channel B
* IN_E-: **IN_B** - Incoming data on channel B

### Outputs
* OUT_A: 5V isolated
* OUT_B: GND isolated
* OUT_C: **CH_A_SWITCHED** - The switched channel A pin
* OUT_D: **CH_B_SWITCHED** - The switched channel B pin

### Software Modes
* GPIO
* UART

### Mechanical
The board is 4 layer, 23.5x28 mm.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/gpio-module/mechanical-drawing.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/gpio-module/mechanical-drawing.png" alt="Mechanical Drawing"/></a>
<br/>
<em>Mechanical Drawing</em>
</p>