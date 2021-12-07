# Project 01

The first project is really just about learning the sudo hdl language that the course uses. This is analogous to an actual Hardware Description Language but no where near as feature rich. It's purely declarative which means that it's extremely easy to learn in an hour but this comes at the cost of there being really no logic being performed in whatsoever. It doesn't matter what order you put your lines in and pretty much everything has to be hardcoded meaning there are no loops, if statements, or anything else you'd come to expect from any sort of programming background. It feels like trying to program a water fall, or a big pit of marbles, something fluid adjacent in the way it moves.

the project itself is using this language to implement 16 extremely basic logic gates. The HDL implementation can be found in the code section of this repository. Visual representations are below.

### Not
![](https://user-images.githubusercontent.com/54682392/144594004-01fdf189-e5a1-4774-8ae6-728f6ee90b7d.png)

### And
![](https://user-images.githubusercontent.com/54682392/144594039-19650d3b-eea9-449a-b438-a4b0e8ab8134.png)

### Or
![](https://user-images.githubusercontent.com/54682392/144594063-704abae2-e4f1-4026-a920-a8e0db2aeea4.png)

### Xor
![](https://user-images.githubusercontent.com/54682392/144594099-a4e047cc-4535-4319-b680-7b8a09bca1d9.png)

### Mux
![](https://user-images.githubusercontent.com/54682392/145063552-d0bc154d-93c1-41e7-a379-6922c39288ef.png)

### DMux
![](https://user-images.githubusercontent.com/54682392/145065463-6c4a7f82-4061-4a29-b17e-4491ad63492d.png)

### Not16
![](https://user-images.githubusercontent.com/54682392/145065557-1cafddf7-8b6b-4af0-8e24-09c8d199b580.png)

### And16
![](https://user-images.githubusercontent.com/54682392/144594227-7a03e78d-032e-4c5d-a9a0-5cbd2e0d6416.png)

### OR16
![](https://user-images.githubusercontent.com/54682392/145065617-99fa2644-9b63-47e5-a859-bf55b1792920.png)

### Mux16
![](https://user-images.githubusercontent.com/54682392/145066163-f55c338e-d9bb-4121-a3d7-f35ba697810e.png)
_Alright by this point I think I was just being dumb because I was kind of burnt out pretty sure I could have just used 16 Mux gates but maybe there's something past joey knew that I don't care enough to figure out right now but I'm pretty sure this is just me being a bad person_

### Or8Way
![](https://user-images.githubusercontent.com/54682392/145066457-19759547-9fff-42f7-ba30-360a60a9196f.png)

### Mux4Way16
![](https://user-images.githubusercontent.com/54682392/145068764-49331291-bc1a-41f8-b1aa-a5fc4fe1e5c1.png)

### Mux8Way16
![](https://user-images.githubusercontent.com/54682392/145068841-d1dbe477-ad81-4f7d-aa87-9a3314157fc1.png)

### DMux4Way
![](https://user-images.githubusercontent.com/54682392/145070477-9d800c64-f30b-421f-909b-279a307a43b3.png)

### DMux8Way
![](https://user-images.githubusercontent.com/54682392/145070565-857e037c-cf54-44b2-9511-34c7fc82a180.png)



Above you can see that And16 does not have a visual representation. This is because And16 is literally just 16 And gates and well, the game I was using to draw up the first five gates only had those 5 as options so the rest of the visual representations are in my notebook and taking pictures of them to then upload here and document sounds like a whole lot of effort for a whole lot of not very much and so I won't.

# _**Also I would like to make explicitly clear once again that this hdl language is barely analogous to a real hdl language and as such does not include functionality like loops. Any one who has ever programmed will look at the above image and be horrified but that is absolutely the best this language can do here. This is not my fault.**_