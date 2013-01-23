The following commands change the line numbers of your program:

<code>RENUM</code>

This instruction will renumber all your program lines in steps of ten, starting with the first line as 10.

<code>RENUM l</code>

makes number ‘l’ the first new line number.

<code>RENUM l,s</code>

uses numbers in whatever step ‘s’ you instruct.

**Note**: When renumbering, all your instructions like GOTO, GOSUB, RESTORE, RUN, LINE, ON ERROR GOTO and so on are dealt with, but any expressions such as GOTO VAL “100”, DELETE 100,100, and RENUM 100,100,100,100 will be ignored.