//TODO:: talk about interrupts, initialisation, main and rst here?
# initialisation.asm

initialisation.asm will initialise everything needed before the main game loop, such as setting the address of the stack pointer register, copying the DMA function from RAM to HRAM, copying tile and sprite data to VRAM, setting up interrupts and the necessary flags for the game.

**Sections in initialisation.asm:**
* [Initialisation, ROM0](#Initialisation)

<br>

<a name = "Initialisation">

### **<u> SECTION "Initialisation", ROM0 </u>**
* Contains the codes and logic needed to initialise the game.
* Located in ROM0.
* Functions:
  * [Initialise](#InitialiseFunc)

<br> 

<a name = "InitialiseFunc"> **Initialise Function:** </a>
* Called at the start of the program by the instruction at $0100. ($0100 is the entry point for the codes on the Gameboy.)
* Anything that needs to be initialised pre-game loop should be done here
```
; ---Initialise Logic---
Initialise:
    ld sp, $E000 ; initialise stack pointer to the end of WRAM 
         ; copy DMA handling routine from RAM to HRAM
         ; wait for VBLANK to shut off LCD and update VRAM
         ; copy tiles and map data needed to VRAM
         ; Initialise data for entities like player eg.
         ; set more flags in the registers for interrupts and visuals
         ; turn back the screen
      ei ; enable interupts

    jp MainGameLoop ; go to main game loop
```
<br> 
</a>

# update_loop.asm

update_loop.asm contains the logic for the [main game loop](#MainGame) and the logic to [handle Vblank interrupt](#VBlankInterrupt). Both the logic for the main game loop and Vblank interrupt is placed in ROM0.

**Sections in game_loop.asm:**
* [Update Loop, ROM0](#UpdateLoop)
* [VBlank Handler, ROM0](#VBlankInterrupt)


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
* Huge warning: Updating the registers for screen scrolling has to be here, or else it might cause screen tearing.

<br>

```
; ---VBlankHandler Logic---
VBlankHandler:
         ; Clean data in OAM
         ; Update latest sprite data from shadowOAM in RAM to OAM
         ; Update screen scrolling.

    reti ; return to the next instruction before the interrupt is called
```

</a>