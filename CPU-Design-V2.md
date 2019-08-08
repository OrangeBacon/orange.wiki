# Description
16 bit fully microcoded CPU with support for user and supervisor modes.  No pipeline is planned.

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
* This might be implemented later, not in the first version, due to it being complicated to implement.

# Registers
* There will be 8 registers, although more can be added if there is the instruction space for accessing them.
* They will all be general purpose, can be used for all instructions as source and destination.
* Each thread gets its own set of registers, implemented as each register being a SRAM with the current thread ID as its address.  This should make context switches very fast and only take one instruction as register values will not need to be saved.
* Register names: IP (Instruction Pointer), SP (Stack Pointer), AR (Address Register), A, B, C, D, E.

# Flags
* Flag names: SM (Supervisor/User Mode), IE (Interrupts Enabled), ME (Memory management Enabled), CT (Comparison True)
* There will be several flags used by the microcode, although only one can be read at any given time.
* They will be in a control register and the microcode can select a flag ID to be output which will be used as an input to the microcode.  E.G. to check supervisor mode microcode will output the ID of the relevant flag and the update flag signal, and then next clock cycle the supervisor mode flag will be available.
* The current flag will always be reset to output 0 at the end of a microcode instruction.

# Supervisor and User Mode
* Some instructions will only be able to run in supervisor mode, they will error in user mode.
* The CPU will start in supervisor mode.
* It will switch to supervisor mode when an interrupt is triggered.
* Supervisor mode can make the switch back to user mode at the end of an interrupt.

# Interrupts
* Disabled by default, change interrupts enabled flag to true to enable.
* There is one interrupt vector per interrupt line, they are addresses in thread 0.
* There will be 4 interrupt lines, the first one is for software triggered interrupts, the other 3 are for hardware interrupts.
* When an interrupt is triggered, the CPU will automatically context switch and jump to that address.  The last page will remain mapped from the process that the CPU was running, so if the interrupt was triggered by that process, the page can contain data as arguments for the interrupt, e.g. when running syscalls.
* If an interrupt has been triggered, then the microcode flag will be set to 1 during the fetch cycle, which will trigger it to switch to an interrupt handler instead of the instruction pointed to by IP.

# Conditional Jumps and Comparisons
* To jump depending on a calculation a comparison opcode will be implemented.  A comparison is a 3 bit value which shows when the output should be true.  Bit 0 is A < B, bit 1 is A = B and bit 2 is A > B.  (e.g. for greater than or equal to, use 011).
* Both test reg cmp reg and test reg cmp intermediate will exist
* If a comparison is executed, the CT flag will be set to its result and "jump comparison" and "jump not comparison" can be used for jumps.

# ALU
* 2 modes - 16bit and 8 bit.
* No multiplication/division/modulo support.
* Has carry and overflow flags separate from the microcode flags.
* Instructions to put an ALU flag into a register, they can be tested using test reg = 0 etc.
* Can do addition, subtraction, bitwise operations, bit shifts.

# Assembly Instructions
* 3 argument instructions (c = a + b), not based on accumulator
* Register arguments implemented by microcode.
* Comparison argument can be passed to ALU.
* Intermediate arguments can be put onto the data bus.