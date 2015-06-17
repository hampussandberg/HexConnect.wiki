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

### Schematics
Schematics can be found [here](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Documentation/version-2/schematics/Serial%20Monitor%20UI%20Processor%20Board%20Project.PDF).

### MCU
The MCU is a [STM32F429ZI](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1577/LN1806/PF255419) which is basically an ARM Cortex-M4 with some convenient graphics peripherals. Some key features are:
- SDRAM interface
- Chrom-ART Accelerator (DMA2D) for handling graphics
- LCD controller
- A lot of communication interfaces (SPI, I2C, etc)
- 2MB of flash memory
- Real time clock (RTC)

### Debug Header
The JTAG-SWD connector has the following pinout:

Header | Name | MCU
--- | --- | ---
1 | 3.3V | -
2 | JTMS-SWDIO | PA13
3 | GND | -
4 | JTCK-SWCLK | PA14
5 | GND | -
6 | JTDO | PB3
7 | (KEY) | -
8 | JTDI | PA15
9 | GND | -
10 | NJTRST | PB4


### Data Header
The data header is used to communicate with the data processor board. To avoid problems with ground loops and other nasty things the SPI signals coming from the MCU is converted to LVDS signals that are available at the header. It has the following pinout:

Header | Name | MCU After LVDS Driver/Receiver
--- | --- | ---
1 | SPI5_nCS_P | PF6
2 | SPI5_nCS_N | PF6
3 | SPI5_SCK_P | PF7
4 | SPI5_SCK_N | PF7
5 | SPI5_MISO_N | PF8
6 | SPI5_MISO_P | PF8
7 | SPI5_MOSI_P | PF9
8 | SPI5_MOSI_N | PF9


### Power Header
The power header provides the power to the board in from a 5V supply. It also has a pin with 3.3V coming from the board so that it can power external devices with 3.3V. VBAT is used to power the RTC when no external power is present on the 5V_IN pin, this makes sure the clock is still running. A POWER_STAT pin is used in conjunction with the connector board to tell which power source is in use. The I2C interface can be used for external communication with for example a "smart" battery pack.

Header | Name | MCU
--- | --- | ---
1 | 5V_IN | -
2 | GND | -
3 | 5V_IN | -
4 | GND | -
5 | 3.3V | -
6 | GND | -
7 | VBAT | -
8 | POWER_STAT | PB7
9 | I2C3_SDA | PC9
10 | I2C3_SCL | PA8


### UART1 Header
UART1 is available here to be used for debugging, bootloading or to connect some external peripheral. The pinout is:

Header | Name | MCU
--- | --- | ---
1 | 3.3V | -
2 | GND | -
2 | UART1_TX | PA9
3 | UART1_RX | PA10


### LCD-connector
The LCD connects to the board using a 40-pin 0.5mm pitch flat flex cable (FPC/FFC) which can be found easily on eBay or any other place. The pinout is:

- 1-2. BL_VDD (backlight power supply, can be set to 5V or 3.3V using jumper R18 and R17)
- 3. GND
- 4. 3.3V
- 5-6. R0-R1 (grounded)
- 7-12. R2-R7
- 13-14. G0-G1 (grounded)
- 15-20. G2-G7
- 21-22. B0-B1 (grounded)
- 23-28. B2-B7
- 29. GND
- 30. CLK (pixel clock)
- 31. DISP_EN (display enable)
- 32. HSYNC (horizontal sync)
- 33. VSYNC (vertical sync)
- 34. DE
- 35. BL_ADJ (backlight PWM adjust)
- 36. GND
- 37. SDA (touchcontroller)
- 38. SCL (touchcontroller)
- 39. CTP_RST (reset for touchcontroller)
- 40. CTP_INT (interrupt from touchcontroller)

**Please note that a 40-pin LCD can NOT be plugged into this connector directly as the board does not have a LED driver on it.** To avoid any damage to anyone doing this anyway, pin 1 and 2 of the connector is connected to the same voltage BL_VDD which means that no current will flow trough the LCDs backlight which has VLED- on pin 1 and VLED+ on pin 2. The last four pin are also different from most 40-pin LCD which use these for any resistive touch panel that might be present.  
**TODO:** Adapter board with LED driver so that one can connect a 40-pin LCD easily without using the big LCD board?


### USB-connector

### SDRAM Memory
A 64-Mbit SDRAM is used as a buffer for the LCD and as a buffer for the graphics. More information on how this is handled can be found on the [Simple GUI page](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Simple-GUI).  
**TODO:** Leave some memory for the user to store other things from the external flash for example.

### Flash Memory
The board has a 16-Mbit flash memory that can be used to store large images that are to be used on the display for example.

### EEPROM
A 256Kbit EEPROM is available on the board for storing data. This can be used to save settings or other things that need to be retained after the power to the board has been removed.

### Buzzer

### LEDs

### Mechanical
The board is 4 layer, 85x45 mm. It has three mounting holes that can be used to secure it to a case or another board.

**TODO:** Mechanical drawing