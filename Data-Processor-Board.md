### 3D Renderings
<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/data-processor-board/top-3d.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/data-processor-board/top-3d.png" alt="Top View"/></a>
<br/>
<em>Top View</em>
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/data-processor-board/bottom-3d.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/data-processor-board/bottom-3d.png" alt="Bottom View"/></a>
<br/>
<em>Bottom View</em>
</p>

### Data Header
The data header is used to communicate with the UI processor board. To avoid problems with ground loops and other nasty things the SPI signals coming from the UI processor is converted to LVDS signals that are available at the header. It has the following pinout:

1. SPI_CS_N
2. SPI_CS_P
3. SPI_SCK_N
4. SPI_SCK_P
5. SPI_MISO_N
6. SPI_MISO_P
7. SPI_MOSI_N
8. SPI_MOSI_P


### Power Header
The power header provides the power to the board in from a 5V supply. It also has a pin with 3.3V coming from the board so that it can power external devices with 3.3V.

1. 5V_IN
2. GND
3. 5V_IN
4. GND
5. 3.3V
6. GND
7. NC
8. NC
9. NC
10. NC

### FPGA

### SDRAM Memory

### A/D Converter

### Config MCU

### UART1 Header
UART1 is available here to be used for debugging, bootloading or to connect some external peripheral. The pinout is:

1. GND
2. UART1_TX
3. UART1_RX

### Flash Memory

### MicroSD Card

### Mechanical
The board is 85x45 mm. It has three mounting holes that can be used to secure it to a case or another board.

**TODO:** Mechanical drawing