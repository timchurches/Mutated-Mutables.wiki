* Removing the TWNQ oscillator (actually noise) model saves about 1k in the compiled code - might be enough.
* Implement preset settings save in 10 slots of 100 bytes each (96 bytes settings, two bytes checksum, two bytes whatever).
* Always boots to preset 1?
* New menu setting to select preset.
  * SAVE saves to current preset.
  * Menu setting to allow copy of current preset to a new slot.
    * Use the arm to specify destination of copy, then long-click to copy trick.
* There are 25 bytes in the 96 byte setting block left in version 3
  * Use 16 bytes of these for a pitch setting for each step. Just capture pitch value from the V/oct input as per the FS&H facility.
  * Use remaining bytes to specify:
    * Enable preset-sequence mode
    * Clock divider for preset sequencer
    * Number of repeats for current preset
    * Identity of next preset to chain to, or choose random preset.
      * Possibly random or sequential branching - like the Nodal sequencer.
