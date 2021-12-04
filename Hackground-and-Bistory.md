# Breakdown
This background will subdivide my project into parts based on how low or high level they are in terms of human comprehension. Starting with the lowest level of Logic gates, chips, and basic hardware through to low level processing all the way up to Higher level structures like the operating system that will sit on top of the machine.

## Logic, Low level chips, and Architecture

Logic gates historically date as far back as the early 20th century with creations like rudimentary adders like the _Model K_ made by George Stibitz. This was a device built from relays (electro magnet actuate switches) which "coded decimal numbers as groups of four binary digits[,a [nibble](https://en.wikipedia.org/wiki/Nibble)] (bits) each."(History of Information) devices like this showcased the first implementations of boolean logic in computing and a similar implementation can be found in my project 1 page [[(1) Logic Gates and HDL]]. Later on in 1940 Stibitz put into operation an expansion of this device called the _Complex Number Calculator_, this device is analogous to the Arithmetic Logic Unit [[(2) ALU]] in my current project as it could compute numerous different functions on its inputs.(Biography)

Computer architecture refers the organization and implementation of low level pieces and how they interact. There are many different architectures and types of architectures. The earliest of which is The Von Neumann Model created by John von Neumann in 1945(Von Neumann Architecture) which is also the model that the architecture described in the course I'm following is based off of.

Von Neumann Model:
![](https://user-images.githubusercontent.com/54682392/144706603-1b7026e4-60c2-46ea-ba1d-3d36e5dcdf5c.png)

Hack Model:
![](https://user-images.githubusercontent.com/54682392/144706653-ae51944b-4753-43b5-8454-f6dba48b44c3.png)

Hack CPU:
![](https://user-images.githubusercontent.com/54682392/144706664-e1e41c64-f2b5-48c8-b603-cf8e673a767f.png)

## Assembler and Machine Language

Machine language is almost interchangeable with binary and is the instructions and information that is sent through the system hardware. Machine language is the output of the Assembler which translates assembly to Machine language. Assembly sits practically one step above hardware and is the lowest form of interacting with the system besides physically altering circuits. The first assembler was created in 1947 at the University of Cambridge Mathematical Laboratory by David Wheeler for the Electronic Delay Storage Automatic Calculator.(EDSAC) The assembler was invented to speed up the process of entering commands into computers so that those working with them no longer had to remember specific codes or memory addresses to accomplish tasks. The assembler is no longer really a 'seen' aspect of a computer as it's job has been speed up and simplified by higher level interfaces but remains as the interpreter of those interfaces.

## Operating System

Operating systems can sort of be thought of as an interpreter for the user. They control all of the process that run below the surface in a manner compliant with the way the user tells them to. The earliest one was the GM-NAA I/O created in 1956 by Robert L. Patrick and was produced by General Motors for the current IBM system of the time.(GM-Naa I/O)



### Sources
“George Stibitz Builds the First Electromechanical Computers in America and Does the First Demonstration of Remote Computing.” George Stibitz Builds the First Electromechanical Computers in America and Does the First Demonstration of Remote Computing : History of Information, https://www.historyofinformation.com/detail.php?id=623. 

“Biography.” IEEE Computer Society George R Stibitz Comments, https://www.computer.org/profiles/george-stibitz. 

“Von Neumann Architecture.” Wikipedia, Wikimedia Foundation, 17 Nov. 2021, https://en.wikipedia.org/wiki/Von_Neumann_architecture. 

“EDSAC.” Wikipedia, Wikimedia Foundation, 11 Nov. 2021, https://en.wikipedia.org/wiki/EDSAC. 

“GM-Naa I/O.” Wikipedia, Wikimedia Foundation, 17 Aug. 2021, https://en.wikipedia.org/wiki/GM-NAA_I/O#:~:text=The%20GM%2DNAA%20I%2FO,Mock%20of%20North%20American%20Aviation. 