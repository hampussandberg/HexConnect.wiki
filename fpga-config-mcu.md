This software is running on the STM32F103C8 on the [Data Processor Board](https://github.com/hampussandberg/HexConnect/wiki/Data-Processor-Board).

### SPI Flash Memory Map
The main purpose of the SPI Flash is to store different configuration bit files for the FPGA. Bit files can vary in size depending on if compression is enabled or not but the largest possible size for the FPGA currently used (EP4CE10) is 2 944 088 bits = 368 011 bytes.

The SPI Flash (S25FL116K0XMFI011) is organized in pages of 256 bytes each. This means that a bit file will occupy at most 1438 pages in the flash. To be able to know how large the file is an additional page is being used where the size is stored as a 32 bit number at the first four bytes. More information can be added to this page later to make it easier to detect what bit file is stored after, version number for example.

A memory map of the SPI Flash can be seen below.

Block | Sector | Page | Startaddress (Hex) | Content
--- | --- | --- | --- | ---
x | x | 0 | 0x00000000 | _reserved_
- | - | - | - | -
x | x | 1 | 0x00000100 | FPGA Bit File 1 Header
x | x | 2 | 0x00000100 | FPGA Bit File 1 first page
x | x | 1439 | 0x00059F00 | FPGA Bit File 1 last page
- | - | - | - | -
x | x | 1440 | 0x0005A000 | FPGA Bit File 2 Header
x | x | 1441 | 0x0005A100 | FPGA Bit File 2 first page
x | x | 2878 | 0x000B3E00 | FPGA Bit File 2 last page
- | - | - | - | -
x | x | 8192 | 0x00200000 | Last page on SPI Flash