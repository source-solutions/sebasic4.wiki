Welcome to the Fallibly Answered Questions page. This page has the simple aim of correcting some of the misinformation that is trotted out with alarming regularity on the World of Spectrum forums.

**What is the most compatible ROM to put in a 128K Spectrum?**  
The answer used to be the ZX Spectrum SE ROM. However, since FUSE now distributes SE Basic IV as the firmware for the ZX Spectrum SE model you'll now need to make your own version of the old firmware. In a 32K ROM machine use the original Spectrum ROM (48.rom) as ROM 1 and use the UK Editor ROM (128-0.rom) as ROM 0 with the following modifications:

<pre>&0240    AF      XOR   A
&0241    D3 FF   OUT   (&FF), A</pre>

Now software that requires an unmodified version of the BASIC ROM will run and software that requires a UK editor ROM will run. You can use all the UDGs in 128 BASIC (PLAY and SPECTRUM are displayed as normal in the editor, but as UDGs with LIST or LLIST). The only gotcha is that there is no support for the keypad. But if you have a keypad you should be using the original Spanish 128 ROM in any case.

In a tape-based 64K ROM machine, duplicate ROM 0 and 1 in ROM 2 and 3 respectively. In a +3 you would lose disk support, so you should use the +3e ROM instead.