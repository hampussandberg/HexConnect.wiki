This software is running on the STM32F103C8 on the [Data Processor Board](https://github.com/hampussandberg/HexConnect/wiki/Data-Processor-Board).

### SPI Flash Memory Map
The main purpose of the SPI Flash is to store different configuration bit files for the FPGA. Bit files can vary in size depending on if compression is enabled or not but the largest possible size for the FPGA currently used (EP4CE10) is 2 944 088 bits = 368 011 bytes.

The SPI Flash (S25FL116K0XMFI011) has this memory organization:
- 32 blocks with 64 kbytes in each
- 512 sectors with 4 kbytes in each
- 8192 pages with 256 bytes in each

**This means 1 block = 16 sectors = 256 pages**

Erase commands can be done on the full chip, a block or a sector. We therefore have to align the bit files so that it's easy to erase them separately. One bit file takes up 368011/(64*1024) = 5,6154... blocks ≈ 6 blocks. If we assign 6 blocks for each bit file we should get the best erase performance.

A memory map of the SPI Flash can be seen below.

Block | Sector | Page | Startaddress (Hex) | Content
--- | --- | --- | --- | ---
0 | 0 | 0 | 0x00000000 | _reserved_
- | - | - | - | -
6 | 96 | 1536 | 0x00060000 | FPGA Bit File 1 Header
6 | 96 | 1537 | 0x00060100 | FPGA Bit File 1 Data Start
- | - | - | - | -
12 | 192 | 3072 | 0x000C0000 | FPGA Bit File 2 Header
12 | 192 | 3073 | 0x000C0100 | FPGA Bit File 2 Data Start
- | - | - | - | -
31 | 511 | 8192 | 0x00200000 | Last page on SPI Flash


### FPGA Bit File Header
- Bit[0:3]: 32-bit number with the size of the bit file. This is checked before reading a bit file in memory to make sure it's a valid bit file.

### UART1 Communication
The UART1 can be used to write bit files to the SPI Flash or to configure the FPGA. To make sure the communication is a bit more reliable there is a checksum byte at the end of a transmission.

The basic structure of a command is:  
` [0xAA, 0xBB, 0xCC, (1 byte command), (2 byte data count), (data), (1 byte checksum)] `  
Where 0xAA, 0xBB, 0xCC is a header to detect the start of a transmission

Value | Command | Data | Return Value
--- | --- | --- | ---
0x10 | UART_COMM_COMMAND_SET_FLASH_WRITE_ADDRESS | 4 bytes write address to save | None
0x11 | UART_COMM_COMMAND_GET_FLASH_WRITE_ADDRESS | None | The 4 byte write address MSByte first
0x20 | UART_COMM_COMMAND_ERASE_FULL_FLASH | None | None
0x21 | UART_COMM_COMMAND_ERASE_SECTOR_IN_FLASH | 4 bytes address for sector to erase | None
0x22 | UART_COMM_COMMAND_ERASE_FPGA_BIT_FILE | 1 byte number of the bit file | None
0x30 | UART_COMM_COMMAND_WRITE_DATA_TO_FLASH | The data to write, 0 to 512 bytes | None
0x40 | UART_COMM_COMMAND_READ_DATA_FROM_FLASH | 4 bytes read address, 1 byte num of bytes to read | The data read
0x50 | UART_COMM_COMMAND_START_FPGA_CONFIG | 1 byte number of the bit file to config with | None