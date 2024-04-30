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

This for upwards of a dozen peripherals.

A peripheral's registers are typically refered to via symbolic names. The names are typically acronyms.

For example, here is a symbolic register used in the example MCU: ``GPIODIR``. This symbol represents:
- GPIO Direction (used to select the input output mode of a GPIO pin)
- an offset in a block of addresses for the port
- a macro for read/write access to the register



