## We start with the RegisterAccess class
> We'll use the keywords ``class`` and ``struct`` interchangeably.
> In C++ they ,eam the same thing except that with ``class`` we can control the visibility of its members.

```
struct RegisterAccess {
    static inline void setbits(uint32_t registerAddress, uint32_t bits) {
        *(volatile uint32_t*)registerAddress |= bits;
    }
    static inline void clearbits(uint32_t registerAddress, uint32_t bits) {
        *(volatile uint32_t*)registerAddress &= ~ bits;
    }
    ...
};
```
This class defines the primitve methods to either set or clear a bin in a 32-bit MMIO register.
Each method require two paramters:
- registerAddress: a 32-bit address to locate the MMIO register to be written
- bits: a 32-bit word containing the specific bits to be set or cleared

## Register class
This class defines a number of class templates that are useful for access the bits in 32-bit registers.
The one of interest here is Register::RegisterBit for accessing a single bit.

```
struct Register {

    // definition: RegisterBit<0x3000, 4> bit
    // usage: bit = true
    template<uint32_t registerAddress, uint8_t bitNumber>
    struct RegisterBit : RegisterAccess {
        void inline operator=(bool onoff) {
            const uint32_t bitmask = (1 << bitNumber);
            if (onoff) {
                setbits(registerAddress, bitmask);
            } else {
                clearbits(registerAddress, bitmask);
            }
        }
        inline operator bool() const {
            return (read(registerAddress) & (1 << bitNumber)) != 0;
        }
    };
};
```
This is a very interesting class.

First notice that the RegisterBit class is templated with two parameters: registerAddress and bitNumber.
It also inherits the RegisterBits class, which give it access to the bitset and bitcclear primitives.

There is a very interesting method in this class called ``operator=``.
It takes a single boolean argument, but notice that by being defined inside a class template,
it also gets the compile-time parameters ``registerAddress`` and ``bitNumber``.
- at compile time, the registerAddress and bitNumber are defined
- at runtime, the boolean ``onoff` determines whether the bit is set or cleared

Now we can look at the body of the ``opereator=`` method.
First it converts the parameter ``binNumber`` into a bit mask.
That's a 32-bit word of zero bits except for a single  binary "1" at the ``bitNumber``th bit.
This shift operation is marked constexpr, so we expect the compiler to do that and compile time.
There's no runtime code involved.

Next it tests the boolean value of the runtim ``onoff`` parameter.
If the value is true, it take the branch that calls ``bitset`` and otherwise it take the branch that calls bitclear.

It's also important to note that since the bitset and bitclear methods are marked ``inline`` we expect the
compile to inline the code and not emit a method call.

> Since the RegisterBit class inherits the RegisterAccess class. the bitset and bitclear methods become part of the
> RegisterBit class. This is an instructive example of code reuse by inheritance.

## The Port class
Now to tie it together with the Port class


