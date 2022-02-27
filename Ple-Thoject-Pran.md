# Background 
I've enrolled in two courses provided on coursera by the Hebrew University of Jerusalem. The course is an introductory to computer architecture and low level concepts taught over a range of 2 semesters including a total of 12 chapters. The course is delivered in a series of videos and is accompanied by a text book freely available and written by the hosts of the videos. The topics covered by each chapter are as follows:

[[(1) Logic Gates and HDL]]

[[(2) ALU]]

[[(3) Memory]]

[[(4) Machine Language]]

[[(5) Architecture]]

[[(6) Assembler]]

[[(7) Machine Language and VM stack]]

[[(8) VM program control]]

[[(9) Highlevel language]]

[[(10) compiler syntax analysis]]

[[(11) Compiler code generation]]

[[(12) Operating system]]

The first two phases of this project will be divided into phase 1 comprised of chapters 1-6 as well phase 2 chapters 7-12. Progress on these early phases will be recorded in the pages linked above.

# Tools utilized

The course provides a suit of tools to help prototype the chips, chip-sets, and systems that will be designed throughout the course.

### Hardware simulator

"Simulates and tests logic gates and chips implemented in the HDL (Hardware Description Language) described in the book. Used in hardware construction projects."

### CPU Emulator

"Emulates the operation of the Hack computer system. Used to test and run programs written in the Hack machine language, in both its binary and assembly versions."

### VM Emulator

"Emulates the operation of our virtual machine (similar to Java's JVM); used to run and test programs written in the VM language (similar to Java's Bytcode)."

### Assembler

"Translates programs from the Hack assembly language to Hack binary code. The resulting code can be executed directly on the Computer chip (in the hardware simulator), or emulated on the supplied CPU Emulator (much faster and more convenient)."

### Compiler

"Translates programs written in Jack (a simple, Java-like object-based language) into VM code. The resulting code can run on the supplied VM Emulator. Alternatively, the VM code can be translated further by the supplied VM translatorinto Hack assembly code that can then be executed on the supplied CPU Emulator."

### Operating system

"Two OS implementations are supplied: (i) a collection of eight .vm class files, written originally in Jack (just like Unix is written in C), and (ii) a faster implementation of all the OS services, embedded in the supplied VM Emulator."

### Text Comparer

"This utility checks if two input text files are identical, up to white space differences. Used in various projects. In Unix use "diff" instead."

## information about the tool suite

for more information on the tool suit as well as tutorials on using them this is the original page that these descriptions were retrieved from.
https://www.nand2tetris.org/software

# Plan

_This will be expanded upon as progress is made and phases are completed_ 

This project will be divided into phases. As of now there are three primary phases but the third may be expanded, shrunk, or further divided.

## Phase 1

This Phase is simply the first 6 chapters of the course, as mentioned above. These chapters are primarily about developing hardware culminating in very basic software generation abilities. Updates on my progress throughout this phase can be found in the respective chapter journals listed above.

In addition to completing the projects outlined in the course I'm also going to throw a couple of source meetings in the mix with the first one being Ali Hadi. upon completing the assembler I will have all of the architecture, base logic, and base functionality sorted out and will be meeting with Ali Hadi as he teaches SEC480 and I want to learn how my system compares with modern machines. I want to know what's the same? what's different? And those implementations that are different, why? and how do they function?

## Phase 2

Phase 2 is built in the exact same manner as Phase 1. It is comprised of the remaining chapters of the course and culminates in a functional barebones computer with the massive processing capabilities of a really *really* fancy calculator, like a ti-86 hopped up on pixie sticks and meth. _funfact: the ti-86 ran on a z80 microprocessor which is actually rather comparable to what I'm currently constructing._ This phase will build upon the hardware constructed in phase 1 and will focus primarily on the software side.

## Phase 3

This is my extra phase that may or may not be achieved at this point, this phase consistes of personal projects performed with out course guidance and will be in effort to expand the system built during the course. Possible Projects included here would be Networking(_My primary project of phase 3_) as well as storage methods and filesystem implementation.

# Risks and Challenges

The first and primary challenge is time. Having squandered my first semester almost entirely I'm left with about a semester to work through 11 chapters each consisting of (rough estimate) 5-10 hours of work per chapter. I'm hoping I can manage to compress the work into a completion rate of about 2 chapters per week hopefully allowing me to complete the course in just under 2 months allowing plenty of time for the hopeful phase 3. 





These are just notes for the above and how to organize \/\/\/\/\/\/\/\/\/

12 chapters two wiki entries per chapter one for content and one describing the programming project

Phase one is chapters 1 to 6

A working computer with working and storage is end goal

A working computer is base structure

Testing could be another fork in the overall design

Phase 1 is learning maybe?
 And then phase 2 would be build

Describe tools provided
