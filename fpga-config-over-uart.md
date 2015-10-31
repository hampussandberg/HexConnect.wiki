### Examples

- Write the bit file "test-compressed.rbf" to position 1:  
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -n 1 -b test-compressed.rbf `

- Write the bit file "test-uncompressed.rbf" to position 2:  
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -n 2 -b test-uncompressed.rbf `

- Start configuration using bit file at position 1:  
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -s 1 `

- Start configuration using bit file at position 2:  
` python fpga-config-over-uart.py -p /dev/cu.usbserial-A800JCSE -s 2 `

- Display the help:  
` python fpga-config-over-uart.py -h `