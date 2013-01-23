The most requested command to add to SE BASIC IV was PLAY. But there was no room. Instead, the AY is supported by the SOUND command, which enables you to send a set of register pairs to the AY chip. Unlike the PLAY command, the SOUND command will keep playing until an error, or the end of the program, are encountered. When an error report is printed, the AY is silenced. The AY is supported simultaneously on the Spectrum+ 128K and the TS2068 ports. For example, to play the note of A for one second on a 50Hz machine:

<pre>10 SOUND 0,124;1,0;8,13;7,62
20 PAUSE 50</pre>

The SOUND command allows you to compose music in harmony, with three channels instead of BEEP’s one at your disposal. It can also produces some interesting sound effects to add to your programs.

The SOUND command is followed by pairs of numbers, the pairs separates by semicolons and the individual numbers within the pairs by commas. You can include up to 15 pairs of numbers in each SOUND statement. In each pair, the first designates one of fifteen registers—storage locations—within the special sound/music synthesizer chip. These registers control pitch, duration, and volume of the sound being produced. The following examples are from the Timex Sinclair TS2068 User Manual:

**Gunshots**  
<pre>10 SOUND 6,15;7,7;8,16;9,16;10,16;12,16;13,0
20 PAUSE 50
30 GOTO 10</pre>

**Explosion**  
<pre>10 SOUND 6,6;7,7;8,16;9,16;10,16;12,56;13,8
20 PAUSE 75
30 SOUND 8,0;9,0;10,0</pre>

**Whistling Bomb**  
<pre>10 SOUND 7,62;8,15
20 FOR I=50 TO 100
30 SOUND 0,I: PAUSE 2.5
40 NEXT</pre>

# AY-3-891x Note Tables
Note that the discrepancies in the tables in the TS2068 User Manual and the TS2068 Intermediate/Advanced Guide are due to the former being calculated against a 1.75 Mhz chip with truncation instead of rounding, and the latter being calculated on the TS2068 ROM which contains floating point errors that were present in the original ROM.

[Note Table (1.75000 Mhz)](Note Table (1.75000 Mhz)) - Chloe 280SE, TC2068, Spectrum 16K/48K with external AY  
[Note Table (1.76400 Mhz)](Note Table (1.76400 Mhz)) - TS2068  
[Note Table (1.77345 Mhz)](Note Table (1.77345 Mhz)) - Spectrum 128K