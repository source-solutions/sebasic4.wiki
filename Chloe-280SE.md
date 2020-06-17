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
  * Joystick x 2 (Atari D-type, configurable)
  * MMC (WiFi SDHC card with file upload included)
