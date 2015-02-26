### Overview
---

### Tick generator and baud rates
---

### The importance of synchronizing your asynchronous input signals
I learned this the hard way... After first simulating a test receiver for the UART I thought everything should work just fine and it did for the most part of it. The problem was that sometimes when sending a lot of data after each other to the UART receiver on the FPGA from an external FT232RL chip the byte that was read by the FPGA would be wrong. This didn't happen all the time but it was enough for it to make the receiver useless (random wrong data is not good).

After some thinking I came to the conclusion that it had to be some problem with the stop bit and that the FT232RL I was using together with CoolTerm was not generating it correctly. I simulated the "error" by making the stop bit smaller than it should as can be seen at the cursor in the image below. This seemed to give the same error as I could see on the FPGA board sometimes (the output being "1111 0101"), but if this was the true cause of the error it meant nothing was wrong with my design. Unfortunately I didn't have access to an oscilloscope so I couldn't verify if the stop bit actually was too short or not.
<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/uart-rx-bad-stop-bit.png"><img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/revision-2/images/fpga/uart-rx-bad-stop-bit.png" alt="Bad stop bit simulation"/></a>
<br/>
<em>Bad stop bit simulation</em>
</p>

After some more Googling I found this post on StackExchange (http://electronics.stackexchange.com/questions/137194/uart-receiver-glitches). It didn't really relate to my problem but there was one word in the post that got me thinking, ** asynchronous**. 
