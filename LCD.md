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

### FSMC Timings
The following table can be found in the reference manual rev 6 on page 1527 which describe the parameters you can set for the FSMC interface.  

Parameter | Function | Unit | Min. | Max.
----------|----------|------|------|-----
Address setup | Duration of the address setup phase | AHB clock cycle (HCLK) | 0 | 15
Address hold | Duration of the address hold phase | AHB clock cycle (HCLK) | 1 | 15
Data setup | Duration of the data setup phase | AHB clock cycle (HCLK) | 1 | 256
Bust turn | Duration of the bus turnaround phase | AHB clock cycle (HCLK) | 0 | 15
Clock divide ratio | Number of AHB clock cycles (HCLK) to build one memory clock cycle (CLK) | AHB clock cycle (HCLK) | 2 | 16
Data latency | Number of clock cycles to issue to the memory before the first data of the burst | Memory clock cycle (CLK) | 2 | 17
<p align="center">
<em>Table 1. FSMC Parameters</em>
</p>

To calculate these values you need, according to the [AN2790 application note](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/application_note/CD00201397.pdf), the following values found on page 58 in the [datasheet](http://www.buydisplay.com/download/ic/RA8875.pdf) for the RA8875 controller:  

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
<p align="center">
<em>Table 2. LCD Characteristics</em>
</p>

The application note says: _"Usually, ModeB is used for LCD interfacing (so the extended mode is not used) and the same timings are used for read and write operations."_ We therefore only need to calculate three of the parameters in Table 1: **ADDSET**, **DATAST** and **ADDHOLD** (the abbrevation should hopefully be logical). These parameters are calculated according to the LCD characteristics and as a function of the STM32F407 AHB clock (HCLK), f_HCLK = 168 MHz.  
We have the following equations taken from the application note page 14:
* Write/Read access = ((ADDSET + 1) + (DATAST + 1)) × HCLK = t_CYC
* Write Enable signal low to high = DATAST × HCLK
* ((ADDSET + 1) + (DATAST + 1)) × HCLK = max(t_CYC, t_CYC(READ))
* DATAST × HCLK = t_WRLW
* DATAST = (((t_ACC + t_AS ) + (t_su(Data_NE)+ t_v(A_NE)))/HCLK) – ADDSET – 4

As the application note is for STM32F10xxx the values for t_su(Data_NE) and t_v(A_NE) need to found for STM32F407 but it seems like they are mixing the parameter and the symbol for t_su(Data_NE). Here's what the app note says:  
* t_su(Data_NE): FSMC_NEx low to data valid
* t_v(A_NE): FSMC_NEx low to FSMC_A valid
* (t_su(Data_NE)+ t_v(A_NE)) = 36 ns

But in the [datasheet for STM32F10xxx High-Density](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/CD00191185.pdf) we have this connection:
* t_su(Data_NE): Data to FSMC_NEx high setup time =  2*t_HCLK + 25 [ns] = 2 * 1/(72 MHz) + 25 [ns] ≈ 53 [ns]
* t_v(Data_NE): FSMC_NEx low to data valid =  t_HCLK + 7 = 1/(72 MHz) + 7 [ns] ≈ 21 [ns]
* tv(A_NE) = 7 [ns]

The equations doesn't add up at all so something is obviously wrong here but it sounds like it should be 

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