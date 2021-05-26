### Coding

<u> IDE </u>
*  Download visual studio code
*  Download the RGBDS Z80 language extension

<br>

<u> Compiler/assembler </u>
* Download [RGBDS](https://rgbds.gbdev.io/docs/)
* Helps to compile the codes and build a .gb file to run the game
* Can also help convert .png files or tile map data to its proper format so it can be used in the code
* [How to setup](https://rgbds.gbdev.io/install/windows)

<br>

<u> How to compile code: </u>
* Head to this [link](https://www.google.com/url?q=https://eldred.fr/gb-asm-tutorial/hello-world.html&sa=D&source=editors&ust=1622029597573000&usg=AOvVaw248sVkBjq0AfuFN16nM8xq) and copy the hello world code from here
* In your code file directory, open up command prompt and run the commands to build the .gb file
```
rgbasm -o main.o helloWorld.asm ; this makes an obj file
rgblink -o helloWorld.gb main.o ; links all the obj files into a .gb file
rgbfix -v -p 0 helloWorld.gb ; fix up the .gb file
```

<br>

<u> Emulators and debugging </u>
* Download [BGB](https://bgb.bircd.org/), it is a really good emulator that is great for debugging graphics and what's going on with the gameboy's VRAM (Video memory)
* Download [Emulicious](https://emulicious.net/), it's great for debugging codes it'll show the codes as it is instead of hexadecimal

<br>

<u> Art </u>
* Has to be 8x8 pixels
* Can just use normal programs like photoshop or GIMP to draw the art, RGBDS has a command to help you convert it into the proper format
* For map designing and level editing, can use [Tiled](https://www.mapeditor.org/), again RGBDS has a command to help convert it into the proper format
