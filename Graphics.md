TODO:: WRITE MORE ABT VRAM, HOW THE GRAPHICS IS ACCESS, PPU, HOW THINGS ARE RENDERED, META SPRITES EG.

# The Rendering Process

**Pixel processing unit (PPU)**
* The Gameboy possess a PPU, it is like a very primitive GPU, help makes graphics.
* Has 12 registers used for graphics, registers at $FF40 - $FF4B.
* PPU is connected to VRAM and OAM RAM.

<br>

**How it's drawn**
* Draw the screen each line from left to right. The lines are then drawn line by line from top to bottom.

<br>

**What happens when a line is being drawn**
* When a line is being drawn, it is in the pixel transfer mode of PPU, it usually takes 43 clocks per line. And this is done for 144 lines. (resolution of Gameboy is 160p x 144p)
* But before the 43 clocks for the Pixel transfer, there is an additional 20 clocks for OAM search and after the 43 clocks for the pixel transfer, there are another 51 clocks for the H-Blank.
* So in total when a line is being drawn it looks like this: 20 clocks of OAM search -> 43 clocks of Pixel transfer -> 51 clocks for H-blank

<br>

**OAM search**
* 20 cycles at the start of each line.
* PPU needs to decide which sprites are visible in the line it is drawing.
* Need to find the lines that are visible.
* Do not do 16-bit calculation of data from $FE00 to $FEFF (the OAM RAM location), it will destroy OAM RAM.

<br>

**H-blank (Horizontal blanking)**
* H-blank is the little time period after a line on the screen is finish being drawn horizontally.
* Thus, it is the time period from a line on the screen finish being drawn to the start of the next line being drawn.
* It takes about 51 clocks
* In H-blank mode, the PPU is idling, does not do anything.

<br>

**V-blank (vertical blanking)**
* The screen waits for a little till the next frame goes back to the top of the screen and draw line by line downwards, the time interval is vertical blanking, V-blank.
* PPU also does not do anything here.
* About 1140 clocks.

<br>

**Accessing VRAM and OAM**
* CPU must make sure PPU is in the right mode, or else it will not be able to access (read and write) VRAM or OAM RAM.
* During pixel transfer cannot access VRAM, but VBLANK, HBLANK and OAM search can access.
* To access OAM RAM, can only do it during HBLANK and VBLANK.
* If you want to do anything related to graphics, moving background map, moving camera, update OAM data, updating sprite screen pos eg., best to do it during VBlank since you'll have the most uninterrupted time.

<br>

**Rendering Layers**
* There are 3 rendering layers, the window layer, background layer and sprite layer.
* Window layer: The position of the window is fixed regardless of where you move your screen viewport. This is perfect for UI. You can set the window position.
* Background layer: 32 tiles x 32 tiles map. That's 256 pixels x 256 pixels. Since the viewport is only 160 pixels x 144 pixels, we can easily move the viewport around to see the other parts of the map by changing some registers. ScrollX ($FF43) and scrollY ($FF42) register. 
* Sprite layer: We want to put our sprites here. Sprites can be position freely.

<br>

**More info and references on rendering and graphics**
* More info: https://www.youtube.com/watch?v=HyzD8pNlpwI&t=2621s&ab_channel=media.ccc.de
* https://gbdev.io/pandocs/Rendering.html





**Screen Position**
* 

//they have attributes, the OAM has those attributes
//the very left of the screen, x pos 0x08, position y is 0x10 (16), cause there needs to be a way to scroll them in
//priority 1, can draw in front of the background color 0, those
//sprite will draw on top of another sprite if it has a smaller x pos
//sprite and sprite priority is fixed, if sprite both same x pos, the one in lower number win, array in memory, the one that is earlier draws over the one that comes later
//

# How data is stored in VRAM

8kb of VRAM

# Sprites


