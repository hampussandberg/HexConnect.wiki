### 3D Renderings
<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/ui-processor-board/top-3d.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/ui-processor-board/top-3d.png" alt="Top View"/></a>
<br/>
<em>Top View</em>
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/ui-processor-board/bottom-3d.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/ui-processor-board/bottom-3d.png" alt="Bottom View"/></a>
<br/>
<em>Bottom View</em>
</p>

### MCU
The MCU is a [STM32F429ZI](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1577/LN1806/PF255419) which is basically an ARM Cortex-M4 with some convenient graphics peripherals. Some key features are:
- SDRAM interface
- Chrom-ART Accelerator (DMA2D) for handling graphics
- LCD controller
- A lot of communication interfaces (SPI, I2C, etc)
- 2MB of flash memory
- Real time clock (RTC)

The JTAG-SWD connector has the following pinout:

1. 3.3V
2. JTMS-SWDIO
3. GND
4. JTCK-SWCLK
5. GND
6. JTDO
7. (KEY)
8. JTDI
9. GND
10. NJTRST

### Data Header
The data header is used to communicate with the data processor board and has two SPI channels on it (SPI4 and SPI5). It has the following pinout:

1. SPI4_NSS
2. SPI4_SCK
3. SPI4_MISO
4. SPI4_MOSI
5. GND
6. GND
7. SPI5_NSS
8. SPI5_SCK
9. SPI5_MISO
10. SPI5_MOSI

### Power Header
The power header provides the power to the board in form a 5V supply. It also has a pin with 3.3V coming from the board so that it can power external devices with 3.3V. VBAT is used to power the RTC when no external power is present on the 5V_IN pin, this makes sure the clock is still running. A POWER_STAT pin is used in conjunction with the connector board to tell which power source is in use. The I2C interface can be used for external communication with for example a "smart" battery pack.

1. 5V_IN
2. GND
3. 5V_IN
4. GND
5. 3.3V
6. GND
7. VBAT
8. POWER_STAT
9. I2C3_SDA
10. I2C3_SCL

### LCD-connector

### USB-connector

### EEPROM

### SDRAM Memory

### FLASH Memory

### Power

### Mechanical