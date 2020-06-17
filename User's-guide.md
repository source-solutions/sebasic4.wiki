## The working environment

The first thing you'll see when starting SE Basic IV is the working environment. Like Microsoft BASIC, but unlike practically all modern compilers and interpreters, SE Basic IV's working environment serves both as a development environment and as a canvas on which to execute BASIC commands directly. With a few exceptions, practically all commands that can be run in the working environment can be used in a program, and vice versa.

The default SE Basic IV screen has 24 rows and 80 columns. In some video modes, there are only 40 or 20 columns. Editing takes place on the lowest row.

Logical lines exceed the width of the physical row: if you keep typing beyond the screen width, the text will wrap to the next line but SE Basic IV will still consider it part of the same line. A logical line can be as long as you want providing the memory required to store it is available.

If you press Return, SE Basic IV will attempt to execute the logical line on which the cursor is placed as a command. When the command is executed correctly, SE Basic IV will display the prompt `Ok`. If there is an error, it will display an error message. If the line starts with a number, it will be stored as a program line. No prompt is displayed.

### Special keys

Key | Description
--- | ---
`↑` | Move the cursor up, except at the top row.
`↓` | Move the cursor down, except at the bottom row.
`←` | Move the cursor left. The left edge of the screen wraps around, except at the top row.
`→` | Move the cursor right. The right edge of the screen wraps around, except at the bottom row.
`Tab` | Move the cursor to the next tab stop. Tab stops are 8 columns wide.
`Backspace` | Delete the character left of the cursor, shift all further characters on the logical line one position to the left.
`Del` | Delete the character at the cursor and shift all further characters one position to the left.
`Clr` | Delete the current logical line.
`Enter` | Execute or store the current logical line. A line starting with a number is stored as a program line.
`End` |	Move the cursor to the first position after the end of the logical line.
`Home` | Move the cursor to the top left of the edit line.
`Page Up` | Move backward through the automatic listing.
`Page Down` | Move forward through the automatic listing.
`Help` | Reserved
`Ins` | Reserved
`Compose` | Reserved

When a program is started, the commands in the program are followed until the program quits and returns to direct mode or until user input is required. When a program is running, a few keys have immediate effect:

Key | Description
--- | ---
`Esc` | Stop execution and return to direct mode. A Break message is printed.
`F0` (NMI)| As with `Esc` but also works from machine code. 

If user input is required by the `INPUT` statement, most keys have the same effect as in direct mode. The following keys have a different effect:

Key | Description
--- | ---
`Esc` | Equivalent of pressing `Space`.
`Return` | Finish input and return to the previous mode.

### Keyboard shortcuts
The function keys can be used as keyboard shortcuts for some keywords. The default values for the function keys are:

Function key | Command
--- | ---
`F0` | `NMI`
`F1` | `LIST`
`F2` | `RUN` `Return`
`F3` | `LOAD"`
`F4` | `SAVE"`
`F5` | `CONT` `Return`
`F6` | `COLOR 7,1` `Return`
`F7` | `TRON` `Return`
`F8` | `TROFF` `Return`
`F9` | `EDIT`
`F10` | `SCREEN`
`F11` | `BLOAD"`
`F12` | `BSAVE"`
`F13` | `AUTO`
`F14` | `GOTO`
`F15` | `KEY`

The function key shortcuts can be redefined with the `KEY` statement.

### Keyword abbreviations

## Programs and files

## Connecting to peripherals

## Changing the interface