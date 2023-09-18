Welcome to the M8-Game-Board wiki!

The M8 Game Board is an accessory board for a single board, or multi board M8 bus compliant system. It provides composite video, stereo synthesizer audio, joystick input, and serial I/O which may be used for different purposes. It is a step on the path to a standard card size and format, 10x10 cm. with a bus connector on one end, and any external connectors on the other end. The current four mounting holes are an attempt to provide flexible, if not perfectly convenient, mounting options. I have already found, the card is too heavy to just plug in and hang there. I allowed clearance on the alternate edges that can be inserted into a slot or guide.

Here it is attached to the HD6303Y EVB board, with a 7 inch mini monitor:

![](https://github.com/KenWillmott/M8-Game-Board/blob/main/IMG_20230915_113249.jpg)

Here is the test pattern program running. It configures and displays 8x8 text in the TMS9918A's Graphics II mode. In this mode, you have a pixel addressable 256x192 array, with a per-byte choice of 16 foreground and background colours. The characters are backwards because that is how the CGA character set I found was made, in practice a correct font file would be used.

![video screen](https://github.com/KenWillmott/M8-Game-Board/blob/main/IMG_20230915_120120.jpg)

The Graphics II mode uses most of the 16k video RAM, and is the most detailed. For this test, the sprites are disabled, but they are also available in this mode. The colour palette is much more pleasant than the one produced by simple RGB mixing of a few bits, as seen on other displays. There are several other graphics modes and a text mode, but this one uses the most memory so is good for testing. The test program is written in assembler, so it implements the minimal display data that is necessary to prove it is operating correctly - nothing fancy yet.

### Special Problems

The peripherals on the card must be run at or below their maximum access cycle timing values. Precise values haven't been worked out yet, but it is at least certain that the 1.0MHz bus speed of the EVB (running at 3.0MHz and using E clock stretching) is perfectly safe. Systems that run on a baud rate crystal, e.g. 7.3728, have a 1.8432MHz E clock and so only mainly 2.0MHz parts will work such as the "B" series Motorola, e.g. MC68B50. I'm reviewing timing to try to come up with a maximum bus speed that it can tolerate. In the design phase, I thought that it should run safely at 2.0MHz but the review and testing is needed.

A gremlin came up - MOS/CMOS imperfect compatibility. As a result, with a CMOS processor like the HD6303, you can write the TMS9918A but you can not read reliably since it's a NMOS chip. This is really a case for all CMOS processor main boards or modules, to have TTL compatible buffers, e.g. 74HCTxx type. They can better read and write legacy NMOS peripheral IC's.

The VDP consumes a lot of power and so gets quite hot. I found, with an extension USB cable, the system would not boot correctly. This was because the supply voltage had dropped considerably as a result of the extra current (the rest of the sytem uses very little). I anticipated this and put jumpers on the board for external 5 volt power. If unregulated USB power is used, there is a practical limit to what legacy hardware you can supply it with. So it is better to supply power from an external 5V source.

Graphics Mode II has display memory allocation restrictions that are not clearly documented in the manufacturer data sheet. This can't be overlooked since it is the only mode that has full 256x192 pixel address-ability for general purpose graphics. Fortunately, I was able to fully qualify those:

* the Pattern Generator Table and the Pattern Colour Table must each begin on an 8k boundary. As mentioned in the data sheet, in this one special case, the "low order bits" of their control registers must be set to one, what isn't clear is that it is the single high order bit of each register value, determines which half of memory will be used. Thus one of them will always be "0" and the other one will be "1".
* the Sprite Pattern Table and the Sprite Name Table register must point to the same 8k block of display memory, i.e. the tables must be in the same 8k block. This restricts the entire Sprite memory to exactly 2k. In consequence slightly fewer sprites can be used, since the Pattern and Name table must share the 2k space. Luckily, only a few sprites are sacrificed for that, example 28 instead of 32 16x16 sprite patterns.
