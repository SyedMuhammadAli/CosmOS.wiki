## Welcome to the CosmOS wiki!

NOTE: This project was developed as a part of my Operating System course in 2012, and has not been maintained since. The main ideas in this project are taken from the Operating System Concepts book by Abraham Silberschatz, Greg Gagne, and Peter Baer Galvin. The underlying VM is based on the specifications which can be found in the project.

### Virtual Machine Architecture

**Main Memory**
* Memory addressing is 16 bits
* Memory is simulated by taking a byte (unsigned char) array of 64K
* All memory references are through Load and Store instructions between Memory and General purpose Registers
* Stack is of 50 bytes for each process

Registers
* The architecture has sixteen, 16-bit general purpose registers
* Sixteen, 16-bit special purpose registers:
* * The value of first register is always Zero
* * Three registers for code (base, limit, & counter)
* * Three registers for stack (base, limit, & counter)
* * Two registers for data (base & limit)
* * One for flags
* * Six Registers reserved for future use
* Register code is of one byte
* The register codes are as follows: