These individual bits of certain system variables are flags as follows:

**FLAGS**  
0 - Set to prevent leading space.  
6 - Set if numeric result.  
7 - Reset if checking syntax.  

**VDU-FLAG**  
0 - Set when lower screen in use.  
4 - Set if automatic listing required.  
5 - Set to clear lower screen.  

**FLAGS2**  
0 - Set to clear main screen.  
1 - Set if software defined screen in use.
2 - Set if a ':' is within quotes.
3 - Set if caps lock on.
4 - Set if K channel in use.  
7 - Set if trace enabled.

**FLAGX**  
0 - Set if string.  
1 - Set if variable.  
5 - Set if INPUT mode.  
7 - Set if INPUT line.  

**ONERRFLAG**  
0-7 = Set to STOP.  
1-6 = Set to CONTINUE.  
6-7 = Reset to GOTO.  

**PFLAG**  
4 - Set if PEN 9.  
5 - Set if PEN 9.  
6 - Set if PAPER 9.  
7 - Set if PAPER 9.  