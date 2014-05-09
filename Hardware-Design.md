## Circuit Design
The circuit design for the different blocks will be described below.
### MCU
A [STM32F407VG](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1577/LN11/PF252140) was chosen for the project. This is an ARM Cortex-M4 microcontroller in a 100-pin LQFP package with the following important key features:
* 1 Mbyte of Flash memory
* 192 Kbytes of SRAM
* Flexible static memory controller (FSMC) for interfacing with the [LCD](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/LCD)
* 2 x CAN interfaces
* 4 x UARTs
* 2 x I2C, one for external channel and one used internally
* SDIO interface for SD card
* Real-time Clock (RTC)
* Available as part of the [STM32F4DISCOVERY](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF252419) evaluation tool. -> Possible to test the system before sending the PCB off for manufacturing.

One good thing about the STM32 series of microcontroller (and many other ARM based ones) is the ability to map the peripherals to many different pins. This makes it easier to design as you have more choices where on the package you want your inputs and outputs. A pinmapping for this project can be found as a PDF [here](https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Hardware/STM32F407%20Pin%20Mapping.pdf).

### CAN
**CAN Transceiver:**  

**Isolation:**  


### UART
**Power Switching Relay:**  

**Isolation:**  


### RS232
**RS232 Transceiver:**  

**Isolation:**  


### I2C
**Pull-ups:**  

**Power Switching Relay:**  

**Isolation:**  


### Power
**Raw Power:**  

**USB Power:**  

**Power Switching Circuit:**  


### ADC
**Voltage Divider:**  

**PGA:**  

**ADC:**  

**Isolation:**  


### Communication
**USB:**  

**Spark Core:**  

**Switching Relay:**  


### Storage
**External FLASH:**  

**SD Card:**  


### Temperature Sensor

## PCB Design
The design of the PCB will be described here.