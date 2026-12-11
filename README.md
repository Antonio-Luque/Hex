# Hex 2

![Loading screen](hex-load.png)
![In-game screenshot](hex-ingame.png)

[Hex](https://en.wikipedia.org/wiki/Hex_(board_game)) board game for the ZX Spectrum 16K/48K, written in Z80 assembly.

Inspired by Greg Surma's [article](https://gsurma.medium.com/hex-creating-intelligent-opponents-with-minimax-driven-ai-part-1-%CE%B1-%CE%B2-pruning-cc1df850e5bd) and based on Jack van Rijswijck's [thesis](https://webdocs.cs.ualberta.ca/~hayward/theses/jackmsc.pdf), this is my (real) first ZX Spectrum assembly project.

## Play it

Download the [tape file](https://github.com/Antonio-Luque/Hex/raw/master/TapeFiles/Hex2.tap) and open it in any ZX Spectrum emulator (Fuse, ZEsarUX, Spectaculator...). On a real machine or an emulator without auto-load, type `LOAD ""` and press ENTER.

## How to play

- The board has 7×7 hexagons. **CYAN** must connect the top and bottom borders, **RED** must connect the left and right borders. Draws are impossible in Hex: someone always wins.
- CYAN always moves first. You and Speccy swap colours after every match.
- Type your move as a column letter (`a`-`g`) followed by a row number (`1`-`7`), then press ENTER. Key `0` deletes.
- Every match you win lights a mark, every match you lose turns one off. Light three marks to level up.
- There are four levels, and Speccy thinks one move deeper on each one. After passing level 4 you can choose the level to restart from.

Main menu keys: `S` start a new game, `H` how to play, `C` credits.

## How it works

- **BRAINIAC**: alpha-beta search that chooses Speccy's moves.
- **PATHFINDER**: breadth-first search used to calculate the two-distance heuristic described in van Rijswijck's thesis. Each board is evaluated from both sides with the potential and attack mobility of each player.
- A small opening book provides Speccy's first move as CYAN.

## Building

The project is developed with [SpectNet IDE](https://dotneteer.github.io/spectnetide/) (Visual Studio extension): open `Hex.sln` and compile `Z80CodeFiles/Hex2.z80asm`, which includes the rest of the source files.

You can also use another assembler by importing the [source code](https://github.com/Antonio-Luque/Hex/tree/master/Z80CodeFiles) with only a few changes.

Memory map:

| Address | Contents |
|---|---|
| `$6000` (24576) | Code and data (about 7.3 KB) |
| `$7D00`-`$7FFF` | Cyan positions, red positions and candidates (256-byte aligned areas) |
| below `$6000` | Stack |

## Credits and acknowledgements

- Einar Saukas and his amazing [BRAINIAC](https://spectrumcomputing.co.uk/entry/31171/ZX-Spectrum/BRAINIAC) and [PATHFINDER](https://spectrumcomputing.co.uk/entry/28178/ZX-Spectrum/PATHFINDER) adaptations, loading screen and King+ font.
- Shiru and his [BeepFX](https://shiru.untergrund.net/software.shtml) sound effects tool.
- ChibiAkumas [lessons](https://www.chibiakumas.com/z80/simplesamples.php#LessonS2).
- Santiago Romero [assembler course](https://wiki.speccy.org/cursos/ensamblador/indice).
- The [Spectrum Computing forums](https://spectrumcomputing.co.uk/forums/) community, for their help and code contributions.
- Special thanks to my wife Sonia.

## License

The source code written by Antonio Luque is released under the [MIT license](LICENSE).

`Sound.z80asm` is based on the sound effects player generated with [BeepFX](https://shiru.untergrund.net/software.shtml) by Shiru, released under the [WTFPL v2](http://www.wtfpl.net/) license, and adapted for Hex by Antonio Luque.

### Third-party material

The following material is not covered by the MIT license. Its copyright remains with its owners:

- `Brainiac.z80asm`: [BRAINIAC](https://spectrumcomputing.co.uk/entry/31171/ZX-Spectrum/BRAINIAC) by Einar Saukas, adapted for Hex by Einar Saukas. © Einar Saukas, used in Hex with his permission.
- `PathFinder.z80asm`: based on [PATHFINDER](https://spectrumcomputing.co.uk/entry/28178/ZX-Spectrum/PATHFINDER) by Einar Saukas, adapted for Hex by Antonio Luque with the help of Einar Saukas. © Einar Saukas and Antonio Luque, used in Hex with Einar Saukas' permission.
- `Timer.z80asm`: based on the disassembly of "Chess", © 1982 Psion.
- `Input_Move` routine (`Input.z80asm`) and `Print_String` routine (`Print.z80asm`): based on examples from Santiago Romero's [assembler course](https://wiki.speccy.org/cursos/ensamblador/indice), licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- Loading screen (`TapeFiles/hex2$.tap` and its screenshot `hex-load.png`): © Einar Saukas, used in Hex with his permission.
- King+ font (`Z80CodeFiles/King+.bin`): designed by Einar Saukas for Hex, based on the "King" font from the [ZX-ALFA](https://spectrumcomputing.co.uk/entry/25245/ZX-Spectrum/ZX-ALFA) collection. Used in Hex with his permission.
- `Rom/ZxSpectrum48.rom`: ZX Spectrum 48K ROM, © 1982 Sinclair Research Ltd, now owned by Amstrad. It is included unmodified for use with the emulator of the development environment. Amstrad have kindly given their permission for the redistribution of their copyrighted material but retain that copyright.
