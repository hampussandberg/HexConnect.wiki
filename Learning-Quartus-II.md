As I'm using the DE0-Nano development board which has an Altera FPGA on it I chose to use their development environment, Quartus II, as well. Here are some things I've learned about it.

### Creating a symbol file from a block diagram / schematic
If you want to use a block diagram as a part of another block diagram you have to create a symbol for it. This can be done by opening the block diagram and then choosing File -> Create/Update -> Create Symbol Files For Current File.