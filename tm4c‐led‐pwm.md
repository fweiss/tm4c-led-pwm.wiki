An intuitive HAL for a TI tm4c123g MCU

Programming an app for an MCU layered. At the lowest level, one starts with the chip's Data Sheet. this defines a number of features:
- system block diagram
- pin out
- electrical characteristics
- CPU instruction set
- memory map
- system control
- interrupt
- GPIO control
- peripheral programming

Most of the MCU's interesting functionality does not lie in the instruction set, but in the control and data registers for each type of peripheral. This is where the bulk of the data sheet dwells:
- peripheral block diagram
- register map
- register descriptions
- register, register field, and register bit definitions

This pattern is applied to upwards of a dozen peripherals.

A peripheral's registers are typically refered to via symbolic names. The names are typically acronyms.

For example, here is a symbolic register used in the example MCU: ``GPIODIR``. This symbol represents:
- GPIO Direction (used to select the input output mode of a GPIO pin)
- an offset in a block of addresses for the port
- a macro for read/write access to the register

## Comparisons
### [1] Direct register
```
GPIO_DIR(GPIOF) |= GPIO2;
```
### [2] Object
```
DigitalPin<PortF, Pin2> pin;
pin.outputEnable = true;
```
The notable differences between [1] and [2] are:
- ``GPIO_DIR`` vs ``outputEnable``
- ``GPIOF`` vs 'PortF``
- ``GPIO2`` vs ``Pin2``
- ``|=`` vs ``= true``

Form [1] requires referring to the libcm4 macros and the tm4c data sheet. Form [2] 
almost fluently reads "For pin 2 on port F, enable output".

## libopencm4
Here is the code ladder for a particular function:
```
gpio_set(RGB_PORT, LED_G);
...
static inline void gpio_write(uint32_t gpioport, uint8_t gpios, uint8_t data)
...
#define GPIO_DIR(port)			MMIO32((port) + 0x400)
...
#define MMIO16(addr)		(*(volatile uint16_t *)(addr))
```



