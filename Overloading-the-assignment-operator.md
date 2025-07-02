Some people may object to 
``PortA.clockEnable = true;``
This use operator overloading which is a well-known code smell in C++ code.
However the assignment operator "=" is considerably different than arithmetic operators,
such as "+", "/".
The latter should have no side effects. For example when we see (where T generalizes a type, such as int):
```
T a = 1;
T b = 3;
T c = 4;
a = b + c;
```
We expect ``a`` to be _mutated_ and equal to 7, while ``b`` and ``c`` remain unchanged, _unmutated_.

The assignment operator "=" is different. It does _mutate_ the LHS.

We can use the assignment operator to mutate bits as well. For example:
```
struct SomeRegister {
    boolsomeBit : 1;
} reg;
reg.someBit = true;
```
We expect ``someBit`` to now be true.

So now let's turn to using this for manipulating bits in MMIO registers.
We will overload the asignment operator which give the same effect as in th bitfield example above.

Here's the code (simplified for this illustration):
```
template<uint32_t registerAddress, uint8_t bitNumber>
struct RegisterBit {
    void inline operator=(bool onoff) {
        const uint32_t bitmask = (1 << bitNumber);
        if (onoff) {
            *(volatile uint32_t*)registerAddress |= bitmask;
        } else {
            *(volatile uint32_t*)registerAddress &= ~ bitmask;
        }
    }
};
struct Port {
    RegisterBit<0x40022380, 0> clockEnable;
};
Port portA;
portA.clockEnable = 1;
```
Here we declare a struct template ``RegisterBit``.
It has two template parameters, ``registerAddress`` and ``bitNumber``.
It has a member function ``operator=`` which overloads the assignment operator "=".
That member function take a single boolean parameter ``onoff``.
