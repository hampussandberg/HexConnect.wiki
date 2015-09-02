### Command Format
Byte0 | Byte1
--- | ---
Command | Data

### General Commands

***

**0x10 - Channel Power**  
Compatible modules: All  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
res | res | res | Op[1] | Op[0] | Ch[2] | Ch[1] | Ch[0]

_Operation (Op[1:0]):_
- Op=0x0: Get Current Power  
- Op=0x1: Enable Power  
- Op=0x2: Disable Power
- Op=0x3: reserved

_Channel (Ch[2:0]):_
- Ch=0x0: reserved
- Ch=0x1-0x6: Channel no 1 to 6
- Ch=0x7: All channels

***

**0x20 - Channel Output**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [CAN Module](https://github.com/hampussandberg/HexConnect/wiki/CAN-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
res | res | res | Op[1] | Op[0] | Ch[2] | Ch[1] | Ch[0]

_Operation (Op[1:0]):_
- Op=0x0: Get current output
- Op=0x1: Enable output
- Op=0x2: Disable output
- Op=0x3: reserved

_Channel (Ch[2:0]):_
- Ch=0x0: reserved
- Ch=0x1-0x6: Channel no 1 to 6
- Ch=0x7: All channels

***

**0x30 - Channel ID**  
Compatible modules: All  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
res | res | res | Op[1] | Op[0] | Ch[2] | Ch[1] | Ch[0]

_Operation (Op[1:0]):_
- Op=0x0: Get channel ID
- Op=0x1: Update channel ID
- Op=0x2: reserved
- Op=0x3: reserved

_Channel (Ch[2:0]):_
- Ch=0x0: reserved
- Ch=0x1-0x6: Channel no 1 to 6
- Ch=0x7: All channels

***

**0x40 - Channel Direction**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)  
Data byte:  

Bit7 | Bit6 | Bit5 | Bit4 | Bit3 | Bit2 | Bit1 | Bit0
--- | --- | --- | --- | --- | --- | --- | ---
res | res | Op[1] | Op[0] | SubCh | Ch[2] | Ch[1] | Ch[0]

_Operation (Op[1:0]):_
- Op=0x0: Get channel direction
- Op=0x1: Set channel direction
- Op=0x2: reserved
- Op=0x3: reserved

_Subchannel (SubCh):_
- SubCh=0x0: Subchannel A
- SubCh=0x1: Subchannel B

_Channel (Ch[2:0]):_
- Ch=0x0: reserved
- Ch=0x1-0x6: Channel no 1 to 6
- Ch=0x7: All channels

***

### CAN Module Specifics
**Enable Termination**  

**Disable Termination**  

**Get Termination**  

### GPIO Module Specifics

### RS-232 Module Specifics