# Welcome to the Serial Monitor Project wiki!

Documentation for the project will we located here as it is written. [Updates](https://github.com/hampussandberg/Serial-Monitor-Project/wiki#updates) are available on the bottom of this page.

## Current Status
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/lcd/lcd-gui-mockup.png" alt="GUI Mockup on the LCD"/>
<br/>
<em><a href="https://github.com/hampussandberg/Serial-Monitor-Project/wiki/GUI">GUI Mockup</a> on the LCD</em>
</p>

## Introduction
This project is aiming to create a serial monitor for displaying data from various serial ports. The idea came from my recent purchase of a [Rigol DG1032Z](http://www.rigolna.com/products/waveform-generators/dg1000z/dg1032z/), which is an Arbitrary Waveform Function Generator. I started thinking what other types of equipment I could need in my electronics lab to help me with my projects. One thing that came to mind was this serial monitor, which you can connect to for example the TX and RX pins of an Arduino and display the data coming out there. The alternative would be to open up the Arduino Enviroment and the serial monitor there and therefore require a computer.  

Inspiration was also taken from the oscilloscope I have, a [Rigol DS1052E](http://www.rigolna.com/products/digital-oscilloscopes/ds1000e/ds1052e/). It might seem like I'm trying to advertise for Rigol here but it's more like I'm on a student budget, though they are both great equipments I'm really happy with. Anyway, I wanted the GUI of the Serial Monitor to resemble that of an oscilloscope with different colors for the channels and a big section for the data you want to see. The mockup I've come up with is available in the [GUI section](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/GUI) of the wiki. Enough of the introduction, let's get to the specifications.

## Requirement Specification
**The serial monitor should be able to listen to and display these serial interfaces:**
* 2 x [UART](http://en.wikipedia.org/wiki/Uart) at TTL-levels
* 1 x [RS232](http://en.wikipedia.org/wiki/Rs232)
* 2 x [CAN](http://en.wikipedia.org/wiki/Controller_area_network)
* 1 x [I2C](http://en.wikipedia.org/wiki/I2C)

**General things:**
* All channels should be properly isolated with both power and communication isolation. 
* All channels should work independently and it should also be possible to remove channels (not populate them on the PCB) if one does not need CAN for example.  
* The device must fit inside a case to protect it from the environment it's used in.  
* Connectors should be located on the back of the device with respect to the screen in order to have easy access.
* All channels should be disconnectable by a relay and must be so when the device powers up.

**Power:**
* It should be portable in the sense that no bulky power supply should be needed.
* A USB port should be available to power the device from an USB external battery pack.
* A pluggable terminal block for power should be available with input protection and with at least 24 Vin capability.
* It should be possible to adjust the screen brightness if one wants to decrees the power consumption.
* All channels should supply the isolated power and ground in the connector with the power limitations of the isolated DC/DC converter specified.

**UART:**
* The UART channels should be able to switch between 3.3 V and 5 V.
* The baud rate should be selectable.

**RS232:**
* The baud rate should be selectable.

**CAN:**
* The CAN channels should have selectable bit rate
* A termination resistor should be able to be switched in if wanted by the user.
* The termination resistor should be located after the disconnect relay so that it can be terminated without the channel being on.

**I2C:**
* Pull-ups should be able to be switched on or off.
* The power should be switchable between the internal isolated 5 V or external power supplied by the I2C connector.
* The device should be able to scan the I2C bus for other devices.

**Extra features which are not as important:**
* 2 x ADC channels with auto-ranging capability and 0-50 V input
* **TODO** N x GPIO channels for outputting PWM, relay?, input?
* A real-time clock should display the time on the display.
* A user should be able to set the clock via the touch interface.
* A temperature sensor should be available to display the temperature on the screen.

**Storage:**
* SD-card should be removable by the user in order to save/load data.
* FLASH-memory

**Wireless communication:**
* [Spark Core](https://www.spark.io/) socket, optional part

## Hardware
* [LCD](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/LCD)
* [Hardware Design](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Hardware-Design)
* [Pinout and Dimensions](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Pinout-and-Dimensions)

## Software
The software can be found [here](https://github.com/hampussandberg/Serial-Monitor-Project/tree/master/Software)
* **TODO:** freertos-serial-monitor
* [freertos-serial-monitor-lcd-test](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/freertos-serial-monitor-lcd-test)

## Updates
**2014-06-01:** The LCD is now working using a [STM32F4DISCOVERY](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF252419) board. More test are to be done but now we know the pin connections are correct.
