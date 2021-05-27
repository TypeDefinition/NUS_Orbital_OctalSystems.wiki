//TODO:: talk about interrupts, initialisation, main and rst here?

# game_loop.asm

game_loop.asm contains the logic for the [main game loop](#MainGame) and the logic to [handle Vblank interrupt](#VBlankInterrupt). Both the logic for the main game loop and Vblank interrupt is placed in ROM0.

<br>

<a name = "MainGame">

### **<u> SECTION "Main Game Loop", ROM0 </u>**
* Contains the logic for the main game loop.
* Located in ROM0.
* Functions:
  * [MainGameLoop](#MainGameLoopFunc)

<br> 

<a name = "MainGameLoopFunc"> **MainGameLoop Function:** </a>
* It is called after intialisation.
* Currently handles the main game logic and calls the correct functions in this loop, such as calling functions to Update Player or inputs.

```
; ---MainGameLoop Logic---
MainGameLoop:
         ; Handle inputs 
         ; Game logic
         ; Clean shadowOAM data
         ; Update latest sprite data to shadowOAM
    halt ; save power, wait for vBlank interrupt

    jr MainGameLoop ; repeat loop
```

</a>

<br> 

<a name = "VBlankInterrupt">

### **<u> SECTION "VBlank Handler", ROM0 </u>**
* Contains the logic for handling things during VBlank.
* VBlank handler should do logic that can only be done during VBlank, such as accessing OAM and VRAM.
* Anything related to VRAM such as rendering, graphics should be here.
* Located in ROM0.
* Functions:
  * [VBlankHandler](#VblankHandlerFunc)

<a name = "VblankHandlerFunc"> **VBlankHandler Function:** </a>
* It is called whenever there's a Vblank interrupt.
* Handles and update OAM, along with anything related to VRAM's registers such as graphics, rendering, screen eg.

<br>

```
; ---VBlankHandler Logic---
VBlankHandler:
         ; Clean data in OAM
         ; Update latest sprite data from shadowOAM in RAM to OAM
         ; Update screen scrolling

    reti ; return to the next instruction before the interrupt is called
```

</a>