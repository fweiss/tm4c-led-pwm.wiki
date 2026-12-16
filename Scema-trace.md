trace of a high-level assignment through the templater layers.

## RegisterAccess [register.h]
This class defines the primitive, low-level ways to access a register.
Tells ther compiler to reinterpret a long integer into a volatile pointer dereference.

## Register [register.h]
Extends the Register class with bit, field, and other structured access methods.
Uses operator overloading, such as ``operator=()``, to expose a non-function call API.
Even though operator overloading is typically implemented via function call,
the compiler can collapse it as inline code.

## addresses.h
This provides a structured set of ``static constexpr`` definitionsm for the MMIO registers.
This mirrors the low-levl CMSIS defines.
Hower, instead of being preprocessor defines in a flat namespace,
it organizes and structures them.

## timer.h
This provide a semantic layer on top of Register to access the timer control registers.
It has to deal with some complexity because the timer register are spread across
sections of the MMIO address space.

## common.h
Many registers hacve multibit field for configuring one-of-many options.
This file provides enums, which also alloed for typs-safe setting.

## Example trace
```
[1]    TimerBlock<TimerBlockIndex::Timer2> timerBlock;
[2]    timerBlock.clockEnable = true; // 400F E604
[3]    timerBlock.configuration = TimerBlockConfiguration::SingleWide; // 4003 2000
```
Line 1 simply declares an alias timerBlock`` for a ``TimerBlock`` static class with the given parameter.
in this case, the template parameter ``Timer2`` specifies the TimerBlock for timer 2.

The ``TimerBlock`` entity is defined in ``timer.h``.
It extends the ``Register`` class so it can use the register accessors defined in that class.
> could this be done with delegation or using?
The template argument ``TimerBlockIndex::Timer2`` is found in common.h.

There are three type of timer blocks/
A time block has two components:
- clockEnable - a RegisterBit
- configuration - a RegisterField of type TimerBlockConfiguration

### clockEnable
This expands to ``RegisterBit<S.RCGCTIMER, TimerBlockIndex::Timer2>``, where
- ``S.RCGCTIMER`` expands to ``base + 0x604`` => 0X400FE604 [in addresse.h]
- ``TimerBlockIndex::Timer2`` expands to 2 [in timers.h]

In other words, bit 2 of register ``0X400FE604``.
Since the class is ``RegisterBit``, ``clockEnable`` presents a boolena getter/setter on that bit.

