# Soft Touch IO Board
### Not Verified, all this can change

> [!NOTE]
> This board hasn't been built and tested as it is, but the same power protection and soft touch bypass circuit is in use in pedals I sell, so it should work.

> [!IMPORTANT]
> The footswitch does nothing until the ATtiny412 is programmed. Flash it with the [Sheepylove MCU code](https://github.com/szukalski/sheepylove-mcu) (the `ATtiny412` folder) over the UPDI pads.

A 125B jack-end board: DC jack with power protection, input and output jacks, and relay soft-touch bypass run by an ATtiny412 (needs the Sheepylove MCU firmware).

**Schematic, PCB, BOM, and build notes are on the wiki: [Soft Touch IO Board](https://github.com/drlholloway/guitar-effects-layouts/wiki/Soft-Touch-IO-Board)**

![PCB Front](soft-touch-io-board-pcb-front.png)

## Files

| File | Description |
|------|-------------|
| [GERBER-Soft-Touch-IO-Board-r2026-12-04.zip](GERBER-Soft-Touch-IO-Board-r2026-12-04.zip) | PCB gerbers |
| [BOM-Soft-Touch-IO-Board.csv](BOM-Soft-Touch-IO-Board.csv) | Assembly BOM for the SMD parts (LCSC part numbers) |
| [CPL-Soft-Touch-IO-Board.csv](CPL-Soft-Touch-IO-Board.csv) | Assembly placement file for the SMD parts |
| [soft-touch-io-board-schematic.svg](soft-touch-io-board-schematic.svg) | Schematic |
| [soft-touch-io-board-pcb-front.png](soft-touch-io-board-pcb-front.png) | PCB front |
| [soft-touch-io-board-pcb-back.png](soft-touch-io-board-pcb-back.png) | PCB back |
