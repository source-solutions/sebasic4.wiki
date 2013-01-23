SE BASIC IV sets a default 64-colour mode palette for ULAplus, although this mode is off by default.

This program tests if ULAplus hardware is present:

<code>10 PALETTE 9,0: PAUSE 1: LET i = IN 65339  
 20 IF i = 0 THEN PRINT "ULAplus detected" </code>

To switch on 64-colour RGB mode:
<code>PALETTE 64,1</code>

To switch on 64-colour HSL mode:
<code>PALETTE 64,2</code>

To switch on 64-colour CMYK mode:
<code>PALETTE 64,3</code>

To switch off 64-colour mode:
<code>PALETTE 64,0</code>

The following program will display the default palette.

<code>10 FOR i = 0 TO 255  
 20 PRINT COLOR i; CHR$ 131;  
 30 NEXT i</code>

The palette is designed to work well with existing software, and to be easy to use from BASIC. The fourth CLUT (3) is an approximation of a grey scale and has the same colours for PEN and PAPER enabling you to combine any of the colours in a character cell.

To restore the default palette:
<code>RESET</code>

To set one of the 64 colours:
<code>PALETTE c, BIN gggrrrbb</code>

where c is a colour (0-63), and g, r, and b are colour bits for green, red, and blue. For example, bright red is BIN 00011100. The value of c corresponds to the colour values 0-7 in each colour look-up table (CLUT)

<pre>  0-7  non-bright PEN  
 8-15  non-bright PAPER (BORDER in lo-res)  
16-23  bright PEN  
24-31  bright PAPER (BORDER in hi-res)  
32-39  flash PEN  
40-47  flash PAPER  
48-55  flash/bright PEN  
56-63  flash/bright PAPER</pre>

You may prefer to use hex (&)

<pre>&00-&07  non-bright PEN  
&08-&0f  non-bright PAPER (BORDER in lo-res)  
&10-&17  bright PEN  
&18-&1f  bright PAPER (BORDER in hi-res)  
&20-&27  flash PEN  
&28-&2f  flash PAPER  
&30-&37  flash/bright PEN  
&38-&3f  flash/bright PAPER</pre>

or octal (\)

<pre>\00-\07  non-bright PEN  
\10-\17  non-bright PAPER (BORDER in lo-res)  
\20-\27  bright PEN  
\30-\37  bright PAPER (BORDER in hi-res)  
\40-\47  flash PEN  
\50-\57  flash PAPER  
\60-\67  flash/bright PEN  
\70-\77  flash/bright PAPER</pre>

You can set the permanent attributes with a single command using COLOR n. Using the octal (\) you can set the CLUT, PAPER, and PEN as follows:

<code>COLOR \cpi</code>

where c is the CLUT (0-3), p is the PAPER selection (0-7), and i is the PEN selection (0-7).

You may want to set the PAPER colours in the first three CLUTS (0-2) to be the same. While this gives only eight background colours, it enables you to use 24 foreground colours without worrying about what the background colour is. The following command will prevent the background colour being changed when you PRINT or PLOT to the screen:

<code>PAPER 8: CLUT 8</code>

When creating your own palettes, you can also use PEN 8: CLUT 8 to set up a palette with 32 PAPERs and 8 PENs if you prefer.

For further information, see: [http://sites.google.com/site/ulaplus/](http://sites.google.com/site/ulaplus/)