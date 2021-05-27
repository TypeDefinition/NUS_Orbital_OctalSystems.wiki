# oam.asm

oam.asm contains all codes, variables and logic related to transferring data to the OAM (sprite attribute table).

**Sections in oam.asm:**
* [Shadow OAM Vars, WRAM0](#ShadowOAMVar)
* [OAM DMA Routine, ROM0](#OAMDMARoutine)
* Clear OAM, ROM0
* OAM DMA, HRAM

<br>
<a name = "ShadowOAMVar">

### **<u>SECTION "Shadow OAM Vars", WRAM0</u>**
* Contains the declaration of the shadow OAM. 
* "Shadow X" means "a copy of X in RAM that has to be copied to the real thing"
* Located at WRAM (work RAM), as we want to be able to read and write to this location.
* We need to make a shadow OAM as we can only update the actual OAM data during VBlank. Thus, during the normal runtime of our program in RAM, we will update the sprite attribute variables through the shadow OAM instead. It is only during VBlank, will we copy over the data from shadow OAM to the actual OAM through the DMA process.
* Thus, at this location, we will reserve 160 bytes for the shadow OAM data.
* Also note, we need to ensure the starting memory address of the shadow OAM is 256 aligned. Thus, it needs to be located at $c100, $C200 or $C000 eg.
* Variables:
  * wShadowOAM (reserve 160 bytes at this location)

```
wShadowOAM::
    ds 4 * 40 ; This is the buffer we'll write sprite data to, reserve 160 bytes for it
.end
```
</a>

<br>
<a name = "OAMDMARoutine">

### **<u>SECTION "OAM DMA Routine", ROM0</u>**

</a>