SE BASIC IV Buffy is an open source implementation of Sinclair BASIC including many improvements over the original, while retaining a high level of compatibility. It includes more than 125 new features:
* BORDER sets the color pair in text mode.
* CALL sets the required value of HL' on return.
* CONTROL-shift enables block graphics, UDGs, and more to be entered directly.
* Cursor up and down in an INPUT line.
* Embedded codes are not permitted in functions.
* Faster drawing in graphics mode.
* Faster editor.
* Fully commented source code.
* Graphics commands can now use the entire display: PLOT 0, -16: PRINT POINT (0,-16).
* Improved support for legacy microdrive syntax.
* Inline color codes are ignored in text mode to prevent screen flicker.
* Labels changed to Logan/O'Hara.
* List a single line or a range of lines: LIST: LIST 10: LIST 10,: LIST ,100.
* META-shift enables characters 32 to 255 to be entered directly.
* Modular assembly listing.
* NEW 48 performs a warm restart and sets compatibility mode.
* NEW 128 performs a cold restart (clearing 128 RAM). For devices that force USR 0 mode.
* Refactored code for improved readability.
* ROM switching service routine.
* SAVE now saves immediately without displaying a message and corrupting the screen.
* SCREEN$ (x,y) support in 80-column mode.
* SCROLL command for console style text handling in 32- or 80-column mode.
* SPEED command sets CPU speed.
* TRACE command for debugging.
* Universal cursor.
* Includes the 100 best features of SE Basic IV Anya
* 16 new commands.
* 128 RAM cleared on cold restart.
* 3 new functions.
* 7-bit character support: UDG 0.
* 8-bit character set support: UDG 1.
* 8-bit mode can be used to provide an additional 128 UDGs.
* 80 column text: MODE 1.
* Abbreviated command entry: GO. 100.
* All symbols accessed via symbol shift only.
* ANSI BASIC-78 / ECMA-55 Minimal BASIC standard compliant.
* Assembly compiles with GNU binutils.
* Assembly file includes X80 virtual co-processor definitions.
* AY silenced on BASIC report.
* AY supported on Timex and 128 ports.
* AY-3-891x support: SOUND 1,2;3,4.
* Based on the ZX81 ROM by John Grant & Steve Vickers, who wrote the Spectrum ROM.
* Built-in support for Spectranet syntax.
* CALL command for calling machine code.
* Chloe font specially designed for maximum legibility in text mode.
* CLEAR performs a RESTORE.
* CLUT command allows in-line changing of CLUTs.
* CLUT command includes old BRIGHT functionality.
* COLOR command enables in-line setting of attributes.
* Cursor down repeatedly to jump to the end of a line.
* Cursor jumps to an error in the line.
* Cursor up repeatedly to jump to the start of a line.
* Cursors can move up and down in an edit line.
* Decimal to hexadecimal string function: ~9
* Default high-contrast white on black display.
* Default ULAplus palette.
* Designed specifically for the Chloe 280SE.
* Detokenizer simplifies editing lines.
* Disable BREAK with ON ERROR CONTINUE.
* Edit any line: EDIT 10
* Enhanced floating point library.
* Enter tab stops directly.
* Error escaping: ON ERROR STOP.
* Error skipping: ON ERROR CONTINUE.
* Error trapping: ON ERROR GOTO 100.
* Extend mode is not required.
* Fast lo-res text printing.
* Fast pilot signal sync.
* Fast reset.
* Four channel sound possible by combining BEEP and SOUND commands.
* Full support for BASIC editing in text mode.
* Full support for block graphics in text mode.
* Full support for UDGs in text mode.
* Fully open source (GPLv2 licensed).
* Geneva Mono font suitable for 32 or 40 column lo-res displays.
* Hexadecimal to decimal function: &F.
* Includes legally machine reverse engineered replacements for critical routines.
* Incorporates elements of SAM BASIC by Andy Wright, creator of BETA BASIC.
* Increased line range: 0-16383.
* Invalid lines generate an error sound.
* INVERSE support in 80 column mode.
* Inverted cursor for text mode.
* IY register available in interrupt mode 1
* Key click is silent by default.
* Key response is mode dependent.
* Keyword mode is not required.
* Load ULAplus screens with LOAD "" CODE 16384: RESET.
* Lower 16K ROM can be used on its own in all existing Sinclair, Timex and Amstrad models.
* Maintains support for software that uses ROM IM2 vectors with well-behaved hardware.
* Maintains support for software that uses the first two bytes of the ROM as a JP instruction.
* More room for BASIC programs.
* Newton-Raphson square root function.
* No keyword locations to memorize.
* No redundant legacy code.
* Not affected by more than 40 bugs that were present in the original ROM.
* Number codes dropped from error reports.
* Octal to decimal function: /7.
* Only 32K ROM supported by devices that force USR 0 mode.
* Optimized for speed.
* OVER support in 80 column mode.
* PAUSE defaults to PAUSE 0 without a parameter.
* Prevents accidental deletion of edit line on older keyboards.
* Quick entry for common functions.
* Quick entry for most common tape commands.
* Quick start guide, including memory map, system variables, flags, and command summary.
* Recover from crashes with NMI.
* Remove multiple lines: DELETE 10,100.
* Renumber with step: RENUM 5,5.
* Reset ULAplus palette from buffer: RESET.
* Retained support for embedding control codes.
* Save ULAplus screens with SAVE "screen" 16384, 6976
* Set the color pair in text mode.
* SCREEN$() supports UDGs and 8-bit character sets.
* Scroll counter increased.
* Set the permanent attribute: COLOR 7.
* Sets the standard video mode on reset.
* Shift in CAPS mode gives lower case letters.
* Simple code page support in text mode.
* Simplified error messages.
* Simplified flags.
* Simplified key tables.
* Single code-base for graphics and text ROMs.
* STOP token accessible during INPUT with META+B.
* Supports a large number of legacy devices.
* Supports most existing programs in graphics mode.
* Supports some existing programs in text mode.
* Switching on CAPS LOCK before entering a line prevents tokenizing lower case characters.
* Text after a REM statement is not tokenized.
* Tokenized command entry.
* ULAplus palette buffer following the default screen area.
* ULAplus support: PALETTE 64,1.
* Use REM at the start of a line to clear an unwanted edit line.
* Use reserved words as variable names during tokenization.
* User system variable space accessible via IY register.
* Works with esxDOS on divIDE and divMMC.
* Z80 LDIR block copy: PUT 49152, 16384, 6912.