# R80 CPU
The central processing unit (CPU) core is a minimal-cycle Z80-instruction compatible design with an intended clock speed of 33MHz. Ideally it should not have any wait states for opcode fetches, data or I/O. It is named after the R800 CPU in the MSX Turbo-R but does not feature that chip's additional instructions. It should use a full 16-bit ALU. The data bus remains 8-bit, as in the MC68008.

# Alicia VDP
The video display processor (VDP) core generates a progressive 720×240 pixel picture that is line-doubled to 720×480 pixels. The programmable area can contain up to 128,000 pixels. The core has a fixed palette of 256 colors (G3R3B2). Using 32K of shared VRAM, the core supports various combinations of resolution, color depth, encoding, line data format and frame buffer size. Only certain combinations are supported. Any screen line can use any display mode, although there are some practical limitations on this. Through the use of palette switching, it is possible to display all 256 colors on screen in any screen mode.

### Resolutions

* 160 x 200 (wide pixels)
* 256 x 192
* 320 x 200
* 512 x 192 (tall pixels)
* 640 x 200 (tall pixels)

### Color depths

* 2 color
* 16 color
* 64 color
* 256 color

### Encoding

* 2 bits per pixel
* 4 bits per pixel
* 8 bits per pixel
* attributes (byte)
* attributes (cell)

### Data formats

* arbitrary
* high-byte offset
* linear

### Frame buffer sizes

* 7 K
* 12 K
* 32 K

## I/O


# Arturo FPU
The floating point unit (FPU) core provides 40-bit floating point arithmetic operations:
* Addition
* Subtraction
* Multiplication
* Division

# Cola GLU
The general logic unit (GLU) core provides integration for all the components that are not covered by other coprocessors, such as memory paging.

# Lambda DMA
The direct memory access (DMA) core provides 24-bit memory access and blitter functions.

# Laura PSG
The programmable sound generator (PSG) core provides:
* Dual YM2149F chips (six channel waveform sound)
* Dual 8-bit DACs
* 1-bit buzzer
* Stereo mixer
