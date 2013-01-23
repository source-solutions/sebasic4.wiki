SE BASIC IV is the firmware for the Chloe 280SE (formerly known as the ZX Spectrum SE). It consists of two 16K ROM files. ROM-0 provides an 80x24 character display using the 280SE’s paged hi-res video mode. ROM-1 is a standalone ROM supporting the normal 32x24 character display and can be used with ZX Spectrum emulators or real machines as a replacement ROM or Interface 2 cartridge. For instructions on how to use alternate ROMs or Interface 2 cartridges, refer to your emulator documentation.

ROM-1 does not work with the Editor, Syntax, or OS ROMs used by 128K ZX Spectrums. In a 32K-ROM computer you should put the original Sinclair ROM in the other 16K. In a 64K-ROM computer you should use the +2B ROM set (available in the World of Spectrum archive) and replace the OpenSE BASIC ROM with SE BASIC IV ROM-1. This will ensure you are able to run the widest range of software.

On a 32K ROM computer:  
OUT 32765, 0  = select ROM 0  
OUT 32765, 16 = select ROM 1  
Depending on the ROM used as ROM-0, the MODE 1 command may enable you to switch to ROM-0.

On a 64K ROM computer:  
OUT 8189, 0: OUT 32765, 0  = select ROM 0  
OUT 8189, 0: OUT 32765, 16 = select ROM 1  
OUT 8189, 4: OUT 32765, 0  = select ROM 2  
OUT 8189, 4: OUT 32765, 16 = select ROM 3

**NOTE**: The computer may crash part way through changing ROMs if either OUT instructions causes a ROM other than a version of BASIC to be paged in. When SE BASIC IV is used on a 128K machine it is effectively in ‘USR 0’ mode.