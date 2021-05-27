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
     ; Update sprite data to shadowOAM
halt ; save power, wait for vBlank interrupt

jr MainGameLoop ; repeat loop
```

</a>

<br> 

<a name = "VBlankInterrupt">

### **<u> SECTION "VBlank Handler", ROM0 </u>**
* 


</a>