## Index
**[Introduction](#introduction)**

**[Tasks](#tasks)**
- [Priorities](#priorities)
- [background_task](#background_task)
- [lcd_task](#lcd_task)
- [can1_task](#can1_task)
- [can2_task](#can2_task)
- [uart1_task](#uart1_task)
- [uart2_task](#uart2_task)
- [rs232_task](#rs232_task)
- [gpio0_task](#gpio0_task)
- [gpio1_task](#gpio1_task)

***

## Introduction
To keep the program easy to use and modify a Real-time operating system ([RTOS](http://en.wikipedia.org/wiki/Real-time_operating_system)) was chosen. This makes it possible to divide the program into smaller parts which are somewhat indepent from each other. There are many different kinds of RTOS available and for this project [FreeRTOS](http://www.freertos.org/) was chosen as they had examples for STM32F4 MCUs and there's a lot of information available.

***

## Tasks
Each channel has it's own task that is responsible to manage that channel and they are describe separately below.

### Priorities


### background_task
In this task we take care of things that aren't that important but still needs to be done. These are:
- Blinking LED_0 to indicate that the program is actually running
- Getting the temperature from the onboard sensor and display it on the LCD
- **TODO:** Read the time and display it on the LCD



### lcd_task

### can1_task

### can2_task

### uart1_task

### uart2_task

### rs232_task

### gpio0_task

### gpio1_task