ON ERROR can be used to prevent the user BREAKing into a program, or to trap errors. Note, OK and STOP are not treated as errors, but STOP in INPUT is. The following commands are accepted:

<code>ON ERROR GOTO n</code>  
<code>ON ERROR CONTINUE</code>  
<code>ON ERROR STOP</code>

These statements allow the programmer to disable automatic program termination upon encountering an error condition. The ON ERROR GOTO line number allows the programmer to cause the transfer to the specified line number to handle the encountered error. The ON ERROR CONTINUE statement causes the program to resume execution at the statement in which the error originally occurred. The ON ERROR STOP command disables this feature causing the program to report errors and terminate in the usual manner.

The errors ‘OK’ and ‘STOP’ are not treated as errors and the program will terminate if they are encountered. ‘STOP in INPUT’ is. ON ERROR CONTINUE has the side effect of preventing a user accidentally BREAKing into a program. However, if the program does not encounter an ‘OK’ or ‘STOP’ error, it is possible to get stuck in an infinite loop. The only way to BREAK out of this loop is by triggering a warm restart using the NMI button. To completely prevent the user breaking into the program the NMI BREAK can be disabled by setting the NMIADD system variable to zero.