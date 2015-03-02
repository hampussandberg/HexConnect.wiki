As I'm using the DE0-Nano development board which has an Altera FPGA on it I chose to use their development environment, Quartus II, as well. Here are some things I've learned about it.

### Creating a symbol file from a block diagram / schematic
If you want to use a block diagram as a part of another block diagram you have to create a symbol for it. This can be done by opening the block diagram and then choosing File -> Create/Update -> Create Symbol Files For Current File.


### "Design contains input pins that do not drive logic"
While trying to put some of the small parts of the design together into the final top-level design I came across this error when trying to compile. Basically what it says that at the top-level there are some inputs (physical pins on the FPGA) that with the design hierarchy that I have is not driving anything and therefore the compiler will optimize away the design completely. That's of course what I want! The error message is quite clear but finding where in the design the signal is cut off is proving to be harder. 