# ISA
2^7 opcodes possible (128)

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
* todo: multiply, divide, remainder