# Specs
| Info  |  |
| ------------- | ------------- |
| CPU  | 4mHz  |
| RAM  | 8kb  |
| VRAM | 8kb  |
| Screen Resolution | 160 pixels x 144 pixels  |
| Screen buffer (background) | 256 pixels x 256 pixels (32 x 32 tiles) |
| Tile size | 8 pixels x 8 pixels|
| Sprite size | 8 pixels x 8 pixels or 8 pixels x 16 pixels |
| Max Tile Patterns  | 256 tiles |
| Max Sprite Patterns  | 256 tiles |
| Max Sprites on screen | 40 (max 10 in 1 line) |
| Total Colors | 4 |

_Please note, that the term tiles and sprites are a little different. We'll go into that later._


# Gameboy Memory Layout

| Memory address| Name | Description | Physical location |
| ------------- | ---- | ----------- | ----------------- |
| $0000 - $00FF | Bootstrap ROM | This is part of the 16kb ROM BANK 0, space is reserved for the Boot ROM. | CPU of Gameboy |
| $0100 - $3FFF | ROM Bank 0 (ROM0) | 16kb ROM BANK 0. Read-only. Our codes generally go here. | Cartridge |
| $4000 - $7FFF | ROM Bank 1 - n (ROMX) | 16kb ROM BANKX. Read-only. Our codes generally go here. | Cartridge |
| $8000 - $9FFF | Video RAM (VRAM) | 8kb of VRAM | Built into Gameboy |
| $A000 - $BFFF | External RAM (SRAM) | 8kb of external RAM. Used for save and loading. | Cartridge |
| $C000 - $DFFF | Work RAM (WRAM) | 8kb, able to read and write into it. | Built into Gameboy |
| $E000 - $FDFF | Echo Work RAM | 8kb, just a mirror of WRAM, use unknown. | Built into Gameboy |
| $FE00 - $FE9F | Sprite attribute table (OAM RAM) | 160b, stores sprites data such as rendering pos, flags eg. | Gameboy? |
| $FF00 - $FF7F | I/O Ports | ----- | Gameboy? |
| $FF80 - $FFFE | High RAM (HRAM) | Smaller than WRAM, but faster. Can be written and read. | Gameboy? |
| $FFFF | Interrupt register | Just takes note on whether to enable interrupts or not. | Gameboy? |

**Boot rom:**
<br> 256B of instructions built into the CPU of the Game Boy. Used to initialise the console and compare the Nintendo logo in the Boot ROM to the Nintendo logo in the cartridge for copyright and legal reasons. During boot-up, this area is reserved for the Boot ROM located in the Game Boy's CPU. After boot-up, the normal memory in ROM is then loaded in. [More info](https://gbdev.gg8.se/wiki/articles/Gameboy_Bootstrap_ROM)

**ROM Bank 0 (ROM0):**
<br> 16KB of memory located on the cartridge. This is where the header and game code goes. However, since memory addresses $0000 - $00FF are reserved for the Boot ROM, we cannot use those. So we actually only have 16KB - 256B worth of usable memory. ROM0 is always accessible

**ROM Bank 1 - n (ROMX):**
<br> ROMX is where the banks are. 16KB of memory located on the cartridge. This is where the game code goes. Larger games may be greater than 32KB, but the 8-bit CPU can only address up to 64KB of memory. To get around this, it is possible to map this 32KB of the memory address to different sections of the cartridge’s memory. For example, if we have a larger game that takes up 128KB, we cannot access all 128KB at the same time, but we can access 16KB - 256B in ROM0, and another swappable 16KB in ROMX. To switch banks, we init the bank value to [$2000]. 
`ld [$2000], 1 ; go to bank 1`

**Echo Work RAM:**
<br> A copy of the Work RAM. Any data in the Work RAM will be copied into this area and vice versa. Its purpose is unknown. Game programmers should NOT use these memory addresses.

**References for the memory layout:**
* https://gbdev.gg8.se/wiki/articles/Memory_Map
* http://hisimon.dk/misc/pandocs/
