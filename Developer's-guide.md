* [Building applications](#Building-applications)
* [Building SE Basic IV from source](#Building-SE-Basic-IV-from-source)
  * [Build prerequisites](#Build-prerequisites)
    * [Windows](#Windows)
    * [iOS](#iOS)
  * [Components](#Components)
  * [Binary structure](#Binary-structure)
  * [Boot sequence](#Boot-sequence)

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
