## Background Info
The whole project started when I was searching on eBay after TFT LCDs with capacitive touch and found a company called [BuyDisplay](http://www.buydisplay.com/) with a lot of different displays for sale. They had two 7-inch displays with a capacitive touch panel as an option and I choose the one using the RA8875 controller, [link to the display](http://www.buydisplay.com/default/7-inch-lcd-module-capacitive-touch-screen-panel-i2c-spi-serial). They also have one with the SSD1963 controller but I didn't see that one before my order was placed, [link to the SSD1963 display](http://www.buydisplay.com/default/7-tft-screen-touch-lcd-display-module-w-ssd1963-controller-board-mcu).
### Shipping info
I placed an order for one display on april 27 and received it on may 26 and it was sent from the BuyDisplay on may 7. Worth to note is that I chose the cheapest shipping they had but they offer faster shipping which is probably better to choose of one were to order more than one display at the same time.
### Images
Here are some images of the display I received:
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/lcd/lcd-front.png" alt="Front of display"/>
<br/>
<em>Front of display</em>
</p>
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/lcd/lcd-back.png" alt="Back of display"/>
<br/>
<em>Back of display</em>
</p>
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/lcd/lcd-date.png" alt="Date code of display"/>
<br/>
<em>Date code of display</em>
</p>

## Data Interface
To get the fastest frame update as possible the parallell 16-bit 8080 interface was chosen. There are a couple of jumpers on the LCD board which has to be set or removed in order to select the interface but all the information is available in the [datasheet](http://www.buydisplay.com/download/manual/ER-TFTM070-5_Datasheet.pdf). The [STM32F407VG](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1577/LN11/PF252140) microcontroller used has a FSMC interface which can be setup to interface to 16-bit 8080 as detailed in the [AN2790 application note](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/application_note/CD00201397.pdf). The app note is for the STM32F1 series but the connections is the same for the F4-series.  
**TODO:** insert image of schematic  
**TODO:** Calculations for FSMC interface

### FSMC Parameters
The following table can be found in the reference manual rev 6 on page 1527 which describe the parameters you can set for the FSMC interface.  

Parameter | Function | Unit | Min. | Max.
----------|----------|------|------|-----
Address setup | Duration of the address setup phase | AHB clock cycle (HCLK) | 0 | 15
Address hold | Duration of the address hold phase | AHB clock cycle (HCLK) | 1 | 15
Data setup | Duration of the data setup phase | AHB clock cycle (HCLK) | 1 | 256
Bust turn | Duration of the bus turnaround phase | AHB clock cycle (HCLK) | 0 | 15
Clock divide ratio | Number of AHB clock cycles (HCLK) to build one memory clock cycle (CLK) | AHB clock cycle (HCLK) | 2 | 16
Data latency | Number of clock cycles to issue to the memory before the first data of the burst | Memory clock cycle (CLK) | 2 | 17

To calculate these values you need, according to the [AN2790 application note](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/application_note/CD00201397.pdf), these values found on page 58 in the [datasheet](http://www.buydisplay.com/download/ic/RA8875.pdf) for the RA8875 controller.  

Symbol | Parameter | Value
-------|-----------|------
t_AH | Address hold time | 10 ns
t_AS | Address setup time | 0 ns
t_CYC | System cycle time | 50 ns (1/SYS_CLK)
t_CYC(READ) | System cycle time (Read) | 50 ns (1/SYS_CLK)
t_WRLW | Low pulse width for write | 20 ns (Strobe Pulse width)
t_WRLR | Low pulse width for read | 20 ns (Strobe Pulse width)
t_WRHW | High pulse width for write | 20 ns (Strobe Pulse width)
t_WRHR | High pulse width for read | 20 ns (Strobe Pulse width)
t_DS | Data setup time | 20 ns
t_DH | Data hold time | 20 ns
t_ACC | Data access time | 20 ns maximum

## RA8875 TFT LCD Controller
Datasheet for the controller can be found [here](http://www.buydisplay.com/download/ic/RA8875.pdf)
### Image
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/lcd/lcd-ra8875.png" alt="RA8875 Controller on the LCD"/>
<br/>
<em>RA8875 Controller on the LCD</em>
</p>


## Capacitive Touch
The LCD module is using the FT5206 IC ([datasheet](http://www.buydisplay.com/download/ic/FT5206.pdf)) for the capacitive touch panel.
### Image
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/lcd/lcd-ft5206.png" alt="FT5206 on the LCD"/>
<br/>
<em>FT5206 on the LCD</em>
</p>

## Resistive Touch
A good thing about [this LCD](http://www.buydisplay.com/default/7-inch-lcd-module-capacitive-touch-screen-panel-i2c-spi-serial) is that one can choose a resistive touch panel as well. To interface with the resistive touch panel one simply send some commands to the [RA8875 controller](http://www.buy-display.com/download/ic/RA8875.pdf) which has built in support for this type of panel. It will therefore not require any change in the hardware, only some extra software.