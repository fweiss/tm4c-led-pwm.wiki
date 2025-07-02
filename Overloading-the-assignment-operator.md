Some people may object to 
``PortA.clockEnable = true;``

Here's the code:
```
template<uint32_t registerAddress, uint8_t bitNumber>
struct RegisterBit {
    void inline operator=(bool onoff) {
        const uint32_t bitmask = (1 << bitNumber);
        if (onoff) {
            *(volatile uint32_t*)registerAddress |= bitmask ;
        } else {
            *(volatile uint32_t*)registerAddress &= ~ bitmask ;
        }
    }
};
struct Port {
    RegisterBit<0x40023820, 0> clockEnable;
};
Port portA;
portA.clockEnable = 1;
```