As I'm using the DE0-Nano development board which has an Altera FPGA on it I chose to use their development environment, Quartus II, as well. Here are some things I've learned about it.

### Creating a symbol file from a block diagram / schematic
If you want to use a block diagram as a part of another block diagram you have to create a symbol for it. This can be done by opening the block diagram and then choosing File -> Create/Update -> Create Symbol Files For Current File.


### "Design contains input pins that do not drive logic"
While trying to put some of the small parts of the design together into the final top-level design I came across this error when trying to compile. Basically what it says that at the top-level there are some inputs (physical pins on the FPGA) that with the design hierarchy that I have is not driving anything and therefore the compiler will optimize away the design completely. That's of course what I want! The error message is quite clear but finding where in the design the signal is cut off is proving to be harder.  

I think I found where the problem is by following the input signal and checking if each block in the signal path is affected by the signal by placing an output port at one of the relevant outputs of the block. By setting an output port it seems that we are forcing the block to be active and therefore making sure the input signal is driving logic. By doing this and going down in the design I came to a block where I think the problem is located.  

This block is connected to a FIFO block which is generated using a MegaFunction in Quartus. I'm also getting some error messages saying "Output pins are stuck at VCC or GND" and some of those pins are from the FIFO block.