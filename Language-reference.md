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
_`y`_`=`**`ABS`**`(x)`

Returns the absolute value of `x` if `x` is a number and the value of `x` if `x` is a string.

#### Parameters
* `x` is an expression.

### `ACOS`
***
#### Parameters
* 
#### Notes
* This function is not present in Microsoft BASIC.
#### Errors
* 

### `ASC`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `ASIN`
***
_`y`_`=`**`ASIN`**`(`_`angle`_`)`

Returns the inverse sine of _`angle`_.

#### Parameters
* _`angle`_ is a numeric expression giving the angle in radians.
#### Notes
* This function is not present in Microsoft BASIC.
#### Errors
* _`angle`_ has a string value: `Type mismatch`.




#### Parameters
* 
#### Notes
#### Errors
* 

### `ATAN`
***
_`y`_`=`**`ATAN`**`(x)`

Returns the inverse tangent of`x`.

#### Parameters
* `x` is a numeric expression that gives the angle in radians.
#### Notes
* This function is called `ATN` in Microsoft BASIC.
#### Errors
* _`x`_ has a string value: `Type mismatch`.

### `CHR$`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `COS`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `EXP`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `FN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `HEX$`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `INKEY$`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `INP`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `LEN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `LOG`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `PEEK`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `RND`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `SGN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `SIN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `SQR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `STR$`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `TAN`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `USR`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `VAL`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

### `VAL$`
***
#### Parameters
* 
#### Notes
* 
#### Errors
* 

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



