2^7 opcodes possible (128)

Current total = 68

Remaining = 60

Argument types:
* register: %reg (register id reg)/3
* intermediate: #number /3 or /6 or /9
* address: $number /3 or /6 or /9
* address: $%reg (address is in register reg)/3
* offset address: %base+%offset /6
* index address: %base+%offset*%size /9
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

## Jump (26)
```
call %reg
return

jump $%reg
short jump $/9
offset jump %base+%offset
index jump %base+%offset*%size

jump carry $%reg
jump not carry $%reg
jump zero $%reg
jump not zero $%reg
jump sign $%reg
jump not sign $%reg
jump compare $%reg
jump not compare $%reg
jump overflow $%reg
jump not overflow $%reg

short jump carry $/9
short jump not carry $/9
short jump zero $/9
short jump not zero $/9
short jump sign $/9
short jump not sign $/9
short jump compare $/9
short jump not compare $/9
short jump overflow $/9
short jump not overflow $/9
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

swap register values  %reg %reg

load intermediate %reg, #/6
load intermediate $%addr, #/6

push %reg
push #/6
push $%addr
pop %reg
pop $%addr
```
todo: index based addressing

## ALU operations (24)
```
add %a %b %dest
add with carry %a %b %dest
subtract %a %b %dest
subtraction with borrow %a %b %dest
negate %a %dest

# multiplicationand division work on lower 8 bits only
# full 16 bit output exept on 8 bit mode
imul %a %b %dest
umul %a %b %dest
idiv %a %b %dest

rotate left %a %b %dest
rotate right %a %b %dest
shift left %a %b %dest
shift right %a %b %dest
arithmetic right shift %a %b %dest

logical and %a %b %dest
logical or %a %b %dest
logical xor %a %b %dest
logical nor %a %b %dest
logical not %a %dest

compare %a %b
compare %a %b %dest
decrement %a
increment %a

clear carry
compliment carry
set carry

clear 8bit  # use 8 bit math, not 16 bit
set 8bit 
```
* implemented by using lookup table in sram
* todo: multiply, divide, remainder, bitops, 8bit sign extend, set 0, set 0xFFFF, to bcd, from bcd, bcd byte length (for string conversion)

## Memory management
TODO

## Device
TODO