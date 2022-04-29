# Memory
## Chips made in chapter 3
`Bit`  
smallest unit of memory. It is a single bit that will copy what ever is being sent into it if it's load bit is set to 1. If `input` = 0 and `load` = 1 the bit will output 0. If `input` = 1 and `load` = 0 the bit will output 0. If `input` = 1 and `load` = 1 the bit will store and output 1 until the next time `input` = 0 AND `load` = 1.  

`Register`  
A register is 16 `Bit` chips stacked on top of each other, `load` is still a 1 bit input but now `input` reads from a 16 bit bus.  

`RAM8`  
The RAM8 chip is comprised of a [Dmux8Way](https://github.com/LosephCawtonJurtis/Captopkeystone/wiki/(1)-Logic-Gates-and-HDL) to select between 8 registers and enter data into them while a [Mux8Way16](https://github.com/LosephCawtonJurtis/Captopkeystone/wiki/(1)-Logic-Gates-and-HDL) is used to select from which register to output data when addressed. 

![](https://user-images.githubusercontent.com/54682392/165866491-6fc59d11-5f35-42a4-9003-5c263b0106b8.png)


The following chips are all expansions of this same layout with different bus address ranges to account for the difference in size.

`RAM64`   
![](https://user-images.githubusercontent.com/54682392/165875963-04124909-d7d1-4837-a5fb-903d320d6e86.png) 

`RAM512`  
![](https://user-images.githubusercontent.com/54682392/165875986-e8bfda7a-9558-4581-be52-815bc3471f93.png)

`RAM4K`  
![](https://user-images.githubusercontent.com/54682392/165876004-ba46d0b1-0254-4a3e-abe6-8bf693e768cb.png)

`RAM16K`  
![](https://user-images.githubusercontent.com/54682392/165876026-dc81941e-d06e-4210-b6e6-7866861ca34d.png)


`PC`  
Finally the program counter is simply a chip that increments on a set cycle if it's load bit is set to true and can be flushed if it's reset bit is set to true

![](https://user-images.githubusercontent.com/54682392/165876052-3bbb158d-8dc5-43e6-b0c2-3f6bffedb879.png)
