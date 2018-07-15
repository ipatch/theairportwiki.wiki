## Notes
* _CPU_  _Memory_  _I/O_ all talk to each other via a system bus.
* One of the main purposes for the assembly language is to provide mnemonic instructions for machine code.
* ⚠️ It is to my understanding CPU's operate using a base-2 numerical system, whereas physical memory _RAM_ operates using a base-16 numerical system.

## CPU components
* CPU - consists of 4 components
  * **Control Unit** - Retrieve / Decode instructions and Retrieve / Store data in memory.
  * **Execution Unit** - Actual execution of instruction happens here.
  * **Registers** - Internal memory locations used as _variables_
  * **Flags** - Used to indicate various _events_ when execution is happening.

> CPU requires some sort of internal memory location in order to perform calculations.

* CPU - _Registers_ there are 4 types
  1. general purpose registers
    * CPU consists of 8 general purpose registers
      * EAX, EBX, ECX, EDX, ESI, EDI, EBP, and ESP
        * ECX - dictates how many times a loop is run.
  2. segment registers
  3. instruction pointer register
  4. control register
> Having a solid understanding of how the **EIP** operates is essential
  * **ESP** - always points to the top of the stack.
> Fun fact 11 - register names start with _%_


## Virtual Memory Model
> Every process is unaware of other processes running on the system, ie, runs in isolation.
* **analoc** - refers to pointer in the _virtual memory space_ located in the heap.

### Virtual Memory Space - Linux 2.4 - 2.6
* **/proc** - directory that holds various run-time information about the system.
* **cat /proc/PID/maps** - shows the memory map of the program.
> ⚠️ Linux kernel > 2.6 virtual memory space is randomized to thwart various attacks that rely on hard coded memory address space.

### The Stack
* **Stack** - a LIFO _Last in First Out_ data structure used for short-term storage and addresses memory from high to low.
* **PUSH** - pushes a value onto the stack.
* **POP** - removes the top most value from the stack.

### The Heap
* **heap** - is a managed memory region that allows for the dynamic allocation of variable-sized blocks of memory at run-time.

## Binary
* **.text** - contains the actual program code.

## System Calls
### A list of Linux system calls can be found at the below location
```fish
/usr/include/asm/unistd.h
```
> This is does not apply to macOS ☹️
### A list macOS sys calls are stored in the below location
/usr/include/unistd.h

### Notable sys calls include
* exit()
* read()
* write()
> System calls are invoked by processes using a software interrupt - _INT 0x80_

### To pass arguments to system calls
* EAX - System Call number
* EBX - first argument
* ECX - second argument
* EDX - third argument
* ESI - fourth argument
* EDI - fifth argument

## Assembly language Data Types in **.DATA** segment
* .byte - 1 byte
* .ascii - string
* .asciz - Null terminated string
* .int - 32 bit integer
* .short - 16 bit integer
* .float - Single precision floating point number
* .double - Double precision floating point number

## Assembly language data types in **.BSS** segment
* .comm - declares common memory area
* .lcomm - declares local common memory area

## Assembly language instruction example
```asm
movl %eax, %ebx
```
> The above example moves a 32 bit value from register %eax to register %ebx

## Comparison of Jump operations
| ASM mnemonic | English            | ❓   |
| ------------ |:------------------:| ----:|
| je           | jump if equal      | zf=1 |
| jne          | jump if not equal  | zf=0 |
| jz           | jump if zero       | zf=1 |
| jnz          | jump if not zero   | zf=0 |
| jg           | jump if greater    | zf=0 & sf=of |
| jge          | jump if greater or equal | sf=of |
| jng          | jump if not greater | zf=1 | sf (not equal)of |
| jnge         | jump if not greater or equals | f(not equal)of |
| jl           | jump if less       | sf(not equal)of |


## Useful Links
[Security Tube - Assembly Primer For Hackers](http://www.securitytube.net/video/208)
