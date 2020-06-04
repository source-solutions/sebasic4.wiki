_This guide is intended for Z80 developers who want to build SE Basic IV from source._

## Build prerequisites

The preferred IDE is _Visual Studio Code_ (https://code.visualstudio.com/) with Maziac's _Z80 Debugger_ extension (install from the app).

The compiler is the _Zeus Command Line_ assembler.

The emulator is _ZEsarUX_.

### Linux

* Install _Wine_: `sudo apt-get install wine`
* Build the emulator: https://github.com/chernandezba/zesarux
* Modify the `task.json` file in the `.vscode` folder to 

### macOS (not Catalina or later)

If you are already on Catalina, you can install a Mojave VM on VirtualBox. You still can get the [image](https://apps.apple.com/gb/app/macos-mojave/id1398502828?mt=12) from the App store by clicking the link.

1. Install _HomeBrew_ (https://brew.sh/):

   `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

2. After _HomeBrew_ is installed, install _Wine_:

   `brew cask install wine-stable`

### Windows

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


