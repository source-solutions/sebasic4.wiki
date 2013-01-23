The line editing capabilities have been greatly enhanced by SE BASIC. The cursor shows the current mode:

**<code>[,]</code>** CAPS OFF  
**<code>[’]</code>** CAPS ON  
**<code>[I]</code>** INSERT

You will notice that \[E\] (EXTENDED mode) is missing. You can still use Control (Shift+Alternate) and the number keys to insert control codes, but all symbols are now accessed with Alternate and a key, for instance Alternate ‘I’ produces the copyright symbol. Holding down Shift in caps mode will produce a lower case letter and you can now cursor up and down in an EDIT line.

Because the placement of the EDIT key on some keyboards can cause you to frequently lose lines of code, it is replaced with the TAB key, enabling you to enter tab stops directly in a string. Instead, it is possible to edit any line in the program by using the ‘EDIT’ command. This command is followed by a numeric expression that shows which line is to be edited. If the required line does not exist, then the next program line is used. If no parameter is supplied, the last line entered is used; the equivalent of pressing the EDIT key.

In the original ROM it was possible to use keyword names as variable names. This is still supported if you switch to \[I\]nsert mode before pressing RETURN to enter the line, providing the variable name contains at least one lowercase character (remember that variable names are case insensitive). In this mode keywords must be uppercase or they will be ignored by the tokenizer.

The valid line range has been increased from 1-9999 to 1-16383. Programs using line numbers above 9999 will also work with the original ROM.‪‬‬‬‬‬‬‬‬‬‬‬‬‬‬‬‬