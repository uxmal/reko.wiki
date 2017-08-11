Reko was designed to be independent of any specific [[processor architecture]], operating system, or executable file format. The tables below show what Reko supports as of version 0.7.1.0:

| Architecture             | Maturity  | Comment
|--------------------------|-----------|--------
| ARM                      |           |
| - 32-bit                 | **        | Uncommon instructions are not implemented yet
| - Thumb                  | **        | wide <-> thumb transitions not supported yet
| - 64-bit                 | *         | 
| AVR                      | *         |
| M68k                     | ***       |
| Mips                     | **        |
| Mos6502                  | **        |
| Pdp11                    | **        |
| PowerPC                  | **        |
| RiscV                    | *         |
| Sparc                    | *         |
| SuperH                   | *         |
| Tlcs 90/900              | *         |
| VAX                      | *         | Many CISC instructions not implemented
| x86 
| - 16-bit real mode       | ***       | The first architecture targeted by Reko
| - 16-bit protected mode  | ***       | 16-bit Windows and OS/2 < 2.0
| - 32-bit protected mode  | ***       | Support for some advanced extensions may be missing
| - 64-bit protected mode  | ***       | Support for VEX is not implemented yet
| Xtensa                   | *         |
| Z80                      | **        |

| File format             | Maturity   | Comment
|-------------------------|------------|--------
| MZ executable           |
| - MS-DOS                | ***        | Some common packers supported
| - NE                    | ***        |
| - PE                    | ***        | 
| ELF exectuable          | ***        |
| MacOS BinHex            | *          |
| a.out executable        | *          |
| COFF executable         | *          |
| Mach-O                  | *          |
| AmigaOS Hunk image      | **         |
| C64 disk image loader   | **         |
| Sega Genesis ROM        | **	       |
| Neo Geo Pocket ROM      | **	       |
| Sega Dreamcast loader   | *	       |
| Atari TOS .PRG file     | *	       |
| TRS-80 disk image loader| *	       |
| VAX/VMS executable      | *	       |
| RT-11 SAV file          | **	       |
| RT-11 LDA file          | **	       |
| LLVM IR file            | **	       |
