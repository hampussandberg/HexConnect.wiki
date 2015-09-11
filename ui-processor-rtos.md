### SPI Flash Memory Map
The SPI Flash (S25FL116K0XMFI011) has this memory organization:
- 32 blocks with 64 kbytes in each
- 512 sectors with 4 kbytes in each
- 8192 pages with 256 bytes in each

**This means 1 block = 16 sectors = 256 pages**

A memory map of the SPI Flash can be seen below.

Block | Sector | Page | Startaddress (Hex) | Content
--- | --- | --- | --- | ---
0 | 0 | 0 | 0x00000000 | _reserved_
- | - | - | - | -
6 | 96 | 1536 | 0x00060000 | FPGA Bit File 1 Header
6 | 96 | 1537 | 0x00060100 | FPGA Bit File 1 Data Start
- | - | - | - | -
31 | 511 | 8192 | 0x00200000 | Last page on SPI Flash

***

### HAL_TICK and FreeRTOS
In the new HAL library there is a tick that has to be updated every ms but FreeRTOS "takes over" the SysTick. Therefore we have to add some code in **port.c** in the function _void xPortSysTickHandler( void )_. It should look something like this:
```c
void xPortSysTickHandler( void )
{
	/* The SysTick runs at the lowest interrupt priority, so when this interrupt
	executes all interrupts must be unmasked.  There is therefore no need to
	save and then restore the interrupt mask value as its value is already
	known. */
	( void ) portSET_INTERRUPT_MASK_FROM_ISR();
	{
		/* Increment the RTOS tick. */
		if( xTaskIncrementTick() != pdFALSE )
		{
			/* A context switch is required.  Context switching is performed in
			the PendSV interrupt.  Pend the PendSV interrupt. */
			portNVIC_INT_CTRL_REG = portNVIC_PENDSVSET_BIT;
		}
	}
	portCLEAR_INTERRUPT_MASK_FROM_ISR( 0 );

  /* The HAL need to update it's tick as well */
  HAL_IncTick();
}
```