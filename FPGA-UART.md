### Overview
...

### Tick generator and baud rates
As UART has no clock signal we have to take care of timing in some other way. A simple way that always was mentioned when doing a quick search on the web was oversampling. It means that you read the input faster than it is actually changing. For example if we have a UART at 9600 bits/s and use 16x oversampling we will have a sample tick that is 16*9600 = 153600Hz.

As can be seen in the simulation image below, for each _input_ bit there are 16 _tick_ pulses. Even though it's hard to see in the image the _clk_ signal from which the _tick_ is generated is a lot faster. In this example _clk_ is 100MHz. That means, to get a 153600Hz tick we have to wait 100MHz / 153600Hz 651,04166... ≈ 651 _clk_ cycles. The tick generator is basically a counter that depending on the selected baud rate will count to a specific number (651 for example) and then toggle the _tick_ signal for one _clk_ cycle.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/uart-tick.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/uart-tick.png" alt="UART Tick simulation"/></a>
<br/>
<em>UART Tick simulation</em>
</p>

### The importance of synchronizing your asynchronous input signals
I learned this the hard way... After first simulating a test receiver for the UART I thought everything should work just fine and it did for the most part of it. The problem was that sometimes when sending a lot of data after each other to the UART receiver on the FPGA from an external FT232RL chip the byte that was read by the FPGA would be wrong. This didn't happen all the time but it was enough for it to make the receiver useless (random wrong data is not good).

After some thinking I came to the conclusion that it had to be some problem with the stop bit and that the FT232RL I was using together with CoolTerm was not generating it correctly. I simulated the "error" by making the stop bit smaller than it should be, as can be seen at the cursor in the image below. This seemed to give the same error as I could see on the FPGA board sometimes (the output being "1111 0101"), but if this was the true cause of the error it meant nothing was wrong with my design. Unfortunately I didn't have access to an oscilloscope so I couldn't verify if the stop bit actually was too short or not.
<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/uart-rx-bad-stop-bit.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/uart-rx-bad-stop-bit.png" alt="Bad stop bit simulation"/></a>
<br/>
<em>Bad stop bit simulation</em>
</p>

After some more Googling I found this post on StackExchange (http://electronics.stackexchange.com/questions/137194/uart-receiver-glitches). It didn't really relate to my problem but there was one word in the post that got me thinking, **asynchronous**.  

The _input_ signal in my design is directly connected to the output pin of the FPGA and this means that it's completely asynchronous compared to the rest of the design. I was using this signal at a couple of places in the VHDL code that were synchronous which meant that the signal was not stable at all in relation to the other signals used. The solution was as simple as making an internal copy of the _input_ signal called _synced_input_ this is updated with the value of _input_ on each rising edge of the clock.  

A "quick" synthesize and programming of the FPGA showed that **IT WORKED!!!** Of course doing the same simulation as in the image above will still render the same error of the output. That is because the problem didn't have anything to do with the length of the stop bit which means the simulation is basically useless. When I come to think about it, I have heard/read that you should always synchronize your input signals to avoid problem, but I guess I had to learn it the hard way.

Found some more information about this here: http://www.doulos.com/knowhow/fpga/synchronisation/
