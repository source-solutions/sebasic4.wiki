CALL _&lt;address&gt;_

CLUT _&lt;0-3&gt;_ [;]

COLOR _&lt;0-255&gt;_ [;]

DELETE _&lt;first line&gt;,&lt;last line&gt;_

EDIT _&lt;line number&gt;_

FAST

LDIR _&lt;source&gt;,&lt;destination&gt;,&lt;bytes&gt;_

MODE _&lt;0-1&gt;_

ON ERROR [GOTO _&lt;line number&gt;_ | CONTINUE | STOP]

PALETTE _&lt;register&gt;,&lt;value&gt;_

RENUM _&lt;start line&gt;,&lt;step&gt;_

RESET

SLOW

SOUND _&lt;register,value&gt;_ [;]

UDG [7 | 8]

# Old Command Equivalents
BRIGHT 0: FLASH 0: **CLUT 0**

BRIGHT 1: FLASH 0: **CLUT 1**

BRIGHT 0: FLASH 1: **CLUT 2**

BRIGHT 1: FLASH 1: **CLUT 3**

BRIGHT 8: FLASH 8: **CLUT 8**

LLIST: **LIST #3**

LPRINT: **PRINT #3**