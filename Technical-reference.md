## Keyword tokens

## Microsoft Binary Format (extended)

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
`F12` | $1B
`F13` | $1C
`F14` | $1D
`F15` | $1E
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

## Memory model
