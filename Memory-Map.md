In MODE 0 the memory map is as follows:

<pre>+-----+---------+------------+---------+-------+-----------+-----------+...
| ROM | Display | Attributes | Palette | UDGs  | User      | System    |
|     | File*   |            |         |       | Variables | Variables |
+-----+---------+------------+---------+-------+-----------+-----------+...
^     ^         ^            ^         ^       ^           ^           ^
|     |         |            |         |       |           |           |
0   16384     22528        23296     23360   23528       23550       23734

...+------------+-------------+----+---------+-----------+----+...
   | Microdrive | Channel     | 0x | BASIC   | Variables | 0x |
   | Maps       | Information | 80 | Program |           | 80 |
...+------------+-------------+----+---------+-----------+----+...
   ^            ^                  ^         ^                ^
   |            |                  |         |                |
23734        CHANS               PROG      VARS            ELINE

...+--------------------+---+----+-------+---+------------+------------+...
   | Command or program | N | 0x | INPUT | N | Temporary  | Calculator |
   | line being entered | L | 80 | Data  | L | Work Space | Stack      |
...+--------------------+---+----+-------+---+------------+------------+...
   ^                             ^                        ^            ^
   |                             |                        |            |
ELINE                         WORKSP                   STKBOT       STKEND

...+-------+---------+-------+---+----+
   | Spare | Machine | GOSUB | ? | 0x |
   |       | Stack   | Stack |   | 3e |
...+-------+---------+-------+---+----+
   ^       ^                     ^    ^
   |       |                     |    |
STKEND    SP CHANS          RAMTOP  PRAMT</pre>

\* In MODE 1 the entire area from 16384 to 23549 is available to the user as in this mode the screen is not stored in main RAM. The area from 16384 to 17407 can be used to store a code-page for use with 8-bit character sets.