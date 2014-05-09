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
The CAN controllers on the microcontroller has to be connected to CAN transceivers in order to communicate with other CAN devices on the bus. It's the transceivers job to provide an interface between the CAN controller and the physical two-wire CAN bus described [here](http://en.wikipedia.org/wiki/Controller_area_network#Layers) on Wikipedia. This will provide the differential signals CAN-High and CAN-Low used on the bus. There are many different CAN Transceiver available as can be seen by doing a quick search on DigiKey for example. For this project the [TJA1051](http://www.nxp.com/products/interface_and_connectivity/transceivers/can_transceivers/series/TJA1051.html) from NXP was chosen which is pin compatible with some of the other transceivers.  
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/can1-transceiver.png" alt="CAN1 Transceiver"/>
<br/>
<em>Isolator and Transceiver for CAN1</em>
</p>

**Termination:**  

**Isolation:**  
As can be seen in the image above the signals coming from the MCU (CAN1_RX and CAN1_TX) are isolated using an [ADUM1201](http://www.analog.com/en/interface-isolation/digital-isolators/adum1201/products/product.html) dual channel digital isolator. This will isolate the communication signals but the power has to isolated as well so that everything on the right side of the ADUM1201 is physically disconnected from the left side. This is done using a [CME0505SC](http://www.murata-ps.com/en/cme0505sc.html) isolated DC/DC converter as can be seen in the image below.  
<p align="center">
  <img src="https://github.com/hampussandberg/Serial-Monitor-Project/raw/master/Documentation/images/hardware/can1-iso-pwr.png" alt="CAN1 Power Isolation"/>
<br/>
<em>Power Isolation for CAN1</em>
</p>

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