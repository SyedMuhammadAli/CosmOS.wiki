## Class responsibilities


**Dispatcher**

* Given a filename.
* Loads a program info memory given that sufficient frames are avialable
* Creates a PCB for the given program once the program in loaded into memory.
* Updates the pageTable inside the PCB with the frame numbers in which the program is loaded
* Writes the PCB to the kernel space.
* Adds the process ID to the ready queue.

**PCB**

* Holds information of a process along with its current state (registers)
* Provides interfact to manipulate that information.

**MMU**

* Adds an abstraction layer "over" the memory to "trick" the program into believing that it has contigeous memory locations.
* Maintains a list of free frames using table data structure.
* Accepts a logical address and translates that into a physical address that resides in memory.
* Performs error checking to see if a program in not violating the "address space" of other programs.

**Scheduler**

* Schedules a process and loads its PCB from the memory.
* once the execution is done it writes the PCB back to the memory.