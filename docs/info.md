## How it Works

This is a standalone single tile VGA demo that runs, intentionally, without
input. All input pins are unused, including the reset and enable pins. This
project is what is known as a
[quine](https://en.wikipedia.org/wiki/Quine_(computing)). A quine is generally
a computer program which takes no input and a produces a copy of its own source
code as output. Typically, this involves creating a specially formatted string
of source code and the program emits that approximate string once, and then one
nearly like again. Typically, software quines leverage a mountain of software
abstractions that make it easier to implement a quine in your language of
choice. They generally build upon standard libraries, operating systems, and
other implicit software inputs that are not included in the output. Verilog and
other HDLs generally provide none of this helpful abstraction.

If you inspect the source of this project, you will find two sections which are
nearly identical, separated by a long binary array which encodes 64 ASCII
character codes into a bitmap/pixel font. Each character is 4x8 pixels wide.
The 640x480 VGA display output separates code characters by one pixel in the
horizontal direction and an additional eight pixels vertically. That enables
displaying up to 128x30 (3840) characters. Since the source array is
approximately repeated twice within the quine, that leaves us with about 896
characters of Verilog.

The font bitmap is 2048, represented in binary. This is necessary to improve
routing during synthesis since it effectively must encode the font bitmap ROM
twice--once for the 'character' lookup, and a second time for pixel coloring.
By making the access pattern a single bit rather than four bits like the hex
encoding in earlier code, the routing/wiring is decreased and improved cell
density is afforded. Since whitespace is only required between keywords,
techniques to limit the source array were used. Consequently, the smaller
sources minimizes the combinatorial logic required to encode the source itself
and makes for a smaller circuit. Multiple statements were combined when
possible, single character variables were used, and if a value was used once,
it was rolled into the calculation. Otherwise helpful parentheses were deleted
when order of operations could be leveraged instead. Many of the constants are
large and not obvious, but represent character indexing values. The result is a
very compact, nearly indecipherable blob of logic:

![VGA output vs Verilog source. Find the Easter Egg](vga_vs_verilog.png)

## How to Test

Plug into a VGA monitor and select this circuit to test. The circuit must be
clocked at (or very near) to **25.175 MHz**.

## External hardware

Requires the [TinyVGA PMOD](https://github.com/mole99/tiny-vga)
