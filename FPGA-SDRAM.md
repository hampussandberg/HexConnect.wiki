To save data from the inputs an SDRAM is used that is connected to the FPGA. Because we may want to store a lot of data it makes sense to us an SDRAM instead of an SRAM as they provide more storage. The negative thing about SDRAM is they need a more complicated controller.  

A quick google search gave me these sites:
- http://hamsterworks.co.nz/mediawiki/index.php/Simple_SDRAM_Controller  
- ftp://ftp.altera.com/up/pub/Altera_Material/12.0/Tutorials/VHDL/DE0-Nano/Using_the_SDRAM.pdf  


### PLL Phase Shift tuning
- http://www.alterawiki.com/wiki/Off-chip_Memory_PLL_Tuning_Example  
- http://www.pldworld.com/_altera/html/_excalibur/nios-sdram-tuning/SDRAM_PLL_Tuning.pdf  
Test by setting a phase shift and then write data and read data from the SDRAM. If errors during read change phase shift