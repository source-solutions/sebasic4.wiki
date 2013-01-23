OLDSP       23550   Used by DEF FN.  
KSTATE      23552   (8) Keyboard state.  
LASTK       23560   Shift and key code from last key press.  
REPDEL      23561   Delay before keys auto-repeat (in 50ths. of a second); normally 25.  
REPSPD      23562   Delay between key repeats (in 50ths. of a second); normally 2.
DEFADD      23563   (2) DEF FN address (offset).  
KDATA       23565   Used by keyscan.  
TVDATA      23566   (2) Used in handling control codes and their parameters.  
STREAMS     23568   (38) For streams -3 to 15, a word gives the displacement  
                    from the start of the channels area to the assigned channel.  
                    If the word is zero, the stream is closed.  
CHARS       23606   (2) Address 256 bytes below start of main character set.  
ERRSOUND    23608   Length of error sound in 50ths. of a second; normally 60.  
CLICK       23609   Length of keyboard click (normally zero).  
ERRNR       23610   Error number.  
FLAGS       23611   Main flags byte.  
DFLAG       23612   Display flags.  
ERRSP       23613   (2) SP value to use when an error occurs.  
LISTSP      23615   (2) SP value to use when an automatic list fills the screen.  
MODE        23617   Cursor mode; L, C, E or G.  
NEWPPC      23618   (2) New line to jump to.  
NSPPC       23620   New statement to jump to, or FFH.  
PPC         23621   (2) Current line number during program execution.  
SUBPPC      23623   Current statement number.  
BORDCR      23624   Attributes for lower screen except in MODE 2.  
EPPC        23625   (2) number of line with > cursor.  
VARS        23627   (2) Address of variables.  
DEST        23629   (2) Used in variable assignments.  
CHANS       23631   (2) start of channels area.  
CURCHL      23633   (2) start of current channel.  
PROG        23635   (2) Program start (address of line number of first line).  
NXTLINE     23637   (2) Address of next line in BASIC program.  
DATADD      23639   (2) Data address used by READ command.  
ELINE       23641   (2) Edit line start.  
KCUR        23643   (2) Address of cursor in the edit line.  
CHADD       23645   (2) Current character address.  
XPTR        23647   (2) Address in the edit line of a syntax error.  
STKBOT      23651   (2) Address of bottom of calculator stack.  
STKEND      23653   (2) End of floating point calculator stack.  
BREG        23655   Calculator’s B register.  
MEM         23656   (2) Start of calculator’s memory area.  
KLFLAG      23658   8 if caps lock is on, else zero.  
DFSZ        23659   The number of lines (including one blank line) in the lower
                    part of the screen.  
SDTOP       23660   (2) Line number of top line in an automatic listing.  
COPPC       23662   (2) Line number that CONTINUE goes to.  
COSPCC      23664   Statement number that CONTINUE goes to.  
FLAGE       23665   Flags used by INPUT command and the editor.  
STRIL       23666   (2) Used when variables are assigned to.  
TADDR       23668   (2) Address of next item in syntax table.  
SEED        23670   (2) Random number seed. Set by RANDOMIZE.  
FRAMES      23672   (3) Frames since machine was switched on (LSB first).  
UDG         23675   (2) Address of CHR$ 144.  
XCOORD      23677   Current graphics position x coordinate, with 0 at the left.  
                    The range is 0-255.  
YCOORD      23678   Current graphics position y coordinate, with 175 at the top  
                    of the screen and 0 at the bottom.  
ERRLN       23679   (2) line to go to ON ERROR.  
ONERRFLAG   23680   FFH=STOP, FEH=CONTINUE, else GOTO.  
ECHOE       23682   (2) 33 column number and 24 line number (in lower half) of  
                    end of input buffer.  
DFCCU       23684   (2) Address in display file of upper window PRINT position.  
DFCCL       23686   (2) Address in display file of lower window PRINT position.  
SPOSNU      23688   (2) Upper window position as column/row.  
SPOSNL      23690   (2) Lower window position as column/row.  
SCRCT       23692   (2) Counter used to give “Scroll?” prompt.  
ATTRP       23693   Attributes used by mode 0.  
MASKP       23694   Mask used by mode 0. Bits which are 1 make the corresponding  
                    attribute bit be taken from the screen, not ATTRP.  
ATTRT       23695   Temporary version of ATTRP.  
MASKT       23696   Temporary version of MASKP.  
WORKSP      23649   (2) workspace start.  
PFLAG       23697   Bit 4 and 5 are set for paper 9, bit 6 and 7 for pen 9.  
MEMBOT      23698   (30) Calculator’s memory area.  
NMIADD      23728   (2) Address to jump to when a peripheral activates the NMI.  
RAMPTOP     23730   (2) Address of last byte of BASIC system area.  
PRAMT       23732   (2) Address of last byte of physical RAM.  