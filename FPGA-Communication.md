### Command Format
Byte0 | Byte1
--- | ---
Command | Data

### General Commands

**0x10 - Channel Power**  
Compatible modules: All  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
res | res | res | Op[1] | Op[0] | Ch[2] | Ch[1] | Ch[0]

- Op=0x0 - Get Current Power
- Op=0x1 - Enable Power
- Op=0x2 - Disable Power

- Ch=0x7 - All channels
- Ch=0x0 - No channel
- Ch=0x1-0x6 - Channel no 1 to 6


**0x20 - Channel Output**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [CAN Module](https://github.com/hampussandberg/HexConnect/wiki/CAN-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
res | res | res | Op[1] | Op[0] | Ch[2] | Ch[1] | Ch[0]

- Op=0x0 - Get Current Output
- Op=0x1 - Enable Output
- Op=0x2 - Disable Output

**0x30 - Get Channel ID**  
Compatible modules: All  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
x    | x    | x    | x    | x    | Ch[2] | Ch[1] | Ch[0]


**0x40 - Set Channel Direction**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
x    | x    | x    | x    | x    | Ch[2] | Ch[1] | Ch[0]

**0x41 - Get Channel Direction**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
x    | x    | x    | x    | x    | Ch[2] | Ch[1] | Ch[0]

### CAN Module Specifics
**Enable Termination**  

**Disable Termination**  

**Get Termination**  

### GPIO Module Specifics

### RS-232 Module Specifics