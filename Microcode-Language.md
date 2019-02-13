# About
After the emulator is done, this will be the next required component, in order to tell it how each assembly instruction works.
The language will be used to program a memory used for combinatorial logic, so is just going to be a way of expressing something like a 16 input -> 100 output truth table.  The chances are that only one file is ever going to be written in this language, the one for this emulator, as the output will be useless anywhere else.

The inputs to the language are, currently, the phase counter (4bits), the opcode (7bits) and flags (5bits).  The currently planned flags are: supervisor/user mode, interrupts enabled, carry/overflow flag, zero flag, sign flag.  

# Sample pieces of code
these are to help with how the language looks
```
// comment
0A: ADD(Reg, Reg, Reg){
    0: MI,GE,HE;  // assert the MI, GE, and HE signals when the phase counter is 0, opcode is 0A for all flags
    1: HI,ME,ME,HM;
}

```