## Welcome to the Serial Monitor Project wiki!

Documentation for the project will we located here as it is written.

### Introduction
This project is aiming to create a serial monitor for displaying data from various serial ports. The came from my recent purchase of a [Rigol DG1032Z](http://www.rigolna.com/products/waveform-generators/dg1000z/dg1032z/), which is an Arbitrary Waveform Function Generator. I started thinking what other types of equipment I could need in my electronics lab to help me with my projects. One thing that came to mind was this serial monitor which you can connect to for example the TX and RX pins of an Arduino and don't have to open up the Arduino Enviroment and the serial monitor there.  

Inspiration was also taken from the oscilloscope I have, a [Rigol DS1052E](http://www.rigolna.com/products/digital-oscilloscopes/ds1000e/ds1052e/). It might seem like I'm trying to advertise for Rigol here but it's more like I'm on a student budget, though they are both great equipments I'm really happy with. Anyway, I wanted the GUI of the Serial Monitor to resemble that of an oscilloscope with different colors for the channels and a big section for the data you want to see. The mockup I've come up with is available in the [GUI section](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/GUI) of the wiki. Enough of the introduction, let's get to the specifications.

### Specifications
The serial monitor should be able to listen/display to these serial interfaces:
* [UART](http://en.wikipedia.org/wiki/Uart) at TTL-levels
* [RS232](http://en.wikipedia.org/wiki/Rs232)
* [CAN](http://en.wikipedia.org/wiki/Controller_area_network)
* [I2C](http://en.wikipedia.org/wiki/I2C)


### Hardware
* [LCD](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/LCD)
* **TODO:** PCB

### Software
The software can be found [here](https://github.com/hampussandberg/Serial-Monitor-Project/tree/master/Software)
* **TODO:** freertos-serial-monitor