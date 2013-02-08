Welcome to the Fallibly Answered Questions page. This page has the simple aim of correcting some of the misinformation that is trotted out with alarming regularity on the Internet.

**Which is the best Spectrum to get?**  
In terms of build quality the Timex clones are the best, followed by the Amstrad made machines. The Sinclair machines are terrible and the 128K Spectrum is the worst of the bunch.

If you want the iconic rubber key model you should get a late-model 16K machine. This will enable you to plug-in an external 128K expansion that will let you run almost all Spectrum software and save you having to replace faulty upper RAM.

If you want the iconic toast rack model you should get a Spanish one that comes with a keypad. The build quality is awful but there are some internal modifications you can make to improve things.

If you want a decent keyboard and don't want to make any internal modifications you should get a late model grey +2 (with the fixed HAL chip). However, these are not easy to find and there's no way to tell one from the early model grey +2 by looking at it. You can test in software by reading the AY register port which will usually crash an early model machine.

If you are handy with a soldering iron you should get the +2B (almost every machine labelled as a +2A is in fact a +2B) and modify it to match the 128Ke specification. This will give you a solid machine that will run almost everything.

**What is the most compatible ROM to put in a 128K Spectrum?**  
The answer used to be the ZX Spectrum SE ROM. However, since FUSE now distributes SE Basic IV as the firmware for the ZX Spectrum SE model you'll need to make your own version of the old firmware. In a 32K ROM machine use the original Spectrum ROM (48.rom) as ROM 1 and use the UK editor ROM (128-0.rom) as ROM 0 with the following modifications:

<pre>&0240    AF      XOR   A
&0241    D3 FF   OUT   (&FF), A</pre>

Now software that requires an unmodified version of the BASIC ROM will run and software that requires a UK editor ROM will run. You can use all the UDGs in 128 BASIC (PLAY and SPECTRUM are displayed as normal in the editor, but as UDGs with LIST or LLIST). The only gotcha is that there is no support for the keypad. But if you have a keypad you should be using the original Spanish 128 ROM in any case.

In a tape-based 64K ROM machine, duplicate ROM 0 and 1 in ROM 2 and 3 respectively. In a +3 you would lose disk support, so you should use the +3e ROM instead.

**How can I calculate the BBEP pitch from Hz?**  
The thing to remember is that the ROM tone table is calculated for a 3.5MHz machine. So while BEEP 1,9+12*(LN(Hz/440)/LN(2)) will give middle C for Hz=440 on an original machine, it won't on anything with a different speed CPU.