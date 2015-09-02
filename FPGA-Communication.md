### Command Format
Byte0 | Byte1 
--- | --- 
Command | Data

### General Commands
**0x10 - Enable Channel Power**  
Compatible modules: All

**0x11 - Disable Channel Power**  
Compatible modules: All

**0x12 - Get Channel Power**  
Compatible modules: All

**0x20 - Enable Channel Output**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [CAN Module](https://github.com/hampussandberg/HexConnect/wiki/CAN-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)

**0x21 - Disable Channel Output**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [CAN Module](https://github.com/hampussandberg/HexConnect/wiki/CAN-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)

**0x22 - Get Channel Output**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [CAN Module](https://github.com/hampussandberg/HexConnect/wiki/CAN-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)

**0x30 - Get Channel ID**  
Compatible modules: All


**0x40 - Set Channel Direction**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)

**0x41 - Get Channel Direction**  
Compatible modules: [GPIO Module](https://github.com/hampussandberg/HexConnect/wiki/GPIO-Module), [RS-232 Module](https://github.com/hampussandberg/HexConnect/wiki/RS-232-Module)

### CAN Module Specifics
**Enable Termination**  

**Disable Termination**  

**Get Termination**  

### GPIO Module Specifics

### RS-232 Module Specifics
