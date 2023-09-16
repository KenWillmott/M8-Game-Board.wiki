Welcome to the M8-Game-Board wiki!

The M8 Game Board is an accessory board for a single board, or multi board M8 bus compliant system. It provides composite video, stereo synthesizer audio, joystick input, and serial I/O which may be used for different purposes. It is a step on the path to a standard card size and format, 10x10 cm. with a bus connector on one end, and any external connectors on the other end. The current four mounting holes are an attempt to provide flexible, if not perfectly convenient, mounting options. I have already found, the card is too heavy to just plug in and hang there. I allowed clearance on the alternate edges that can be inserted into a slot or guide.

Here it is attached to the HD6303Y EVB board, with a 7 inch mini monitor:

![](https://github.com/KenWillmott/M8-Game-Board/blob/main/IMG_20230915_113249.jpg)

Here is the test pattern program running. It configures and displays 8x8 text in the TMS9918A's Graphics II mode. In this mode, you have a pixel addressable 256x192 array, with a per-byte choice of 16 foreground and background colours. The characters are backwards because that is how the CGA character set I found was made, in practice a correct font file would be used.

![video screen](https://github.com/KenWillmott/M8-Game-Board/blob/main/IMG_20230915_120120.jpg)

The Graphics II mode uses most of the 16k video RAM, and is the most detailed. For this test, the sprites are disabled, but they are also available in this mode. The colour palette is much more pleasant than the one produced by simple RGB mixing of a few bits, as seen on other displays. There are several other graphics modes and a text mode, but this one uses the most memory so is good for testing. The test program is written in assembler, so it implements the minimal display data that is necessary to prove it is operating correctly - nothing fancy yet.