Programs written in SE BASIC IV will run on the original unmodified ROM providing you restrict yourself to the original commands, although you can safely use line numbers beyond 9999. However, you may want to determine if SE BASIC is present, either to branch or to inform the user that their ROM is not supported. The following program determines if SE BASIC is present:

<pre>10 LET r$ = CHR$ (PEEK 43) + CHR$ (PEEK 44)
20 IF r$ = “SE” THEN PRINT “SE BASIC detected”</pre>

To determine the version number:

<code>PRINT CHR$ (PEEK 37) + “.” + CHR$ (PEEK 38) + CHR$ (PEEK 39)</code>

**Note**: Versions prior to 3.00 are not open source.

# IF ... ELSE
Although SE BASIC IV does not include an ELSE command, IF ... ELSE can be constructed as follows:

<pre>10 IF a = true THEN GOTO lineA
20 IF b = true THEN GOTO lineB
30 IF c = true THEN GOTO lineC
40 GOTO lineD</pre>

# WHILE ... DO
In this kind of loop the test is carried out first. For example:

<pre>10 IF i =&lt; 100 THEN GOTO 40
20 INPUT “Enter a number above 100: “; i
30 GOTO 10
40 REM END</pre>

# REPEAT ... UNTIL
In this kind of loop the commands are carried out first. For example:

<pre>10 INPUT “Enter a number above 100: “; i
20 IF i =&lt; 100 THEN GOTO 10
30 REM END</pre>

# NAMED PROCEDURES
Although SE BASIC IV does not allow you to create named procedures, you can use definitions to make your programs more readable. For example:

<pre>  10 LET HISCORE = 1000
  20 GOSUB HISCORE
1000 REM PROC: HISCORE</pre>

**Note**: If you renumber your program you will have to manually change your definitions. Therefore you should use the REM statement to label your procedures.

# BOOLEAN LOGIC
SE BASIC IV provides three Boolean operators, AND, OR, and NOT. The result of testing these operators is always 1 (true) or 0 (false). To make programs easier to read it may be worth defining variables for these results as follows:

<pre>10 LET true = 1 : LET false = 0</pre>

For example:

<pre>100 IF a AND b = true THEN GOSUB procedure</pre>

# DPOKE
The double POKE command can be implemented as follows:

<pre>10 POKE address, number - INT(number/256)*256
20 POKE address + 1, INT(number/256)</pre>
 ‬
# FREE ()
This will return the same result as DEF FN F()=65536-USR 7962 does on the original ROM:

<pre>10 DEF FN F()=(PEEK 23731*256)+PEEK 23730-((PEEK 23654*256)+PEEK 23653)-110</pre>