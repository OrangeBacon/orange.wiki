2^7 opcodes possible (128)

Current total = 54

remaining = 74

Argument types:
* register: %reg (register id reg)/3
* intermediate: #number /3 or /6
* address: $number /3 or /6
* address: $%reg (address is in register reg)/3
* indexed address: %base+%offset /6
* comparison: >,=,>=,<,<>,<=,true,false (comparison id)/3

Numbers:
* d11 = 11 in base 10
* r4x7 = 7 in base 4
* 0x24 = 24 in base 16
* b01101 = 01101 in base 2
* (number) directly after sigil = allows maths eg +,-,*,/,<<,etc.
* /6 after number = take lowest 6 bits, equivaalent for /3

## General (1)
```
no op
```
TODO: interrupts, syscalls

## Jump (13)
```
call %reg
return
jump %reg
jump carry %reg
jump not carry %reg
jump zero %reg
jump not zero %reg
jump sign %reg
jump not sign %reg
jump compare %reg
jump not compare %reg
jump overflow %reg
jump not overflow %reg
```

## Data (16)
```
copy (reg -> reg) %source %dest
copy (mem -> reg) $%source %dest
copy (reg -> mem) %source $%dest
copy (mem -> mem) $%source $%dest
copy (high8 -> low8) %source %dest
copy (low8 -> high8) %source %dest
copy (low8 -> low8) %source %dest
copy (high8 -> high8) %source %dest

load intermediate %reg, #/6
load intermediate $%addr, #/6

push %reg
push #/6
push $%addr
pop %reg
pop $%addr
swap register values  %reg %reg
```
todo: index based addressing

## ALU operations (24)
```
add
add with carry
subtract
subtraction with borrow
negate

rotate left
rotate right
shift left
shift right
arithmetic right shift

logical and
logical or
logical xor
logical nor
logical not

compare
decrement
increment

clear carry
compliment carry
set carry

set 8bit  # use 8 bit math, not 16 bit
compliment 8bit
set 8bit 
```
* implemented by using lookup table in sram
* todo: multiply, divide, remainder, bitops

## Memory management
TODO

## Device
TODO