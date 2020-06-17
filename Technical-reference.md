## Keyword tokens

## Microsoft Binary Format (extended)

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

## Font file format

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
 