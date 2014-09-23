* Connect the crystals to the correct pins, is reversed i rev 1
* Remove power relays for UART channels and set 3.3V as default. Add a 5V tolerant buffer on the RX and TX pins to the connector.
* Replace relays with mux/DPST analog switch ?
* Look for CME0505 replacement -> they have bad spec for low load!
* Remove the extra mounting holes?
* Supply voltage for CAN isolators on non-isolated side should be 3.3V
* V_IO on TJA1051T/3 should be connected to respective isolated voltage as this pin sets the IO voltage. Was disconnected on rev 1. Change to a different CAN transceiver or fix this!
* Switch to SSD1963 screen + STM32F429/STM32F427. [Video1](https://www.youtube.com/watch?v=TJWeVvicvZk), [Video2](https://www.youtube.com/watch?v=QcKX_Pc6ldU), [Video3](https://www.youtube.com/watch?v=73ygBq9Wq_M). Or use [raw RGB screen](http://www.buydisplay.com/default/7-inch-lcd-screen-tft-display-module-wvga-800x480-at070tn90-at070tn92) and tft controller of STM32