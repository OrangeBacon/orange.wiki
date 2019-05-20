2^7 opcodes possible (128)

Current total = 54

remaining = 74

Argument types
* address: $ABCD  (address ABCD)/6
* intermediate: #ABCD  (word ABCD)/6
* short intermediate: #AB (byte AB)/3
* register: %reg (register id reg)/3
* comparison: >,=,>=,<,<>,<=,true,false (comparison id)/3
* indexed: $ABCD+%reg (address add offset)/9

See how I get on with the number of opcodes avaliable for more/less modes

## General (1)
```
no op
```
TODO: interrupts, syscalls

## Jump (13)
```
call
return
jump
jump carry
jump not carry
jump zero
jump not zero
jump sign
jump not sign
jump compare
jump not compare
jump overflow
jump not overflow
```

## Data (16)
```
copy (reg -> reg)
copy (mem -> reg)
copy (reg -> mem)
copy (mem -> mem)
copy (high8 -> low8)
copy (low8 -> high8)
copy (low8 -> low8)
copy (high8 -> high8)

load intermediate %reg, #ABCD
load intermediate $ABCD, #AB

push %reg
push #ABCD
push $ABCD
pop %reg
pop $ABCD
swap register values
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