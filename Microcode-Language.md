# About
After the emulator is done, this will be the next required component, in order to tell it how each assembly instruction works.
The language will be used to program a memory used for combinatorial logic, so is just going to be a way of expressing something like a 16 input -> 100 output truth table.  The chances are that only one file is ever going to be written in this language, the one for this emulator, as the output will be useless anywhere else. That said, it still should be readable for debugging.

# Sample pieces of code
these are to help with how the language looks

condition codes:
```
*  // run always
admin=0 // run when admin flag is 0
admin = 1 // run when admin flag is 1
```
If a flag is tested, both conditions (0,1) need to be tested or it will error.
Only one condition can be tested at a time (how would i design multiple?)

operations:
```
// comment
opcode ADD(Reg, Reg, Reg) = 78 {
    *: MI,GE,HE;  // assert the MI, GE, and HE signals when the phase counter is 0, opcode is 0A for all flags
    *: HI,ME,ME,HM;
    *: ; // no operation
}

```