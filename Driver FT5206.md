## Introduction
**FILES:** [Source](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/src/drivers/ft5206.c), [Header](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/include/drivers/ft5206.h)  

The FT5206 driver is to manage the capacitive touch interface of the LCD. A datasheet for the FT5206 IC can be found [here](http://www.buydisplay.com/download/ic/FT5206.pdf). It uses I2C for communication and when it's mounted on the [LCD](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/LCD) used in this project it has an address of **0x38**.  

