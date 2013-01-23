Codes refer to the equivalent SAM BASIC error report.

**0: OK**  
No problems, successful completion, everything is OK.

**1: Out of memory**  
There is not enough room in the computer's memory for what you want to do.

**2: Undefined variable**  
The computer cannot find a variable, either because it has not yet been loaded, not been assigned or set up, or you have not set its dimensions.

**3: End of DATA**
You are trying to READ past the end of the existing DATA listing.

**4: Bad subscript**  
Either the number of subscripts is wrong or the subscript is outside the dimensions of the array.

**5: NEXT without FOR**  
Even though there is an ordinary variable with the same name, the control variable has not yet been set up by a FOR statement.

**6: FOR without NEXT**  
Even though there is a FOR loop waiting to run, there is no NEXT statement to go with it.

**7: Undefined FN**  
A user-defined function is missing.

**8: RETURN without GOSUB**  
There is a RETURN statement without a GOSUB to welcome it back.

**14: BREAK into program**  
BREAK has been hit in between two statements, and the line and statement number that are shown refer to the statement before BREAK was used. When you CONTINUE, the program goes to the statement that follows and allows for any program jumps that you have made.

**15: BREAK, CONTINUE repeats**  
BREAK has been hit while a peripheral operation was taking place, so when you CONTINUE the last statement is repeated.

**16: STOP statement**  
When you want to CONTINUE after this, the program will start again at the next statement.

**17: STOP in INPUT**  
When you want to CONTINUE after this, the program will start again by repeating the last INPUT statement.

**18: Bad filename**  
You are trying to SAVE a file but have forgotten to give it a name, or the name is longer than 10 characters.

**19: Loading error**  
The file you want to LOAD has been found but there is something wrong with it and it refuses to LOAD properly or fails to VERIFY. Check your cables, volume level, cassette tape and dirty play-back heads of the cassette player.

**20: Bad device**  
You are trying to SAVE or LOAD data, but you are using the wrong thing for input/output (such as a disk drive instead of a cassette recorder), or have forgotten to plug it in.

**21: Bad stream**  
You are trying to use a stream number that is inappropriate. Streams 0 to 165 are the paths to the various channels, e.g. 47 "K", "S", "R"; or you are trying to use a stream number that is closed.

**22: End of file**  
The end of a file has been reached, usually a disk file.

**23: Bad color**  
You have tried to specify a color with a number that is not appropriate.

**26: Parameter error**  
Either you have used the wrong number of arguments, or the wrong type of argument, like a number instead of a string.

**27: Bad argument**  
You are using an argument that is not suitable for the function you want.

**28: Number too large**  
Your calculations have resulted in a number that is too enormous for the computer to handle.

**29: Syntax error**  
The computer is confused by your (mis)use of BASIC.

**30: Integer out of range**  
A whole number (called an integer) is required, but the argument you are using has been rounded to an integer that is outside of a suitable range.

**31: Missing statement**  
The computer can't make a decision or obey an instruction without the necessary statements. For example, you may have deleted statements after a GOSUB and then RETURNed.

**32: Off screen**  
The graphic requirements that you have asked for cannot fit on the screen.

**33: No room for line**  
There is not enough room in the available memory for the line you are trying to insert, or the line numbering requested in a RENUM is impossible.

**48: Bad CLEAR address**  
You are trying to CLEAR with a number beyond the limits of memory allocated to BASIC.