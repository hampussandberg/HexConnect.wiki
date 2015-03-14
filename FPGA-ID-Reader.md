To be able to distinguish between what type of module is installed for each channel an ID is assigned to each module, more info about this can be found on the [Module IDs](https://github.com/hampussandberg/Serial-Monitor-Project/wiki/Module-IDs) page. This is basically an analog voltage that is converted to a digital value in the FPGA by using an external analog to digital converter (ADC).  

On the DE0-Nano development board I'm using for the prototyping there is a [ADC128S022](http://www.ti.com/product/adc128s022) chip on board and for the final version I will use something similar. The digital interface will be SPI as explained below.  

### Analog parts
**TODO**

### Digital interface (SPI)
More detailed information about the interface can be found on [Wikipedia](http://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus) and in the datasheet for the ADC.  
The master SPI controller I've made can be configured for different data widths and has a prescaler to scale down the input clk to a valid sclk for the SPI device we are trying to control.  

Interfacing with the SPI module is quite straightforward and kept as simple as possible. Before starting a transfer the user of the module has to check the _busy_transfer_ signal to make sure the module is not currently doing a transfer. If that signal is low a transfer can be started by setting _data_to_send_ to the data which you want to send and then asserting the _start_transfer_. The next clk cycle the SPI module will store the value of _data_to_send_ internally and it will assert the _busy_transfer_ to notify the user that it has started processing. After all bits have been transferred _busy_transfer_ will be pulled low and at the same time _valid_data_ goes high to indicate that data has been read from the SPI slave and is now available for the user to read on _data_received_.  

A simulation of two 16-bit transfers can be seen below:
<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/spi_master_controller_simulation.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/spi_master_controller_simulation.png" alt="Two 16-bit SPI transfers"/></a>
<br/>
<em>Two 16-bit SPI transfers</em>
</p>

### ADC Controller
Now that we have a working SPI master controller we need to use to send the appropriate data to use the ADC.  
For the ADC128S022 we have to send 16 bits each time as described in the [datasheet](http://www.ti.com/lit/ds/snas334e/snas334e.pdf) on page 7. The third, fourth and fifth bit we send sets the channel which will be sampled the next time, i.e. we send a command for a channel N and then the next time we send a command we can read the data for channel N.

A simulation of the ADC testbench can be seen below:
<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/adc_tb_simulation.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/adc_tb_simulation.png" alt="ADC Testbench"/></a>
<br/>
<em>ADC Testbench</em>
</p>