These individual bits of certain system variables are flags as follows:

**FLAGS**  
0 - Set to prevent leading space.  
2 - Set if last character detokenized was control code (temporary).  
3 - Set if 8-bit character set in use.  
5 - Set if a key is pressed.  
6 - Set if numeric result.  
7 - Reset if checking syntax.  

**DFLAG**  
0 - Set when lower screen in use.  
3 - Set if EDIT pressed (deprecated).  
4 - Set if automatic listing required.  
5 - Set to clear lower screen.  

**KLFLAG**  
0 - Set to clear main screen.  
3 - Set to enable caps lock.  
4 - Set if K channel in use.  

**FLAGE**  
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