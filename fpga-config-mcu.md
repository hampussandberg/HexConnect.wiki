This software is running on the STM32F103C8 on the [Data Processor Board](https://github.com/hampussandberg/HexConnect/wiki/Data-Processor-Board).

### SPI Flash Memory Map
The main purpose of the SPI Flash is to store different configuration bit-files for the FPGA. The bit files can vary in size depending on if compression is enabled or not but the largest possible size for the FPGA currently used (EP4CE10) is 2 944 088 bits = 368 011 bytes.

Page | Address (Hex) | Content
--- | --- | ---
0 | 0x00000000 | _reserved_
1 | 0x00000100 | FPGA Bit File 1 Header
