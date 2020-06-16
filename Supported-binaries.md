Reko was designed to be independent of any specific [[processor architecture]], operating system, or executable file format. The tables below show what Reko supports as of version 0.9.1.0:

| Architecture             | Maturity                 | Comment
|--------------------------|--------------------------|--------
| Alpha AXP                | &#x25FC;&#x25FB;&#x25FB; |
| ARM                      |                          | For all ARM instruction sets, the base instruction coverage is good, while SIMD instructions need more love
| - A32                    | &#x25FC;&#x25FC;&#x25FB; | 
| - T32                    | &#x25FC;&#x25FC;&#x25FB; | 
| - AArch64                | &#x25FC;&#x25FC;&#x25FB; | 
| AVR                      | &#x25FC;&#x25FB;&#x25FB; |
| BlackFin                 | &#x25FB;&#x25FB;&#x25FB; | 
| Cray Y-MP                | &#x25FB;&#x25FB;&#x25FB; | 
| Intel 8051               | &#x25FC;&#x25FB;&#x25FB; | 
| LatticeMico              | &#x25FC;&#x25FB;&#x25FB; |
| M6809                    | &#x25FC;&#x25FB;&#x25FB; |
| M6812                    | &#x25FC;&#x25FC;&#x25FB; |
| M68k                     | &#x25FC;&#x25FC;&#x25FC; |
| MicroBlaze               | &#x25FC;&#x25FB;&#x25FB; |
| Mips                     | &#x25FC;&#x25FC;&#x25FB; |
| - NanoMips               | &#x25FC;&#x25FB;&#x25FB; |
| Mos6502                  | &#x25FC;&#x25FC;&#x25FB; |
| WDC65816                 | &#x25FB;&#x25FB;&#x25FB; |
| MSP430                   | &#x25FC;&#x25FB;&#x25FB; |
| OpenRISC                 | &#x25FC;&#x25FC;&#x25FB; |
| PA-RISC                  | &#x25FC;&#x25FB;&#x25FB; |
| Pdp11                    | &#x25FC;&#x25FC;&#x25FB; |
| PIC-16                   | &#x25FC;&#x25FC;&#x25FB; |
| PIC-18                   | &#x25FC;&#x25FC;&#x25FB; |
| PowerPC                  | &#x25FC;&#x25FC;&#x25FB; |
| RiscV                    | &#x25FC;&#x25FB;&#x25FB; |
| RL78                     | &#x25FC;&#x25FB;&#x25FB; |
| Sparc                    | &#x25FC;&#x25FB;&#x25FB; |
| SuperH                   | &#x25FC;&#x25FB;&#x25FB; |
| Tlcs 90/900              | &#x25FC;&#x25FB;&#x25FB; |
| TMS 7000                 | &#x25FC;&#x25FB;&#x25FB; |
| VAX                      | &#x25FC;&#x25FB;&#x25FB; | Many CISC instructions not implemented
| WE32100                  | &#x25FC;&#x25FB;&#x25FB; |
| x86                      |                          |
| - 16-bit real mode       | &#x25FC;&#x25FC;&#x25FC; | The first architecture targeted by Reko
| - 16-bit protected mode  | &#x25FC;&#x25FC;&#x25FC; | 16-bit Windows and OS/2 < 2.0
| - 32-bit protected mode  | &#x25FC;&#x25FC;&#x25FC; | Support for some advanced extensions may be missing
| - 64-bit protected mode  | &#x25FC;&#x25FC;&#x25FC; | 
| Xtensa                   | &#x25FC;&#x25FB;&#x25FB; |
| Z80                      | &#x25FC;&#x25FC;&#x25FB; |
| zSeries                  | &#x25FC;&#x25FB;&#x25FB; | 64-bit only; ask for support for 32-bit s360,s370

| File format             | Maturity                 | Comment
|-------------------------|--------------------------|--------
| MZ executable           |                          |
| - MS-DOS                | &#x25FC;&#x25FC;&#x25FC; | Some common packers supported
| - NE                    | &#x25FC;&#x25FC;&#x25FC; |
| - PE                    | &#x25FC;&#x25FC;&#x25FC; | 
| ELF executable          | &#x25FC;&#x25FC;&#x25FC; |
| MacOS BinHex            | &#x25FC;&#x25FB;&#x25FB; |
| a.out executable        | &#x25FC;&#x25FB;&#x25FB; |
| COFF executable         | &#x25FC;&#x25FB;&#x25FB; |
| Mach-O                  | &#x25FC;&#x25FB;&#x25FB; |
| AmigaOS Hunk image      | &#x25FC;&#x25FC;&#x25FB; |
| C64 disk image loader   | &#x25FC;&#x25FC;&#x25FB; |
| Sega Genesis ROM        | &#x25FC;&#x25FC;&#x25FB; |
| Neo Geo Pocket ROM      | &#x25FC;&#x25FC;&#x25FB; |
| Sega Dreamcast loader   | &#x25FC;&#x25FB;&#x25FB; |
| Atari TOS .PRG file     | &#x25FC;&#x25FB;&#x25FB; |
| SNES ROM loader         | &#x25FC;&#x25FB;&#x25FB; | Help wanted!
| TRS-80 disk image loader| &#x25FC;&#x25FB;&#x25FB; |
| VAX/VMS executable      | &#x25FC;&#x25FB;&#x25FB; |
| RT-11 SAV file          | &#x25FC;&#x25FC;&#x25FB; |
| RT-11 LDA file          | &#x25FC;&#x25FC;&#x25FB; |
| LLVM IR file            | &#x25FC;&#x25FC;&#x25FB; |
| HP SOM                  | &#x25FC;&#x25FB;&#x25FB; |
| Nintendo Gamecube/Wii DOL | &#x25FC;&#x25FC;&#x25FB; |
| Xbox 360 XEX | &#x25FC;&#x25FB;&#x25FB; |
