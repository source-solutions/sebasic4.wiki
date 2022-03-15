* [Metasyntax](#Metasyntax)
* [Definitions](#Definitions)
* [Literals](#Literals)
  * [String literals](#String-literals)
  * [Numeric literals](#Numeric-literals)
* [Variables](#Variables)
  * [Types](#Types)
  * [Arrays](#Arrays)
* [Operators](#Operators)
  * [Order of precedence](#order-of-precedence)
  * [Mathematical operators](#mathematical-operators)
  * [String operators](#string-operators)
  * [Relational operators](#relational-operators)
  * [Bitwise operators](#bitwise-operators)
* [Functions](#Functions)
  * [ABS](#ABS), [ACOS](#ACOS), [ASC](#ASC), [ASIN](#ASIN), [ATAN](#ATAN), [CHR$](#CHR), [COS](#COS), [DEEK](#DEEK), [EXP](#EXP), [FIX](#FIX), [FN](#FN), [INKEY$](#INKEY), [INP](#INP), [INSTR](#INSTR), [INT](#INT), [LEFT$](#LEFT), [LEN](#LEN), [LOG](#LOG), [MID$](#MID), [PEEK](#PEEK), [RIGHT$](#RIGHT), [RND](#RND), [SGN](#SGN), [SIN](#SIN), [SQR](#SQR), [STR$](#STR), [STRING$](#STRING), [TAN](#TAN), [USR](#USR), [VAL](#VAL), [VAL$](#VAL-1)
* [Statements](#Statements)
  * [BLOAD](#BLOAD), [BSAVE](#BSAVE), [CALL](#CALL), [CHDIR](#CHDIR), [CLEAR](#CLEAR), [CLOSE](#CLOSE), [CLS](#CLS), [COLOR](#COLOR), [CONT](#CONT), [COPY](#COPY), [DATA](#DATA), [DEF FN](#DEF-FN), [DELETE](#DELETE), [DIM](#DIM), [DOKE](#DOKE), [EDIT](#EDIT), [ELSE](#ELSE), [END](#END), [ERROR](#ERROR), [FILES](#FILES), [FOR](#FOR), [GOSUB](#GOSUB), [GOTO](#GOTO), [IF](#IF), [INPUT](#INPUT), [KEY](#KEY), [KILL](#KILL), [LET](#LET), [LINE](#LINE), [LIST](#LIST), [LOAD](#LOAD), [LOCATE](#LOCATE), [MERGE](#MERGE), [MKDIR](#MKDIR), [NAME](#NAME), [NEW](#NEW), [NEXT](#NEXT), [OLD](#OLD), [ON](#ON), [ON ERROR](#ON-ERROR), [OPEN](#OPEN), [OUT](#OUT), [PALETTE](#PALETTE), [POKE](#POKE), [PRINT](#PRINT), [RANDOMIZE](#RANDOMIZE), [READ](#READ), [REM](#REM), [RENUM](#RENUM), [RMDIR](#RMDIR), [RUN](#RUN), [SAVE](#SAVE), [SCREEN](#SCREEN), [SEEK](#SEEK), [SOUND](#SOUND), [STOP](#STOP), [TRACE](#TRACE), [WAIT](#WAIT), [WEND](#WEND), [WHILE](#WHILE) 
* [Errors and messages](#Errors-and-messages)
  * [Errors](#errors-76)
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

A _line number_ is a whole number in the range `[1 to 16383]`. Note that Microsoft BASIC supports line numbers in the range `[0 to 65529]`. 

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
Arrays are indexed with round brackes. Multidimensional arrays are specified by separating the indeces with commas: `A(0, 0)`, `A(0, 0, 0)`, and so on.

By default, arrays are indexed from `1`. In Microsoft BASIC arrays are indexed from `0`, but this can be changed using `OPTION BASE 1`.

Arrays can be allocated by specifying the largets allowed index using [DIM](#DIM).  Unlike Microsoft BASIC, if all indeces of the array are `10` or less, they _must_ be explicitly allocated. Also, it is not necessary to perform any actions beofre re-allocating an array.

Multi-dimensional arrays are stored in column-major order, such that `A(2, 0)` immediately follows `A(1,0)`.

## Operators

### Order of precedence

The order of precedence of operators is as follows, from tightly bound (high precedence) to loosely bound (low precedence):

10\. `^` \
9\. `*` `/` \
8\. `\` \
7\. `MOD` \
6\. `+` `-` (unary and binary) \
5\. `=` `<>` `<` `>` `<=` `>=` \
4\. `NOT` (unary) \
3\. `AND` \
2\. `OR` \
1\. `XOR`

Unlike Microsoft BASIC, `EQV` and `IMP` are not currently supported. SE Basic IV converts the alternates for _not equal_ (`><`), _greater than or equal_ (`=<`) or _less than or equal_ (`=>`) to standard notation.

Expressions within parentheses `()` are evaluated first. All binary operators are left-associative: operators of equal precedence are evaluated left to right.

#### Examples

* Exponentiation is more tightly bound than negation: `-1^2 = -(1^2) = -1` but `(-1)^2 = 1`.
* Exponentiation is left-associative: `2^3^4 = (2^3)^4 = 4096`.

#### Errors

* If any operator other than `+`, `-` or `NOT` is used without a left operand, an error is raised.
* At the end of a statement, if any operator is used without a right operand, an error is raised. If this occurs elsewhere inside a statement, such as within brackets, an error is raised.

### Mathematical operators

Mathematical operators operate on numeric expressions only. Note however that `+` can take the role of the [string concatenation](#string-concatenation) operator if both operands are strings.

Code|Operation|Result
---|---|----
`x ^ y`|Exponentiation|`x` raised to the power of `y`
`x * y`|Multiplication|Product of `x` and `y`
`x / y`|Division|Quotient of `x` and `y`
`x \ y`|Truncated division|Integer quotient of `x` and `y`
`x MOD y`|Modulo|Integer remainder of `x` by `y` (with the sign of `x`)
`x + y`|Addition|Sum of `x` and `y`
`x - y`|Subtraction|Difference of `x` and `y`
`+ y`|Unary Plus|Value of `y`
`- y`|Negation|Negative value of `y`

#### Notes

The expression `0^0` will return `1` and not raise an error, even though, mathematically, raising zero to the zeroeth power is undefined.

#### Errors

* If either operand is a string, an error will be raised. The exception is `+` which will only raise Type mismatch if either but not both operands are strings.
* If `y=0`, `x / y`, `x MOD y` and `x \ y` will raise an error.
* If `x=0` and `y<0`, `x^y` will raise an error.
* If the result of any operation is too large to fit in a floating-point data type, an error is raised.
* If operands or result of `\` or `MOD` are not in `[-32768 to 32767]`, an error is raised.

### String operators

Code|Operation|Result
---|---|----
`x$ + y$` | Concatenation | The contents of `x$` followed by the contents of `y$`
`x$ * y` | Repetition | The contents of `x$` is repeated `y` times. If `y` is negative, the result is mirrored.
`x$ AND y` | Selection | If `y` is zero, the result is an empty string, otherwise `x$`

### Relational operators

Relational operators can operate on numeric as well as string operands; however, if one operand is string and the other numeric, an error is raised.

Relational operators return either `0` (for false) or `-1` for true.


Code|Operation|Result
---|---|---
`=`|Equal|True if `a` equals `b`, false otherwise.
`<>` (`><`)|Not equal|False if `a` equals `b`, true otherwise.
`<`|Less than|True if `a` is less than `b`, false otherwise.
`>`|Greater than|True if `a` is greater than `b`, false otherwise.
`<=` (`=<`)|Less than or equal|False if `a` is greater than `b`, true otherwise.
`>=` (`=>`)|Greater than or equal|False if `a` is less than `b`, true otherwise.

When operating on numeric operands, both operands are compared as floating-point numbers according to the usual ordering of numbers. The equals operator tests for equality to within machine precision for the highest-precision of the two operator types.

When comparing strings, the ordering is as follows.

* Two strings are equal only if they are of the same length and every character code of the first string agrees with the corresponding character code of the second. This includes any whitespace or unprintable characters.
* Each character position of the strings is compared starting with the leftmost character. When a pair of different characters is encountered, the string with the character of lesser [code point](#code-poin) is less than the string with the character of greater code point.
* If the strings are of different length, but equal up to the length of the shorter string, then the shorter string is less than the longer string.

Note: the tokenizer converts the symbols `><`, `=>` and `=<` to `<>`, `>=` and `<=` respectively.

### Bitwise operators

SE Basic IV has no Boolean type and does not implement Boolean operators. It does, however, implement bitwise operators. In direct mode, SE Basic IV enables characters to be used as a subsitute for typing the operator name.

Character|Code
---|---
`~`|`NOT`
`&`|`AND`
`\|`|`OR`

Bitwise operators operate on numeric expressions only. Floating-point operands are rounded to integers before being used.

Code|Operation|Result
---|---|---
`NOT y`|Complement|`-y-1`
`x AND y`|Bitwise conjunction|The bitwise `AND` of `x` and `y`
`x OR y`|Bitwise disjunction|The bitwise `OR` of `x` and `y`
`x XOR y`|Bitwise exclusive or|The bitwise `XOR` of `x` and `y`

These operators can be used as Boolean operators only if `-1` is used to represent _true_ while `0` represents false. Note that SE Basic IV represents negative integers using the two's complement, so `NOT 0 = -1`. The Boolean interpretation of bitwise operators is given in the table below.

Code|Operation|Result
`NOT y`|Logical negation|True if `y` is false and vice versa
`x AND y`|Conjunction|Only true if both `x` and `y` are true
`x OR y`|Disjunction|Only false if both `x` and `y` are false
`x XOR y`|Exclusive or|True if the truth values of `x` and `y` differ

Be aware that when used on integers other than `0` and `-1`, bitwise operators can not be interpreted as Boolean operators. For example, `2 AND 1` returns `0`.

#### Errors

If either (but not both) operands to a concatenation are numeric, an error will be raised.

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

### DEEK
***
<code><var>value</var> <b>= DEEK(</b><var>address</var><b>)</b></code>

Returns the 16-bit value of the memory at  <code><var>segment</var> * 16 + <var>address</var></code> where <code><var>segment</var></code>
 is the current segment set with [DEF SEG](#DEF-SEG).

#### Parameters
<code><var>address</var></code> is a numeric expression in `[-32768 to 65535]`. Negative values are interpreted as their two's complement.

### EXP
***
<code><var>y</var> <b>= EXP(</b><var>x</var><b>)</b></code>

Returns the exponential of <code><var>x</var></code>, that is `e` to the power <code><var>x</var></code>.

#### Parameters
<code><var>x</var></code> is a number- valued expression.

#### Errors
* <code><var>x</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>x</var></code> is larger than the natural logarithm of the maximum single-precision value: <samp>Overflow</samp>.

### FIX
***
<code><var>whole</var> <b>= FIX(</b><var>number</var><b>)</b></code>

Returns a <code><var>number</var></code> truncated towards zero.

#### Parameters
<code><var>number</var></code> is a numeric expression.

#### Notes
`FIX` truncates towards zero: it removes the fractional part. By contrast, [`INT`](#INT) truncates towards negative infinity.

#### Errors
* <code><var>number</var></code> is a string expression: <samp>Type mismatch</samp>.

### FN
***
<code><var>result</var> <b>= FN</b>[ ]<var>name</var> [<b>(</b><var>arg_0</var> [<b>,</b> <var>arg_1</var>] ...<b>)</b></code>

Evaluates the user-defined function previously defined with [DEF FN](#DEF-FN) <var>name</var></code>. Spaces between `FN` and <code><var>name</var></code> are required.

#### Parameters
* <code><var>name</var></code> is the name of a previously defined function.
* <code><var>arg_0</var>, <var>arg_1</var>, ...</code> are expressions, given as parameters to the function.

#### Notes
* In Microsoft BASIC, spaces between `FN` and <code><var>name</var></code> are optional.
* Unlike Microsoft BASIC, in SE Basic IV, functions can be called recursively, albeit without tail call optimization.

#### Errors
* No function named <code><var>name</var></code> is defined: <samp>Undefined user function</samp>.
* The number of parameters differs from the function definition: <samp>Syntax error</samp>.
* The type of one or more parameters differs from the function definition: <samp>Type mismatch</samp>.
* The return type is incompatible with the function name's sigil: <samp>Type mismatch</samp>.

### INKEY$
***
<code><var>key</var> <b>= INKEY$</b> [ #<var>file_num</var>]</code>

Returns one character from the stream <var>file_num</var>. If no stream is specified, returns one key-press from the keyboard buffer. If the keyboard buffer is empty, returns the empty string. Otherwise, the return value is a one-character string holding the [e-ASCII]() code of the pressed key.

#### Notes
* When a function key <kbd>F1</kbd> to <kbd>F15</kbd> is pressed, `INKEY$` will return the letters of the associated macro unless it's been set to empty with the [KEY](#KEY) statement, in which case it returns the e-ASCII code for the function key.

### INP
***
<code><var>code</var> <b>= INP</b>(<var>port</var>)</code>

Returns the value of a machine port.

#### Parameters
<var>port</var> is a numeric expression in `[0 to 65535]`.

### INSTR
***
<code><var>position</var> <b>= INSTR</b>([<var>start</var>,] <var>parent</var>, <var>chlid</var>)</code>

Returns the location of the first occurrence of the substring <var>chlid</var> in <var>parent</var>.

#### Parameters
* <var>parent</var> and <var>child</var> are string expressions.
* <var>start</var> is a numeric expression in `[1 to 255]`, specifying the starting position from where to look; if not specified, the search starts at character 1.

#### Notes
* If <var>child</var> is not a substring of <var>parent</var> occurring at or before start, `INSTR` returns `0`.
* If the <var>start</var> index is `0` (instead of `1`), it still searches from the beginning.
* If <var>child</var> is empty, it is found right away at the <var>start</var> index.

#### Errors
* <var>start</var> has a string value or parent or child have numeric values: <samp>Type mismatch</samp>.
* <var>start</var> is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <var>start</var> is not in `[1 to 255]`: <samp>Illegal function call</samp>.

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

### LEFT$
***
<code><var>child</var> <b>= LEFT$(</b><var>parent</var>, <var>num_chars</var><b>)</b></code>
...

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

### MID$
***
<code><var>substring</var> <b>= MID$(</b><var>string</var>, <var>position</var> [, <var>length</var>]<b>)</b></code>
...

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

### RIGHT$
***
<code><var>child</var> <b>= RIGHT$(</b><var>parent</var>, <var>num_chars</var><b>)</b></code>
...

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

### STRING$
***
<code><var>string</var> <b>= STRING$(</b><var>length</var>, <var>char</var><b>)</b></code>

Returns a string of <code><var>length</var></code> times the character <code><var>char</var></code>.

#### Parameters
* If <code><var>char</var></code> is a numeric expression, it must be in `[0 to 255]` and is interpreted as the [code point](#code-point) of the character.
* If <code><var>char</var></code> is a string expression, its first character is used.

#### Errors
* <code><var>length</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>char</var></code> is the empty string: <samp>Illegal function call</samp>.
* <code><var>char</var></code> or <code><var>length</var></code> is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>char</var></code> or <code><var>length</var></code> is not in `[0 to 255]`: <samp>Illegal function call</samp>.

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

Returns the numeric value of the string expression <code><var>string</var></code>. See the section on [numeric literals](#Numeric-literals) for the recognised number formats.

#### Notes
* Spaces before a number are ignored: `VAL(" 10")` returns `10`. But unlike Microsoft BASIC, spaces inside a number are not ignored.
* Unlike Microsoft BASIC, expressions inside the string expression are also evaluated. For example, `VAL "5+5"` returns 10 and `VAL "foo"` returns the value of variable `foo`.
* Expressions between curly braces `{` and `}` are not evaluated, but their syntax is checked upon entering. They are interpreted as strings that can be passed to VAL for actual evaluation.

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
* This function is not present in Microsoft BASIC. It is very useful for creating recursive functions, if used together with `AND` applied to string arguments, allowing for selective evaluation.
* Expressions between curly braces `{` and `}` are not evaluated, but their syntax is checked upon entering. They are interpreted as strings that can be passed to VAL$ for actual evaluation.

## Statements
### BLOAD
***
<code><b>BLOAD</b> <var>file_spec</var> <b>,</b> <var>offset</var></code>

Loads a memory image file into memory.

#### Parameters
* The string expression <code><var>file_spec</var></code> is a valid [file specification](#file-specification) indicating the file to read the memory image from.
* <code><var>offset</var></code> is a numeric expression in the range `[-32768 to 65535]`. It indicates an offset in the current  [DEF SEG](#DEF-SEG) segment where the file is to be stored. If not specified, the offset stored in the  [BSAVE](#BSAVE) file will be used. If negative, its two's complement will be used.

#### Errors
* The loaded file is not in <code>BSAVE</code> format: <samp>Bad file mode</samp>.
* <code><var>file_spec</var></code> contains disallowed characters: <samp>Bad file number</samp> (on <code>CAS1:</code>); <samp>Bad file name</samp> (on disk devices).
* <code><var>file_spec</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>offset</var></code> is not in the range `[-32768 to 65535]`: <samp>Overflow</samp>.

### BSAVE
***
<code><b>BSAVE</b> <var>file_spec</var><b>,</b> <var>offset</var><b>,</b> <var>length</var></code>

Saves a region of memory to an image file.

#### Parameters
* The string expression <code><var>file_spec</var></code> is a valid [file specification](#file-specification) indicating the file to write to.
* <code><var>offset</var></code> is a numeric expression in the range `[-32768 to 65535]` indicating the offset into the current [DEF SEG](#DEF-SEG"> segment from where to start reading.
* <code><var>length</var></code> is a numeric expression in the range `[-32768 to 65535]` indicating the number of bytes to read.
* If <code><var>offset</var></code> or <code><var>length</var></code> are negative, their two's complement will be used.

#### Errors
* <code><var>file_spec</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>file_spec</var></code> contains disallowed characters: <samp>Bad file number</samp> (on <code>CAS1:</code>); <samp>Bad file name</samp> (on disk devices).
* <code><var>offset</var></code> is not in the range `[-32768 to 65535]`: <samp>Overflow</samp>.
* <code><var>length</var></code> is not in the range `[-32768 to 65535]`: <samp>Overflow</samp>.

### CALL
***
<code><b>CALL</b> <var>address_var</var> [<b>(</b> <var>p0</var> [<b>,</b> <var>p1</var>] ... <b>)</b>]</code>

Executes a machine language subroutine.

#### Parameters
* <code><var>address_var</var></code> is a numeric variable.
* <code><var>p0</var>, <var>p1</var>, ...</code> are variables.

#### Errors
* <code><var>address_var</var></code> is a string variable: <samp>Type mismatch</samp>.
* <code><var>address_var</var></code> is a literal: <samp>Syntax error</samp>.

### CHDIR
***
<code><b>CHDIR</b> <var>dir_spec</var></code>

Change the current folder on a disk device to <code><var>dir_spec</var></code>. Each disk device has its own current folder.

#### Parameters
* The string expression <code><var>dir_spec</var></code> is a valid [file specification](#file-specification) indicating an existing folder on a disk device.

#### Errors
* No matching path is found: <samp>Path not found</samp>.
* <code><var>dir_spec</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>dir_spec</var></code> is empty: <samp>Bad file name</samp>.

### CLEAR
***
<code><b>CLEAR</b> [<var>mem_limit</var>]</code>

Clears all variables, arrays, [DEF FN](#DEF-FN) user functions. Closes all files. Turns off all sound. Resets [PLAU](#PLAY) state and sets music to foreground. Clears all [ON ERROR](#ON-ERROR) traps. Resets [ERR](#ERR) and [ERL](#ERL) to zero. Switches off all events. Turns [MOUSE](#MOUSE) and [STRIG](#STRIG) off. Resets the random number generator. Clears the loop stack. Resets the [DRAM](#DRAW) state and the current graphics position.

#### Parameters
<code><var>mem_limit</var></code> specifies the upper limit of usable memory. Default is previous memory size. Default memory size is 65535.

#### Notes
* If called inside a [FOR](#FOR) to [NEXT](#NEXT) or [WHILE](#WHILE) to [WEND](#WEND) loop, an error will be raised at the `NEXT` or `WEND` statement, since the loop stacks have been cleared.

#### Errors
* Any of the arguments has a string value: <samp>Type mismatch</samp>.
* <code><var>mem_limit</var></code>, <code><var>stack_size</var></code> are not in `[-32768 to 65535]`: <samp>Overflow</samp>.
* <code><var>mem_limit</var></code> or <code><var>stack_size</var></code> equal <code>0</code>: <samp>Illegal function call</samp>.
* <code><var>mem_limit</var></code> equals <code>-1</code> or <code>65535</code>: <samp>Out of memory</samp>.
* <code><var>mem_limit</var></code> or <code><var>expr</var></code> are too low: <samp>Out of memory</samp>.

### CLOSE
***
<code><b>CLOSE</b> [[<b>#</b>] <var>file_0</var> [<b>,</b> [<b>#</b>] <var>file_1</var>] ...]</code>

Closes files. If no file numbers are specified, all open files are closed. The hash (`#`) is optional and has no effect.

#### Parameters
* <code><var>file_1</var>, <var>file_2</var>, ...</code> are numeric expressions yielding file numbers.

#### Notes
* No error is raised if the specified file numbers were not open.

#### Errors
* <code><var>file_1</var>, <var>file_2</var>, ...</code> are not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>file_1</var>, <var>file_2</var>, ...</code> are not in `[0 to 255]`: <samp>Illegal function call</samp>.
* <code><var>file_1</var>, <var>file_2</var>, ...</code> have a string value: <samp>Type mismatch</samp>.
* The statement ends in a comma, <samp>Missing operand</samp>.
* If an error occurs, only the files before the erratic value are closed.

### CLS
***
<code><b>CLS</b> [<var>x</var>]</code>

Clears the screen or part of it. If <code><var>x</var></code> is not specified, in SCREEN 0 the text view region is cleared; in other screens, the graphics view region is cleared. The comma is optional and has no effect.

#### Parameters
<code><var>x</var></code> is a numeric valued expression that determines what is cleared:
* If <code><var>x</var> = 0</code>, the whole screen is cleared.
* If <code><var>x</var> = 1</code>, the graphics view region is cleared.
* If <code><var>x</var> = 2</code>, the text view region is cleared.

#### Errors
* <code><var>x</var></code> is has a string value: <samp>Type mismatch</samp>.
* <code><var>x</var></code> is not in `[-32768 to 32767]`: <samp>Overflow</samp> .
* <code><var>x</var></code> is not in `[0, 1, 2]`: <samp>Illegal function call</samp>.
* If an error occurs, the screen is not cleared.

### COLOR
***
<code><b>COLOR</b> [<var>foreground</var>] [<b>,</b> [<var>background</var>] [<b>,</b> <var>border</var>]]</code>

Changes the current foreground and background attributes. All new characters printed will take the newly set attributes. Existing characters on the screen are not affected.

#### Parameters
* <code><var>foreground</var></code> is a numeric expression in `[0 to 15]`. This specifies the new foreground attribute.
* <code><var>background</var></code> is a numeric expression in `0 to 15`. This specifies the new background attribute.
* <code><var>border</var></code> is a numeric expression in `[0 to 15]` specifying the border attribute.  It is taken `MOD 8`: Values `8 to 15` produce the same colour as `0 to 7`.

#### Textmode attributes
<table> <tr><th rowspan="2" colspan="2"></th><th colspan="8">Background attribute</th></tr> <tr> <th>0</th> <th>1</th> <th>2</th> <th>3</th> <th>4</th> <th>5</th> <th>6</th> <th>7</th> </tr> <tr><th rowspan="32">FG</th>  <th>0</th> <td><code>00</code> <b><span style="color: #000000; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td>`10` <b><span style="color: #000000; background-color:#0000aa;">X</span><span style="color: #000000; background-color:#0000aa;">X</span></b> </td> <td><code>20</code> <b><span style="color: #000000; background-color:#00aa00;">X</span><span style="color: #000000; background-color:#00aa00;">X</span></b> </td> <td><code>30</code> <b><span style="color: #000000; background-color:#00aaaa;">X</span><span style="color: #000000; background-color:#00aaaa;">X</span></b> </td> <td><code>40</code> <b><span style="color: #000000; background-color:#aa0000;">X</span><span style="color: #000000; background-color:#aa0000;">X</span></b> </td> <td><code>50</code> <b><span style="color: #000000; background-color:#aa00aa;">X</span><span style="color: #000000; background-color:#aa00aa;">X</span></b> </td> <td><code>60</code> <b><span style="color: #000000; background-color:#aa5500;">X</span><span style="color: #000000; background-color:#aa5500;">X</span></b> </td> <td><code>70</code> <b><span style="color: #000000; background-color:#aaaaaa;">X</span><span style="color: #000000; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>1</th> <td><code>01</code> <b><span style="color: #0000aa; background-color:#000000;">X</span><span style="color: #0000aa; background-color:#000000;">X</span></b> </td> <td><code>11</code> <b><span style="color: #0000aa; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>21</code> <b><span style="color: #0000aa; background-color:#00aa00;">X</span><span style="color: #0000aa; background-color:#00aa00;">X</span></b> </td> <td><code>31</code> <b><span style="color: #0000aa; background-color:#00aaaa;">X</span><span style="color: #0000aa; background-color:#00aaaa;">X</span></b> </td> <td><code>41</code> <b><span style="color: #0000aa; background-color:#aa0000;">X</span><span style="color: #0000aa; background-color:#aa0000;">X</span></b> </td> <td><code>51</code> <b><span style="color: #0000aa; background-color:#aa00aa;">X</span><span style="color: #0000aa; background-color:#aa00aa;">X</span></b> </td> <td><code>61</code> <b><span style="color: #0000aa; background-color:#aa5500;">X</span><span style="color: #0000aa; background-color:#aa5500;">X</span></b> </td> <td><code>71</code> <b><span style="color: #0000aa; background-color:#aaaaaa;">X</span><span style="color: #0000aa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>2</th> <td><code>02</code> <b><span style="color: #00aa00; background-color:#000000;">X</span><span style="color: #00aa00; background-color:#000000;">X</span></b> </td> <td><code>12</code> <b><span style="color: #00aa00; background-color:#0000aa;">X</span><span style="color: #00aa00; background-color:#0000aa;">X</span></b> </td> <td><code>22</code> <b><span style="color: #00aa00; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>32</code> <b><span style="color: #00aa00; background-color:#00aaaa;">X</span><span style="color: #00aa00; background-color:#00aaaa;">X</span></b> </td> <td><code>42</code> <b><span style="color: #00aa00; background-color:#aa0000;">X</span><span style="color: #00aa00; background-color:#aa0000;">X</span></b> </td> <td><code>52</code> <b><span style="color: #00aa00; background-color:#aa00aa;">X</span><span style="color: #00aa00; background-color:#aa00aa;">X</span></b> </td> <td><code>62</code> <b><span style="color: #00aa00; background-color:#aa5500;">X</span><span style="color: #00aa00; background-color:#aa5500;">X</span></b> </td> <td><code>72</code> <b><span style="color: #00aa00; background-color:#aaaaaa;">X</span><span style="color: #00aa00; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>3</th> <td><code>03</code> <b><span style="color: #00aaaa; background-color:#000000;">X</span><span style="color: #00aaaa; background-color:#000000;">X</span></b> </td> <td><code>13</code> <b><span style="color: #00aaaa; background-color:#0000aa;">X</span><span style="color: #00aaaa; background-color:#0000aa;">X</span></b> </td> <td><code>23</code> <b><span style="color: #00aaaa; background-color:#00aa00;">X</span><span style="color: #00aaaa; background-color:#00aa00;">X</span></b> </td> <td><code>33</code> <b><span style="color: #00aaaa; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>43</code> <b><span style="color: #00aaaa; background-color:#aa0000;">X</span><span style="color: #00aaaa; background-color:#aa0000;">X</span></b> </td> <td><code>53</code> <b><span style="color: #00aaaa; background-color:#aa00aa;">X</span><span style="color: #00aaaa; background-color:#aa00aa;">X</span></b> </td> <td><code>63</code> <b><span style="color: #00aaaa; background-color:#aa5500;">X</span><span style="color: #00aaaa; background-color:#aa5500;">X</span></b> </td> <td><code>73</code> <b><span style="color: #00aaaa; background-color:#aaaaaa;">X</span><span style="color: #00aaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>4</th> <td><code>04</code> <b><span style="color: #aa0000; background-color:#000000;">X</span><span style="color: #aa0000; background-color:#000000;">X</span></b> </td> <td><code>14</code> <b><span style="color: #aa0000; background-color:#0000aa;">X</span><span style="color: #aa0000; background-color:#0000aa;">X</span></b> </td> <td><code>24</code> <b><span style="color: #aa0000; background-color:#00aa00;">X</span><span style="color: #aa0000; background-color:#00aa00;">X</span></b> </td> <td><code>34</code> <b><span style="color: #aa0000; background-color:#00aaaa;">X</span><span style="color: #aa0000; background-color:#00aaaa;">X</span></b> </td> <td><code>44</code> <b><span style="color: #aa0000; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>54</code> <b><span style="color: #aa0000; background-color:#aa00aa;">X</span><span style="color: #aa0000; background-color:#aa00aa;">X</span></b> </td> <td><code>64</code> <b><span style="color: #aa0000; background-color:#aa5500;">X</span><span style="color: #aa0000; background-color:#aa5500;">X</span></b> </td> <td><code>74</code> <b><span style="color: #aa0000; background-color:#aaaaaa;">X</span><span style="color: #aa0000; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>5</th> <td><code>05</code> <b><span style="color: #aa00aa; background-color:#000000;">X</span><span style="color: #aa00aa; background-color:#000000;">X</span></b> </td> <td><code>15</code> <b><span style="color: #aa00aa; background-color:#0000aa;">X</span><span style="color: #aa00aa; background-color:#0000aa;">X</span></b> </td> <td><code>25</code> <b><span style="color: #aa00aa; background-color:#00aa00;">X</span><span style="color: #aa00aa; background-color:#00aa00;">X</span></b> </td> <td><code>35</code> <b><span style="color: #aa00aa; background-color:#00aaaa;">X</span><span style="color: #aa00aa; background-color:#00aaaa;">X</span></b> </td> <td><code>45</code> <b><span style="color: #aa00aa; background-color:#aa0000;">X</span><span style="color: #aa00aa; background-color:#aa0000;">X</span></b> </td> <td><code>55</code> <b><span style="color: #aa00aa; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>65</code> <b><span style="color: #aa00aa; background-color:#aa5500;">X</span><span style="color: #aa00aa; background-color:#aa5500;">X</span></b> </td> <td><code>75</code> <b><span style="color: #aa00aa; background-color:#aaaaaa;">X</span><span style="color: #aa00aa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>6</th> <td><code>06</code> <b><span style="color: #aa5500; background-color:#000000;">X</span><span style="color: #aa5500; background-color:#000000;">X</span></b> </td> <td><code>16</code> <b><span style="color: #aa5500; background-color:#0000aa;">X</span><span style="color: #aa5500; background-color:#0000aa;">X</span></b> </td> <td><code>26</code> <b><span style="color: #aa5500; background-color:#00aa00;">X</span><span style="color: #aa5500; background-color:#00aa00;">X</span></b> </td> <td><code>36</code> <b><span style="color: #aa5500; background-color:#00aaaa;">X</span><span style="color: #aa5500; background-color:#00aaaa;">X</span></b> </td> <td><code>46</code> <b><span style="color: #aa5500; background-color:#aa0000;">X</span><span style="color: #aa5500; background-color:#aa0000;">X</span></b> </td> <td><code>56</code> <b><span style="color: #aa5500; background-color:#aa00aa;">X</span><span style="color: #aa5500; background-color:#aa00aa;">X</span></b> </td> <td><code>66</code> <b><span style="color: #aa5500; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>76</code> <b><span style="color: #aa5500; background-color:#aaaaaa;">X</span><span style="color: #aa5500; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>7</th> <td><code>07</code> <b><span style="color: #aaaaaa; background-color:#000000;">X</span><span style="color: #aaaaaa; background-color:#000000;">X</span></b> </td> <td><code>17</code> <b><span style="color: #aaaaaa; background-color:#0000aa;">X</span><span style="color: #aaaaaa; background-color:#0000aa;">X</span></b> </td> <td><code>27</code> <b><span style="color: #aaaaaa; background-color:#00aa00;">X</span><span style="color: #aaaaaa; background-color:#00aa00;">X</span></b> </td> <td><code>37</code> <b><span style="color: #aaaaaa; background-color:#00aaaa;">X</span><span style="color: #aaaaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>47</code> <b><span style="color: #aaaaaa; background-color:#aa0000;">X</span><span style="color: #aaaaaa; background-color:#aa0000;">X</span></b> </td> <td><code>57</code> <b><span style="color: #aaaaaa; background-color:#aa00aa;">X</span><span style="color: #aaaaaa; background-color:#aa00aa;">X</span></b> </td> <td><code>67</code> <b><span style="color: #aaaaaa; background-color:#aa5500;">X</span><span style="color: #aaaaaa; background-color:#aa5500;">X</span></b> </td> <td><code>77</code> <b><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>8</th> <td><code>08</code> <b><span style="color: #555555; background-color:#000000;">X</span><span style="color: #555555; background-color:#000000;">X</span></b> </td> <td><code>18</code> <b><span style="color: #555555; background-color:#0000aa;">X</span><span style="color: #555555; background-color:#0000aa;">X</span></b> </td> <td><code>28</code> <b><span style="color: #555555; background-color:#00aa00;">X</span><span style="color: #555555; background-color:#00aa00;">X</span></b> </td> <td><code>38</code> <b><span style="color: #555555; background-color:#00aaaa;">X</span><span style="color: #555555; background-color:#00aaaa;">X</span></b> </td> <td><code>48</code> <b><span style="color: #555555; background-color:#aa0000;">X</span><span style="color: #555555; background-color:#aa0000;">X</span></b> </td> <td><code>58</code> <b><span style="color: #555555; background-color:#aa00aa;">X</span><span style="color: #555555; background-color:#aa00aa;">X</span></b> </td> <td><code>68</code> <b><span style="color: #555555; background-color:#aa5500;">X</span><span style="color: #555555; background-color:#aa5500;">X</span></b> </td> <td><code>78</code> <b><span style="color: #555555; background-color:#aaaaaa;">X</span><span style="color: #555555; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>9</th> <td><code>09</code> <b><span style="color: #5555ff; background-color:#000000;">X</span><span style="color: #5555ff; background-color:#000000;">X</span></b> </td> <td><code>19</code> <b><span style="color: #5555ff; background-color:#0000aa;">X</span><span style="color: #5555ff; background-color:#0000aa;">X</span></b> </td> <td><code>29</code> <b><span style="color: #5555ff; background-color:#00aa00;">X</span><span style="color: #5555ff; background-color:#00aa00;">X</span></b> </td> <td><code>39</code> <b><span style="color: #5555ff; background-color:#00aaaa;">X</span><span style="color: #5555ff; background-color:#00aaaa;">X</span></b> </td> <td><code>49</code> <b><span style="color: #5555ff; background-color:#aa0000;">X</span><span style="color: #5555ff; background-color:#aa0000;">X</span></b> </td> <td><code>59</code> <b><span style="color: #5555ff; background-color:#aa00aa;">X</span><span style="color: #5555ff; background-color:#aa00aa;">X</span></b> </td> <td><code>69</code> <b><span style="color: #5555ff; background-color:#aa5500;">X</span><span style="color: #5555ff; background-color:#aa5500;">X</span></b> </td> <td><code>79</code> <b><span style="color: #5555ff; background-color:#aaaaaa;">X</span><span style="color: #5555ff; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>10</th> <td><code>0a</code> <b><span style="color: #55ff55; background-color:#000000;">X</span><span style="color: #55ff55; background-color:#000000;">X</span></b> </td> <td><code>1a</code> <b><span style="color: #55ff55; background-color:#0000aa;">X</span><span style="color: #55ff55; background-color:#0000aa;">X</span></b> </td> <td><code>2a</code> <b><span style="color: #55ff55; background-color:#00aa00;">X</span><span style="color: #55ff55; background-color:#00aa00;">X</span></b> </td> <td><code>3a</code> <b><span style="color: #55ff55; background-color:#00aaaa;">X</span><span style="color: #55ff55; background-color:#00aaaa;">X</span></b> </td> <td><code>4a</code> <b><span style="color: #55ff55; background-color:#aa0000;">X</span><span style="color: #55ff55; background-color:#aa0000;">X</span></b> </td> <td><code>5a</code> <b><span style="color: #55ff55; background-color:#aa00aa;">X</span><span style="color: #55ff55; background-color:#aa00aa;">X</span></b> </td> <td><code>6a</code> <b><span style="color: #55ff55; background-color:#aa5500;">X</span><span style="color: #55ff55; background-color:#aa5500;">X</span></b> </td> <td><code>7a</code> <b><span style="color: #55ff55; background-color:#aaaaaa;">X</span><span style="color: #55ff55; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>11</th> <td><code>0b</code> <b><span style="color: #55ffff; background-color:#000000;">X</span><span style="color: #55ffff; background-color:#000000;">X</span></b> </td> <td><code>1b</code> <b><span style="color: #55ffff; background-color:#0000aa;">X</span><span style="color: #55ffff; background-color:#0000aa;">X</span></b> </td> <td><code>2b</code> <b><span style="color: #55ffff; background-color:#00aa00;">X</span><span style="color: #55ffff; background-color:#00aa00;">X</span></b> </td> <td><code>3b</code> <b><span style="color: #55ffff; background-color:#00aaaa;">X</span><span style="color: #55ffff; background-color:#00aaaa;">X</span></b> </td> <td><code>4b</code> <b><span style="color: #55ffff; background-color:#aa0000;">X</span><span style="color: #55ffff; background-color:#aa0000;">X</span></b> </td> <td><code>5b</code> <b><span style="color: #55ffff; background-color:#aa00aa;">X</span><span style="color: #55ffff; background-color:#aa00aa;">X</span></b> </td> <td><code>6b</code> <b><span style="color: #55ffff; background-color:#aa5500;">X</span><span style="color: #55ffff; background-color:#aa5500;">X</span></b> </td> <td><code>7b</code> <b><span style="color: #55ffff; background-color:#aaaaaa;">X</span><span style="color: #55ffff; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>12</th> <td><code>0c</code> <b><span style="color: #ff5555; background-color:#000000;">X</span><span style="color: #ff5555; background-color:#000000;">X</span></b> </td> <td><code>1c</code> <b><span style="color: #ff5555; background-color:#0000aa;">X</span><span style="color: #ff5555; background-color:#0000aa;">X</span></b> </td> <td><code>2c</code> <b><span style="color: #ff5555; background-color:#00aa00;">X</span><span style="color: #ff5555; background-color:#00aa00;">X</span></b> </td> <td><code>3c</code> <b><span style="color: #ff5555; background-color:#00aaaa;">X</span><span style="color: #ff5555; background-color:#00aaaa;">X</span></b> </td> <td><code>4c</code> <b><span style="color: #ff5555; background-color:#aa0000;">X</span><span style="color: #ff5555; background-color:#aa0000;">X</span></b> </td> <td><code>5c</code> <b><span style="color: #ff5555; background-color:#aa00aa;">X</span><span style="color: #ff5555; background-color:#aa00aa;">X</span></b> </td> <td><code>6c</code> <b><span style="color: #ff5555; background-color:#aa5500;">X</span><span style="color: #ff5555; background-color:#aa5500;">X</span></b> </td> <td><code>7c</code> <b><span style="color: #ff5555; background-color:#aaaaaa;">X</span><span style="color: #ff5555; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>13</th> <td><code>0d</code> <b><span style="color: #ff55ff; background-color:#000000;">X</span><span style="color: #ff55ff; background-color:#000000;">X</span></b> </td> <td><code>1d</code> <b><span style="color: #ff55ff; background-color:#0000aa;">X</span><span style="color: #ff55ff; background-color:#0000aa;">X</span></b> </td> <td><code>2d</code> <b><span style="color: #ff55ff; background-color:#00aa00;">X</span><span style="color: #ff55ff; background-color:#00aa00;">X</span></b> </td> <td><code>3d</code> <b><span style="color: #ff55ff; background-color:#00aaaa;">X</span><span style="color: #ff55ff; background-color:#00aaaa;">X</span></b> </td> <td><code>4d</code> <b><span style="color: #ff55ff; background-color:#aa0000;">X</span><span style="color: #ff55ff; background-color:#aa0000;">X</span></b> </td> <td><code>5d</code> <b><span style="color: #ff55ff; background-color:#aa00aa;">X</span><span style="color: #ff55ff; background-color:#aa00aa;">X</span></b> </td> <td><code>6d</code> <b><span style="color: #ff55ff; background-color:#aa5500;">X</span><span style="color: #ff55ff; background-color:#aa5500;">X</span></b> </td> <td><code>7d</code> <b><span style="color: #ff55ff; background-color:#aaaaaa;">X</span><span style="color: #ff55ff; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>14</th> <td><code>0e</code> <b><span style="color: #ffff55; background-color:#000000;">X</span><span style="color: #ffff55; background-color:#000000;">X</span></b> </td> <td><code>1e</code> <b><span style="color: #ffff55; background-color:#0000aa;">X</span><span style="color: #ffff55; background-color:#0000aa;">X</span></b> </td> <td><code>2e</code> <b><span style="color: #ffff55; background-color:#00aa00;">X</span><span style="color: #ffff55; background-color:#00aa00;">X</span></b> </td> <td><code>3e</code> <b><span style="color: #ffff55; background-color:#00aaaa;">X</span><span style="color: #ffff55; background-color:#00aaaa;">X</span></b> </td> <td><code>4e</code> <b><span style="color: #ffff55; background-color:#aa0000;">X</span><span style="color: #ffff55; background-color:#aa0000;">X</span></b> </td> <td><code>5e</code> <b><span style="color: #ffff55; background-color:#aa00aa;">X</span><span style="color: #ffff55; background-color:#aa00aa;">X</span></b> </td> <td><code>6e</code> <b><span style="color: #ffff55; background-color:#aa5500;">X</span><span style="color: #ffff55; background-color:#aa5500;">X</span></b> </td> <td><code>7e</code> <b><span style="color: #ffff55; background-color:#aaaaaa;">X</span><span style="color: #ffff55; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>15</th> <td><code>0f</code> <b><span style="color: #ffffff; background-color:#000000;">X</span><span style="color: #ffffff; background-color:#000000;">X</span></b> </td> <td><code>1f</code> <b><span style="color: #ffffff; background-color:#0000aa;">X</span><span style="color: #ffffff; background-color:#0000aa;">X</span></b> </td> <td><code>2f</code> <b><span style="color: #ffffff; background-color:#00aa00;">X</span><span style="color: #ffffff; background-color:#00aa00;">X</span></b> </td> <td><code>3f</code> <b><span style="color: #ffffff; background-color:#00aaaa;">X</span><span style="color: #ffffff; background-color:#00aaaa;">X</span></b> </td> <td><code>4f</code> <b><span style="color: #ffffff; background-color:#aa0000;">X</span><span style="color: #ffffff; background-color:#aa0000;">X</span></b> </td> <td><code>5f</code> <b><span style="color: #ffffff; background-color:#aa00aa;">X</span><span style="color: #ffffff; background-color:#aa00aa;">X</span></b> </td> <td><code>6f</code> <b><span style="color: #ffffff; background-color:#aa5500;">X</span><span style="color: #ffffff; background-color:#aa5500;">X</span></b> </td> <td><code>7f</code> <b><span style="color: #ffffff; background-color:#aaaaaa;">X</span><span style="color: #ffffff; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>16</th> <td><code>80</code> <b><span style="color: #000000; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>90</code> <b><span style="color: #000000; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a0</code> <b><span style="color: #000000; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b0</code> <b><span style="color: #000000; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c0</code> <b><span style="color: #000000; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d0</code> <b><span style="color: #000000; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e0</code> <b><span style="color: #000000; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f0</code> <b><span style="color: #000000; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>17</th> <td><code>81</code> <b><span style="color: #0000aa; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>91</code> <b><span style="color: #0000aa; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a1</code> <b><span style="color: #0000aa; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b1</code> <b><span style="color: #0000aa; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c1</code> <b><span style="color: #0000aa; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d1</code> <b><span style="color: #0000aa; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e1</code> <b><span style="color: #0000aa; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f1</code> <b><span style="color: #0000aa; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>18</th> <td><code>82</code> <b><span style="color: #00aa00; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>92</code> <b><span style="color: #00aa00; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a2</code> <b><span style="color: #00aa00; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b2</code> <b><span style="color: #00aa00; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c2</code> <b><span style="color: #00aa00; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d2</code> <b><span style="color: #00aa00; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e2</code> <b><span style="color: #00aa00; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f2</code> <b><span style="color: #00aa00; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>19</th> <td><code>83</code> <b><span style="color: #00aaaa; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>93</code> <b><span style="color: #00aaaa; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a3</code> <b><span style="color: #00aaaa; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b3</code> <b><span style="color: #00aaaa; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c3</code> <b><span style="color: #00aaaa; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d3</code> <b><span style="color: #00aaaa; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e3</code> <b><span style="color: #00aaaa; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f3</code> <b><span style="color: #00aaaa; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>20</th> <td><code>84</code> <b><span style="color: #aa0000; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>94</code> <b><span style="color: #aa0000; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a4</code> <b><span style="color: #aa0000; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b4</code> <b><span style="color: #aa0000; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c4</code> <b><span style="color: #aa0000; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d4</code> <b><span style="color: #aa0000; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e4</code> <b><span style="color: #aa0000; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f4</code> <b><span style="color: #aa0000; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>21</th> <td><code>85</code> <b><span style="color: #aa00aa; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>95</code> <b><span style="color: #aa00aa; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a5</code> <b><span style="color: #aa00aa; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b5</code> <b><span style="color: #aa00aa; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c5</code> <b><span style="color: #aa00aa; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d5</code> <b><span style="color: #aa00aa; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e5</code> <b><span style="color: #aa00aa; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f5</code> <b><span style="color: #aa00aa; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>22</th> <td><code>86</code> <b><span style="color: #aa5500; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>96</code> <b><span style="color: #aa5500; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a6</code> <b><span style="color: #aa5500; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b6</code> <b><span style="color: #aa5500; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c6</code> <b><span style="color: #aa5500; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d6</code> <b><span style="color: #aa5500; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e6</code> <b><span style="color: #aa5500; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f6</code> <b><span style="color: #aa5500; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>23</th> <td><code>87</code> <b><span style="color: #aaaaaa; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>97</code> <b><span style="color: #aaaaaa; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a7</code> <b><span style="color: #aaaaaa; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b7</code> <b><span style="color: #aaaaaa; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c7</code> <b><span style="color: #aaaaaa; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d7</code> <b><span style="color: #aaaaaa; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e7</code> <b><span style="color: #aaaaaa; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f7</code> <b><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>24</th> <td><code>88</code> <b><span style="color: #555555; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>98</code> <b><span style="color: #555555; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a8</code> <b><span style="color: #555555; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b8</code> <b><span style="color: #555555; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c8</code> <b><span style="color: #555555; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d8</code> <b><span style="color: #555555; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e8</code> <b><span style="color: #555555; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f8</code> <b><span style="color: #555555; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>25</th> <td><code>89</code> <b><span style="color: #5555ff; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>99</code> <b><span style="color: #5555ff; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>a9</code> <b><span style="color: #5555ff; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>b9</code> <b><span style="color: #5555ff; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>c9</code> <b><span style="color: #5555ff; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>d9</code> <b><span style="color: #5555ff; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>e9</code> <b><span style="color: #5555ff; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>f9</code> <b><span style="color: #5555ff; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>26</th> <td><code>8a</code> <b><span style="color: #55ff55; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>9a</code> <b><span style="color: #55ff55; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>aa</code> <b><span style="color: #55ff55; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>ba</code> <b><span style="color: #55ff55; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>ca</code> <b><span style="color: #55ff55; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>da</code> <b><span style="color: #55ff55; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>ea</code> <b><span style="color: #55ff55; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>fa</code> <b><span style="color: #55ff55; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>27</th> <td><code>8b</code> <b><span style="color: #55ffff; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>9b</code> <b><span style="color: #55ffff; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>ab</code> <b><span style="color: #55ffff; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>bb</code> <b><span style="color: #55ffff; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>cb</code> <b><span style="color: #55ffff; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>db</code> <b><span style="color: #55ffff; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>eb</code> <b><span style="color: #55ffff; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>fb</code> <b><span style="color: #55ffff; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>28</th> <td><code>8c</code> <b><span style="color: #ff5555; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>9c</code> <b><span style="color: #ff5555; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>ac</code> <b><span style="color: #ff5555; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>bc</code> <b><span style="color: #ff5555; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>cc</code> <b><span style="color: #ff5555; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>dc</code> <b><span style="color: #ff5555; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>ec</code> <b><span style="color: #ff5555; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>fc</code> <b><span style="color: #ff5555; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>29</th> <td><code>8d</code> <b><span style="color: #ff55ff; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>9d</code> <b><span style="color: #ff55ff; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>ad</code> <b><span style="color: #ff55ff; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>bd</code> <b><span style="color: #ff55ff; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>cd</code> <b><span style="color: #ff55ff; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>dd</code> <b><span style="color: #ff55ff; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>ed</code> <b><span style="color: #ff55ff; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>fd</code> <b><span style="color: #ff55ff; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>30</th> <td><code>8e</code> <b><span style="color: #ffff55; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>9e</code> <b><span style="color: #ffff55; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>ae</code> <b><span style="color: #ffff55; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>be</code> <b><span style="color: #ffff55; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>ce</code> <b><span style="color: #ffff55; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>de</code> <b><span style="color: #ffff55; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>ee</code> <b><span style="color: #ffff55; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>fe</code> <b><span style="color: #ffff55; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> <tr> <th>31</th> <td><code>8f</code> <b><span style="color: #ffffff; background-color:#000000;">X</span><span style="color: #000000; background-color:#000000;">X</span></b> </td> <td><code>9f</code> <b><span style="color: #ffffff; background-color:#0000aa;">X</span><span style="color: #0000aa; background-color:#0000aa;">X</span></b> </td> <td><code>af</code> <b><span style="color: #ffffff; background-color:#00aa00;">X</span><span style="color: #00aa00; background-color:#00aa00;">X</span></b> </td> <td><code>bf</code> <b><span style="color: #ffffff; background-color:#00aaaa;">X</span><span style="color: #00aaaa; background-color:#00aaaa;">X</span></b> </td> <td><code>cf</code> <b><span style="color: #ffffff; background-color:#aa0000;">X</span><span style="color: #aa0000; background-color:#aa0000;">X</span></b> </td> <td><code>df</code> <b><span style="color: #ffffff; background-color:#aa00aa;">X</span><span style="color: #aa00aa; background-color:#aa00aa;">X</span></b> </td> <td><code>ef</code> <b><span style="color: #ffffff; background-color:#aa5500;">X</span><span style="color: #aa5500; background-color:#aa5500;">X</span></b> </td> <td><code>ff</code> <b><span style="color: #ffffff; background-color:#aaaaaa;">X</span><span style="color: #aaaaaa; background-color:#aaaaaa;">X</span></b> </td> </tr> </table>

#### Errors
* Any of the parameters has a string value: <samp>Type mismatch</samp>.
* Any of the parameters is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>foreground</var></code> is not in `[0 to 31]`, <code><var>background</var></code> is not in `[0 to 15]` or <code><var>border</var></code> is not in `[0 to 15]`: <samp>Illegal function call</samp>.
* Statement is used in <code>SCREEN 2</code>: <samp>Illegal function call</samp>.

### COPY
***
<code>COPY <var>file_spec_1</var> <b>TO</b> <var>file_spec_2</var></code>

Copies the disk file <code><var>file_spec_1</var></code> to <code><var>file_spec_2</var></code>.

#### Parameters

The string expressions <code><var>file_spec_1</var></code> and <code><var>file_spec_2</var></code> are valid [file specifications](#file-specification) indicating the source and destination files. The first must point to an existing file on a disk device.

#### Notes

Typically, this command is not present in Microsoft BASIC.

#### Errors
* <code><var>file_spec_1</var></code> or <code><var>file_spec_2</var></code> have number values: <samp>Type mismatch</samp>
* <code><var>file_spec_1</var></code> does not exist: <samp>File not found</samp>

### CONT
***
<code><b>CONT</b></code>

Resumes execution of a program that has been halted by [STOP](#STOP), [END](#END) or <kbd>Esc</kbd>.

#### Notes
* Anything after the `CONT` keyword is ignored.
* This statement can only be used in direct mode.
* If a break is encountered in [GOSUB](#GOSUB) routine called from a continuing direct line (for example, `GOSUB 100:PRINT A$`), `CONT` will overwrite the running direct line. As the subroutine [RETURN](#RETURN)s to the position after the `GOSUB` in the old direct line, strange things may happen if commands are given after `CONT`. In Microsoft BASIC, this can lead to strange errors in non-existing program lines as the parser executes bytes that are not part of a program line. In SE Basic IV, if the new direct line is shorter, execution stops after `RETURN`; but if the direct line is extended beyond the old return position, the parser tries to resume at that return position, with strange effects.

#### Errors
* No program is loaded, a program has not been run, after a program line has been modified or after [CLEAR](#CLEAR): <samp>Can't continue</samp>.
* The break occurred in a direct line: <samp>Can't continue</samp>.
* `CONT` is used in a program: <samp>Can't continue</samp>.

### DATA
***
<code><b>DATA</b> [<var>const_0</var>] [<b>,</b> [<var>const_1</var>]] ... </code>

Specifies data that can be read by a [READ](#READ) statement.

#### Parameters
<code><var>const_0</var>, <var>const_1</var>, ...</code> are string and number literals or may be empty. String literals can be given with or without quotation marks. If quotation marks are omitted, leading and trailing whitespace is ignored and commas or colons will terminate the data statement.

#### Errors
If the type of the literal does not match that of the corresponding [READ](#READ) statement, a <samp>Syntax error</samp> occurs on the `DATA` statement.

### DEF FN
***
<code><b>DEF FN</b>[ ]<var>name</var> [<b>(</b> <var>arg_0</var> [<b>,</b> <var>arg_1</var>] ...<b>)</b>] <b>=</b> <var>expression</var></code>

Defines a function called [FN](#FN) <var>name</var></code> (or <code>FN<var> name</var></code>: spaces between <code>FN</code> and <code><var>name</var></code> are optional). On calling <code>FN<var>name</var>( ... )</code>, <code><var>expression</var></code> is evaluated with the supplied parameters substituted. Any variable names used in the function that are not in the argument list refer to the corresponding global variables. The result of the evaluation is the return value of <code>FN<var>name</var></code>. The type of the return value must be compatible with the type indicated by <code><var>name</var></code>.

### Example
Create the recursive function `FN F(n)` to calculate the factorial for `n`:

`DEF FN F(N)=VAL (({N*FN F(N-1)} AND N)+({1} AND (N=0)))`

#### Notes
* This statement may only be used on a program line.
* As the function must be a single expression and SE Basic IV does not have a ternary operator, the only way to define a recursive function that actually terminates is by using [VAL](#VAL) or [VAL$](#VAL-1).

#### Parameters
* <code><var>name</var></code> must be a legal variable name.
* <code><var>arg_0</var>, <var>arg_1</var>, ...</code> must be legal variable names. These are the parameters of the function. Variables of the same name may or may not exist in the program; their value is not affected or used by the defined function.
* <code><var>expression</var></code> must be a legal SE Basic IV expression.

#### Errors
* The statement is executed directly instead of in a program line: <samp>Illegal direct</samp>.
* If the type of the return value is incompatible with the type of <code><var>name</var></code>, no error is raised at the <code>DEF FN</code> statement; however, a <samp>Type mismatch</samp> will be raised at the first call of <code>FN<var>name</var></code>.

### DELETE
***
<code><b>DELETE</b> [<var>line_number_0</var>|<b>.</b>] [<b>-</b>[<var>line_number_1</var>|<b>.</b>] ]</code>

Deletes a range of lines from the program. Also stops program execution and returns control to the user.

#### Parameters
* <code><var>line_number_0</var></code> and <code><var>line_number_1</var></code> are line numbers in the range `[0 to 65529]`, specifying the inclusive range of line numbers to delete.
* A <code>.</code> indicates the last line edited.
* If the start point is omitted, the range will start at the start of the program.
* If the end point is omitted, the range will end at the end of the program.
* If no range is specified, the whole program will be deleted.

#### Errors
* <code><var>line_number_0</var></code> or <code><var>line_number_1</var></code> is greater than <code>65529</code>: <samp>Syntax error</samp>.
* The range specified does not include any program lines stored: <samp>Illegal function call</samp>.

### DIM
***
<code><b>DIM</b> <var>name</var> {<b>(</b>|<b>[</b>} <var>limit_0</var> [<b>,</b> <var>limit_1</var>] ... {<b>)</b>|<b>]</b>}</code>

Allocates memory for arrays. The `DIM` statement also fixes the number of indices of the array. An array can only be allocated once; to re-allocate an array, [ERASE](#ERASE) or [CLEAR](#CLEAR) must be executed first. If an array is first used without a `DIM` statement, it is automatically allocated with its maximum indices set at `10` for each index position used. If an array's `DIM` statement specifies no indices, it is allocated with a single index with maximum `10`. The least index allowed is determined by [OPTION BASE](#OPTION-BASE).

#### Parameters
* <code><var>name</var></code> is a legal variable name specifying the array to be allocated.
* <code><var>limit_0</var>, <var>limit_1</var>, ...</code> are numeric expressions that specify the greatest index allowed at that position.

#### Notes
* Mixed brackets are allowed.
* The size of arrays is limited by the available BASIC memory.
* The maximum number of indices is, theoretically, <code>255</code>. In practice, it is limited by the 255-byte limit on the length of program lines.

#### Errors
* <code><var>name</var></code> has already been dimensioned: <samp>Duplicate definition</samp>.
* An index is empty: <samp>Syntax error</samp>.
* An index is missing at the end: <samp>Missing operand</samp>.
* <code><var>limit_0</var>, <var>limit_1</var>, ...</code> have a string value: <samp>Type mismatch</samp>.
* <code><var>limit_0</var>, <var>limit_1</var>, ...</code> are not within `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>limit_0</var>, <var>limit_1</var>, ...</code> are negative: <samp>Illegal function call</samp>.
* The array exceeds the size of available variable space: <samp>Out of memory</samp>.

### DOKE
***
<code><b>DOKE</b> <var>address</var><b>,</b> <var>value</var></code>

Sets the 16-bit value of the memory byte pair at <code><var>segment</var> * 16 + <var>address</var></code> to <code><var>value</var></code>, where <code><var>segment</var></code> is the current segment set with [DEF SEG](#DEF-SEG).

#### Parameters
* <code><var>address</var></code> is a numeric expression in `[0 to 65535]`. Negative values are interpreted as their two's complement.
* <code><var>value</var></code> is a numeric expression in `[0 to 65535]`.

#### Notes
* `DEF SEG` is not yet implemented in SE Basic IV.

#### Errors
* <code><var>address</var></code> or <code><var>value</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>address</var></code> is not in `[-32768 to 65535]`: <samp>Overflow</samp>.
* <code><var>value</var></code> is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>value</var></code> is not in `[0 to 65535]`: <samp>Illegal function call</samp>.

### EDIT
***
<code><b>EDIT</b> {<var>line_number</var>|<b>.</b>}</code>

Displays the specified program line with the cursor positioned for editing. <code><var>line_number</var></code> must be a line that exists in the program, or a period (.) to indicate the last line stored.

#### Errors
* No line_number is specified: <samp>Undefined line number</samp>.
* More characters are written after the line number: <samp>Illegal function call</samp>.
* <code><var>line_number</var></code> is not in `[0 to 65529]` <samp>Illegal function call</samp>.
* The specified line number does not exist: <samp>Undefined line number</samp>.

### ELSE
***
<code><b>ELSE</b> [<var>anything</var>]</code>

Unless part of an <code>[IF](#IF)</code> statement on the same line, anything after `ELSE` is ignored in the same way as after `'` or <code>:[REM](#REM)</code>. Unlike Microsoft BASIC, a colon `:` preceding the `ELSE` statement is required. However, if you enter a space before `ELSE` the tokenizer will add the colon for you. See <code>[IF](#IF)</code> for normal usage.


### END
***
<code><b>END</b></code>

Closes all files, stops program execution and returns control to the user. No message is printed. It is possible to resume execution at the next statement using [CONT](#CONT).

### ERROR
***
<code><b>ERROR</b> <var>error_number</var></code>

Raises the error with number <code><var>error_number</var></code>.

#### Parameters
* <code><var>error_number</var></code> is an expression with a numeric value.

#### Errors
* <code><var>error_number</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>error_number</var></code> is not in  `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>error_number</var></code> is not in `1 to 255]`: <samp>Illegal function call</samp>.

### FILES
***
<code><b>FILES</b> [<var>filter_spec</var>]</code>

Displays the files fitting the specified filter in the specified folder on a disk device. If <code><var>filter_spec</var></code> is not specified, displays all files in the current working folder.

#### Parameters
* <code><var>filter_spec</var></code> is a string expression that is much like a [file specification](#file-specification), but optionally allows the file name part to contain <dfn>wildcards</dfn>.

#### Notes
Wildcards are not currently supported.

#### Errors
* <code><var>filter_spec</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>filter_spec</var></code> is the empty string: <samp>Bad file name</samp>.
* The specified filter does not match any files: <samp>File not found</samp>.

### FOR
***
<code><b>FOR</b> <var>loop_var</var> <b>=</b> <var>start</var> <b>TO</b> <var>stop</var> [<b>STEP</b> <var>step</var>]</code>

Initiates a <code>FOR to NEXT</code> loop.

Initially, <code><var>loop_var</var></code> is set to <code><var>start</var></code>. Then, the statements between the <code>FOR</code> statement and the [](#NEXT">NEXT</a></code> statement are executed and <code><var>loop_var</var></code> is incremented by <code><var>step</var></code> (if <code><var>step</var></code> is not specified, by 1). This is repeated until <code><var>loop_var</var></code> has become greater than <code><var>stop</var></code>. Execution then continues at the statement following <code>NEXT</code>. The value of <code><var>loop_var</var></code> equals <code><var>stop</var>+<var>step</var></code> after the loop.

#### Parameters
* <code><var>loop_var</var></code> is a numeric variable.
* <code><var>start</var></code>, <code><var>stop</var></code> and <code><var>step</var></code> are numeric expressions.

#### Errors
* No <code>NEXT</code> statement is found to match the <code>FOR</code> statement: <samp>FOR without NEXT</samp> occurs at the <code>FOR</code> statement.
* <code><var>loop_var</var></code> is a string variable or <code><var>start</var></code>, <code><var>stop</var></code>, or <code><var>end</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>loop_var</var></code> is an array element: <samp>Syntax error</samp> .
* <code><var>loop_var</var></code> is an integer variable and a <code><var>start</var></code>, <code><var>stop</var></code> or <code><var>step</var></code> is outside the range `[-32768, 32767]`: <samp>Overflow</samp> .

### GOSUB
***
<code><b>GO</b>[ ]<b>SUB</b> <var>line_number</var> [<var>anything</var>]</code>

Jumps to a subroutine at <code><var>line_number</var></code>. The next [](#RETURN">RETURN</a></code> statement jumps back to the statement after `GOSUB`. Anything after <code><var>line_number</var></code> until the end of the statement is ignored. If executed from a direct line, `GOSUB` runs the subroutine and the following `RETURN` returns execution to the direct line.

#### Parameters
* <code><var>line_number</var></code> is an existing line number literal.
* Further characters on the line are ignored until end of statement.

#### Notes
* If no `RETURN` is encountered, no problem.
* One optional space is allowed between <code>GO</code> and <code>SUB</code>; it will not be retained in the program.

#### Errors
* If <code><var>line_number</var></code> does not exist: <samp>Undefined line number</samp>.
* If <code><var>line_number</var></code> is greater than <code>65529</code>, only the first 4 characters are read (for example, <code>6553</code>)

### GOTO
***
<code><b>GOTO</b> <var>line_number</var> [<var>anything</var>]</code>

Jumps to <code><var>line_number</var></code>.  Anything after <code><var>line_number</var></code> until the end of the statement is ignored. If executed from a direct line, <code>GOTO</code> starts execution of the program at the specified line.

#### Parameters
* <code><var>line_number</var></code> is an existing line number literal.
* Further characters on the line are ignored until end of statement.

#### Notes
No spaces are allowed between <code>GO</code> and <code>TO</code>.

#### Errors
* <code><var>line_number</var></code> does not exist: <samp>Undefined line number</samp>.

### IF
***
<code><b>IF</b> <var>truth_value</var>  {<b>THEN</b>|<b>GOTO</b>} [<var>compound_statement_true</var>|<var>line_number_true</var> [<var>anything</var>]] [<b>ELSE</b> [<var>compound_statement_false</var>|<var>line_number_false</var> [<var>anything</var>]]]
   </code>

If <code><var>truth_value</var></code> is non-zero, executes <code><var>compound_statement_true</var></code> or jumps to <code><var>line_number_true</var></code> . If it is zero, executes <code><var>compound_statement_false</var></code> or jumps to <code><var>line_number_false</var></code> .

#### Parameters
* <code><var>truth_value</var></code> is a numeric expression.
* <code><var>line_number_false</var></code> and <code><var>line_number_true</var></code> are existing line numbers.
* <code><var>compound_statement_false</var></code> and <code><var>compound_statement_true</var></code> are compound statements, consisting of at least one statement, optionally followed by further statements separated by colons <code>:</code>. The compound statements may contain nested <code>IF to THEN to ELSE</code> statements.

#### Notes
* The comma is optional and ignored.
* [ELSE](#ELSE) clauses are optional; they are bound to the innermost free `IF` statement if nested. Additional `ELSE` clauses that have no matching `IF` are ignored.
* All clauses must be on the same program line.
* `THEN` and `GOTO` are interchangeable; which one is chosen is independent of whether a statement or a line number is given. `GOTO PRINT 1`</code>` is fine.
* As in [GOTO](#GOTO), anything after the line number is ignored.

#### Errors
* If <code><var>truth_value</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>truth_value</var></code> equals <code>0</code> and <code><var>line_number_false</var></code> is a non-existing line number, or <code><var>truth_value</var></code> is nonzero and <code><var>line_number_true</var></code> is a non-existing line number: <samp>Undefined line number</samp>.

### INPUT
***
<code><b>INPUT</b> [<b>;</b>] [<var>prompt</var> {<b>;</b>|<b>,</b>}] <var>var_0</var> [<b>,</b> <var>var_1</var>] ... </code>

Prints <code><var>prompt</var></code> to the screen and waits for the user to input values for the specified variables. The semicolon before the prompt, if present, stops a newline from being printed after the values have been entered. If the prompt is followed by a semicolon, it is printed with a trailing <code>?</code>. If the prompt is followed by a comma, no question mark is added.

#### Parameters
* <code><var>prompt</var></code> is a string literal.
* <code><var>var_0</var>, <var>var_1</var>, ...</code> are variable names or fully indexed array elements.

#### Notes
* Values entered must be separated by commas. Leading and trailing whitespace is discarded.
* String values can be entered with or without double quotes (<code>"</code>).
* If a string with a comma, leading or trailing whitespace is needed, quotes are the only way to enter it.
* Between a closing quote and the comma at the end of the entry, only white- space is allowed.
* If quotes are needed in the string itself, the first character must be neither a quote nor whitespace. It is not possible to enter a string that starts with a quote through <code>INPUT</code>.
* If a given <code><var>var_n</var></code> is a numeric variable, the value entered must be number literal.
* Characters beyond the 255th character of the screen line are discarded.
* If user input is interrupted by <kbd>Ctrl</kbd>+<kbd>Break</kbd>, [](#CONT">CONT</a></code> will re-execute the <code>INPUT</code> statement.

#### Errors
* If the value entered for a numeric variable is not a valid numeric literal, or the number of values entered does not match the number of variables in the statement, <samp>?Redo from start</samp> is printed and all values must be entered again.
* A <samp>Syntax error</samp> that is caused after the prompt is printed is only raised after the value shave been entered. No values are stored.

### KEY
***
<code><b>KEY</b> <var>key_id</var>, <var>string_value</var></code>

Defines the string macro for functino key `key_id`. Only the first 15 characters of `string_value` are stored.

#### Parameters
* `key_id` is a numeric expression in the range `[1 to 15]`.
* `string value` is a string expression.

#### Notes
* If `key_id` is not in the prescribed range, an error is raised.
* If `string_value` is the empty string or the first character of `string_value` is `CHR$(0)`, the function key macro is switched off and subsequent catching of the associated function key with [INKEY$](#INKEY$) is enabled.

#### Errors
* `key_id` is not in `[-32768 to 32767]`: <sample>Overflow</sample>.
* `key_id` is not in `[1 to 255]`: <sample>Illegal function call</sample>.
* `key_id` has a string value: <sample>Type mismatch</sample>.


### KEY LIST
***
<code><b>KEY LIST</b></code>

Prints a list of the 15 function keys with the functino-key macros defined for those keys to the console.

Most characters are represented by their symbol equivalent in the current [codepage](#codepage). However, some characters get a different represenation, which is a symbolic representation of the effect as control characters on the screen.

Code point | Replacement | Usual glyph
---|---|---
`$07` | `$0E` | ♫
`$08` | `$FE` | ■
`$09` | `$1A` | →
`$0A` | `$1B` | ←
`$0B` | `$7F` | ⌂
`$0C` | `$16` | ▬
`$0D` | `$1B` | ←
`$1C` | `$10` | ►
`$1D` | `$11` | ◄
`$1E` | `$18` | ↑
`$1F` | `$19` | ↓

### KILL
***
<code><b>KILL</b> <var>file_spec</var></code>

Deletes a file on a disk device.

#### Parameters
The string expression <code><var>file_spec</var></code> is a valid [file specification](#file-specification) indicating the file to delete. It must point to an existing file on a disk device.

#### Errors
* <code><var>file_spec</var></code> has a number value: <samp>Type mismatch</samp>.
* The file <code><var>file_spec</var></code> is open: <samp>File already open</samp>
* The file or path <code><var>file_spec</var></code> does not exist: <samp>File not found</samp>
* The user has no write permission: <samp>Permission denied</samp>
* If a syntax error occurs after the closing quote, the file is removed anyway.

### LET
***
<code>[<b>LET</b>] <var>name</var> <b>=</b> <var>expression</var></code>

Assigns the value of <code><var>expression</var></code> to the variable or array element <code><var>name</var></code>.

#### Parameters
* <code><var>name</var></code> is a variable that may or may not already exist.
* The type of <code><var>expression</var></code> matches that of <code><var>name</var></code>: that is, all numeric types can be assigned to each other but strings can only be assigned to strings.

#### Errors
<code><var>name</var></code> and <code><var>expression</var></code> are not of matching types: <samp>Type mismatch</samp>.

### LIST
***
<code><b>LIST</b> [<var>line_number_0</var>|<b>.</b>] [<b>-</b>[<var>line_number_1</var>|<b>.</b>]] [<b>,</b> <var>file_spec</var> [<var>anything</var>]]</code>

Prints the program to the screen or a file, starting with <code><var>line_number_0</var></code> up to and including <code><var>line_number_1</var></code>. Also stops program execution and returns control to the user. If the <code>LIST</code> statement ends with a file specification, anything further is ignored. In all cases, any further statements in a compound after <code>LIST</code> will be ignored, both in a program and in direct mode.

When listing to the screen, the same control characters are recognised as in the [](#PRINT">PRINT</a></code> statement.

#### Notes
* In Microsoft BASIC, `LIST` will not show line numbers `65531` to `65535` inclusive.
* SE Basic IV's line range is currently `[0 to 16383]`.
* There is no `LLIST` command. Instead, `LIST` can be directed to the printer stream using `LIST #`.

#### Parameters
* <code><var>line_number_0</var></code> and <code><var>line_number_1</var></code> are line numbers in the range `[0 to 65529]` or a <code>.</code> to indicate the last line edited. The line numbers do not need to exist; they specify a range. If the range is empty, nothing is printed.
* The string expression <code><var>file_spec</var></code> is a valid [file specification](#file-specification) indicating the file to list to. If this file already exists, it will be overwritten.

#### Errors
* A line number is greater than <code>65529</code>: <samp>Syntax error</samp>.
* <code><var>file_spec</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>file_spec</var></code> ends in a colon but is not a device name or drive letter: <samp>Bad file number</samp>.
* <code><var>file_spec</var></code> contains disallowed characters: <samp>Bad file number</samp> (on <code>CAS1:</code>); <samp>Bad file name</samp> (on disk devices).

### LOAD
***
<code><b>LOAD</b> <var>file_spec</var> [<b>,{"R"|"T"}</b>]</code>

Loads the program stored in a file into memory. Existing variables will be cleared and any program in memory will be erased. `LOAD` implies a `[CLEAR](#CLEAR)`.

If `,"R"` is specified, keeps all data files open and runs the specified file.
If `,"T"` is specified, loads a tokenized program.

#### Parameters
The string expression <code><var>file_spec</var></code> is a valid [file specification](#file-specification) indicating the file to read the program from.

#### Notes
* Unlike Microsoft BASIC, SE Basic IV always expects BASIC programs to be in plain text format.
* Unlike Microsoft BASIC, the `R` directive must be in quotes. Otherwise SE Basic IV would treat it as a variable.

#### Errors
* <code><var>file_spec</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>file_spec</var></code> contains disallowed characters: <samp>Bad file number</samp> (on <code>CAS1:</code>); <samp>Bad file name</samp> (on disk devices).
* The file specified in <code><var>file_spec</var></code> cannot be found: <samp>File not found</samp>.
* A loaded text file contains lines without line numbers: <samp>Direct statement in file</samp>.
* A loaded text file contains lines longer than 255 characters: <samp>Line buffer overflow</samp>. Attempting to load a text file that has <code><i>LF</i></code> rather than <code><i>CR LF</i></code> line endings may cause this error.

### LOCATE
***
<code><b>LOCATE</b> [<var>row</var>] <b>,</b> [<var>col</var>]</code>

Set the next print position to <code><var>row</var></code>, <code><var>col</var></code> on the screen. 

#### Notes
* In Microsoft BASIC, the cursor can be displayed or made invisible and its shape can be changed. This is not supported in SE Basic IV.

#### Errors
* Any parameter has a string value: <samp>Type mismatch</samp>.
* Any parameter is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>row</var></code> is outside the current view area: <samp>Illegal function call</samp>.
* <code><var>col</var></code> is greater than the current width: <samp>Illegal function call</samp>.
* <code><var>cursor_visible</var></code> is not in `[0, 1]` (`[0 to 255]` on Tandy/PCjr): <samp>Illegal function call</samp>.

### MERGE
***
<code><b>MERGE</b> <var>file_spec</var></code>

Merges the program stored in a file into memory.

#### Parameters
The string expression <code><var>file_spec</var></code> is a valid [file specification](#file-specification) indicating the file to read the program from.

#### Notes
Unlike Microsoft BASIC, SE Basic IV always expects BASIC programs to be in plain text format.

#### Errors
* <code><var>file_spec</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>file_spec</var></code> contains disallowed characters: <samp>Bad file number</samp> (on <code>CAS1:</code>); <samp>Bad file name</samp> (on disk devices).
* The file specified in <code><var>file_spec</var></code> cannot be found: <samp>File not found</samp>.
* A loaded text file contains lines without line numbers: <samp>Direct statement in file</samp>.
* A loaded text file contains lines longer than 255 characters: <samp>Line buffer overflow</samp>. Attempting to load a text file that has <code><i>LF</i></code> rather than <code><i>CR LF</i></code> line endings may cause this error.

### MKDIR
***
<code><b>MKDIR</b> <var>dir_spec</var></code>

Creates a new folder on a disk device.

#### Parameters
The string expression <code><var>dir_spec</var></code> is a valid [file specification](#file-specification) that specifies the path of the new folder on a disk device.

#### Errors
* <code><var>dir_spec</var></code> is not a string: <samp>Type mismatch</samp>.
* The parent folder does not exist: <samp>Path not found</samp>.
* The folder name already exists on that path: <samp>Path/File access error</samp>.
* The user has no write permission: <samp>Permission denied</samp>.

### NAME
***
<code><b>NAME</b> <var>old_name</var> <b>TO</b> <var>new_name</var></code>

Renames the disk file <code><var>old_name</var></code> into <code><var>new_name</var></code>.

#### Parameters
* The string expressions <code><var>old_name</var></code> and <code><var>new_name</var></code> are valid <a href="#filespec">file specifications</a> giving the path on a disk device to the old and new filenames, respectively.

#### Notes
<code><var>new_name</var></code> will be modified into <a href="#eightpointthree">all-uppercase 8.3 format</a>.

#### Errors
* <code><var>old_name</var></code> or <code><var>new_name</var></code> have number values: <samp>Type mismatch</samp>.
* <code><var>old_name</var></code> does not exist: <samp>File not found</samp>.
* <code><var>old_name</var></code> is open: <samp>File already open</samp>.
* <code><var>new_name</var></code> exists: <samp>File already exists</samp>.

### NEW
***
<code><b>NEW</b></code>

Stops execution of a program, deletes the program in memory, executes [CLEAR](#CLEAR) and [RESTORE](#RESTORE) and returns control to the user.

### NEXT
***
<code><b>NEXT</b> [<var>var_0</var> [<b>,</b> <var>var_1</var>] ...]</code>

Iterates a <code>FOR to NEXT</code> loop: increments the loop variable and jumps to the [](#FOR">FOR</a></code> statement. If no variables are specified, next matches the most recent <code>FOR</code> statement. Several nested <code>NEXT</code> statements can be consolidated into one by using the variable list. If one or more variables are specified, their order must match the order of earlier <code>FOR</code> statements.

#### Parameters
<code><var>var_0</var>, <var>var_1</var>, ...</code> are numeric variables which are loop counters in a <code>FOR</code> statement.

#### Errors
* No <code>FOR</code> statement is found to match the <code>NEXT</code> statement and variables: <samp>NEXT without FOR</samp>.
* <code><var>var_0</var>, <var>var_1</var>, ...</code> are string variables: <samp>NEXT without FOR</samp>.
* The (implicit or explicit) loop variable is an integer variable and is taken outside the range `[-32768, 32767]` when incremented after the final iteration: <samp>Overflow</samp>.

### OLD
***
<code><b>OLD</b></code>

Loads a backup from disk of the program that was in memory the last time a `NEW` command was issued and returns control to the user.

### ON
***
<code><b>ON</b> <var>n</var> {<b>GOTO</b>|<b>GOSUB</b>} <var>line_number_0</var> [, <var>line_number_1</var>] ...</code>

Jumps to the `n`th line number specified in the list. If _`n`_ is `0` or greater than the number of line numbers in the list, no jump is performed. If `GOTO` is specified, the jump is unconditional; if `GOSUB` is specified, jumps to a subroutine.

#### Parameters
* _`n`_ is a numeric expression in `[0 to 255]`.
* _`line_number_0, <var>line_number_1, ...`_ are existing line numbers in the program.

#### Errors
* _`n`_ has a string value: <samp>Type mismatch</samp>.
* _`n`_ is not in `[-32768 to 32767]`, <samp>Overflow</samp>.
* _`n`_ is not in `[0 to 255]`: <samp>Illegal function call</samp>.
* The line number jumped to does not exist: <samp>Undefined line number</samp>.

### ON ERROR
***
<code><b>ON ERROR GOTO</b> {<var>line_number</var>|<b>0</b>}</code>

Turns error trapping on or off. When <code><var>line_number</var></code> is set, any error causes the error handling routine starting at that line number to be called; no message is printed and program execution is not stopped. The error handling routine is ended by a [](#RESUME">RESUME</a></code> statement. While in an error handling routine, events are paused and error trapping is disabled. After the <code>RESUME</code> statement, any triggered events are picked up in the following order: <code>KEY</code>, <code>TIMER</code>, <code>PLAY</code> - the order of the others is unknown. Unlike event trapping, error trapping remains active when no program is running. <code>ON ERROR GOTO 0</code> turns off error trapping.

#### Parameters
<code><var>line_number</var></code> is an existing line number in the program.

#### Notes
It is not possible to start the error handler at line number <code>0</code>.

#### Errors
<code><var>line_number</var></code> does not exist: <samp>Undefined line number</samp>.

### OPEN
***
<code><b>OPEN #</b> <var>file_num</var>, "<var>mode_char</var>" [,<var>file_spec</var>]</code>

Opens a data file on a device.

#### Parameters
* The string expression <var>file_spec</var> is a valid [file specification](#file-specification).
* <var>file_num</var> is a valid stream `[3 to 15]`.
* <var>mode_char</var> is a string expression of which the first character is one of:
  * `["K", "S"]` - system channel (keyboard or screen).
  * `["I", "O", "A", "R"] - [access mode](#access-modes) for a disk file.
  * other alpha character - a used defined channel.

#### Access modes

The <var>mode_char</var> are as follows:

<var>mode_char</var> | Meaning | Effect
--- | --- | ---
"I" | INPUT | Opens a text file for reading and positions the file pointer at the start.
"O" | OUTPUT | Truncates a text file at the start and opens it for writing. Any data previously present in the file will be deleted.
"A" | APPEND | Opens a text file for writing at the end of any existing data.
"R" | RANDOM | Opens a file for random access.

A single character can be read with <code>c$=INKEY$ #<var>file_num</var></code> or written with <code>PRINT #<var>file_num</var>;c$;</code>. Strings are terminated with a carriage return. A string can be read with <code>INPUT #<var>file_num</var>;s$</code> or written with <code>PRINT #<var>file_num</var>;s$</code>.

#### File specification
<code><var>file_spec</var></code> is a non-empty string expression of the form <code><b>"</b><var>parameters</var><b>"</b></code>. 

<code><var>parameters</var></code> must specify a valid file path of the form <code>[<b>/</b>][<var>dirname</var><b>/</b>] ... <var>filename</var></code>. 

In SE Basic IV, file support is provided using the OS kernel. UnoDOS 3 follows MS-DOS file system conventions with the exception that folder names are separated with forward slashes (`/`). SE Basic IV adds syntactic sugar to the short filename format. File names consist of an 8-character name and 3-character extension. Folder names consist of an 11-character name. Permissible characters are the printable ASCII characters in the range `[$20 to $7E]` excluding the characters <code>" * + . , / : ; < = > ? \ [ ] |</code>. Spaces are allowed but are converted to underscores. 

A path starting with a forward slash is interpreted as an absolute path, starting at the root of the specified disk device. Otherwise, the path is interpreted as relative to the current folder on the specified device. The special folder name <code><b>..</b></code> refers to the parent folder of a preceding path, or the parent folder of the current folder if no path is given. The special folder name <code><b>.</b></code> refers to the same folder as given by the preceding path, or the current folder if no preceding path is given. 

The [LOAD](#LOAD) and [SAVE](#SAVE) statements do not currently implicitly add a default extension `.BAS` if no extension is specified..

#### Compatibility notes 

UnoDOS 3 allows certain characters in the range `$7F to $FF`. However, their permissibility and interpretation depends on the console code page, which may be different from the display code page currently in use. Therefore you should avoid using these characters.

#### Errors

* <var>file_num</var> is a non-existent stream: <samp>Undefined stream</samp>.
* <var>file_num</var> is not in range `[0 to 15]`: <samp>Bad I/O device</samp>.
* <var>mode_char</var> is a non-existent channel: <samp>Undefined channel</samp>.
* <var>file_spec</var> is non-existent in input or append mode: <samp>File not found</samp>.

### OUT
***
<code><b>OUT</b> <var>port</var><b>,</b> <var>value</var></code>

Sends a byte to an emulated machine port.

#### Parameters
* <code><var>port</var></code> is a numeric expression in `[0 to 65535]`.
* <code><var>value</var></code> is a numeric expression in `[0 to 255]`.

#### Errors
* <code><var>port</var></code> or <code><var>value</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>port</var></code> is not in `[0 to 65535]`: <samp>Overflow</samp>.
* <code><var>value</var></code> is not in `[0 to 32767]`: <samp>Overflow</samp>.
* <code><var>value</var></code> is not in `[0 to 255]`: <samp>Illegal function call</samp>.

### PALETTE
***
<code><b>PALETTE</b> [<var>attrib</var><b>,</b> <var>color</var>]</code>

Assigns a colour to an attribute. All pixels with that attribute will change colour immediately. If no parameters are specified, <code>PALETTE</code> resets to the initial setting.

#### Parameters
* <code><var>attrib</var></code> is a numeric expression from `[0 to 63]`.
* <code><var>color</var></code> is a numeric expression between `[0 and 255]`

#### Notes
Colors are entered in compressed RGB format (lowest to highest bit). The red and green levels are each stored in three bits (`0 to 7`) while the blue level is stored in two bits (`0 to 3`). The easiest way to enter values is in octal (`@BGR`). For example, to set <code><var>attribute</var></code> to maximum blue, you would enter <code>PALETTE <var>attribute</var>, @300</code>.

#### Errors
* <code><var>attrib</var></code> or <code><var>colour</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>attrib</var></code> or <code><var>colour</var></code> is not in `[ to 32767]`: <samp>Overflow</samp>
* <code><var>attrib</var></code> or <code><var>colour</var></code> is not in range: <samp>Illegal function call</samp>



### POKE
***
<code><b>POKE</b> <var>address</var><b>,</b> <var>value</var></code>

Sets the value of the memory byte at <code><var>segment</var> * 16 + <var>address</var></code> to <code><var>value</var></code>, where <code><var>segment</var></code> is the current segment set with [DEF SEG](#DEF-SEG).

#### Parameters
* <code><var>address</var></code> is a numeric expression in `[-32768 to 65535]`. Negative values are interpreted as their two's complement.
* <code><var>value</var></code> is a numeric expression in `[0 to 255]`.

#### Notes
* `DEF SEG` is not yet implemented in SE Basic IV.

#### Errors
* <code><var>address</var></code> or <code><var>value</var></code> has a string value: <samp>Type mismatch</samp>.
* <code><var>address</var></code> is not in `[-32768 to 65535]`: <samp>Overflow</samp>.
* <code><var>value</var></code> is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>value</var></code> is not in `[0 to 255]`: <samp>Illegal function call</samp>.

### PRINT
***
<code><b>PRINT</b> [<b>#</b> <var>stream</var><b>,</b>] [<var>expr_0</var>|<b>;</b>|<b>,</b>|<b>SPC(</b> <var>n</var><b>)</b>|<b>TAB(</b> <var>n</var><b>)</b>] ... [<b>USING</b> <var>format</var><b>;</b> <var>uexpr_0</var> [{<b>;</b>|<b>,</b>} <var>uexpr_1</var>] ... [<b>;</b>|<b>,</b>]]</code>

Writes expressions to the screen, a file or another device. If <code><var>stream</var></code> is specified, output goes to the file or device open under that number. `?` is a shorthand for `PRINT`.

When writing a string expression to the screen, the following control characters have special meaning. Other characters are shown as their corresponding glyph in the current [codepage]().

Code point | Control character | Effect
--- | --- | ---
`$07` | _`BEL`_ | Beep the speaker.
`$08` | _`BS`_ | Erase the character in the previous column and move the cursor back.
`$09` | _`HT`_ | Jump to the next 8-cell tab stop.
`$0A` | _`LF`_ | Go to the leftmost column in the next row; connect the rows to one logical line.
`$0B` | _`VT`_ | Move the cursor to the top left of the screen.
`$0C` | _`FF`_ | Clear the screen.
`$0D` | _`CR`_ | Go to the leftmost column in the next row.
`$1C` | _`FS`_ | Move the cursor one column to the right.
`$1D` | _`GS`_ | Move the cursor one column to the left.
`$1E` | _`RS`_ | Move the cursor one row up.
`$1F` | _`US`_ | Move the cursor one row down.

__Note__: In SE Basic IV, anything after `PRINT CHR$(12)` is not printed.

Expressions can optionally be separated by one or more of the following keywords:

Keyword | Effect
--- | ---
`;` | Attaches two expressions tight together; strings will be printed without any space in between, numbers will have one space separating them, in addition to the space or minus sign that indicate the sign of the number.
`,` | The expression after will be positioned at the next available tab stop.
`'` | Inserts a newline.
<code>SPC(<var>n</var>)</code> | Produces _`n`_ spaces, where _`n`_ is a numeric expression. If _`n`_ is less than zero, it defaults to zero. If _`n`_ is greater than the file width, it is taken modulo the file width.
<code>TAB(<var>n</var>)</code> | Moves to column _`n`_, where _`n`_ is a numeric expression. if _`n`_ is less than zero, it defaults to zero. If _`n`_ is greater than the file width, it is taken modulo the file width. If the current column is greater than _`n`_, `TAB` moves to column _`n`_ on the next line.

If the print statement does not end in one of these four separation tokens, a newline is printed after the last expression. String expressions can be separated by one or more spaces, which has the same effect as separating by semicolons.

### RANDOMIZE
***
<code><b>RANDOMIZE</b> [<var>expr</var>]</code>

Seeds the random number generator with <code><var>expr</var></code>. If no seed is specified, <code>RANDOMIZE</code> will prompt the user to enter a random seed. The user-provided value is rounded to an integer. The random seed is formed of the last two bytes of that integer or <code><var>expr</var></code>. If <code><var>expr</var></code> is a float (4 or 8 bytes), these are [](#boolean-operators">XOR</a></code>ed with the preceding 2. The first 4 bytes of a double are ignored. The same random seed will lead to the same sequence of pseudorandom numbers being generated by the [](#RND">RND</a></code> function.

#### Parameters
<code><var>expr</var></code> is a numeric expression.

#### Notes
* For the same seed, SE Basic IV produces the same pseudorandom numbers as Microsoft BASIC 3.23.
* The random number generator is very poor and should not be used for serious purposes. See [](#RND">RND</a></code> for details.

#### Errors
* <code><var>expr</var></code> has a string value: <samp>Illegal function call</samp>.
* The user provides a seed outside `[-32768 to 32767]` at the prompt: <samp>Overflow</samp>.

### READ
***
<code><b>READ</b> <var>var_0</var> [<b>,</b> <var>var_1</var>] ... </code>

Assigns data from a [](#DATA">DATA</a></code> statement to variables. Reading starts at the current <code>DATA</code> position, which is the <code>DATA</code> entry immediately after the last one read by previous <code>READ</code> statements. The <code>DATA</code> position is reset to the start by the [](#RUN">RUN</a></code> and [](#RESTORE">RESTORE</a></code> statements.

#### Parameters
<code><var>var_0</var></code>, <code><var>var_1</var></code> are variables or array elements.

#### Errors
* Not enough data is present in <code>DATA</code> statements: <samp>Out of DATA</samp>.
* The type of the variable is not compatible with that of the data entry being read: a <samp>Syntax error</samp> occurs on the <code>DATA</code> line.

### REM
***
<code>{<b>REM</b>|<b>'</b>} [<var>anything</var>]</code>

Ignores everything until the end of the line. The `REM` statement is intended for comments. Everything after `REM` will be stored in the program unaltered and uninterpreted. Apostrophe (`'`) is an alias for `REM`.

Note that a colon `:` does not terminate the `REM` statement; the colon and everything after it will be treated as part of the comment.

### RENUM
***
<code><b>RENUM</b> [<var>new</var>|<b>.</b>] [<b>,</b> [<var>old</var>|<b>.</b>] [<b>,</b> <var>increment</var>]]</code>

Replaces the line numbers in the program by a systematic enumeration starting from <code><var>new</var></code> and increasing by <code><var>increment</var></code>. If <code><var>old</var></code> is specified, line numbers less than <code><var>old</var></code> remain unchanged. <code><var>new</var></code>, <code><var>old</var></code> are line numbers; the dot <code>.</code> signifies the last line edited. <code><var>increment</var></code> is a line number but must not be a dot or zero.

#### Notes
* The following keywords can reference line numbers, which will be renumbered by `RENUM`: [GOSUB](#GOSUB), [GOTO](#GOTO), [LIST](#LIST), [RESTORE](#RESTORE), [RUN](#RUN).

#### Errors
* Any of the parameters is not in `[0 to 65529]`: <samp>Syntax error</samp>.
* Any of the newly generated line numbers is greater than `65529`: <samp>Illegal function call</samp>. The line numbers up to the error have not been changed.
* <code><var>increment</var></code> is empty or zero: <samp>Illegal function call</samp>.
* <code><var>old</var></code> is specified and <code><var>new</var></code> is less than or equal to an existing line number less than old: <samp>Illegal function call</samp>.


### RESTORE
***
<code><b>RESTORE</b> [<var>line</var>]</code>

Resets the [DATA](#DATA) pointer. <code><var>line</var></code> is a line number. If <code><var>line</var></code> is not specified, the `DATA` pointer is reset to the first `DATA` entry in the program. If it is specified, the `DATA` pointer is reset to the first `DATA` entry in or after <code><var>line</var></code>.

#### Errors
<code><var>line</var></code> is not an existing line number: <samp>Undefined line number</samp>.

### RETURN
***
<code><b>RETURN</b> [<var>line</var>]</code>

Returns from a [GOSUB](#GOSUB) subroutine. If <code><var>line</var></code> is not specified, `RETURN` jumps back to the statement after the `GOSUB` that jumped into the subroutine. If <code><var>line</var></code> is specified, it must be a valid line number. `RETURN` jumps to that line (and pops the `GOSUB` stack). When returning from an error trapping routine, `RETURN` re-enables the event trapping which was stopped on entering the trap routine.

#### Errors
<code><var>line</var></code> is not an existing line number: <samp>Undefined line number</samp>.

### RMDIR
***
<code><b>RMDIR</b> <var>dir_spec</var></code>

Removes an empty folder on a disk device.

#### Parameters
The string expression <code><var>dir_spec</var></code> is a valid [file specification](#file-specification) that specifies the path and name of the folder.

#### Errors
* <code><var>dir_spec</var></code> has a numeric value: <samp>Type mismatch</samp>.
* <code><var>dir_spec</var></code> is an empty string: <samp>Bad file name</samp> .
* No matching path is found: <samp>Path not found</samp> .


### RUN
***
<code><b>RUN</b> [<var>line_number</var> | <var>app_name</var>]</code>

Executes a program. Existing variables will be cleared and any program in memory will be erased. <code>RUN</code> implies a [CLEAR](#CLEAR). If an <code><var>app_name</var></code> is specified, opens the application.

#### Parameters
* <code><var>line_number</var></code> is a valid line number in the current program. If specified, execution starts from this line number. The rest of the <code>RUN</code> statement is ignored in this case.
* The string expression <code><var>app_name</var></code>, if specified, is a valid application name (case-insensitive, truncated to the first 11 characters).

#### Errors
* <code><var>line_number</var></code> is not a line number in the current program: <samp>Undefined line number</samp>.
* <code><var>app_name</var></code> cannot be found: <samp>File not found</samp>.

### SAVE
***
<code><b>SAVE</b> <var>file_spec</var> [<b>,"T"</b>]</code>

Stores the current program in a file.

If `,"T"` is specified, saves a tokenized program.

#### Parameters
The string expression <code><var>file_spec</var></code> is a valid [file specification](#file-specification) indicating the file to store to.

#### Notes
In Microsofr BASIC you can append `, A` to save the file in plain text or `, P` to save a protected listing. Otherwise the file is saved in tokenized format. In SE Basic IV the file is always saved in plain text format.

#### Errors
* <code><var>file_spec</var></code> has a number value: <samp>Type mismatch</samp>.
* <code><var>file_spec</var></code> is an empty string: <samp>Bad file number</samp>.
* <code><var>file_spec</var></code> contains disallowed characters: <samp>Bad file number</samp> (on <code>CAS1:</code>); <samp>Bad file name</samp> (on disk devices).
* [](#--strict-protect">strict-protect</a></code> is enabled, the current program is protected and <code>,P</code> is not specified: <samp>Illegal function call</samp>.

### SCREEN
***
<code><b>SCREEN</b> [<var>mode</var>] [<b>,</b> [<var>colorburst</var>] [<b>,</b> [<var>apage</var>] [<b>,</b> [<var>vpage</var>] [<b>,</b> <var>erase</var>]]]]</code>

Change the video mode, composite colorburst, active page and visible page. Video modes are described in the <a href="#videomodes">Video Modes</a> section.

#### Parameters
<code><var>mode</var></code> is a numeric expression that sets the screen mode.

Video mode | Notes
--- | ---
`0` | Text mode.</br>80x24 characters.</br>Two attributes picked from 16 colors.
`1` | Bitmap mode.</br>240 x 192 pixles.</br>40x24 characters of 6x8 pixels.</br>8x1 attributes from 16 colors.

#### Notes
The driver for `SCREEN 1` is stored in RAM and can be replaced with a driver for any screen mode supported by the hardware. 

#### Errors
* No parameters are specified: <samp>Missing operand</samp>.
* Any parameter has a string value: <samp>Type mismatch</samp>.
* Any parameter is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>mode</var></code> is not an available video mode number for your video card setting: <samp>Illegal function call</samp>.

### SEEK
***
<code><b>SEEK #</b><var>file_num</var>, <var>file_pos</var></code>

Moves the current position in _`file_num`_ to _`file_pos`_.

#### Parameters
* <code><var>file_num</var></code> is a numeric expressions yielding a file number.
* <code><var>file_pos</var></code> is a numeric expressions.

#### Notes
* No error is raised if the specified file number is not open.

### SOUND
***
<code><b>SOUND</b> <var>frequency</var><b>,</b> <var>duration</var> [<b>,</b> <var>volume</var> [<b>,</b> <var>voice</var>]]</code>

Produces a sound at <code><var>frequency</var></code> Hz for <code><var>duration</var>/18.2</code> seconds. On PCjr and Tandy, the volume and voice channel can additionally be specified.

If <code>PLAY "MB"</code> has been executed, <code>SOUND</code> plays in the background. If <code>PLAY "MF"</code> has been executed, sound plays in the foreground and the interpreter blocks until the sound is finished. Foreground mode is default. Unlike [](#PLAY">PLAY</a></code>, the sound played by the most recent <code>SOUND</code> statement always plays in the background, even if <code>PLAY "MF"</code> has been entered. In background mode, each <code>SOUND</code> statement counts as 1 toward the length of the queue reported by the [](#PLAY-function">PLAY</a></code> function.

#### Parameters
* <code><var>frequency</var></code> is a numeric expression in `[37 to 32767]` or `0` (for <code>syntax={advanced | pcjr}</code>) or in `[-32768 to 32767]` (for <code>syntax=tandy</code>).
* <code><var>duration</var></code> is a numeric expression in `[0 to 65535]`.
* <code><var>volume</var></code> is a numeric expression in [0, 15]. 0 is silent, 15 is full volume; every step less reduces the volume by 2 dB. (For <code>syntax={pcjr | tandy}</code>)
* <code><var>voice</var></code> is a numeric expression in [0, 2], indicating which of the three tone voice channels is used for this sound. (For [](#--syntax">syntax</a>={pcjr | tandy}</code>)

#### Notes
* If <code><var>duration</var></code> is zero, any active background sound is stopped and the sound queue is emptied.
* If <code><var>duration</var></code> is zero, <code><var>volume</var></code> and <code><var>voice</var></code> must not be specified.
* If <code><var>duration</var></code> is less than <code>.022</code> but nonzero, the sound will be played in background and continue indefinitely until another sound statement is executed. This is also the behaviour for negative <code><var>duration</var></code>.
* If <code><var>frequency</var></code> equals <code>32767</code> or <code>0</code>, a silence of length <code><var>duration</var></code> is queued.

#### Errors
* Any argument has a string value: <samp>Type mismatch</samp>.
* <code><var>frequency</var></code> is not in its allowed range, and <code><var>duration</var></code> is not zero: <samp>Illegal function call</samp>.
* <code><var>duration</var></code> is zero and more than two arguments are specified: <samp>Syntax error</samp>.
* [](#--syntax">syntax</a>={ pcjr | tandy }</code> is not set and more than two arguments are specified: <samp>Syntax error</samp>.
* <code><var>frequency</var></code> is not in `[-32768 to 32767]`: <samp>Overflow</samp>.
* <code><var>duration</var></code> is not in `[-65535 to 65535]`: <samp>Illegal function call</samp>.
* <code><var>volume</var></code> is not in `[0 to 15]`: <samp>Illegal function call</samp>.
* <code><var>voice</var></code> is not in `[0 to 2]`: <samp>Illegal function call</samp>.

### STOP
***
<code><b>STOP</b></code>

Breaks program execution, prints a <samp>Break</samp> message on the console and returns control to the user. Files are not closed. It is possible to resume program execution at the next statement using [CONT](#CONT).

### TRACE
***
<code><b>TRACE</b> {<b>ON</b>|<b>OFF</b>}</code>

Turns line number tracing on or off. If line number tracing is on, BASIC prints a tag <samp>[100]</samp> to the console when program line <code>100</code> is executed, and so forth.

#### Notes
Tracing is turned off by the [NEW](#NEW) and [LOAD](#LOAD) statements.

### WAIT
***
<code><b>WAIT</b> <var>frames</var></code>

Pauses for (_`frames`_/60) seconds.

#### Parameters
_`frames`_ is in `[0 to 65535]`.

#### Notes
In Microsoft BASIC, `WAIT` waits for input from a given port.

#### Errors
Any parameter has a string value: <samp>Type mismatch</samp>.

### WEND
***
<code><b>WEND</b></code>

Iterates a `WHILE—WEND` loop: jumps to the matching `WHILE` statement, where its condition can be checked.

#### Notes
* `WHILE—WEND` loops can be nested. `WEND` jumps to the most recent `WHILE` statement that has not been closed by another `WEND`.

#### Errors
All previous `WHILE` statements have been closed by another `WEND` or no `WHILE` statement has been executed before: <sample>WEND without WHILE.</sample>

### WHILE
***
<code><b>WHILE</b> <var>expr</var></code>

Initiates a `WHILE—WEND` loop. If expr evaluates to zero, `WHILE` jumps to the statement immediately after the matching `WEND`. If not, execution continues.

#### Parameters

`expr` is a numeric expression.

#### Errors

* No matching `WEND` is found: <sample>WHILE without WEND</sample>.
* `expr` has a string value: <sample>Type mismatch</sample>.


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

20. `FOR without NEXT`

    A `FOR` statement has been encountered for which no matching `NEXT` statement can be found.

22. `WHILE without WEND`

    A `WHILE` statement has been encountered for which no matching `WEND` statement can be found.

22. `WEND without WHILE`

    A `WEND` statement has been encountered for which no matching `WHILE` statement can be found.

23. `File not found`

    A named file on a disk device cannot be found.

24. `Input past end`

    An attempt is made to retrieve input from a file that has passed its end of file.

25. `Path not found`

    An `OPEN`, `MKDIR`, `RMDIR`, or `CHDIR` statement is executed referring to a (parent) path that does not exist on the disk device.

### Other messages

`Break` Program execution interrupted.

`Ok` Progam execution finished.

