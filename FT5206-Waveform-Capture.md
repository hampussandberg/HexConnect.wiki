## FT5206 Waveform Capture
In the following waveform captures channel 1 (yellow) is connected to _RX1_ of the FT5206 and channel 2 (blue) is connected to _TX15_. Note that the captured waveforms are a bit noisy, probably because of the test setup where ~50mm wires were soldered to the connector of the touch panel. Using a ground spring and probing directly on the contact would result in a better waveform but the functional behavior is still visible here.

Note that the waveforms shown here are from one of the many firmwares the FT5206 can be running. This is using a binary filed called "ft5206-sc3037-800X480.bin".

***

### No Touch:
In this capture we can see that the value _RX1_ is the same during the period where _TX15_ is active as it is before. This is the expected behavior.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/1-no-touch.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/1-no-touch.png" alt="No Touch"/></a>
<br/>
<em>No Touch</em>
</p>

***

### Touch On Column 15, Row 1
The voltage level of _RX1_ is dropping here as the touching finger is interfering with the electric field between _TX15_ and _RX1_.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/2-touch-column-15-row-1.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/2-touch-column-15-row-1.png" alt="Touch On Column 15, Row 1"/></a>
<br/>
<em>Touch On Column 15, Row 1</em>
</p>

***

### Touch On Column 14, Row 1
Similarly, when touch column 14 the part before _TX15_ is active is affected. This is where _TX14_ is active -> column 14.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/3-touch-column-14-row-1.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/3-touch-column-14-row-1.png" alt="Touch On Column 14, Row 1"/></a>
<br/>
<em>Touch On Column 14, Row 1</em>
</p>

***

### Touch On Column 13, Row 1
Same as before but now touching column 13 instead.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/4-touch-column-13-row-1.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/4-touch-column-13-row-1.png" alt="Touch On Column 13, Row 1"/></a>
<br/>
<em>Touch On Column 13, Row 1</em>
</p>

***

### TX15 Active Period
This waveform shows the period where _TX15_ is active. The signal is toggling 34 times between 0 and ~5.8V. This indicates that there is some kind of boost circuitry inside the chip as the power supply is only 3.3V.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/5-tx15-active.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/5-tx15-active.png" alt="TX15 Active"/></a>
<br/>
<em>TX15 Active</em>
</p>

***

### Active & Idle Mode
While testing I noticed that the controller is switching between two different modes. When a touch is present it samples the rows more often than during the idle period. During idle the duty cycle is around 13% and when a touch is present it increases to 44%.

The controller stays in the active mode for 10s after the touch is removed as can be seen in the last waveform.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/6-no-touch-idle.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/6-no-touch-idle.png" alt="Idle Mode"/></a>
<br/>
<em>Idle Mode</em>
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/7-touch-active.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/7-touch-active.png" alt="Active Mode"/></a>
<br/>
<em>Active Mode</em>
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/8-time-active-to-idle.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/8-time-active-to-idle.png" alt="Time to idle"/></a>
<br/>
<em>Time to idle</em>
</p>

***

### Multitouch
Because there are 9 separate row signals that can be read at the same time and 15 columns that are scanned, it is possible to detect multiple fingers. In the waveforms below _RX6_ is shown as purple. The first shows with no touch and the second shows one finger touching (column 15, row 1) and another touching (column 13, row 6). To separate between which finger is which there has to be some clever algorithm.

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/9-rx6-rx1-tx15-no-touch.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/9-rx6-rx1-tx15-no-touch.png" alt="RX6, RX1, TX15 - No touch"/></a>
<br/>
<em>RX6, RX1, TX15 - No touch</em>
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/10-rx6-rx1-tx15-dual-touch.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/ft5206-waveform-capture/10-rx6-rx1-tx15-dual-touch.png" alt="RX6, RX1, TX15 - Dual touch"/></a>
<br/>
<em>RX6, RX1, TX15 - Dual touch</em>
</p>