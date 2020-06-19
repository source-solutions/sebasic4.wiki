* [Metasyntax](#Metasyntax)
* [Definitions](#Definitions)
* [Literals](#Literals)
  * [String literals](#String-literals)
  * [Numeric literals](#Numeric-literals)
* [Variables](#Variables)
  * [Types](#Types)
  * [Arrays](#Arrays)
* [Operators](#Operators)
* [Functions](#Functions)
  * [ABS](#ABS), [ACOS](#ACOS), [ASC](#ASC), [ASIN](#ASIN), [ATAN](#ATAN), [CHR$](#CHR), [COS](#COS), [EXP](#EXP), [FN](#FN), [HEX$](#HEX), [INKEY$](#INKEY), [INP](#INP), [LEN](#LEN), [LOG](#LOG), [PEEK](#PEEK), [RND](#RND), [SGN](#SGN), [SIN](#SIN), [SQR](#SQR), [STR$](#STR), [TAN](#TAN), [USR](#USR), [VAL](#VAL), [VAL$](#VAL-1)
* [Statements](#Statements)
  * [BLOAD](#BLOAD), [BSAVE](#BSAVE), [CALL](#CALL), [CLEAR](#CLEAR), [CLOSE](#CLOSE), [CLS](#CLS), [COLOR](#COLOR), [CONT](#CONT), [COPY](#COPY), [DATA](#DATA), [DEF FN](#DEF-FN), [DELETE](#DELETE), [DIM](#DIM), [EDIT](#EDIT), [END](#END), [ERROR](#ERROR), [FILES](#FILES), [FOR](#FOR), [GOSUB](#GOSUB), [GOTO](#GOTO), [IF](#IF), [INPUT](#INPUT), [KILL](#KILL), [LET](#LET), [LINE](#LINE), [LIST](#LIST), [LOAD](#LOAD), [LOCATE](#LOCATE), [MKDIR](#MKDIR), [NAME](#NAME), [NEW](#NEW), [NEXT](#NEXT), [ON ERROR](#ON-ERROR), [OPEN](#OPEN), [OUT](#OUT), [PALETTE](#PALETTE), [POKE](#POKE), [PRINT](#PRINT), [RANDOMIZE](#RANDOMIZE), [READ](#READ), [REM](#REM), [RENUM](#RENUM), [RMDIR](#RMDIR), [RUN](#RUN), [SAVE](#SAVE), [SCREEN](#SCREEN), [SOUND](#SOUND), [STOP](#STOP), [TRON](#TRON), [WAIT](#WAIT) 
* [Errors and messages](#Errors-and-messages)
  * [Errors](#Errors)
  * [Other messages](#Other-messages)

***

This documentation describes the SE Basic IV language. Differences with Microsoft BASIC do arise, and where this is the case they are documented.

Note that Microsoft's official documentation is rather hit-and-miss; it leaves several features undocumented and incorrectly describes others. To avoid making the same errors, the present documentation was written from scratch with reference to the actual behavior. The errors in this document are therefore all our own. Contact us if you encounter them.

## Metasyntax
In descriptions of BASIC syntax, the following conventions apply. Exact rendering of the markup may vary depending on the means used to display this documentation.

__`bold`__: Type exactly as shown.

_`italic`_: Replace with appropriate metavariable.

`[a]`: Entities within square brackets are optional.

`{ a | b }`: Disjunct alternatives of which one must be chosen.

`[ a | b ]`: Optional disjunct alternatives.

`a ...`: Preceding entity can be repeated.

## Definitions
A _program line_ consists of a line number followed by a compound statement. Program lines are terminated by a `CR` or by the end of the file.

A _line number_ is a whole number in the range `[1 to 16383]`. Note that Microsoft BASIC supports line numbers in the range [0 to 65529]. 

A _compound statement_ consists of [statements](#Statements) separated by colons:

`statement [: statement] ...`

An _expression_ takes one of the following forms:

_`unary_operator`_`{`_`literal`_`|`_`variable`_`|`_`array_element`_`|`_`function`_`}`

_`expression binary_operator expression`_

`(`_`expression`_`)`

whose elements are described the sections [Literals](#Literals), [Variables](#Variables), [Operators](#Operators) and [Functions](#Functions).

An _array element_ takes the form:

_`array`_`{[|(}`_`numeric_expression`_`[,`_`numeric_expression`_`] ... {)|]}`


## Literals
### String literals
String literals are of the following form:

`"[`_`characters`_`]"`

where _characters_ is a string of characters. Any character from the current code page can be used.

String literals should not contain any of the characters in the ASCII range $00—$1F, which lead to unpredictable results. There is no escaping mechanism. To include one of the above characters in a string, use [string concatenation](#string concatenation) and the [CHR$](CHR$) function.

### Numeric literals
Numeric literals have one of the following forms:

`[+|-] [0|1|2|3|4|5|6|7|8|9]... [.][0|1|2|3|4|5|6|7|8|9]... [{E|e|}`

`$[0|1|2|3|4|5|6|7|8|9|A|B|C|D|E|F|a|b|c|d|e|f]...`

`@[0|1|2|3|4|5|6|7]...`

`%[0|1]...`

Literals may contain spaces.

Hexadecimal, octal and binary literals denote positive integers and do not include a sign. They must range between `[$0 to $ffff]`. This is in contrast to Microsoft BASIC where the range [$8000 to $ffff] is interpreted as a two's complement negative integer; for example, `$FFFF = -1`.

Floating-point literals must be specified in decimal notation. The decimal separator is the point. A base-10 exponent may be specified after E. 

Examples of valid numeric literals are `-1` `42` `1.3523523` `.235435` `-.3` `3.` `1.1e+7` `1e2` `1e-2` `@7` `$ffff` `@20` `$` `@` `%` `65537` `1.1`

Note that expressions such as `@-77` are legal; these are however _not_ negative octals but rather the expression `@` (empty octal; zero) less 77 (decimal 77).

## Variables
Variable names must start with a letter; all characters of the variable name (except the `$`) must be letters `A to Z` or figures `0 to 9`. A dot (`.`) is not permitted. All characters in the name are significant. A variable name must not be identical to a reserved word or a reserved word plus '$'. Therefore, for example, you cannot name a variable `TO$` but you can name it `AS$`. Variable names may contain any reserved word. Variable names may also start with a reserved word. Thus `COST` and `LUSR$` are legal variable names.

For each name, two different variables may exist corresponding to the two types. That is, you can have `A$` and `A` as different variables.

Currently, the array `A()` is separate from the scalar variables of the same name but the array `A$()` is not. Unlike Microsoft BASIC, the latter is a character array.

### Types
SE Basic IV recognizes three variable types. Strings are indicated with a `$` suffix. Whole numbers in the range `-65536 to 65535` are stored as integers. All other numbers are stored as extended-precision floating-point numbers precise to ~9 significant figures.

### Arrays

## Operators

## Functions
_Functions_ can only be used as part of an expression within a statement; they may take input values between parentheses and produce a return value. For example, in `PRINT ABS(-1)` the `ABS` function is used in an expression within a `PRINT` statement; in `Y = SQR(X) + 2` the `SQR` function is used in an expression within a `LET` statement.

Some reference works also use terms such as system variable for functions that do not take an input, presumably since in the Microsoft BASIC syntax such functions have no parentheses, in contrast to the languages in the C family (and indeed some modern BASICs). However, this is simply the Microsoft BASIC syntax for functions without inputs. For example, one can do `DEF FN A=1: PRINT FN A` in which no parentheses are allowed.

In Microsoft BASIC, the input of a function must be contained in parentheses. In SE Basic IV the parentheses are usually optional.

### ABS
***
<code><var>y</var><b> = ABS(</b><var>x</var><b>)</b></code>

Returns the absolute value of <code><var>x</var></code> if <code><var>x</var></code> is a number and the value of <code><var>x</var></code> if <code><var>x</var></code> is a string.

#### Parameters
<code><var>x</var></code> is an expression.

### ACOS
***
<code><var>y</var><b> = ACOS(</b><var>x</var><b>)</b></code>

Returns the inverse cosine of <code><var>x</var></code>.

#### Parameters
<code><var>x</var></code> is a numeric expression that gives the angle in radians.

#### Errors
<code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.

### ASC
***
<code><var>val</var><b> = ASC(</b><var>char</var><b>)</b></code>

Returns the [code point](Technical-reference#Codepage-437) (ASCII value) for the first character of <code><var>char</var></code>.

#### Parameters
<code><var>char</var></code> is an expression with a string value.

#### Errors
* <code><var>char</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>char</var></code> equals `""`: <samp>Illegal function call</samp>.

### ASIN
***
<code><var>y</var><b> = ASIN(</b><var>x</var><b>)</b></code>

Returns the inverse sine of <code><var>x</var></code>.

#### Parameters
<code><var>x</var></code> is a numeric expression that gives the angle in radians.

#### Errors
<code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.

### ATAN
***
<code><var>y</var><b> = ATAN(</b><var>x</var><b>)</b></code>

Returns the inverse tangent of <code><var>x</var></code>.

#### Parameters
<code><var>x</var></code> is a numeric expression that gives the angle in radians.

#### Errors
<code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.
	
### CHR$
***
<code><var>char</var> <b>= CHR$(</b><var>x</var><b>)</b></code>

Returns the character with [code point](Technical-reference#Codepage-437) <code><var>x</var></code>.

#### Parameters
<code><var>x</var></code> is a numeric expression in the range [`0 to 255`].

#### Errors
* <code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>x</var></code> is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>x</var></code> is not in `0 to 255`: <samp>Illegal function call</samp>.
	
### COS
***
<code><var>cosine</var> <b>= COS(</b><var>angle</var><b>)</b></code>

Returns the cosine of <code><var>angle</var></code>.

#### Parameters
<code><var>angle</var></code> is a numeric expression that gives the angle in radians.

#### Errors
<code><var>angle</var></code> has a string value: <samp>Type mismatch</samp>.
	
### EXP
***
<code><var>y</var> <b>= EXP(</b><var>x</var><b>)</b></code>

Returns the exponential of <code><var>x</var></code>, that is `e` to the power <code><var>x</var></code>.

#### Parameters
<code><var>x</var></code> is a number- valued expression.

#### Errors
* <code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>x</var></code> is larger than the natural logarithm of the maximum single-precision value: <samp>Overflow</samp>.

### FN
***
<code><var>result</var> <b>= FN</b>[ ]<var>name</var> [<b>(</b><var>arg_0</var> [<b>,</b> <var>arg_1</var>] ...<b>)</b></code>

Evaluates the user-defined function previously defined with [DEF FN](#DEF-FN) <var>name</var></code>. Spaces between `FN` and <code><var>name</var></code> are required.

#### Parameters
* <code><var>name</var></code> is the name of a previously defined function.
* <code><var>arg_0</var>, <var>arg_1</var>, ...</code> are expressions, given as parameters to the function.

#### Notes
In Microsoft BASIC, spaces between `FN` and <code><var>name</var></code> are optional.

#### Errors
* No function named <code><var>name</var></code> is defined: <samp>Undefined user function</samp>.
* The number of parameters differs from the function definition: <samp>Syntax error</samp>.
* The type of one or more parameters differs from the function definition: <samp>Type mismatch</samp>.
* The return type is incompatible with the function name's sigil: <samp>Type mismatch</samp>.
* The function being called is recursive or mutually recursive: <samp>Out of memory</samp>.

### HEX$
***
<code><var>hex_repr</var> <b>= HEX$(</b><var>x</var><b>)</b></code>

Returns a string with the hexadecimal representation of <code><var>x</var></code>.

#### Parameters
<code><var>x</var></code> is a numeric expression in `[0 to 65535]`.

#### Notes
In Microsoft BASIC, <code><var>x</var></code> is a numeric expression in `[-32768 to 65535]`. 

#### Errors
* <code><var>x</var></code> is not in `[-32768 to 65535]`: <samp>Overflow</samp>.
* <code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.
INKEY$
	
### INKEY$
***
<code><var>key</var> <b>= INKEY$</b></code>

Returns one key-press from the keyboard buffer. If the keyboard buffer is empty, returns the empty string. Otherwise, the return value is a one- or two- character string holding the [e-ASCII]() code of the pressed key.

#### Notes
* This function takes no arguments.
* When a function key <kbd>F1</kbd> to <kbd>F15</kbd> is pressed, `INKEY$` will return the letters of the associated macro  to  unless this macro has been set to empty with the [KEY](#KEY) statement, in which case it returns the e-ASCII code for the function key.
	
### INP
***
<code><var>code</var> <b>= INP(</b><var>port</var><b>)</b></code>

Returns the value of an emulated machine port.

#### Parameters
<code><var>port</var></code> is a numeric expression in `[0 to 65535]`.

#### Errors
* <code><var>port</var></code> is not in `[-32768 to 65535]`: <samp>Overflow</samp>.
* <code><var>port</var></code> has a string value: <samp>Type mismatch</samp>.
INPUT$
	
### INT
***
<code><var>whole</var> <b>= INT(</b><var>number</var><b>)</b></code>

Returns <code><var>number</var></code> truncated towards negative infinity.

#### Parameters
<code><var>number</var></code> is a numeric expression.

#### Notes
[FIX](#FIX) truncates towards zero: it removes the fractional part. By contrast, `INT` truncates towards negative infinity.

#### Errors
<code><var>number</var></code> is a string expression, <samp>Type mismatch</samp> .

### LEN
***
<code><var>length</var> <b>= LEN(</b><var>string</var><b>)</b></code>

Returns the number of characters in <code><var>string</var></code>.

#### Parameters
<code><var>string</var></code> is a string expression.

#### Errors
<code><var>string</var></code> has a number value: <samp>Type mismatch</samp>.

	
### LOG
***
<code><var>y</var> <b>= LOG(</b><var>x</var><b>)</b></code>

Returns the natural logarithm of <code><var>x</var></code>.

#### Parameters
<code><var>x</var></code> is a numeric expression greater than zero.

#### Errors
* <code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>x</var></code> is zero or negative: <samp>Illegal function call</samp>.

### PEEK
***
<code><var>value</var> <b>= PEEK(</b><var>address</var><b>)</b></code>

Returns the value of the memory at  <code><var>segment</var> * 16 + <var>address</var></code> where <code><var>segment</var></code>
 is the current segment set with [DEF SEG](#DEF-SEG).

#### Parameters
<code><var>address</var></code> is a numeric expression in `[-32768 to 65535]`. Negative values are interpreted as their two's complement.

#### Notes
Currently PEEK only accepts values in the range `[0 to 65535]` and ignores `SEG`, returning values from the 64K address space.

#### Errors
* <code><var>address</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>address</var></code> is not in `[-32768 to 65535]`: <samp>Overflow</samp>.

### RND
***
<code><var>random</var> <b>= RND</b>[<b>(</b><var>x</var><b>)</b>]</code>

Returns a pseudorandom number in the interval `0 to 1)</code>.

#### Parameters
<code><var>x</var></code> is a numeric expression.
* If <code><var>x</var></code> is zero, `RND` repeats the last pseudo-random number.
* If <code><var>x</var></code> is greater than zero, a new pseudorandom number is returned.
* If <code><var>x</var></code> is negative, <code><var>x</var></code> is converted to a single-precision floating-point value and the random number seed is set to the absolute value of its mantissa. The function then generates a new pseudorandom numer with this seed. Since the only the mantissa of <code><var>x</var></code> is used, any two values whose ratio is a power of 2 will produce the same seed. Note that this procedure for generating a new seed differs from that used by [RANDOMIZE](#RANDOMIZE).

#### Notes
* SE Basic IV's `RND` function produces different random numbers from Microsoft BASIC.
* It is a very poor random number generator. `RND` should not be used for cryptography, scientific simulations or anything else remotely serious.

#### Errors
* <code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.
	
### SGN
***
<code><var>sign</var> <b>= SGN(</b><var>number</var><b>)</b></code>

Returns the sign of <code><var>number</var></code>: `1` for positive, `0` for zero and `-1` for negative.

#### Parameters
<code><var>number</var></code> is a numeric expression.

#### Errors
<code><var>number</var></code> has a string value: <samp>Type mismatch</samp>.
SIN
	
### SIN
***
<code><var>sine</var> <b>= SIN(</b><var>angle</var><b>)</b></code>

Returns the sine of <code><var>angle</var></code>.

#### Parameters
<code><var>angle</var></code> is a numeric expression giving the angle in radians.

#### Errors
<code><var>angle</var></code> has a string value: <samp>Type mismatch</samp>.
	
### SQR
***
<code><var>root</var> <b>= SQR(</b><var>number</var><b>)</b></code>

Returns the square root of <code><var>number</var></code>.

#### Parameters
<code><var>number</var></code> is a numeric expression.

#### Errors
<code><var>number</var></code> has a string value: <samp>Type mismatch</samp>
	
### STR$
***
<code><var>repr</var> <b>= STR$(</b><var>number</var><b>)</b></code>

Returns the string representation of <code><var>number</var></code>.

#### Parameters
<code><var>number</var></code> is a numeric expression.

#### Errors
<code><var>number</var></code> has a string value: <samp>Type mismatch</samp>.

### TAN
***
<code><var>tangent</var> <b>= TAN(</b><var>angle</var><b>)</b></code>

Returns the tangent of <code><var>angle</var></code>.

#### Parameters
<code><var>angle</var></code> is a numeric expression giving the angle in radians.

#### Errors
<code><var>angle</var></code> has a string value: <samp>Type mismatch</samp>.

### USR
***
<code><var>value</var> <b>= USR</b>[<var>n</var>]<b>(</b><var>expr</var><b>)</b></code>

Calls a machine-code function and returns its return value.

#### Parameters
* <code><var>n</var></code> is a digit `<b>0</b> to <b>9</b>`.
* <code><var>expr</var></code> is an expression.

#### Errors
<code><var>n</var></code> is not a digit `[0 to 9]`: <samp>Syntax error</samp>.
VAL
	
### VAL
***
<code><var>value</var> <b>= VAL(</b><var>string</var><b>)</b></code>

Returns the numeric value of the string expression <code><var>string</var></code>. Parsing stops as soon as the first character is encountered that cannot be part of a number. If no characters are parsed, `VAL` returns zero. See the section on [numeric literals](#Numeric-literals) for the recognised number formats.

#### Notes
Spaces before a number are ignored: `VAL(" 10")` returns `10`. But unlike Microsoft BASIC, spaces inside a number are not ignored.

#### Errors
<code><var>string</var></code> has a number value: <samp>Type mismatch</samp>.

### VAL$
***
<code><var>repr</var> <b>= VAL$(</b><var>string</var><b>)</b></code>

Evaluates a <code><var>string</var></code> as a string expression. For example

```
10 INPUT a$, x$
20 PRINT VAL$ a$
```
The string value assigned to `a$` should be an expression using `x$`. For example, `"x$+x$"`. A string value is then assigned to `x$`, for example `"yo"`. `VAL$` strips the quotes of the value of `a$` to get `x$+x$` and evaluates it using the value assigned to `x$` displaying the result `yoyo`.

#### Notes
This function is not present in Microsoft BASIC. It is seldom used and may be removed in a future release.

## Statements
### `BLOAD`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `BSAVE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `CALL`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `CLEAR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `CLOSE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `CLS`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `COLOR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `CONT`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `COPY`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `DATA`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `DEF FN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `DELETE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `DIM`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `EDIT`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `END`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `ERROR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `FILES`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `FOR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `GOSUB`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `GOTO`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `IF`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `INPUT`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `KILL`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `LET`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `LINE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `LIST`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `LOAD`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `LOCATE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `MKDIR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `NAME`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `NEW`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `NEXT`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `ON ERROR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `OPEN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `OUT`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `PALETTE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `POKE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `PRINT`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `RANDOMIZE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `READ`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `REM`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `RENUM`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `RETURN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `RMDIR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `RUN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `SAVE`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `SCREEN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `SOUND`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `STOP`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `TRON` and `TROFF`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `WAIT`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

## Errors and messages

### Errors

1. `NEXT without FOR`

   A `NEXT` statement has been encountered for which no matching `FOR` can be found.

2. `Syntax error`

   The BASIC syntax is incorrect. A statement or expression has been mistyped or called in one of many incorrect ways. This error is also raised on a DATA line if a READ statement encounters a data entry of an incorrect format.

3. `RETURN without GOSUB`

   A `RETURN` statement has been encountered for which no `GOSUB` call has been made.

4. `Out of DATA`

   A READ statement is attempting to read more data entries than can be found from the current `DATA` location onward.

5. `Illegal function call`

   A statement, function or operator has been called with parameters outside the accepted range. This error is also raised for a large variety of other conditions – check the reference for the statement or function called.

6. `Overflow`

   A numeric expression result or intermediate value is too large for the required number format.

7. `Out of memory`

   There is not enough free BASIC memory to complete the operation. Too much memory is consumed by the program; variables, arrays and strings, or execution stacks for loops, subroutines or user-defined functions.

8. `Undefined line number`

   A reference is made to a line number that does not exist in the program.

9. `Subscript out of range`

   An array index (subscript) is used that is outside the range reserved for that array by the DIM statement.

10. `Undefined variable`

    A simple variable has been used without assigning it a value, or a control variable has been used with `NEXT` without first setting it up in a `FOR` statement, or a subscripted value has been used before dimensioning the array with `DIM`.

11. `Address out of range`

    The value specified in a `CLEAR` statement is either too big or too small.

12. `Statement missing`

    A jump has been attempted to a statement that no longer exists.

13. `Type mismatch`

    The expression used is of a type that cannot be converted to the required type for the function or statement. Most commonly, this is raised if a string argument is supplied to a statement or function that expects a number, or vice versa.

14. `Out of screen`

    INPUT has generated more than 23 lines in the lower part of the screen.

15. `Bad I/O device`

    File handling report.

16. `Undefined stream`

    Attempted to read or write from a stream that has not been defined with an `OPEN` statement.

17. `Undefined channel`

    Attempted to open a stream to an unrecognized channel.

18. `Undefined user function`

    The `FN` function is called with a function name for which no definition was made by a `DEF FN` statement.

19. `Line buffer overflow`

    There is not enough memory space left to enter the new program line.

20. `FOR Without NEXT`

    A `FOR` statement has been encountered for which no matching `NEXT` statement can be found.

21. `File not found`

    A named file on a disk device cannot be found.

22. `Input past end`

    An attempt is made to retrieve input from a file that has passed its end of file.

23. `Path not found`

    An `OPEN`, `MKDIR`, `RMDIR`, or `CHDIR` statement is executed referring to a (parent) path that does not exist on the disk device.

### Other messages

`Break` Program execution interrupted.

`Ok` Progam execution finished.

`Ready` Restart is complete



