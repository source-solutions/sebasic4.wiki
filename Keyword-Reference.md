This reference contains full descriptions of all the keywords available in SE BASIC IV. Each entry includes:
* abbreviation
* class
* purpose
* use
* format

Keywords fall into one or more of the following classes:

**Command**  
 A keyword which causes an action to occur and can be used to form a direct command. It is carried out on being entered. Examples — RUN, LOAD

**Statement**  
 A keyword which causes an action to occur and which can be used in a program line. It is carried out only when the program is run. Examples — DRAW, INPUT

**Function**   
A keyword which produces a value of some kind. It forms part of a command or statement. Examples — RND, INT.

**Logical Operator **  
A keyword which is used to express logic in a statement or command. It can determine or change the truth of certain conditions. SE BASIC IV has three logical operator keywords — AND, OR and NOT.

Numbers are stored to an accuracy of 9 or 10 digits. The number handling range is about 1038 to 4 * 10-39. Three types of variables are accepted:

**Number**   
Any length, starting with a letter. Spaces are ignored and all letters are converted to lower-case letters. Capital and lower-case letters are not distinguished. You can use keywords as variables, only if you enter keywords in capitals and variables in lower or mixed case and enter G mode before entering a line.

**String**   
Any single letter followed by $. Capital and lower-case letters are not distinguished.

**Array**  
 For array variables and subscripts, see DIM.

The following abbreviations are used in the keyword descriptions:
* num-const — a numeric constant, such 24.5.
* num-var — a variable that may contain a numeric constant, such as sum.
* num-expr — any valid combination of numeric constants, variables and keywords that gives a number, such as RND*7.
* int-num-const, int-num-var, int-num-expr — a numeric constant, variable or expression whose value is rounded to the nearest integer.
* string-const — a string constant or string, such as “SE BASIC”.
* string-var — a variable that may contain a string, such as a$.
* string-expr — any valid combination of string constants, variables and keywords that gives a string, such as a$(6 TO 8).
* letter — any capital or lower-case letter.
* letter$ — any capital or lower-case letter followed by $.
* cond — a condition or sub-condition within a condition, such as x=10 AND t<10.
* statement — any SE BASIC IV statement that is valid when used with another statement, such as PRINT PEN 2;x.
* prompt — [string-const][(String-expr)][AT int-num-expr,int-num-expr][statement][:][,][’]
* [ ] — an optional item that may be repeated.

The following signs are used in SE BASIC IV:
* $ string variable.
* ‘ begins new line.
* ( open bracket.
* ) close bracket.
* &lt;= is less than or equal to.
* &lt;&gt; is not equal to.
* &gt;= is greater than or equal to.
* &lt; is less than.
* &gt; is greater than.
* ^ raise to the power.
* - subtraction or negative.
* + addition, positive, string concatenation .
* = is equal to.
* : separates statements in the program line.
* / division.
* * multiplication.
* . decimal point.
* ; displays at next column, separates statements within a program statement.
* “ open and close string.
* , displays at column 0 or 16, separates values following keywords
* & converts the following four characters from a hex string to decimal
* ~ converts the following positive integer into a hex string
* \ converts the following positive integer from octal to decimal

# Keywords

**ABS**  
ABSolute value  
_Function_  
ABS num-const  
ABS num-var  
ABS (num-expr)

**ACOS**  
Arc COSine  
_Function_  
ACOS num-const  
ACOS num-var  
ACOS (num-expr)

**AND**  
_Logical Operator/Function_  
cond AND cond  
num-expr AND num-expr  
string-expr AND num-expr

**ASIN**  
Arc SINe
_Function_
ASIN num-const  
ASIN num-var  
ASIN (num-expr)

**AT**  
See INPUT, PRINT.

**ATN**  
Arc TaNgent  
_Function_  
ATN num-const  
ATN num-var  
ATN (num-expr)

**ATTR**  
ATTRibutes  
_Function_  
ATTR (num-expr,num-expr)

**BEEP**  
_Statement/Command_  
BEEP num-expr,num-expr

**BIN**  
BINary number  
_Function_  
BIN [0][1]

**BORDER**  
_Statement/Command_  
BORDER int-num-expr

**CALL**  
_Statement/Command_  
CALL int-num-expr[;]

**CHR$**  
CHaRacter (string)  
CHR$ int-num-const[;]  
[+] CHR$ int-num-var[;]  
[+]CHR$ (int-num-expr)[;][+]

**CIRCLE**  
_Statement/Command_  
CIRCLE [statement;]int-num-expr,int-num-expr,int-num-expr

**CLEAR**  
_Statement/Command_  
CLEAR [num-expr]

**CLOSE**  
_Statement/Command_  
CLOSE #int-num-expr

**CLS**  
_Statement/Command_  
CLS

**CLUT**  
_Statement/Command_  
CLUT int-num-expr[;]

**CODE**  
_Function_  
CODE string-const  
CODE string-var  
CODE (string-expr)

**COLOR**  
_Statement/Command_  
COLOR int-num-expr[;]

**CONTINUE**  
_Command_  
CONTINUE

**COS**  
COSine  
_Function_  
COS num-const  
COS num-var  
COS (num-expr)

**DATA**  
_Statement_  
DATA num-expr[,num-expr][,string-expr]  
DATA string-expr[,num-expr][,string-expr]

**DEF FN**  
DEFine FuNction  
_Statement_  
DEF FN letter([letter][,letter]) = num-expr  
DEF FN letter$([letter$][letter][,letter][,letter$]) = string-expr

**DELETE**  
_Command_  
DELETE int-num-const,int-num-const  
DELETE int-num-var,int-num-var  
DELETE (num-expr),(num-expr)

**DIM**  
DIMension array  
_Statement_  
DIM letter (num-expr[,num-expr])  
DIM letter$ (num-expr[,num-expr])

**DRAW**  
_Statement/Command_  
DRAW [statement;]int-num-expr,int-num-expr[,int-num-expr]

**EDIT**  
_Command_  
EDIT int-num-const  
EDIT int-num-var  
EDIT (int-num-expr)

**EXP**  
EXPonent  
_Function_  
EXP num-const  
EXP num-var  
EXP (num-expr)

**FN**  
FuNction  
FN letter([num-expr][,num-expr])  
FN letter$([string-expr][num-expr][,num-expr][,string-expr])

**FOR**  
_Statement/Command_  
FOR letter = num-expr TO num-expr [STEP num-expr]

**GOSUB**  
GO to SUBroutine  
_Statement/Command_  
GOSUB int-num-expr

**GOTO**  
GO TO line  
_Statement/Command_  
GOTO int-num-expr

**IF**  
_Statement/Command_  
IF num-expr THEN statement[:statement]  
IF cond THEN statement[:statement]

**IN**  
_Function_  
IN num-const  
IN num-var  
IN (num-expr)

**INKEY$**  
INput Key (string)  
_Function_  
INKEY$

**INPUT**  
_Statement/Command_  
INPUT [prompt][;][,][']num-var  
INPUT [prompt][;][,][']string-var  
INPUT [prompt][;][,]['] LINE string-var

**INT**  
INTeger  
_Function_
INT num-const  
INT num-var  
INT (num-expr)

**INVERSE**  
_Statement/Command_  
INVERSE int-num-expr

**LEN**  
LENgth of string  
_Function_  
LEN string-const  
LEN string-var  
LEN (string-expr)

**LET**  
_Satement/Command_  
LET num-var = num-expr  
LET string-var = string-expr

**LINE**  
See INPUT, SAVE

**LIST**  
_Command_  
LIST [int-num-expr]

**LOG**  
LOGarithm (Natural)  
_Function_  
LOG num-const  
LOG num-var  
LOG (num-expr)

**LOAD**  
_Command/Statement_  
LOAD string-expr  
LOAD string-expr CODE [int-num-expr][,int-num-expr]  
LOAD string-expr DATA letter\[$]()  
LOAD string-expr SCREEN$

**MERGE**  
_Statement/Command_  
MERGE string-expr

**MODE**  
_Statement/Command_  
MODE int-num-expr

**NEW**  
_Command_  
NEW

**NEXT**  
_Statement/Command_  
NEXT letter

**NOT**  
_Logical Operator/Function_  
NOT cond  
NOT num-expr

**ON ERROR**  
_Statement/Command_  
ON ERROR CONTINUE  
ON ERROR GOTO num-expr  
ON ERROR STOP

**OPEN**  
_Statement/Command_  
OPEN #int-num-expr

**OR**  
_Logical Operator/Function_  
cond OR cond  
num-expr OR num-expr

**OUT**  
_Statement/Command_  
OUT int-num-expr,num-expr

**OVER**  
_Statement/Command_  
OVER int-num-expr

**PALETTE**  
_Statement/Command_  
PALETTE num-expr,num-expr

**PAPER**  
_Statement/Command_  
PAPER int-num-expr[;]

**PAUSE**  
_Statement/Command_  
PAUSE [int-num-expr]

**PEEK**  
_Statement/Command_  
PEEK int-num-const  
PEEK int-num-var  
PEEK (int-num-expr)

**PEN**  
_Statement/Command_  
PEN int-num-expr[;]

**PI**  
_Function_  
PI

**PLOT**  
_Statement/Command_  
PLOT [statement:]int-num-expr,int-num-expr

**POINT**  
_Function_  
POINT (int-num-expr, int-num-expr)

**POKE**  
_Statement/Command_  
POKE int-num-expr, int-num-expr

**PRINT**  
_Statement/Command_  
PRINT [TAB int-num-expr;][AT int-num-expr,int-num-expr;][CHR$ (int-num-expr);][statement;][num- expr][string-expr][;][,][']

**PUT**  
_Statement/Command_  
PUT int-num-expr,int-num-expr,int-num-expr

**RANDOMIZE**  
_Statement/Command_  
RANDOMIZE [int-num-expr]

**READ**  
_Statement/Command_  
READ num-var[,num-var][,string-var]  
READ string-var[,num-var][,string-var]

**REM**
REMark  
REM [any characters]

**RENUM**  
RENUMber  
_Command_  
RENUM [int-num-expr][,int-num-expr]

**RESET**  
_Statement/Command_  
RESET

**RESTORE**  
_Statement/Command_  
RESTORE int-num-expr

**RETURN**  
_Statement/Command_  
RETURN

**RND**  
RaNDom number  
_Function_  
RND

**RUN**  
_Statement/Command_  
RUN [int-num-expr]

**SAVE**  
_Statement/Command_  
SAVE string-expr [LINE int-num-expr]  
SAVE string-expr CODE int-num-expr,int-num-expr  
SAVE string-expr DATA letter\[$]()  
SAVE string-expr SCREEN

**SCREEN$**  
SCREEN (string)  
_Function_  
SCREEN$ (int-num-expr,int-num-expr)

**SCROLL**  
_Statement/Command_  
SCROLL [int-num-expr]

**SGN**  
SiGN  
_Function_  
SGN num-const SGN num-var SGN (num-expr)

**SIN**  
SINe  
_Function_  
SIN num-const SIN num-var SIN (num-expr)

**SOUND**  
_Statement/Command_  
SOUND int-num-expr,int-num-expr[;int-num-expr,int-num-expr]

**SPEED**  
_Statement/Command_  
SPEED int-num-expr

**SQR**  
SQuare Root  
_Function_  
SQR num-const  
SQR num-var  
SQR (num-expr)

**STEP**  
See FOR.

**STOP**  
_Statement/Command_  
STOP

**STR$**  
STRing (string)  
_Function_  
STR$ num-const  
STR$ num-var  
STR$ (num-expr)

**TAB**  
TABulate  
See PRINT.

**TAN**  
TANgent  
_Function_  
TAN num-const  
TAN num-var  
TAN (num-expr)

**THEN**  
See IF.

**TO**  
_Function_  
string-const ([num-expr] TO [num-expr])  
string-var ([num-expr] TO [num-expr])  
(string-expr)([num-expr] TO [num-expr])

**TRACE**  
_Statement/Command_  
TRACE int-num-expr

**UDG**  
User Defined Graphics  
_Statement/Command_  
UDG int-num-const

**USR**  
User Sub-Routine  
_Function_  
USR int-num-const  
USR int-num-var  
USR (int-num-expr)  
USR string-const  
USR string-var

**VAL**  
VALue  
_Function_  
VAL string-const  
VAL string-var

**VAL$**  
VALue (string)  
_Function_  
VAL$ string-expr

**VERIFY**  
_Command/Statement_  
VERIFY string-expr  
VERIFY string-expr CODE [int-num-expr][,int-num-expr]  
VERIFY string-expr DATA letter\[$]()  
VERIFY string-expr SCREEN$