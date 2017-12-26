We try to use Xilinx terminology for as many things as possible. Where we introduce our own terms we try to make sure they don't collide  with Xilinx terms.

The [Xilinx UG912](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2016_2/ug912-vivado-properties.pdf) provides excellent descriptions for many of the Xilinx terms used to describe device features and design netlists.

# Xilinx Terminology

## Actual Hardware

#### BEL

A **B**asic **EL**ement on the chip. For example a LUT5, LUT6, CARRY4, or MUX, but not PIPs.

Sometimes called "BLE" -- **B**asic **L**ogic **E**lement.

BELs come in two types;
 * Basic BEL - A logic unit which does things.
 * Routing BEL - A unit which is statically configured at the routing time.

#### Tile

A container for Sites and Slices. The whole chip is a grid of Tiles.

The most important tile types are left and right interconnect tiles (`INT_L` and `INT_R`) and left and right CLB logic/memory tiles (`CLBLL_L`, `CLBLL_R`, `CLBLM_L`, `CLBLM_R`).

#### Slice

Slices are the parts of CLB tiles that contain the BELs. A `CLBLL_L`/`CLBLL_R` tile contains two SLICEL slices. A `CLBLM_L`/`CLBLM_R` tile contains one `SLICEL` slice and one `SLICEM` slice.

#### Site

A site is the part of a tile where BELs can be placed. The slices in CLB tiles are sites.

#### Wire

A physical wire within a tile.

#### Node

A routing node on the device. Routing nodes that are local to a tile map 1:1 to a wire. A routing node that spans multiple tiles maps to multiple wires, one in each tile it spans.

#### PIP

A **P**rogrammable **I**nterconnect **P**oint. This is a programmable connection between two wires in a tile.

## Netlists

#### Cell

FIXME: Add info

#### Net

FIXME: Add info

## Bit-Stream

#### Configuration Column

A collection of tiles that are configured by the same set of configuration frames. Logic columns span 50 tiles vertically and two tiles horizontally (pairs of logic tiles and interconnect tiles).

#### Configuration Frame

A configuration frame in the bit-stream. Each frame has a 32 bit frame address and 101 payload words, 32 bit each. The 50th payload words is an EEC. The 7 LSB bits of the frame address are the frame index within the configuration column (called "minor frame address" in the Xilinx documentation), the rest of the frame address identifies the configuration column (called "base frame address" in our nomenclature).

The bits in an individual frame are spread out over the entire column. For example, in a logic column with 50 tiles, the first tile is configured with the first two words in each frame, the next tile with the next two words, and so forth.

# Project X-Ray Terminology

#### Region of Interest (ROI)

A rectangular region on the FPGA that is the current focus of our study. Right now this is `SLICE_X12Y100:SLICE_X27Y149` on a `xc7a50tfgg484-1` chip.

#### Frame Base Address

The first configuration frame address for a column. A frame base address has always the 7 LSB bits cleared.

#### Segment

All configuration bits for a horizontal slice of a Column. This corresponds to two ranges: a range of frames and a range of words within frames. A Segment of a logic column is 36 frames wide and 2 words high.

#### Database

Text files containing meaningful labels for bit positions within Segments.

#### Fuzzer

Scripts and a Makefile to generate one or more Specimens and then turn the data from those Specimens into a Database.

#### Specimen

A bitstream of a (usually auto-generated) design with additional files containing information about the placed and routed design. This additional files are usually generated using Vivado TCL scripts querying the Vivado design database.
