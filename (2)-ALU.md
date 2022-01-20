# ALU

This second project is about implementing 5 more gates. Additionally the chapter explained how negative numbers and 2's compliment works with binary and I now possess a give or take 45% concrete understanding of this topic. This chapter culminates in the creation of the Arithmetic Logic Unit which will become the computational brain of the CPU. This gate/chip is different from the other gates in that it can perform numerous different functions on multiple inputs where as every other chip so far has just performed a single action on a given number of inputs. This one can select between multiple.

Thankfully most of the functionality that the ALU computes has already been created in the previous project. Those that haven't are simple to implement the difficult part is just stringing it all together into one chip. Diagrams are below. or will be below if I haven't finished uploading them yet.

ALU Truth Table
![](https://user-images.githubusercontent.com/54682392/145733123-77869fa3-c421-41b2-b1af-d06698bbc5e6.jpg)

Unary ALU
![](https://user-images.githubusercontent.com/54682392/145733126-5716b145-d538-4975-b1a4-c179c319e898.jpg)
This is just for simplicity sake I did not actually implement this as a separate chip in HDL code

ALU
![](https://user-images.githubusercontent.com/54682392/145733128-51214cef-b882-4e4e-b0c9-dce772eb3717.jpg)

Implementation in HDL
![](https://user-images.githubusercontent.com/54682392/145733234-8e68b1d7-788b-4a3e-9806-de51842baff8.png)

for presentation, golly gee 2's compliment still makes no sense
![](https://user-images.githubusercontent.com/54682392/145733515-b3eff740-fc2e-4dfe-8a53-6cd1fb6c349d.png)


## Other chips made in this chapter:

Half Adder
![](https://user-images.githubusercontent.com/54682392/150275183-d36d06c9-34c7-4a29-94f9-cd2074c13d1e.png)

Full Adder
![](https://user-images.githubusercontent.com/54682392/150275236-fb465a7a-1c5c-436d-81b6-eea4653d326f.png)

Add16

I didn't have a diagram on hand and I didn't want to reconstruct a decent one in NandGame(the visual aid game that was made to go along with the course that someone else created and most of my diagrams are from) so I made a bad one in paint. Enjoy.
![](https://user-images.githubusercontent.com/54682392/150275651-91a3575f-b8a9-4d5a-bf2b-e488e7913a37.png)
It's literally just a half adder with 15 full adders on the end and the final carry bit set to off(I think though that part might not matter I made it a while If I want to know for sure I'll read an hdl)

Inc16
![](https://user-images.githubusercontent.com/54682392/150275894-60d4c6ff-8072-44b5-a3a5-24abe10ddf68.png)
In this diagram I used an inputless nand gate to give basically a positive unchanging electrical signal this is not how human people create this chip, but the b input would just be set to one so that is accurate.