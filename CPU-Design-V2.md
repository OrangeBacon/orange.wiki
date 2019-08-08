# Description
16 bit fully microcoded CPU with support for user and supervisor modes.

# Instructions and Microcode
* 16 bit fixed length instructions.
* 8 microcode phases per instruction -> 3 bits.
* 1 flag can be read at a time by the microcode.
* This gives 20 bits, which can be used as an address to a 1MxN memory holding the microcode instructions.
* Opcodes can be of any length within the 16 bits, so it should make it possible to have all possible 16 bit's worth of instructions run slightly different code, e.g. NOP could be 0x0000, and 0x0001 could be a completely different instruction.
* For the microcode memory, looking at nvSRAM, e.g. [this](https://www.digikey.co.uk/product-detail/en/cypress-semiconductor-corp/CY14B116N-Z30XI/2015-CY14B116N-Z30XI-ND/9771397).

# Memory
* All addresses will be 16-bit.
* The CPU will have a MMU which implements memory protection and paging so more than 128KiB of memory will be able to be addressed, although not simultaneously.
* All devices that use memory, such as hard drives, serial ports and graphics cards will use a memory page that can be mapped by a program that requires it, instead of something like x86 ports.  This does mean that memory management will be required to be enabled for any sort of output.
* On startup, the MMU will be disabled and a default memory map will be loaded:
  ```
  $0000-$7FFF = ROM
  $8000-$FFFF = RAM
  ```
  The ROM will contain the initialisation code, like the BIOS on a modern computer, and a bootloader.  The code in the ROM will have to enable the memory management to allow disks to be read to find a suitable operating system.  It can map the first page of each disk to check for bootable OS's on the disk.  This should allow the OS to start and properly setup the memory management.
* All programs will run with their first address being $0000, I am not planning on writing position independent code.  To allow this, each program that runs will be given an ID and a separate memory map.  Currently planning on allowing 64 different IDs, more than that will be an error.  Each address space starting at $0000 is a separate thread, with separate memory and registers, although only one will be running at any given time.  One thread can call functions from another thread.
* When the processor starts, the currently running program's ID will be set to 0.
* Page Table:
  * Contains 2 sections.
  * Section 1 contains the information about each thread, i.e. its memory map for the purposes of address lookup.  The page id found in section 1 can be used as an address in section 2 to get the page's information.
  * Section 2 contains the list of all pages that exist at the moment and which threads have permission to map that page.  It also contains information about where the data is physically located, i.e. where in RAM or which device it belongs to.

# Registers
* There will be 8 registers, although more can be added if there is the instruction space for accessing them.
* They will all be general purpose, can be used for all instructions as source and destination.
* Each thread gets its own set of registers, implemented as each register being a SRAM with the current thread ID as its address.  This should make context switches very fast and only take one instruction as register values will not need to be saved.
* Register names: IP (Instruction Pointer), SP (Stack Pointer), AR (Address Register), A, B, C, D, E.