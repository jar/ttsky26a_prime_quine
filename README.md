![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Tiny Tapeout Single Tile VGA Quine

This began as an entry into the [TTSKY26A Demoscene
Competition](https://tinytapeout.com/competitions/demoscene-ttsky26a-announce/).
That demo was two tiles and this updated version has been compressed to a
single tile.

A quine is a program which takes no input and outputs a copy of its own source
code. As far as I know, this has never been done in silicon before this
project. Every software quine generally benefits from a mountain of software
layers which amount to additional implicit inputs. They do not need to consider
the concept of a font and interface signals are abstracted. This single tile
circuit encodes an ASCII font bitmap and the logic required to output its HDL
source over VGA:

![VGA output vs Verilog source. Find the Easter Egg](docs/vga_vs_verilog.png)

[Read the documentation](docs/info.md) to learn how this works and how to use
the circuit.

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper
than ever to get your digital and analog designs manufactured on a real chip.

To learn more and get started, visit https://tinytapeout.com.
