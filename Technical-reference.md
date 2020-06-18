* [Keyword tokens](#Keyword-tokens)
* [Microsoft Binary Format](#Microsoft-Binary-Format)
* [Character codes](#Character-codes)
  * [ASCII](#ASCII)
  * [Codepage 437](#Codepage-437)
* [Keycodes](#Keycodes)
  * [Scancodes](#Scancodes)
* [Memory model](#Memory-model)
  * [Framebuffer](#Framebuffer)
* [System variables](#System-variables)
  * [Flags](#Flags)
* [Programmable sound generator](#Programmable-sound-generator)
* [Chloe 280SE specification](#Chloe-280SE-specification)
* [Releases](#Releases)
  * [Beta releases](#Beta-releases)

## Keyword tokens
The final code points of the tokens have not yet been determined.

## Microsoft Binary Format

MBF extended precision numbers consist of an 8-bit base-2 exponent with a bias of 128, so that exponents −127…−1 are represented by x = 1…127 ($01…$7F), exponents 0…127 are represented by x = 128…255 ($80…$FF), with a special case for x = 0 ($00) representing the whole number being zero, a sign bit (positive mantissa: s = 0; negative mantissa: s = 1) and a  31-bit mantissa of the significand. There is always a 1-bit implied to the left of the explicit mantissa, and the radix point is located before this assumed bit. Unlike IEEE floating point, MBF doesn't support denormal numbers, infinities or NaNs.

#### MBF extended-precision format (40 bits)

Exponent | Sign | Significand
--- | --- | ---
8 bits, bit 39–32 | 1 bit, bit 31 | 31 bits, bit 30–0
xxxxxxxx | s | mmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm

#### Examples
* __10__: $84, $20, $00, $00, $00
* __1__: $81, $00, $00, $00, $00
* __0__: $00, $00, $00, $00, $00
* __0.5__: $80, $00, $00, $00, $00
* __0.25__: $7F, $00, $00, $00, $00
* __-0.5__: $80, $80, $00, $00, $00
* __sqrt(0.5)__: $80, $35, $04, $F3, $34
* __sqrt(2)__: $81, $35, $04, $F3, $34
* __ln(2)__: $80, $31, $72, $17, $F8
* __log2(e)__: $81, $38, $AA, $3B, $29
* __pi/2"__: $81, $49, $0F, $DA, $A2
* __2*pi__: $83, $49, $0F, $DA, $A2

## Character codes
Depending on context, SE Basic IV will treat a code point in the control characters range as a control character or as a glyph defined by the active code page which by default is code page 437. Depending on context, code points of $80 or higher are interpreted as a token or a code page glyph.

### ASCII
This is a list of the American Standard Code for Information Interchange (ASCII). ASCII only covers 128 characters and defines the code point ranges $00–$1F and $7F as control characters which do not have a printable glyph assigned to them. This includes such values as the Carriage Return (CR) character that ends a program line.

. | _0` | _1` | _2` | _3 | _4 | _5 | _6 | _7 | _8 | _9 | _A | _B | _C | _D | _E | _F
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- 
**0_** | NUL | SOH | STX | ETX | EOT | ENQ | ACK | BEL | BS | HT | LF | VT | FF | CR | SO | SI 
**1_** | DLE | DC1 | DC2 | DC3 | DC4 | NAK | SYN | ETB | CAN | EM | SUB | ESC | FS | GS | RS | US 
**2_** | | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | /
**3_** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ?
**4_** | @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O
**5_** | P | Q | R | S | T | U | V | W | X | Y | Z | [ | \ | ] | ^ | _
**6_** | ` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o
**7_** | p | q | r | s | t | u | v | w | x | y | z | { | \| | } | ~ | DEL

### Codepage 437
This table shows the characters that are produced by the 256 single-byte code points when the DOS Latin USA code page 437 is loaded, which is the default. Other code pages can be loaded to assign other characters to these code points.

* SE Basiv IV adds the Euro currency symbol (€) at code point 255.
* Redefining characters in the printable ASCII code point range $20–$7E will result in a different glyph being shown on the screen, but the character will continue to be treated as the corresponding ASCII character.
* All characters can be redefined by loading another code page.

. | _0 | _1 | _2 | _3 | _4 | _5 | _6 | _7 | _8 | _9 | _A | _B | _C | _D | _E | _F
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
**0_** || ☺ | ☻ | ♥ | ♦ | ♣ | ♠ | • | ◘ | ○ | ◙ | ♂ | ♀ | ♪ | ♫ | ☼
**1_** | ► | ◄ | ↕ | ‼ | ¶ | § | ▬ | ↨ | ↑ | ↓ | → | ← | ∟ | ↔ | ▲ | ▼
**2_** || ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | /
**3_** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ?
**4_** | @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O
**5_** | P | Q | R | S | T | U | V | W | X | Y | Z | [ | \ | ] | ^ | _
**6_** | ` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o
**7_** | p | q | r | s | t | u | v | w | x | y | z | { | \| | } | ~ | ⌂
**8_** | Ç | ü | é | â | ä | à | å | ç | ê | ë | è | ï | î | ì | Ä | Å
**9_** | É | æ | Æ | ô | ö | ò | û | ù | ÿ | Ö | Ü | ¢ | £ | ¥ | ₧ | ƒ
**A_** | á | í | ó | ú | ñ | Ñ | ª | º | ¿ | ⌐ | ¬ | ½ | ¼ | ¡ | « | »
**B_** | ░ | ▒ | ▓ | │ | ┤ | ╡ | ╢ | ╖ | ╕ | ╣ | ║ | ╗ | ╝ | ╜ | ╛ | ┐
**C_** | └ | ┴ | ┬ | ├ | ─ | ┼ | ╞ | ╟ | ╚ | ╔ | ╩ | ╦ | ╠ | ═ | ╬ | ╧
**D_** | ╨ | ╤ | ╥ | ╙ | ╘ | ╒ | ╓ | ╫ | ╪ | ┘ | ┌ | █ | ▄ | ▌ | ▐ | ▀
**E_** | α | ß | Γ | π | Σ | σ | µ | τ | Φ | Θ | Ω | δ | ∞ | φ | ε | ∩
**F_** | ≡ | ± | ≥ | ≤ | ⌠ | ⌡ | ÷ | ≈ | ° | ∙ | · | √ | ⁿ | ² | ■ | €

## Keycodes
SE Basic IV primarily reads the keyboard using a 40-key matrix. However, the top row can only be read using the PS/2 scan codes. It stores key presses in the keyboard buffer with the following codes:

Key | Code | Notes
--- | --- | --- 
`Esc`| $20 | + `SHIFT`
`Backspace` | $0C
`Tab` | $06
`Enter` | $0D
`F1` | $11
`F2` | $12
`F3` | $13
`F4` | $14
`F5` | $15
`F6` | $16
`F7` | $17
`F8` | $18
`F9` | $19
`F10` | $1A
`F11` | $1B
`F12` | $1C
`F13` | $1D
`F14` | $1E
`F14` | $1E
`F15` | $1F
`Home` | $02
`End` | $03
`Page Up` | $04
`Page Down` | $05
`↑` | $0B
`←` | $08
`→` | $09
`↓` | $0A
`Insert` | $00
`Delete` | $7F
`Help` | $10
`Clr` | $01

### Scancodes

Key | Code | Notes
--- | --- | --- 
`F1` | $05
`F2` | $06
`F3` | $04
`F4` | $0C
`F5` | $03
`F6` | $0B
`F7` | $83
`F8` | $0A
`F9` | $01
`F10` | $09
`F11` | $1B
`F12` | $78
`F13` | $07
`F14` | $7C | Ext
`F14` | $7E
`F15` | $77 | Ext

## Memory model

In normal operation, the 64-bit address space is used as follows:

```
+-----+-------+-----------+-------------+----+---------+-----------+----+--------------------+---+...
| ROM | BASIC | System    | Channel     | 0x | BASIC   | Variables | 0x | Command or program | N |
|     | (RAM) | Variables | Information | 80 | Program |           | 80 | line being entered | L |
+-----+-------+-----------+-------------+----+---------+-----------+----+--------------------+---+...
^     ^       ^           ^                  ^         ^                ^
|     |       |           |                  |         |                |
0   $4000   $5BB9       CHANS               PROG      VARS            ELINE

...+----+-------+---+------------+------------+-------+---------+-------+---+----+
   | 0x | INPUT | N | Temporary  | Calculator | Spare | Machine | GOSUB | ? | 0x |
   | 80 | Data  | L | Work Space | Stack      |       | Stack   | Stack |   | 3e |
...+----+-------+---+------------+------------+-------+---------+-------+---+----+
        ^                        ^            ^       ^                     ^    ^
        |                        |            |       |                     |    |
      WORKSP                   STKBOT       STKEND    SP CHANS          RAMTOP  PRAMT

```

## Framebuffer

The framebuffer is stored outside main RAM. In 80 column mode it is used as follows:
```
$FFFF +---------------+ 65535
      | font          |
$F800 +---------------+ 63488
      | odd columns   |
$E000 +---------------+ 57344
      | palette       |
$DFC0 +---------------+ 57280
      | temp stack    |
$DF80 +---------------+ 57216
      | character map |
$D800 +---------------+ 55296
      | even columns  |
$C000 +---------------+ 49152
```
In 40 column mode the bitmap is stored in the `even columns` area and the attribute map is stored in the `odd columns` area.

## System variables
```
K-HEAD      23550   Points to head of keyboard buffer.
K-TAIL      23551   Points to tail of keyboard buffer.
KSTATE      23552   (8) Keyboard state.
REPDEL      23560   Delay before keys auto-repeat (in 50ths. of a second); normally 25.
REPSPD      23561   Delay between key repeats (in 50ths. of a second); normally 2.
DEFADD      23562   (2) DEF FN address (offset).
ONERR       23564   (2) Status of ON ERROR and line to jump to.
MASKADD     23566   (2) Address of user IM1 routine.
STREAMS     23568   (38) For streams -3 to 15, a word gives the displacement from the start of the channels area to the assigned channel. If the word is zero, the stream is closed.
SEG         23606   (2) Reserved.
RASP        23608   Length of error sound in 60ths of a second; normally 60.
PIP         23609   Length of keyboard click (normally zero).
ERR-NR      23610   Error number.
FLAGS       23611   Main flags byte.
VDU-FLAG    23612   Display flags.
ERR-SP      23613   (2) SP value to use when an error occurs.
LIST-SP     23615   (2) SP value to use when an automatic list fills the screen.
MODE        23617   Cursor mode; L, C, E or G.
NEWPPC      23618   (2) New line to jump to.
NSPPC       23620   New statement to jump to, or FFH.
PPC         23621   (2) Current line number during program execution.
SUBPPC      23623   Current statement number.
BORDCR      23624   Attributes for lower screen except in SCREEN 0.
E-PPC       23625   (2) Number of line with > cursor.
VARS        23627   (2) Address of variables.
DEST        23629   (2) Used in variable assignments.
CHANS       23631   (2) Start of channels area.
CURCHL      23633   (2) Start of current channel.
PROG        23635   (2) Program start (address of line number of first line).  
NXTLINE     23637   (2) Address of next line in BASIC program.  
DATADD      23639   (2) Data address used by READ command.  
E-LINE      23641   (2) Edit line start.
K-CUR       23643   (2) Address of cursor in the edit line.
CH-ADD      23645   (2) Current character address.
X-PTR       23647   (2) Address in the edit line of a syntax error.
WORKSP      23649   (2) workspace start.
STKBOT      23651   (2) Address of bottom of calculator stack.
STKEND      23653   (2) End of floating point calculator stack.
BREG        23655   Calculator’s B register.
MEM         23656   (2) Start of calculator’s memory area.
FLAGS2      23658   8 if caps lock is on, else zero.
DF-SZ       23659   The number of lines (including one blank line) in the lower part of the screen.
S-TOP       23660   (2) Line number of top line in an automatic listing.
OLDPPC      23662   (2) Line number that CONTINUE goes to.
OSPCC       23664   Statement number that CONTINUE goes to.
FLAGX       23665   Flags used by INPUT command and the editor.  
STRLEN      23666   (2) Used when variables are assigned to.
T-ADDR      23668   (2) Address of next item in syntax table.
SEED        23670   (2) Random number seed. Set by RANDOMIZE.
FRAME       23672   Current frame (0-59).
TIME_T      23673   (4) POSIX time (unsigned).
COORD-Y     23677   Y pixel co-ordinate (0-255).
COORD-X     23678   X pixel co-ordinate (0-65535).
NMIADD      23680   Address to jump to on non-maskable interrupt.
ECHO-E      23682   (2) 33 column number and 24 line number (in lower half) of end of input buffer.  
DF-CC       23684   (2) Address in display file of upper window PRINT position.  
DF-CCL      23686   (2) Address in display file of lower window PRINT position.  
S-POSN      23688   (2) Upper window position as column/row.  
SPOSNL      23690   (2) Lower window position as column/row.  
SCR-CT      23692   (2) Counter used to give “Scroll?” prompt.  
ATTR-P      23693   Attributes used by mode 0.  
MASK-P      23694   Mask used by mode 0. Bits which are 1 make the corresponding attribute bit be taken from the screen, not ATTRP.  
ATTR-T      23695   Temporary version of ATTRP.  
MASK-T      23696   Temporary version of MASKP.  
P-FLAG      23697   Bit 4 and 5 are set for paper 9, bit 6 and 7 for pen 9.  
MEMBOT      23698   (30) Calculator’s memory area.  
DOSVAR      23728   (2) Used by the operating system.  
RAMPTOP     23730   (2) Address of last byte of BASIC system area.  
P-RAMT      23732   (2) Address of last byte of physical RAM.
```
### Flags
The individual bits of certain system variables are flags as follows:

`FLAGS`  
`0`: Set to suppress a leading space.  
`6`: Set if scanning result is numeric.  
`7`: Reset if checking syntax.

`VDU-FLAG`  
`0`: Set if lower screen in use.  
`3`: Set if editing a line.  
`4`: Set if an automatic listing.  
`5`: Set if lower screen to be cleared.

`FLAGS2`  
`0`: Set if main screen to be cleared.  
`1`: Set if software defined screen in use.  
`2`: Set if a `:` is within quotes.  
`3`: Set if caps lock on.  
`4`: Set if K channel in use.  
`7`: Set if trace enabled.

`FLAGX`  
`0`:- Set if handling a simple string.  
`1`: Set if handling a new variable.  
`5`: Set if in input mode.  
`7`: Set if handling INPUT LINE.

`ONERR-H`  
`0-7`: Set to STOP.  
`1-6`: Set to CONTINUE.  
`6-7`: Reset to GOTO.

## Programmable sound generator

The Chloe 280SE's PSG (programmable sound generator) is clocked at 1.75MHz. However, SE Basic IV can also run on hardware with PSGs clocked at other speeds. Note tables are provided for the most common variants.

### Pentagon @ 1.75000 Mhz
```
                Ideal            Tune Registers   Actual
Note  Octave  Frequency  Period   Coarse  Fine   Frequency
 C      1       32.703    3344      13     16      32.708
 C#     1       34.648    3157      12     85      34.645
 D      1       36.708    2980      11    164      36.703
 D#     1       38.891    2812      10    252      38.896
 E      1       41.203    2655      10     95      41.196
 F      1       43.654    2506       9    202      43.645
 F#     1       46.249    2365       9     61      46.247
 G      1       48.999    2232       8    184      49.003
 G#     1       51.913    2107       8     59      51.910
 A      1       55.000    1989       7    197      54.990
 A#     1       58.270    1877       7     85      58.271
 B      1       61.735    1772       6    236      61.724
 C      2       65.406    1672       6    136      65.416
 C#     2       69.296    1578       6     42      69.312
 D      2       73.416    1490       5    210      73.406
 D#     2       77.782    1406       5    126      77.792
 E      2       82.407    1327       5     47      82.423
 F      2       87.307    1253       4    229      87.291
 F#     2       92.499    1182       4    158      92.534
 G      2       97.999    1116       4     92      98.006
 G#     2      103.826    1053       4     29     103.870
 A      2      110.000     994       3    226     110.035
 A#     2      116.541     939       3    171     116.480
 B      2      123.471     886       3    118     123.448
 C      3      130.813     836       3     68     130.831
 C#     3      138.591     789       3     21     138.625
 D      3      146.832     745       2    233     146.812
 D#     3      155.563     703       2    191     155.583
 E      3      164.814     664       2    152     164.721
 F      3      174.614     626       2    114     174.720
 F#     3      184.997     591       2     79     185.068
 G      3      195.998     558       2     46     196.013
 G#     3      207.652     527       2     15     207.543
 A      3      220.000     497       1    241     220.070
 A#     3      233.082     469       1    213     233.209
 B      3      246.942     443       1    187     246.896
 C      4      261.626     418       1    162     261.663
 C#     4      277.183     395       1    139     276.899
 D      4      293.665     372       1    116     294.019
 D#     4      311.127     352       1     96     310.724
 E      4      329.628     332       1     76     329.443
 F      4      349.228     313       1     57     349.441
 F#     4      369.994     296       1     40     369.510
 G      4      391.995     279       1     23     392.025
 G#     4      415.305     263       1      7     415.875
 A      4      440.000     249       0    249     439.257
 A#     4      466.164     235       0    235     465.426
 B      4      493.883     221       0    221     494.910
 C      5      523.251     209       0    209     523.325
 C#     5      554.365     197       0    197     555.203
 D      5      587.330     186       0    186     588.038
 D#     5      622.254     176       0    176     621.449
 E      5      659.255     166       0    166     658.886
 F      5      698.456     157       0    157     696.656
 F#     5      739.989     148       0    148     739.020
 G      5      783.991     140       0    140     781.250
 G#     5      830.609     132       0    132     828.598
 A      5      880.000     124       0    124     882.056
 A#     5      932.328     117       0    117     934.829
 B      5      987.767     111       0    111     985.360
 C      6     1046.502     105       0    105    1041.667
 C#     6     1108.731      99       0     99    1104.798
 D      6     1174.659      93       0     93    1176.075
 D#     6     1244.508      88       0     88    1242.898
 E      6     1318.510      83       0     83    1317.771
 F      6     1396.913      78       0     78    1402.244
 F#     6     1479.978      74       0     74    1478.041
 G      6     1567.982      70       0     70    1562.500
 G#     6     1661.219      66       0     66    1657.197
 A      6     1760.000      62       0     62    1764.113
 A#     6     1864.655      59       0     59    1853.814
 B      6     1975.533      55       0     55    1988.636
 C      7     2093.005      52       0     52    2103.365
 C#     7     2217.461      49       0     49    2232.143
 D      7     2349.318      47       0     47    2327.128
 D#     7     2489.016      44       0     44    2485.795
 E      7     2637.020      41       0     41    2667.683
 F      7     2793.826      39       0     39    2804.487
 F#     7     2959.955      37       0     37    2956.081
 G      7     3135.963      35       0     35    3125.000
 G#     7     3322.438      33       0     33    3314.394
 A      7     3520.000      31       0     31    3528.226
 A#     7     3729.310      29       0     29    3771.552
 B      7     3951.066      28       0     28    3906.250
 C      8     4186.009      26       0     26    4206.731
 C#     8     4434.922      25       0     25    4375.000
 D      8     4698.636      23       0     23    4755.435
 D#     8     4978.032      22       0     22    4971.591
 E      8     5274.041      21       0     21    5208.333
 F      8     5587.652      20       0     20    5468.750
 F#     8     5919.911      18       0     18    6076.389
 G      8     6271.927      17       0     17    6433.824
 G#     8     6644.875      16       0     16    6835.938
 A      8     7040.000      16       0     16    6835.938
 A#     8     7458.620      15       0     15    7291.667
 B      8     7902.133      14       0     14    7812.500
```

### Timex TS2068 @ 1.76400 Mhz
```
                Ideal            Tune Registers   Actual
Note  Octave  Frequency  Period   Coarse  Fine   Frequency
 C      1       32.703    3371      13     43      32.705
 C#     1       34.648    3182      12    110      34.648
 D      1       36.708    3003      11    187      36.713
 D#     1       38.891    2835      11     19      38.889
 E      1       41.203    2676      10    116      41.200
 F      1       43.654    2526       9    222      43.646
 F#     1       46.249    2384       9     80      46.246
 G      1       48.999    2250       8    202      49.000
 G#     1       51.913    2124       8     76      51.907
 A      1       55.000    2005       7    213      54.988
 A#     1       58.270    1892       7    100      58.272
 B      1       61.735    1786       6    250      61.730
 C      2       65.406    1686       6    150      65.391
 C#     2       69.296    1591       6     55      69.296
 D      2       73.416    1502       5    222      73.402
 D#     2       77.782    1417       5    137      77.805
 E      2       82.407    1338       5     58      82.399
 F      2       87.307    1263       4    239      87.292
 F#     2       92.499    1192       4    168      92.492
 G      2       97.999    1125       4    101      98.000
 G#     2      103.826    1062       4     38     103.814
 A      2      110.000    1002       3    234     110.030
 A#     2      116.541     946       3    178     116.543
 B      2      123.471     893       3    125     123.460
 C      3      130.813     843       3     75     130.783
 C#     3      138.591     796       3     28     138.505
 D      3      146.832     751       2    239     146.804
 D#     3      155.563     709       2    197     155.501
 E      3      164.814     669       2    157     164.798
 F      3      174.614     631       2    119     174.723
 F#     3      184.997     596       2     84     184.983
 G      3      195.998     563       2     51     195.826
 G#     3      207.652     531       2     19     207.627
 A      3      220.000     501       1    245     220.060
 A#     3      233.082     473       1    217     233.087
 B      3      246.942     446       1    190     247.197
 C      4      261.626     421       1    165     261.876
 C#     4      277.183     398       1    142     277.010
 D      4      293.665     375       1    119     294.000
 D#     4      311.127     354       1     98     311.441
 E      4      329.628     334       1     78     330.090
 F      4      349.228     316       1     60     348.892
 F#     4      369.994     298       1     42     369.966
 G      4      391.995     281       1     25     392.349
 G#     4      415.305     265       1      9     416.038
 A      4      440.000     251       0    251     439.243
 A#     4      466.164     237       0    237     465.190
 B      4      493.883     223       0    223     494.395
 C      5      523.251     211       0    211     522.512
 C#     5      554.365     199       0    199     554.020
 D      5      587.330     188       0    188     586.436
 D#     5      622.254     177       0    177     622.881
 E      5      659.255     167       0    167     660.180
 F      5      698.456     158       0    158     697.785
 F#     5      739.989     149       0    149     739.933
 G      5      783.991     141       0    141     781.915
 G#     5      830.609     133       0    133     828.947
 A      5      880.000     125       0    125     882.000
 A#     5      932.328     118       0    118     934.322
 B      5      987.767     112       0    112     984.375
 C      6     1046.502     105       0    105    1050.000
 C#     6     1108.731      99       0     99    1113.636
 D      6     1174.659      94       0     94    1172.872
 D#     6     1244.508      89       0     89    1238.764
 E      6     1318.510      84       0     84    1312.500
 F      6     1396.913      79       0     79    1395.570
 F#     6     1479.978      74       0     74    1489.865
 G      6     1567.982      70       0     70    1575.000
 G#     6     1661.219      66       0     66    1670.455
 A      6     1760.000      63       0     63    1750.000
 A#     6     1864.655      59       0     59    1868.644
 B      6     1975.533      56       0     56    1968.750
 C      7     2093.005      53       0     53    2080.189
 C#     7     2217.461      50       0     50    2205.000
 D      7     2349.318      47       0     47    2345.745
 D#     7     2489.016      44       0     44    2505.682
 E      7     2637.020      42       0     42    2625.000
 F      7     2793.826      39       0     39    2826.923
 F#     7     2959.955      37       0     37    2979.730
 G      7     3135.963      35       0     35    3150.000
 G#     7     3322.438      33       0     33    3340.909
 A      7     3520.000      31       0     31    3556.452
 A#     7     3729.310      30       0     30    3675.000
 B      7     3951.066      28       0     28    3937.500
 C      8     4186.009      26       0     26    4240.385
 C#     8     4434.922      25       0     25    4410.000
 D      8     4698.636      23       0     23    4793.478
 D#     8     4978.032      22       0     22    5011.364
 E      8     5274.041      21       0     21    5250.000
 F      8     5587.652      20       0     20    5512.500
 F#     8     5919.911      19       0     19    5802.632
 G      8     6271.927      18       0     18    6125.000
 G#     8     6644.875      17       0     17    6485.294
 A      8     7040.000      16       0     16    6890.625
 A#     8     7458.620      15       0     15    7350.000
 B      8     7902.133      14       0     14    7875.000
```

### Spectrum 128 @ 1.77345 Mhz
```
                Ideal            Tune Registers   Actual
Note  Octave  Frequency  Period   Coarse  Fine   Frequency
 C      1       32.703    3389      13     61      32.706
 C#     1       34.648    3199      12    127      34.649
 D      1       36.708    3020      11    204      36.702
 D#     1       38.891    2850      11     34      38.891
 E      1       41.203    2690      10    130      41.205
 F      1       43.654    2539       9    235      43.655
 F#     1       46.249    2397       9     93      46.241
 G      1       48.999    2262       8    214      49.001
 G#     1       51.913    2135       8     87      51.916
 A      1       55.000    2015       7    223      55.008
 A#     1       58.270    1902       7    110      58.276
 B      1       61.735    1795       7      3      61.750
 C      2       65.406    1695       6    159      65.393
 C#     2       69.296    1600       6     64      69.275
 D      2       73.416    1510       5    230      73.404
 D#     2       77.782    1425       5    145      77.783
 E      2       82.407    1345       5     65      82.409
 F      2       87.307    1270       4    246      87.276
 F#     2       92.499    1198       4    174      92.521
 G      2       97.999    1131       4    107      98.002
 G#     2      103.826    1068       4     44     103.783
 A      2      110.000    1008       3    240     109.961
 A#     2      116.541     951       3    183     116.552
 B      2      123.471     898       3    130     123.431
 C      3      130.813     847       3     79     130.863
 C#     3      138.591     800       3     32     138.551
 D      3      146.832     755       2    243     146.809
 D#     3      155.563     713       2    201     155.457
 E      3      164.814     673       2    161     164.696
 F      3      174.614     635       2    123     174.552
 F#     3      184.997     599       2     87     185.043
 G      3      195.998     566       2     54     195.831
 G#     3      207.652     534       2     22     207.567
 A      3      220.000     504       1    248     219.922
 A#     3      233.082     476       1    220     232.858
 B      3      246.942     449       1    193     246.861
 C      4      261.626     424       1    168     261.417
 C#     4      277.183     400       1    144     277.102
 D      4      293.665     377       1    121     294.007
 D#     4      311.127     356       1    100     311.350
 E      4      329.628     336       1     80     329.883
 F      4      349.228     317       1     61     349.655
 F#     4      369.994     300       1     44     369.469
 G      4      391.995     283       1     27     391.663
 G#     4      415.305     267       1     11     415.133
 A      4      440.000     252       0    252     439.844
 A#     4      466.164     238       0    238     465.717
 B      4      493.883     224       0    224     494.824
 C      5      523.251     212       0    212     522.833
 C#     5      554.365     200       0    200     554.203
 D      5      587.330     189       0    189     586.458
 D#     5      622.254     178       0    178     622.700
 E      5      659.255     168       0    168     659.766
 F      5      698.456     159       0    159     697.111
 F#     5      739.989     150       0    150     738.938
 G      5      783.991     141       0    141     786.104
 G#     5      830.609     133       0    133     833.388
 A      5      880.000     126       0    126     879.688
 A#     5      932.328     119       0    119     931.434
 B      5      987.767     112       0    112     989.648
 C      6     1046.502     106       0    106    1045.666
 C#     6     1108.731     100       0    100    1108.406
 D      6     1174.659      94       0     94    1179.156
 D#     6     1244.508      89       0     89    1245.400
 E      6     1318.510      84       0     84    1319.531
 F      6     1396.913      79       0     79    1403.046
 F#     6     1479.978      75       0     75    1477.875
 G      6     1567.982      71       0     71    1561.136
 G#     6     1661.219      67       0     67    1654.338
 A      6     1760.000      63       0     63    1759.375
 A#     6     1864.655      59       0     59    1878.655
 B      6     1975.533      56       0     56    1979.297
 C      7     2093.005      53       0     53    2091.333
 C#     7     2217.461      50       0     50    2216.813
 D      7     2349.318      47       0     47    2358.311
 D#     7     2489.016      45       0     45    2463.125
 E      7     2637.020      42       0     42    2639.063
 F      7     2793.826      40       0     40    2771.016
 F#     7     2959.955      37       0     37    2995.693
 G      7     3135.963      35       0     35    3166.875
 G#     7     3322.438      33       0     33    3358.807
 A      7     3520.000      31       0     31    3575.504
 A#     7     3729.310      30       0     30    3694.688
 B      7     3951.066      28       0     28    3958.594
 C      8     4186.009      26       0     26    4263.101
 C#     8     4434.922      25       0     25    4433.625
 D      8     4698.636      24       0     24    4618.359
 D#     8     4978.032      22       0     22    5038.210
 E      8     5274.041      21       0     21    5278.125
 F      8     5587.652      20       0     20    5542.031
 F#     8     5919.911      19       0     19    5833.717
 G      8     6271.927      18       0     18    6157.813
 G#     8     6644.875      17       0     17    6520.037
 A      8     7040.000      16       0     16    6927.539
 A#     8     7458.620      15       0     15    7389.375
 B      8     7902.133      14       0     14    7917.188
```
## Chloe 280SE specification
The primary target for SE Basic IV is the Chloe 280SE, a personal color computer implemented as an FPGA core for a board derived from the [ZX-Uno](http://zxuno.speccy.org/). It is envisaged as coming from an alternative 1987. It has the following features (subject to change):

* CPU: Z80 @ 28MHz
* Interrupt: 60Hz (programmable)
* ROM: 40K (BASIC and OS)
* RAM: 512K
  * 128K pageable in 16K chunks at the top of RAM.
  * Two exclusive banks of 64K, pageable in 8K chunks across the address space. 
* BASIC: SE Basic IV (23K, Microsoft BASIC compatible, extensible)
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

### Comparison chart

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


## Releases

Aside from Windows, which has gone back to using numbers, most operating systems now have some kind of naming convention. For example, Debian is named after characters from _Toy Story_ while Ubuntu is named after animals in alphabetical order. Because of the usenet:comp.sys.sinclair obsession with _Buffy the Vampire Slayer_, it seemed appropriate to name future releases of SE Basic after female characters from the Buffyverse. It seems unlikely that SE Basic will ever get as far as a 6.5 release, but just in case here is the canonical list of version names:

* `4.0` [Anya](https://buffy.fandom.com/wiki/Anya_Jenkins)
* `4.1` [Buffy](https://buffy.fandom.com/wiki/Buffy_Summers)
* `4.2` [Cordelia](https://buffy.fandom.com/wiki/Cordelia_Chase)
* `4.3` [Drusilla](https://buffy.fandom.com/wiki/Drusilla)
* `4.4` [Eve](https://buffy.fandom.com/wiki/Eve_(Potential_Slayer))
* `4.5` [Faith](https://buffy.fandom.com/wiki/Faith_Lehane)
* `4.6` [Glory](https://buffy.fandom.com/wiki/Glorificus)
* `4.7` [Harmony](https://buffy.fandom.com/wiki/Harmony_Kendall)
* `4.8` [India](https://buffy.fandom.com/wiki/India_Cohen)
* `4.9` [Jenny](https://buffy.fandom.com/wiki/Jennifer_Calendar)
* `5.0` [Kendra](https://buffy.fandom.com/wiki/Kendra_Young)
* `5.1` [Lucy](https://buffy.fandom.com/wiki/Lucy)
* `5.2` [Molly](https://buffy.fandom.com/wiki/Molly)
* `5.3` [Nikki](https://buffy.fandom.com/wiki/Nikki_Wood)
* `5.4` [Olivia](https://buffy.fandom.com/wiki/Olivia_Williams)
* `5.5` [Peaches](https://buffy.fandom.com/wiki/Peaches)
* `5.6` [Queen](https://buffy.fandom.com/wiki/Queen_Puffles)
* `5.7` [Rona](https://buffy.fandom.com/wiki/Rona)
* `5.8` [Sandy](https://buffy.fandom.com/wiki/Sandy_(vampire))
* `5.9` [Tara](https://buffy.fandom.com/wiki/Tara_Maclay)
* `6.0` [Uftar](https://buffy.fandom.com/wiki/Oofdar)
* `6.1` [Violet](https://buffy.fandom.com/wiki/Violet)
* `6.2` [Willow](https://buffy.fandom.com/wiki/Willow_Rosenberg)
* `6.3` [Xin](https://buffy.fandom.com/wiki/Xin_Rong)
* `6.4` [Yuki](https://buffy.fandom.com/wiki/Yuki_Makimura)
* `6.5` [Zoe](https://buffy.fandom.com/wiki/Zo%C3%AB_Kuryakin)

### Beta releases

SE Basic IV has a release cycle of nine betas a year. They have an incept date and a codename based on replicants from Blade Runner. Codenames are reused with updated incept dates. The release schedule is:
  
* 200214 [Pris](https://bladerunner.fandom.com/wiki/Pris)
* 200410 [Leon](https://bladerunner.fandom.com/wiki/Leon_Kowalski)
* 200523 [Rachael](https://bladerunner.fandom.com/wiki/Rachael)
* 200612 [Zhora](https://bladerunner.fandom.com/wiki/Zhora)
* 200715 [Morton](https://bladerunner.fandom.com/wiki/Sapper_Morton)
* 200930 [Iggy](https://bladerunner.fandom.com/wiki/Iggy_Cygnus)
* 201120 [Rick](https://bladerunner.fandom.com/wiki/Rick_Deckard)
* 201221 [Freysa](https://bladerunner.fandom.com/wiki/Freysa_Sadeghpour)
* 210107 [Roy](https://bladerunner.fandom.com/wiki/Roy_Batty)
