The Chloe 280SE has four video pages offset at 0x0000 and 0x6000 in home banks 5 and 7. These can be used to display three different display modes:
* 256x192 pixels with cell attributes using one page.
* 256x192 pixels with byte attributes using two pages.
* 512x192 pixels in monochrome using two pages.

SE BASIC IV uses two of these combinations to provide the following video modes:
* MODE 0 — 32x24 characters, cell attributes, offset 0x0000 in home bank 5.
* MODE 1 — 80x24 characters, monochrome, offset 0x0000 and 0x6000 in home bank 7. 
 
Mode 0 is the same as a normal ZX Spectrum, and this is the default mode. Mode 1 provides a high resolution text display, but in this mode the following commands either have no effect or return zero or null:
* ATTR (x,y)
* CIRCLE
* DRAW
* POINT (x,y)
* PLOT
* SCREEN$ (x,y)

Although these commands are of no practical use in mode 1, it is still useful to be able to edit programs that will run in mode 0 using an 80-column display.

In mode 1, the foreground colour must be the opposite of the background colour so the following commands will set both the PEN and PAPER:
* PAPER
* PEN
