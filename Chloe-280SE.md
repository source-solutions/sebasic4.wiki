The Chloe 280SE is a personal color computer implemented as an FPGA core for a board derived from the ZX-Uno. The original prototype was created in 2000 with the assistance of Jarek Adamski, based on a Timex TC2048. It has the following features (subject to change):

* CPU: Z80 @ 28MHz
* Interrupt: 60Hz (programmable)
* ROM: 40K (BASIC and OS)
* RAM: 512K
  * 128K pageable in 16K chunks at the top of RAM.
  * Two exclusive banks of 64K, pageable in 8K chunks across the address space. 
* BASIC: SE Basic IV 4.2  Cordelia (23K, Microsoft BASIC compatible, extensible)
* OS: UnoDOS 3 (ROM-based, FAT32 compatible, API compatible with esxDOS 0.8.5)
* Video:
  * NTSC / 60FPS.
  * 32K VRAM (mirrors main RAM).
  * User programmable raster interrupt.
  * 256 colors (G3R3B2).
* Software Video Modes:
  * 240 x 192  with 16 colors (palette of 256),  8 x 1 attributes, 40 column x 24 row text
  * 480 x 192 with 2 colors (palette of 256), 80 column x 24 row text
* Physical Video Modes:
  * Legacy:
    * 256 x 192, 8 x 8 attributes, 16 / 64 colors (palette of 256)
    * 256 x 192, 8 x 1 attributes 16 / 64 colors (palette of 256)
    * 512 x 192, 2 colors (palette of 256)
* Audio
  * 6-channel PSG (Dual AY-3-8913)
  * 8-bit / 44.1 KHz DAC
  * 1-channel beeper
* Ports
  * Video out (VGA and composite NTSC)
  * Stereo audio out (3.5mm)
  * Mono audio in (3.5mm)
  * Keyboard (PS/2)
  * Mouse (PS/2)
  * Joystick x 1 (Atari D-type, configurable)
  * MMC (SDHC card)

## Comparison chart

|Model           |Year|Price   |CPU @ MHz     |ROM |RAM |Colors|Res     |Voices|Keys|
|----------------|----|--------|--------------|----|----|------|--------|------|----|
|Apple IIGS      |1986|US$999  |65C816 2.80   |128K|256K|4096  |640x200 |32    |79  |
|Atari 520ST     |1985|US$799  |MC68K 8.00    |192K|512K|512   |640x400 |3     |95  |
|Chloe 280SE     |_1987_|?     |R80 33.33     |40K |512K|256   |640x200 |6     |88  |
|Commodore Amiga |1985|US$1,295|MC68K 7.16    |256K|256K|4096  |640x400 |4     |89  |
|Commodore 65    |1991|-       |CSG4510R3 3.54|128K|128K|4096  |1280x400|6     |77  |
|Panasonic FSA1GT|1992|US$999  |R800 7.16     |96K |512K|19268 |256x212 |12    |92  |
|Tandy 1000      |1984|US$1,200|8088 4.70     |?   |128K|16    |16      |3     |99  |
|TI-99/4A        |1981|US$525  |TMS9900 3.00  |16K |16K |16    |256x192 |3     |48  |
|TS1500          |1983|        |Z80 3.25      |8K  |16K |2     |256x192 |0     |41  |
|TS2068          |1983|        |Z80 3.58      |24K |48K |16    |512x192 |3     |42  |
