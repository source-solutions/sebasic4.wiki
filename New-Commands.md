The following commands do not have equivalents in the ZX Spectrum ROM.

# Editing Commnads

**DELETE** _&lt;first line&gt;,&lt;last line&gt;_  
You would use this command to delete a block of program lines, where f is the first line number of the block and l is the last. If the value of f is greater than l then the error message “Integer out of range” is displayed on-screen. See [The Editor](The Editor).

**EDIT** _&lt;line number&gt;_  
Use this command to display line l in the input line and activate the line-editor. If no line number is provided, the last line entered is used. See [The Editor](The Editor).

**RENUM** _&lt;start line&gt;,&lt;step&gt;_  
A command used to renumber the current program. See [Renumbering](Renumbering).

# Color Commands

**CLUT** _&lt;0-3&gt;_ [;]  
A command used to set the CLUT.

**COLOR** _&lt;0-255&gt;_ [;]  
A command used to set the permanent attribute.

**PALETTE** _&lt;register&gt;,&lt;value&gt;_  
A command used to set the colours in computers fitted with the ULAplus display chip. 

**RESET**  
Use this command to reset the default palette.

For more information see [ULAplus Support](ULAplus Support).

# Text Commands

**MODE** [0 | 1]  
Used to switch between normal screen mode (0) and 80x24 text mode (1). See [Video Modes](Video Modes).

**UDG** [0 | 1]  
A command used to toggle UDG support on and off (enabling 8-bit character sets) where b is 0 or 1. By default 7-bit character sets are used and characters above 127 are displayed as block graphics, UDGs, and tokens.

#Miscellaneous Commands

**CALL** _&lt;address&gt;_  
A command used to call a machine code routine without assigning the value returned in BC.

**ON ERROR** [GOTO _&lt;line number&gt;_ | CONTINUE | STOP]  
Use ON ERROR GOTO n to go to line ‘n’ when an error is trapped. Use ON ERROR CONTINUE to continue the program without displaying the error message. Use ON ERROR STOP to display the error message. See [Error Trapping](Error Trapping).

**PUT** _&lt;source&gt;,&lt;destination&gt;,&lt;bytes&gt;_  
A command to enable access to the Z80’s LDIR (block copy) instruction. A total of l bytes are copied from the source address s to the destination address d. Use with extreme caution as overwriting the system variables or the BASIC program will probably cause a crash.

**SCROLL** [n]  
A command used to scroll the display [n] lines (1 by default) and set the cursor to the lower left of the main screen area.

**SOUND** _&lt;register,value&gt;_ [;]  
A command used to produce sound effects and three channel tunes in computers fitted with an AY-3-8912 sound chip. See [Programmable Sound Generator](Programmable Sound Generator).

**SPEED** [n]  
A command used to set the CPU speed on the Chloe 280SE.

**TRACE** [0 | 1]  
A command used to help with debugging.

# Old Command Equivalents
BRIGHT 0: FLASH 0: **CLUT 0**  
BRIGHT 1: FLASH 0: **CLUT 1**  
BRIGHT 0: FLASH 1: **CLUT 2**  
BRIGHT 1: FLASH 1: **CLUT 3**  
BRIGHT 8: FLASH 8: **CLUT 8**  
LLIST: **LIST #3**  
LPRINT: **PRINT #3**

**Note**: The Microdrive commands have been replaced with new commands but the old syntax will still work with the new commands if an Interface 1 is connected. There is no equivalent for the VERIFY command.