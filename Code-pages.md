Character sets may contain eight additional characters on character codes 24 to 31. No definitions are provided by default but you may use these characters in your own user defined character sets.

# 8-bit Character Set Support
This is controlled by bit 3 of the system variable FLAGS. You can enable 8-bit character set support from SE Basic IV with UDG 0 and switch it off again with UDG 1. SE Basic IV defaults to UDG 1 after program execution has completed to ensure listings are displayed correctly.

When the mode is enabled, instead of printing block graphics, UDGs, and tokens, the print routine will expect to find a further 128 character definitions after the © character (addressed by the CHARS system variable). 

Characters 24-255 are printable but the CHARS system variable (23606-23607) should be set to point to the zero character.

# Terminal Code Page Support
In MODE 1 it is possible to load an extended character set into the memory location where the screen is stored in MODE 0. If you switch back to MODE 0 the extend character set will be replaced with the contents of the screen. You must set UDG 0 to display the full character set.

The following code pages are currently available:

* IBM-437 (PC DOS)
* 512 (Atari ST)
* Windows-1251 (Cyrillic)
* Windows-1252 (Latin I)