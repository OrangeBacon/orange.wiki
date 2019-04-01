```
add
subtract
negate (2's compliment)
bitwise and
bitwise or
bitwise xor
bitwise not (1's compliment)
(logical/arithmetic) left shift
cyclic left shift
logical right shift
arithmetic right shift
cyclic right shift
```
flag to work with 8bit values instead of 16 bit
Need to build a barrel shifter and a bitwise/addition unit.  
All functions calculate all the time, then the alu input flags (4 bits) choose which one to output and ALU enable flag to latch the flags from the calculation and enable output to the bus.  If an invalid code is sent, in user mode it should throw a fault and in supervisor mode it should throw a kernal error, crashing the system.