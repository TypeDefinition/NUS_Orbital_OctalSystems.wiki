TODO:: WRITE MORE ABT VRAM, HOW THE GRAPHICS IS ACCESS, PPU, HOW THINGS ARE RENDERED, META SPRITES EG.

# The Rendering Process

**Pixel processing unit (PPU)**
* The Gameboy possess a PPU, it is like a very primitive GPU, help makes graphics.
* Has 12 registers used for graphics, registers at $FF40 - $FF4B.
* 
* More info: https://www.youtube.com/watch?v=HyzD8pNlpwI&t=2621s&ab_channel=media.ccc.de



* Layers

//talk about viewport, how it's moving through the 32x32 map
//the top of screens
//window layout, background layer, sprite layout (can position them freely, also called as OBJ)
//they have attributes, the OAM has those attributes
//the very left of the screen, x pos 0x08, position y is 0x10 (16), cause there needs to be a way to scroll them in
vblank, Hblank
//priority 1, can draw in front of the background color 0, those
//sprite will draw on top of another sprite if it has a smaller x pos
//sprite and sprite priority is fixed, if sprite both same x pos, the one in lower number win, array in memory, the one that is earlier draws over the one that comes later
//

# How data is stored in VRAM

8kb of VRAM

# Sprites
