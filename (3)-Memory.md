# Memory
## Chips made in chapter 3
`Bit`  
smallest unit of memory. It is a single bit that will copy what ever is being sent into it if it's load bit is set to 1. If `input` = 0 and `load` = 1 the bit will output 0. If `input` = 1 and `load` = 0 the bit will output 0. If `input` = 1 and `load` = 1 the bit will store and output 1 until the next time `input` = 0 AND `load` = 1.  

`Register`  
A register is 16 `Bit` chips stacked on top of each other, `load` is still a 1 bit input but now `input` reads from a 16 bit bus.  

`RAM8`  
The RAM8 chip is comprised of a [Dmux8Way](https://github.com/LosephCawtonJurtis/Captopkeystone/wiki/(1)-Logic-Gates-and-HDL) to select between 8 registers and enter data into them while a [Mux8Way16](https://github.com/LosephCawtonJurtis/Captopkeystone/wiki/(1)-Logic-Gates-and-HDL) is used to select from which register to output data when addressed. 

![](https://user-images.githubusercontent.com/54682392/165866491-6fc59d11-5f35-42a4-9003-5c263b0106b8.png)


`RAM64`
`RAM512`
`RAM4K`
`RAM16K`
`PC`
