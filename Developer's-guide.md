* [Building applications](#Building-applications)
* [Building SE Basic IV from source](#Building-SE-Basic-IV-from-source)
  * [Build prerequisites](#Build-prerequisites)
    * [Windows](#Windows)
    * [iOS](#iOS)
  * [Components](#Components)
  * [Binary structure](#Binary-structure)
  * [Boot sequence](#Boot-sequence)
* [X80 pseudo op-codes](#X80-pseudo-op-codes)
  * [Instruction set](#Instruction-set)

***

# Building applications

Applications are stored as a collection of files and folders within a folder in a top-level folder called `PROGRAMS`. Application names can be any length and contain any valid FAT32 filename character (including space). In SE Basic IV 4.2, applications are launched with `RUN "MY APP NAME"`. The application name is truncated to derive the folder and binary filenames and spaces are converted to underscores.
```
PROGRAMS
|----------- MY_APP_N.AME
             |----------- PRG
                          |----------- MY_APP_N.PRG
                          RSC
                          |----------- RESOURCE.BIN
```
The `RUN` command sets the stack pointer to `$6000`, loads the binary (`PRG` file) at $6000, changes the path to the resource (`RSC`) folder and sets the program counter to `$6000`.

If the binary fails to load it restores the stack and falls back to BASIC. This means the binary can be up to 40K in length. The binary is then responsible for loading its own resources. The method for passing parameters to the app is to define a variable in BASIC.

This approach has a number of advantages over the single executable file method. For example, with multi-lingual software, only the selected language resources need to be loaded. It is also easy to customize the app without the need to recompile it.

# Building SE Basic IV from source

SE Basic IV is developed using [Git](https://git-scm.com/) source control and the [VScode]() text editor on [Debian](https://www.debian.org/), [macOS](https://www.apple.com/macos/) and [Windows](https://www.microsoft.com/windows/) and hosted on [GitHub](https://github.com/). Documentation depends on [Markdown](https://pypi.python.org/pypi/Markdown).

## Build prerequisites

The preferred IDE is _Visual Studio Code_ (https://code.visualstudio.com/) with Maziac's _Z80 Debugger_ extension (install from the app).

The compiler is _RASM_, although Windows also requires the _Zeus Command Line_ assembler. The emulator is _ZEsarUX_. Binaries are included in the repository.

These steps are valid for Linux, macOS and Windows:

* Install [Visual Studio Code](https://code.visualstudio.com/#alt-downloads).
* Install [Git](https://git-scm.com/downloads).
* Clone the repository: `git clone https://github.com/cheveron/sebasic4.git`

You can now use the build scripts within Visual Studio Code to build the project.

### Windows 

The API reference requires Perl, which is not included with Windows:

1. Create a subfolder called `perl`in the `asmdoc` folder.
2. Install the portable version of Strawberry Perl: http://strawberryperl.com/releases.html.

### iOS

It is not possible to build on iOS but it is possible to edit the source with _Textastic_ and manage the repository with _Working Copy_.
You can add Z80 syntax highlighting to _Textastic_ by using a _Sublime 3_ [plugin](https://github.com/psbhlw/sublime-text-z80asm) and [copying](https://www.textasticapp.com/v7/manual/managing_files/local_files_icloud.html) it to a folder called  `#Textastic` in  `Local Files`.

## Components

The firmware comprises:

* __BOOT__: A small program that initializes the hardware and copies the font and parts of the BASIC and DOS programs to the required locations in memory.
* __BASIC__: A 23K program containing the BIOS and an interpreter for the BASIC language.
* __OS__: A 16K program that provides an interface between the BIOS and MMC media.

## Binary structure

The binaries are contained in three ROM files:

* __0__: First 8K of OS.
* __1__: Bootstrap, second 8K of OS and last 7K of BASIC.
* __2__: First 16K of BASIC.

## Boot sequence

From a cold start:

* ROM-__0__ is selected.
  1. Initialization of OS commences.
  2. Second half of OS is copied from ROM-1 to OS-RAM.
  3. OS jumps to start of ROM-2, where code ensures that:
* ROM-__1__ is selected.
  1. All RAM is cleared.
  2. All audio is muted.
  3. Initial palette is set.
  4. The font is copied to the frame buffer.
  5. The last 7K of BASIC is copied to HOME-RAM, then:
* ROM-__2__ is selected.
  1. BASIC system variables and editor are initialized.
  2. Copyright message is displayed and the user is prompted for input.

# X80 pseudo op-codes

X80 is an unofficial name for the virtual floating-point unit originally implemented in T/S1000 BASIC and subsequently used in SE Basic IV.

Because the original names of the calculator op-codes are unknown, the X80 specification defines its own, based loosely on those used by the Intel 8087 and the Motorola 68881. All X80 instructions start with an `F`. You can add the instructions to assemblers that support macros, for example:

```
MACRO fwait;							// stop the Z80
	rst $28;
ENDM

MACRO fjpt n;							// jump if true
	defb 0, {n} - $ - 1;
ENDM
```

__Note__: Typically, macros are case sensitive, so you must decide in advance if you prefer upper or lower case.

## Instruction Set

```
Opcode	Instruction	Description

RST28H	FWAIT		cpu wait
00	FJPT		jump true
01	FXCH		exchange
02	FDEL		delete
03	FSUB		subtract
04	FMUL		multiply
05	FDIV		divide
06	FTOP		to power
07	FBOR		binary or
08	FBAND		binary and
09	FCP	.LE	compare (less or equal)
0A	FCP	.GE	compare (greater or equal)
0B	FCP	.NE	compare (not equal)
0C	FCP	.GT	compare (greater than)
0D	FCP	.LT	compare (less than)
0E	FCP	.EQ	compare (equal)
0F	FADD		add
10	FBANDS		string binary and
11	FCPS	.LE	string compare (less or equal)
12	FCPS	.GE	string compare (greater or equal)
13	FCPS	.NE	string compare (not equal)
14	FCPS	.GT	string compare (greater than)
15	FCPS	.LT	string compare (less than)
16	FCPS	.EQ	string compare (equal)
17	FCAT		string concatenate
18	FVALS		VAL$
19	FUSRS		USR$
1A	FREAD		read in
1B	FNEG		negate
1C	FASC		character ASCII value
1D	FVAL		VAL
1E	FLEN		length of string
1F	FSIN		sine
20	FCOS		cosine
21	FTAN		tangent
22	FASIN		arcsine
23	FACOS		arccosine
24	FATAN		arctangent
25	FLOGN		natuaral logarithm
26	FEXP		exponential
27	FINT		integer
28	FSQRT		square root
29	FSGN		signum
2A	FABS		absolute magnitude
2B	FPEEK		PEEK
2C	FIN		IN
2D	FUSR		USR
2E	FSTRS		STR$
2F	FCHRS		CHR$
30	FNOT		not
31	FMOVE		move
32	FMOD		modulus
33	FJP		jump
34	FSTK		stack data
35	FDJNZ		equivalent to DJNZ
36	FCP	.LZ	less than zero
37	FCP	.GZ	greater than zero
38	FCE		cpu enable
39	FGET		get argument
3A	FTRN		truncate
3B	FSGL		single operation 
3C	FETOF		e to floating-point
3D	FRSTK		restack

The following two opcodes can be used to add new instructions, not present in the
original implementation.

3E	double byte instruction in the form 0x3Exx
3F	double byte instruction in the form 0x3Fxx

A0	FSTK0		stack zero
A1	FSTK1		stack one
A2	FSTK.5		stack half
A3	FSTKPIX.5	stack pi/2
A4	FSTK10		stack ten

C0	FST	0	store in mem 0
C1	FST	1	store in mem 1
C2	FST	2	store in mem 2
C3	FST	3	store in mem 3
C4	FST	4	store in mem 4
C5	FST	5	store in mem 5

E0	FGT	0	get from mem 0
E1	FGT	1	get from mem 1
E2	FGT	2	get from mem 2
E3	FGT	3	get from mem 3
E4	FGT	4	get from mem 4
E5	FGT	5	get from mem 5
```

Other values are used by the series generator.