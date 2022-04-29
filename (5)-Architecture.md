# Architecture
In this unit I finally assembled all of the hard ware that I had been implementing in the course up till now. The main obstacle of this project was assembling the CPU which meant combining the ALU from unit two with the primary registers and program counter as well as logical control gates.

### The CPU  
![](https://user-images.githubusercontent.com/54682392/165884911-ed11c76f-9815-46d4-af88-4d8fa79aa956.png)

As mentioned above the CPU consists of a few primary components, the `ALU` the D and A `Registers` and the `Program Counter`. The CPU has three inputs the `instruction`, `inM` and `reset`. Additionally the CPU has 4 outputs, `OutM`, `writeM`, `addressM`, and ``Program Counter`.  

The most important input is the instruction, this is the hack assembly(translated to binary) instruction that is fed to the CPU. The first piece of control logic that the instruction meets as it enters the system is a muxer that selects whether or not to load the A register with an A instructions address data or with the output of the `ALU`. This decision is made by checking the Op Code(least significant bit) this will be discussed more later when describing the control logic in the CPU.

After this the instruction can be fed both into the addressM output, the second muxer, and the program Counter. I'll get to the program counter later when dealing with how the system handles jump logic. The addressM output is simply the address in memory that we're currently manipulating and will always be equal to what ever value is currently stored in the A register. The second muxer uses the 12th bit([first compute bit](https://github.com/LosephCawtonJurtis/Captopkeystone/wiki/%284%29-Machine-Language)) to decide whether to send the data held in the inM input or the A register, both of these pieces of data will always be a numerical value.

From here this data will go to the ALU. The ALU's only inputs come from the above mentioned muxer and the D register which is only used for data as opposed to the A register which is used for either Addresses or data. Additionally the ALU has six control bits which are fed bits ([11-6](https://github.com/LosephCawtonJurtis/Captopkeystone/wiki/%284%29-Machine-Language) and dictates how the values fed into the ALU will be compared. The result of this computation is then output from the CPU but also redirected to both the A and D registers but they will only except that output based on the state of the write logic that will be addressed next.

### Write Logic  
![](https://user-images.githubusercontent.com/54682392/165892621-5962fd6b-6510-4fbd-8343-c3466fe1545f.png)

The write logic only uses 4 bits of the instruction the lsb is used to make sure that the given instruction is a C instruction otherwise the instruction will not contain any write directions. The bits 3, 4, and 5 within a c instruction all correlate to a destination that the output of the operation can be sent to. so each of these will simply be checked against the lsb and if they are both the lsb and the given bit are true(set to 1) then the related destination will be set to open and will receive the output of the computation.

### Jump Logic
![](https://user-images.githubusercontent.com/54682392/165892653-15ee9c39-7957-4ccd-b914-71ad76f45145.png)

The jump logic starts in the same manner as the write logic but this time it is comparing the first 3 bits(correlating to jump conditions) against the opcode to make sure they are legitimate conditions. The output of these comparisons will be tested against the the special outputs from the ALU that tell whether or not a result was negative or zero. Now would be a good time to explain that the program counters output tells the system which instruction to read from ROM next. The comparisons are all used to set the value of two jump [variables], jump1 and jump2 these are then compared against the output and then the program counter's value will be set to point to the corresponding instruction in ROM. This functionality is used in constructing loops.

### ROM  
The rom is extremely simple as it's just where the instructions are housed that will be fed to the CPU

### Memory   
The memory is also extremely simple, the first section is all just addressable for what ever purpose and then there's a section for the screen memory map and a single register for keyboard input.

### The Computer  
To assemble the computer now all that has to be done is to plug the ROM into the the inputs and the RAM into the outputs and that's it.
