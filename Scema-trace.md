trace of a high-level assignment through the templater layers.

## RegisterAccess [register.h]
This class defines the primitive, low-level ways to access a register.
Tells ther compiler to reinterpret a long integer into a volatile pointer dereference.

## Register [register.h]
Extends the Register class with bit, field, and other structured access methods.
Uses operator overloading, such as ``operator=()``, to expose a non-function call API.
Even though operator overloading is typically implemented via function call,
the compiler can collapse it as inline code.

## Exmple trace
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
There are three type of timer blocks/
A time block has two components:
- clockEnable - a RegisterBit
- configuration - a RegisterField of type TimerBlockConfiguration