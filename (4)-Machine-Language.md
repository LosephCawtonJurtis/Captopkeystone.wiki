## The HACK Assembly Language

### The CPU
![](https://user-images.githubusercontent.com/54682392/152711137-3ea184f7-2ee1-4971-8c51-c8bca7784f9a.png)
This is basically the same diagram they use in the Nand2Tetris Course to demonstrate the CPU as far as assembly is concerned. The general principal of use is that instructions are loaded into ROM the cpu begins running through them and manipulating RAM as instructed by your program, this is how every task the computer can be given is accomplished.

you have 2 registers directly in contact with the CPU that you can manipulate through code. The A register and the D register. A and D can both store data as in numerical values but the A register can also be used as Address storage. The M register simply correlates to the selected register in ram that you are manipulating. This means that what ever value you set A to will be the selected M register so if the value stored in A is "0" then if you access the M register and store something else in that, then that data will actually be stored in RAM 0. M = RAM[A]

To do these manipulations you have 2 instructions to work with, the A and C instructions. An A instruction looks like this:

`0 _Value_ `

or for example, if your value is 1 then this:

`0000000000000001`

The a instruction is designated by the 0 at the beginning. All this instruction can do is load a value into the A register. Additionally this is the only way to input data into the computer.

The C instruction is a little more complicated
