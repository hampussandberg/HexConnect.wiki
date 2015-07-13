### Introduction
The measurements were done on a STM32F429 Discovery Board using pin PG5 because that pin was close to a GND pin on the header. It is using an external crystal of 8MHz and the PLL inside is set to output a 180MHz SYSCLK. A Rigol DS1054Z was used to do the measurements.

### 2MHz
GPIO_Speed_2MHz (GPIO_Low_Speed):  
Rise time ≈ 9.5ns

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/stm32-gpio-speed-measurement/2MHz.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/stm32-gpio-speed-measurement/2MHz.png" alt="2MHz Rise Time"/></a>
<br/>
<em>2MHz Rise Time</em>
</p>

### 25MHz
GPIO_Speed_25MHz (GPIO_Medium_Speed):  
Rise time ≈ 3.7ns

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/stm32-gpio-speed-measurement/25MHz.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/stm32-gpio-speed-measurement/25MHz.png" alt="25MHz Rise Time"/></a>
<br/>
<em>25MHz Rise Time</em>
</p>

### 50MHz
GPIO_Speed_50MHz (GPIO_Fast_Speed):  
Rise time ≈ 2.4ns

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/stm32-gpio-speed-measurement/50MHz.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/stm32-gpio-speed-measurement/50MHz.png" alt="50MHz Rise Time"/></a>
<br/>
<em>50MHz Rise Time</em>
</p>

### 100MHz
GPIO_Speed_100MHz (GPIO_High_Speed):  
Rise time ≈ 1.9ns

<p align="center">
<a href="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/stm32-gpio-speed-measurement/100MHz.png"><img src="https://raw.githubusercontent.com/hampussandberg/HexConnect/master/Documentation/version-2/images/stm32-gpio-speed-measurement/100MHz.png" alt="100MHz Rise Time"/></a>
<br/>
<em>100MHz Rise Time</em>
</p>