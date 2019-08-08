# Description
16 bit fully microcoded CPU.

# Instructions and Microcode
* 16 bit fixed length instructions.
* 8 microcode phases per instruction -> 3 bits.
* 1 flag can be read at a time by the microcode.
* This gives 20 bits, which can be used as an address to a 1MxN memory holding the microcode instructions.
* Opcodes can be of any length within the 16 bits, so it should make it possible to have all possible 16 bit's worth of instructions run slightly different code, e.g. NOP could be 0x0000, and 0x0001 could be a completely different instruction.
* For the microcode memory, looking at nvSRAM, e.g. [this](https://www.digikey.co.uk/product-detail/en/cypress-semiconductor-corp/CY14B116N-Z30XI/2015-CY14B116N-Z30XI-ND/9771397).

# Memory
* All addresses will be 16-bit.
* The CPU will have a MMU which implements memory protection and paging so more than 128KiB of memory will be able to be addressed, although not simultaneously
* All devices that use memory, such as hard drives, serial ports and graphics cards will use a memory page that can be mapped by a program that requires it, instead of something like x86 ports.  This does mean that memory management will be required to be enabled for any sort of output.
* On startup, the MMU will be disabled and a default memory map will be loaded:
  ```
  $0000-$7FFF = ROM
  $8000-$FFFF = RAM
  ```
  The ROM will contain the initialisation code, like the BIOS on a modern computer, and a bootloader.  The code in the ROM will have to enable the memory management to allow disks to be read to find a suitable operating system.  It can map the first page of each disk to check for bootable OS's on the disk.  This should allow the OS to start and properly setup the memory management.

# Registers
