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
