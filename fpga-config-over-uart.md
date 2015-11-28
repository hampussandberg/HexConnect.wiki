### Parameters
- -p \<serialPort\> : Specifiy the serial port to use
- -n \<bitFileNum\> : Specifiy the position the bitfile should be saved
- -b \<binFile\> : Path to the bitfile
- -s \<bitFileNum\> : Start config of the specified bitfile
- -r : Read the bitfile headers stored in flash
- -v : Verbose mode, i.e. display all information
- -l : List the available serial ports
- -h : Display this help

### Examples

- Write the bit file "test-compressed.rbf" to position 1:  
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -n 1 -b test-compressed.rbf `

- Write the bit file "test-uncompressed.rbf" to position 2:  
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -n 2 -b test-uncompressed.rbf `

- Start configuration using bit file at position 1:  
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -s 1 `

- Start configuration using bit file at position 2:  
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -s 2 `

- Read the bitfile headers:
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -r `

- Display the help:  
` python fpga-config-over-uart.py -h `