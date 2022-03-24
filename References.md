| | Citation |
| -- | -- |
| [1](references#1) | "Writing a Simple Operating System - from Scratch" by Nick Blundell
https://www.cs.bham.ac.uk/~exr/lectures/opsys/10_11/lectures/os-dev.pdf
School of Computer science, University of Birmingham, UK Dec 2, 2010
|  | This is a helpful and comprehensive book on the OS design fundamentals |
| [2](references#2) | "From Nand to Tetris" Noam Nisan, Shimon Schocken
https://www.nand2tetris.org/
| |  seems cute, comprehensive, and easy to follow |
| [3](references#3) | "The little book about OS development"  Erik Helin, Adam Renberg
https://littleosbook.github.io/
2015-01-19 
| | unfilled |
| [4](references#4) | https://web.archive.org/web/20160412174753/http://www.jamesmolloy.co.uk/tutorial_html/index.html
web archive of JamesMolloy kernel development
| | unfilled |
| [5](references#5) | http://rosettacode.org/wiki/Category:C I'm not sure hot to cite this but it seems useful
| | unfilled |
| [6](references#6) | UKEssays. (November 2018). Assistive Technology for Differently-Abled Learners. Retrieved from https://www.ukessays.com/essays/technology/assistive-technology-for-differently-abled-learners.php?vref=1
| | unfilled |
| [7](references#7) | "Writing an RTOS From Scratch!" Feb 15, 2019
https://medium.com/another-one-bytes-the-dust/writing-an-rtos-part-1-introduction-2157e9489d23
should I decide to try and focus on a a smaller scale topic.
| | unfilled |
| [8](references#8) | https://www.freertos.org/tutorial/solution1.html
I'm not sure how to cite this one either yet.
| | unfilled |
| [9](references#9) | https://github.com/dgreif/ring
just a resource on a ring api if I decided to look at the embedded rtos on that
| | unfilled |
| [10](references#10) |



https://csc-knu.github.io/sys-prog/books/Andrew%20S.%20Tanenbaum%20-%20Operating%20Systems.%20Design%20and%20Implementation.pdf this needs to go in there some where

| | unfilled |


also Ali Hadi, love that guy

new stuff for my second attempt at 410:

https://dl.acm.org/doi/10.1145/1067627.806588 Observations on the development of an operating system

Deutsch, L. P. and Taft, E. A., 'Requirements for an Experimental Programming Environment,' report # CSL-80-10, Xerox Corporation, Palo Alto Research Center, Palo Alto, 1980. -specifically a review of how the "pilot" operating system was developed but discusses the topic of general development and how decisions are made and then attempts to categorize operating systems into five destinct categories based off certain factors. might help me understand more about what goes into designing an operating system and if not at least I'll be able to categorize mine when I'm done.

The Dorado: A High-performance Personal Computer, Three Papers. Technical Report CSL-81-1, Xerox Palo Alto Research Center, Palo Alto, California, January 1981 -an article detailing strategies for rapid prototyping of systems in experimental programming environments in order to increase efficiency and save on the rising cost of software in the 1980's. can provide insights on optimizations at the lower levels which I certainly won't be bothered to implement but may benefit from understanding.

Lampson, B. W. and Sturgis, H. E., 'Reflections on an Operating System Design.' Communications of the ACM, vol. 19, no. 5, May 1976. -a short review detailing early operating system designs in regards to organizing the entire system into a sequence of layers with each layer building on the previous lower layer(in the same way that modern systems are constructed going from hardware, low-level programming, compiler, etc) as well as the issues that erupted when initializing this system and proposed solutions for rectifying them. My system doesn't have much design really left in it I simply follow the course and build it but this might give me insight into why it was desgign


_Note_ you may have noticed that all of these articles are from the early 80s or before then which may sound outdated but actually melds surprisingly well with my system as the hardware I'm currently building in its simplicity closely resembles these systems in a variety of ways. Also generally speaking for the most part we've sort of got OS development figured out so they're aren't a whole lot of modern studies on the subject though I bet quantum computers will change that.

Nison, Noam, and Shimon Schocken. “Home.” nand2tetris, https://www.nand2tetris.org/. 

The homepage for the online course I'm taking. Going from bare components using essentially relays to create logic gates to assembling more complex chips to writing your own software to run on this hardware. The course is exceedingly comprehensive in what it covers and as such comprises the backbone of my capstone research project.

“Von Neumann Architecture.” Computer Science GCSE GURU, 16 Apr. 2019, https://www.computerscience.gcse.guru/theory/von-neumann-architecture. 

An easily digestible overview of the Von Neumann Architecture. This is the architecture that my system is based upon and is still used in many modern computer systems. This reference is only being used to round out my personal understanding and help me explain more concisely how my system operates.