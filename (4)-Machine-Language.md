## The HACK Assembly Language

The assembly language used for this system is called the HACK language

### The CPU
![](https://user-images.githubusercontent.com/54682392/152711137-3ea184f7-2ee1-4971-8c51-c8bca7784f9a.png)
This is basically the same diagram they use in the Nand2Tetris Course to demonstrate the CPU as far as assembly is concerned. The general principal of use is that instructions are loaded into ROM the cpu begins running through them and manipulating RAM as instructed by your program, this is how every task the computer can be given is accomplished.

you have 2 registers directly in contact with the CPU that you can manipulate through code. The A register and the D register. A and D can both store data as in numerical values but the A register can also be used as Address storage. The M register simply correlates to the selected register in ram that you are manipulating. This means that what ever value you set A to will be the selected M register so if the value stored in A is "0" then if you access the M register and store something else in that, then that data will actually be stored in RAM 0. M = RAM[A]

### Instructions

To do these manipulations you have 2 instructions to work with, the A and C instructions. An A instruction looks like this:

`0 _Value_ `

or for example, if your value is 1 then this:

`0000000000000001`

The a instruction is designated by the 0 at the beginning. All this instruction can do is load a value into the A register. Additionally this is the only way to input data into the computer.

when written in HACK the a command looks like this:

`@35`

The C instruction is a little more complicated
![](https://user-images.githubusercontent.com/54682392/152711304-19ee0d90-7756-48df-bcfc-43b32bcc62ce.png)

The first bit, or last bit, or most significant bit(or maybe least but I'm pretty sure most, I always get them confused) is set to 1 to designate it as a c instruction, the next two bits are unutilized then you have 7 bits for the computation that you want to perform according to the ALU's truth table. after that you have 3 destination bits and 3 jump bits.
in practice though a C instruction written in HACK is much more simple as you're just writing out the computation you want to perform and then the destination to store that computation in and whether or not you should jump based on that computation.
Jumping is the most difficult part of a C instruction but is fairly simple in actuality. Jump just means goto, so using an A instruction you would set the A register to be equal to the address in ROM where you want to point the CPU an then if the conditions are met you go there. Jumping is what allows you to set up loops

And finally here are the two programs I wrote for this week:

```
// This file is part of www.nand2tetris.org
// and the book "The Elements of Computing Systems"
// by Nisan and Schocken, MIT Press.
// File name: projects/04/Mult.asm

// Multiplies R0 and R1 and stores the result in R2.
// (R0, R1, R2 refer to RAM[0], RAM[1], and RAM[2], respectively.)
//
// This program only needs to handle arguments that satisfy
// R0 >= 0, R1 >= 0, and R0*R1 < 32768.

// Put your code here.

@R2
M=0
@R1
D=M
@END
D;JEQ
@n
M=D
@i
M=0
D=0
(LOOP)
@R2
D=M
@R0
D=D+M
@R2
M=D
@i
M=M+1
@n
D=M
@compareIN
M=D
@i
D=M
@compareIN
M=M-D
@compareIN
D=M
@LOOP
D;JGT
@END
0;JMP

(END)
@END
0;JMP
```

As described in the requirements at the top section this program multiples the values of R0 and R1 and stores the result in R2. It does this by adding R0 to itself the number of times described by R1. This also means if you want to optimize running this program you should place the bigger number in R0 as this will result in viewer total additions. This problem also showcases that this code sucks and should never/will never be used for this task in any serious situation and I'll figure out something else when ever I write an actual method for multiplication.

Next we have Fill.asm

```// This file is part of www.nand2tetris.org
// and the book "The Elements of Computing Systems"
// by Nisan and Schocken, MIT Press.
// File name: projects/04/Fill.asm

// Runs an infinite loop that listens to the keyboard input.
// When a key is pressed (any key), the program blackens the screen,
// i.e. writes "black" in every pixel;
// the screen should remain fully black as long as the key is pressed. 
// When no key is pressed, the program clears the screen, i.e. writes
// "white" in every pixel;
// the screen should remain fully clear as long as no key is pressed.

// Put your code here.

@SCREEN
D=A
@address
M=D
@i
M=0
@8000
D=A
@n
M=D

(UPDATE)
@KBD
D=M
@SETUP
D;JNE
@i
D=M
@n
D=M-D
@RESET
D;JEQ


@address
D=M
@i
A=M+D
M=0
@i
M=M+1


@UPDATE
0;JMP

(BLACKLOOP)
@KBD
D=M
@RESET
D;JEQ
@address
D=M
@i
A=M+D
M=-1
@i
M=M+1
D=M
@n
D=M-D
@BLACKLOOP
D;JGT

(SETUP)
@i
M=0
@BLACKLOOP
0;JMP

(RESET)
@i
M=0
@UPDATE
0;JMP
```

This program checks to see if the user is interacting in anyway with the keyboard and if they are it fills the screen. Both the Keyboard and screen are handled be their own specific memory maps stored in ram that aren't used for anything else. The keyboard only requires one 16 bit register as 16 bits is more than enough combinations to account for ever possible key press. The screen however requires much more and has an entire chunk of memory named the screen memory map. what this program does is check to see if the register corresponding to the keyboard is above one, as this would mean one or more keys are being pressed, if it is then it loops through every register in the screen memory map and sets them to -1(resulting in a register of all 1's) as each bit in a register in the screen memory map correlates to a pixel on the screen. once this is complete the entire screen will be black.

One additional note, you may have noticed that there are certain places in each program where a upper register(or a register that you can directly control) is set to 0,1, or -1. which seems like it clashes with what I said earlier regarding how the only way to input data to the system is through an A instruction. Here this is not data being entered, these are all computations that the ALU can perform so each of these are actually a C instruction. for example

`D=0` is perfectly valid, but `D=42` is not.


