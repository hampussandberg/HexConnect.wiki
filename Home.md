# Welcome to the Serial Monitor Project wiki!

Documentation for the project will we located here as it is written. [Updates](https://github.com/hampussandberg/Serial-Monitor-Project/wiki#updates) are available at the bottom of this page.

## Current Status
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/serial-monitor-case.jpg" alt="The serial monitor in it's case"/>
<br/>
<em>The serial monitor in it's case</em>

## More pictures can be found [here](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Pictures)

## Introduction
This project is aiming to create a serial monitor for displaying data from various serial ports. The idea came from my recent purchase of a [Rigol DG1032Z](http://www.rigolna.com/products/waveform-generators/dg1000z/dg1032z/), which is an Arbitrary Waveform Function Generator. I started thinking what other types of equipment I could need in my electronics lab to help me with my projects. One thing that came to mind was this serial monitor, which you can connect to for example the TX and RX pins of an Arduino and display the data coming out there. The alternative would be to open up the Arduino Enviroment and the serial monitor there and therefore require a computer.  

Inspiration was also taken from the oscilloscope I have, a [Rigol DS1052E](http://www.rigolna.com/products/digital-oscilloscopes/ds1000e/ds1052e/). It might seem like I'm trying to advertise for Rigol here but it's more like I'm on a student budget, though they are both great equipments I'm really happy with. Anyway, I wanted the GUI of the Serial Monitor to resemble that of an oscilloscope with different colors for the channels and a big section for the data you want to see. The mockup I've come up with is available in the [GUI section](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/GUI) of the wiki. Enough of the introduction, let's get to the specifications.

## Requirement Specification
**The serial monitor should be able to listen to and display these serial interfaces:**
* 2 x [UART](http://en.wikipedia.org/wiki/Uart) at TTL-levels
* 1 x [RS232](http://en.wikipedia.org/wiki/Rs232)
* 2 x [CAN](http://en.wikipedia.org/wiki/Controller_area_network)
* 2 x GPIO

**General things:**
* All channels should be properly isolated with both power and communication isolation
* All channels should work independently and it should also be possible to remove channels (not populate them on the PCB) if one does not need CAN for example
* The device must fit inside a case to protect it from the environment it's used in
* Connectors should be located on the back of the device with respect to the screen in order to have easy access
* All channels should be able to disconnect via a relay and must do so when the device powers up

**Power:**
* It should be portable in the sense that no bulky power supply should be needed
* A USB port should be available to power the device from an USB external battery pack
* A pluggable terminal block for power should be available with input protection and with at least 24 Vin capability
* It should be possible to adjust the screen brightness if one wants to decrees the power consumption
* All channels should supply the isolated power and ground in the connector with the power limitations of the isolated DC/DC converter specified

**UART:**
* _The UART channels should be able to switch between 3.3 V and 5 V_ **(removed)**
* The baud rate should be selectable
* Choose between different display modes (ASCII, Hex, Decimal, etc.)

**RS232:**
* Mostly the same specs. as for the UARTs

**CAN:**
* The CAN channels should have selectable bit rate
* A termination resistor should be able to be switched in if wanted by the user
* The termination resistor should be located after the disconnect relay so that it can be terminated without the channel being on
* Filtering of messages
* Sorting of messages

**GPIO:**
* Selectable between input, output and PWM
* Trigger for the different channels, e.g. start capturing CAN1 data when GPIO0 goes HIGH
* (Use the GPIO channels to listen to other serial interfaces, e.g. I2C. This will be done in software)

**Extra features which are not as important:**
* 2 x ADC channels with auto-ranging capability and 0-50 V input
* A real-time clock should display the time on the display
* A user should be able to set the clock via the touch interface
* An internal temperature sensor should be available to display the temperature on the screen
* An input for an external thermocouple temperature sensor
* Sound a signal on the piezo for certain triggers (certain message, when messages are (not) received, etc)
* Saving output to SD card

**Storage:**
* SD-card should be removable by the user in order to save/load data
* FLASH-memory

**Wireless communication:**
* [Spark Core](https://www.spark.io/) socket, optional part

## Hardware
* [LCD](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/LCD)
* [Hardware Design](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Hardware-Design)
* [To fix in next hardware revision](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Hardware-Rev1-Fixes)
* [Pinout and Dimensions](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Pinout-and-Dimensions)
* [Schematic](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Hardware/Serial%20Monitor%20Project%20Schematics.PDF)
* [Revision 2 Mockup](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Revision-2-Mockup)  

## Software
The software can be found [here](https://github.com/hampussandberg/Serial-Monitor-Project/tree/master/Software)
* [freertos-serial-monitor](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/freertos-serial-monitor) (Main software)
* [freertos-serial-monitor-lcd-test](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/freertos-serial-monitor-lcd-test) (Test software, not used anymore)

**Drivers:**
* [FT5206](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Driver-FT5206)
* [MCP9808](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Driver-MCP9808)
* [Simple GUI](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Simple-GUI)

## Updates
**2014-11-07:** Finally found a big bug in the code that caused the whole program to hang because something was corrupting the RAM and registers. It turned out to be bad coding on my side as I didn't do any sanity check on a subtraction which led to overflow and then everything turned bad fast. More info can be found in commit [3932ef6](https://github.com/hampussandberg/Serial-Monitor-Project/commit/3932ef67ffbb82029ed4c94748c2873d0b38507a).  

**2014-10-22:** Started work on what needs to be done for the next revision of the Serial Monitor. More information can be found on the [Revision-2-Mockup page](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Revision-2-Mockup).  

**2014-10-15:** Today I received a new LCD I ordered from [Haoyu Electronics](http://www.hotmcu.com/7-inch-1024x600-tft-lcd-display-with-capacitive-touch-panel-p-70.html?cPath=6_16). More info can be found on the new [LCD HY070CTP-HD page](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/LCD-HY070CTP-HD).  

**2014-10-11:** Decided a few days ago to start reworking how data is read from memory and displayed in a GUITextBox. Took a few versions before I settled on the one in commit [31f5d5e](https://github.com/hampussandberg/Serial-Monitor-Project/commit/31f5d5e0689c9ff0663213af0946a01dedfce6b7). Now each GUITextBox is basically responsible of reading data from SPI flash and keeping track of the start and end address of the displayed data. Hopefully this will make it easier to continue with the development. I've already notice a speed improvement in the scroll as it's using the DMA better now!  

**2014-10-08:** After finally getting the hang of the advanced timers I have now implemented frequency control of the PWM on the GPIO channel. I also added the buzzer for when a button is pressed but this can be turned off under the settings tab.  

**2014-10-07:** Note on using STM32F4 TIM1 and TIM8 which are so called "advanced timers". I had connected the GPIO1 pin to TIM8_CH3N but for some reason I couldn't get it to work. The problem was the "N" in the name which implies it's the complementary output so I needed to set that one up which used another function call in the HAL library. The changes can be seen in commit [cbd79ce](https://github.com/hampussandberg/Serial-Monitor-Project/commit/cbd79ce521e3833b397fce8db4825419cc053058)  

**2014-10-06:** I have now printed a first version of the case that actually fits and works. Some small adjustments can be done but this will work for now. An image of the case can be seen [here](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Documentation/images/hardware/serial-monitor-case.jpg)  

**2014-09-16:** More hardware bugs found, but fortunately this one was an easy fix. On the CAN transceiver I chose (TJA1050T/3) there's a pin called V_IO that I didn't connect because on other transceivers like the SN65HVD1050 that I looked on first, this pin is called Vref which is an output voltage reference that is Vcc/2. But the V_IO pin on the TJA1051T/3 is an input that determines the voltage of the IO pins so it should be connected to Vcc.

**2014-09-14:** A lot of work has been done on the UART channels and the GUI so that scroll now is functional and data can be written and read from the SPI FLASH. Next thing to do are the CAN channels.

**2014-09-12:** BIG FAT NOTE regarding the STM32CubeF4! If you want to have a UART remember to use the UART library files **NOT** the USART library files. I learned this the hard way!  

**2014-09-09:** I received the PCBs on september 5th and assembled one immediately. For some reason it wouldn't work when I tried to program it and when I followed to code execution during a debug session there was an indication that something was wrong with the external oscillator. One look at the schematic and the problem was obvious, the two oscillators are connected to the opposite pins! It was therefore trying to run the MCU on 32.768 kHz instead of 8 MHz. Unfortunately the fix required me to cut some traces on the board and solder some jumper wires but now it works at least.  

**2014-08-17:** The PCB is now done and ordered from [OSH Park](https://oshpark.com/). It should arrive in the beginning of september.  

**2014-06-01:** The LCD is now working using a [STM32F4DISCOVERY](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF252419) board. More test are to be done but now we know the pin connections are correct.