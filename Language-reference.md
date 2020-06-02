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

A _compound statement_ consists of [statements](#statements) separated by colons:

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

## Statements

## Errors and messages

### Errors

### Other messages

