```
0000: signed add
0001: unsigned add
0010: signed subtract
0011: unsigned subtract
0100: bitwise and
0101: bitwise or
0110: bitwise xor
0111: bitwise not (1's compliment)
1000: left shift
1001: cyclic left shift
1010: right shift
1011: cyclic right shift
```
flag to work with 8bit values instead of 16 bit
Need to build a barrel shifter and a bitwise/addition unit.  
All functions calculate all the time, then the alu input flags (4 bits) choose which one to output and ALU enable flag to latch the flags from the calculation and enable output to the bus.  If an invalid code is sent, in user mode it should throw a fault and in supervisor mode it should throw a kernal error, crashing the system.