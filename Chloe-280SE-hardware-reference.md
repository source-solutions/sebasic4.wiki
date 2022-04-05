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
The VDP uses the ULAplus palette (and I/O ports). It supports the Timex video modes in either video page (5 or 7), with or without ULAplus. It also provides four new modes. Video modes are selected via port #FF:

### D0-2: Screen mode.
* `000` – 256×192 (cell attributes) Spectrum [1]
* `001` – 256×192 (offset cell attributes) Offset Spectrum [1][2]
* `010` – 256×192 (byte attributes) Timex 8x1 [1]
* `011` – 160×200 × 8bpp (256 colors) chunky [3][5]
* `100` – 320/640×200 × 4/2bpp (16 colors/line from 256) low/med res [4][5]
* `101` – 320×200 × 4bpp (15 colors/line from 256) filled [4][5][6]
* `110` – 512×192 × 1bpp (2 colors from 256) Timex mono [1]
* `111` – 320/640 × 200 (byte attributes) low/med res [4][5][7]

1. With or without ULAplus.
2. Offset from start of VRAM page by $2000.
3. Standard screen size on C64, Amstrad CPC. 
4. Standard screen size on Atari ST, Amiga.
5. Following the bitmap data there are 200 entries that specify the offset to the start of each line of data and 200 entries that specify which of 256 palettes to use for each line. This requires a total of 4096 palette registers.
6. In filled mode, zero is replaced with the previous value written to the screen. This limits the number of colors per line to 15 from each palette.
7. Attibute byte is offset by 160 bytes from the bitmap byte. Attributes have foreground/background as per VIC II hi-res mode. Low bits of the attribute byte are background. High bits are foreground.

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
