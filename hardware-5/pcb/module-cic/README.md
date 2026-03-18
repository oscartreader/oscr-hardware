# CIC Module
A working CIC module is required if you want to dump [SA1 SNES games](https://en.wikipedia.org/wiki/List_of_Super_NES_enhancement_chips#List_of_Super_NES_games_with_enhancement_chips).

## Third-Party Microcontroller (PIC)
The `module-cic` files are for using either the PIC12F629 DIP or SMD (flashed with `snescic-lock-resync.hex`) or PIC16F630 DIP (flashed with `supercic-lock_p16f630.hex`) microcontrollers. They are region-free so they can dump SA1 cartridges from any country. This is the recommended option.

### Hex Files
- [snescic-lock-resync.hex](https://github.com/mrehkopf/sd2snes/tree/develop/cic)
- [supercic-lock_p16f630.hex](https://sd2snes.de/blog/cool-stuff/supercic)

### More Info
- [Flashing the snesCIC](https://github.com/sanni/cartreader/wiki/Flashing-the-snesCIC)

## OEM ICs

The `module-cic_oem` files are for using the original CIC chip either out of a cartridge(D411) or out of a SNES console(F411). They will be region locked and you can only dump SA1 games from the region of the CIC chip. Furthermore it has not been tested if this works at all, so right now it's just an unproven idea to save people the trouble of programming a PIC microcontroller.

> [!IMPORTANT]
> The OEM CIC module is completely untested, so the PCB files might contain errors or not work at all.
