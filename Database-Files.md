The databases are plain text files, using either simple line-based syntax or JSON. The databases are located in `database/<device_class>/`.

The `settings.sh` file contains some configurations used by the tools that generate the database, including the region of interest (ROI, see [[Glossary]]).

## Tilegrid

The file `tilegrid.json` contains lists of all tiles in the ROI and the configuration segments formed by those tiles. It also documents the membership relationship of tiles and segments.

For each segment this contains the configuration frame base address, and the word offset within the frames, as well as the number of frames for the segment and number of occupied words in each frame.

For each tile this file contains the tile type, grid X/Y coordinates for the tile, and sites (slices) within the tile.

Note that pairs of INT-tiles and non-INT-tiles form a segment. The same type-name (e.g. `CLBLL_R` is used for the non-INT tile within the segment, and the segment itself). So for example, a `CLBLL_R` segment contains a `CLBLL_R` tile and an `INT_R` tile.

## Tileconn

The file `tileconn.json` contains the information how the wires of neighboring tiles are connected to each other. It contains one entry for each pair of tile types, each containing a list of pairs of wires that belong to the same node.

## Segment bit positions

Bit positions within a segment are written using the following notation: A two digit decimal number followed by an underscore followed by a two digit decimal number. For example `26_47`.

The first number indicates the frame address relative to the base frame address for the segment and ranges from `00` to `35` for Atrix-7 CLB segments.

The second number indicates the bit position within that frame, relative to the word offset for the segment. So 47 refers to bit position 47, or bit 15 in the second word.

## .bits example

Say entry is: bit_0002050b_002_05

2 step process:
* Decode which segment
* Decode which bit within that segment

We have:
* Frame address 0x0002050b (hex)
* Word #: 2 (decimal, 0-99)
* Bit #: 5 (decimal, 0-31)

The CLB tile and the associated interconnect switchbox tile are configured together as a segment. However, configuration data is grouped by segment column rather than tile column. First, note this segment consists of 36 frames. Second, note there are 100 32 bit words per frame (+ 1 for checksum => 101 actual). Each segment takes 2 of those words meaning 50 segments (ie 50 CLB tiles + 50 interconnect tiles) are effected per frame. This means that the smallest unit that can be fully configured is a group of 50 CLB tile + switchbox tile segments taking 4 * 36 * 101 = 14544 bytes. Finally, note segment columns are aligned to 0x80 addresses (which easily fits the 36 required frames).

tilegrid.json defines addresses more precisely. Taking 0x0002050b, the frame base address is 0x0002050b & 0xFFFFFF80 => 0x00020500. The frame offset is 0x0002050b & 0x7F => 0x0B => 11.

So in  summary:
* Frame base address: 0x00020500
* Frame offset: 0x0B (11)
* Frame word #: 2
* Frame word bit #: 5

So, with this in mind, we have frame base address 0x00020500 and word # 2. This maps to tilegrid.json entry SEG_CLBLL_L_X12Y101 (has "baseaddr": ["0x00020600", 2]). This also yields "type": "clbll_l" meaning we are configuring a CLBLL_L.

Looking at segbits_clbll_l.db, we need to look up the bit at segment column 11, offset at bit 5. However, this is not present, so we fall back to segbits_int_l.db. This yields a few entries related to EL1BEG (ex: INT_L.EL1BEG_N3.EL1END0 11_05 13_05).

## Mask Files

For each segment type there is a mask file `mask_<seg_type>.db` that contains one line for each bit that has been observed being set in any of the example designs generated during generation of the database. The lines simply contain the keyword `bit` followed by the bit position. This database is used to identify unused bits in the configuration segments.

## Tag Files

Tag files document the meaning of individual configuration bits or bit pattern. They contain one line for each pattern. The first word (sequence of non-whitespace characters) in that line is the *configuration tag*, the remaining words in the line is the list of bits for that pattern. A bit prefixed with a `!` marks a bit that must be cleared, a bit bit not prefixed with a `!` marks a bit that must be set.

No configuration tag may include the bit pattern for another tag as subset. If it does then this is an indicator that there is an incorrect entry in the database. Usually this either means that a tag has additional bits in their pattern that should not be there, or that `!<bit>` entries are missing for one or more tags.

# Interconnect PIP Tags

Tags for interconnect PIPs are stored in the `segbits_int_l.db` and `segbits_int_r.db` database files. For example, look at `segbits_int_l.db` for the bits that configure the `INT_L` tile in a `CLBLL_L` or `CLBLM_L` segment. 

Tags that enable interconnect PIPs have the following syntax: `<tile_type>.<destination_wire>.<source_wire>`.

The `<tile_type>` may be `INT_L` or `INT_R`. The destination and source wires are wire names in that tile type. For example, consider the following entry in `segbits_int_l.db`: `INT_L.NL1BEG1.NN6END2 07_32 12_33`

This means that the bits `07_32` and `12_33` must be set in the segment to drive the value from the wire `NN6END2` to the wire `NL1BEG1`.

# Pseudo PIPs

Pseudo PIPs are PIPs in the Vivado tool, but do not have actual bit pattern. The `ppips_*.db` files contain information on pseudo-PIPs. Those files contain one entry per pseudo-PIP, each with one of the following three tags: `always`, `default` or `hint`. The tag `always` is used for pseudo-PIPs that are actually always-on, i.e. that are permanent connections between two wires. The tag `default` is used for pseudo-PIPs that represent the default behavior if no other driver has been configured for the destination net (all `default` pseudo-PIPs connect to the `VCC_WIRE` net). And the tag `hint` is used for PIPs that are used by Vivado to tell the router that two logic slice outputs drive the same value, i.e. behave like they are connected as far as the routing process is concerned.

# CLB Configurations Tags

Tags for CLB tiles use a dot-separated hierarchy for their tag names. For example the tag `CLBLL_L.SLICEL_X0.ALUT.INIT[00]` documents the bit position of the LSB LUT init bit for the ALUT for the slice with even X coordinate within a `CLBLL_L` tile. (There are 4 LUTs in a slice: ALUT, BLUT, CLUT, and DLUT. And there are two slices in a CLB tile: One with an even X coordinate using the `SLICEL_X0` namespace for tags, and one with an odd X coordinate using the `SLICEL_X1` namespace for tags.)

Also note mapping between FF/latch library elements and CLB FF's:

|  Element | CE | CK | D | SR | Q |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| FDRE | CE | C | D | R | Q |
| FDPE | CE | C | D | PRE | Q |
| FDSE | CE | C | D | S | Q |
| FDCE | CE | C | D | CLR | Q |
| LDPE | GE | G | D | PRE | Q |
| LDCE | GE | G | D | CLR | Q |

And required configuration (as noted below):

|  Element | FFSYNC | LATCH | ZRST |
| ------------- | ------------- | ------------- | ------------- |
| FDPE |  |  |  |
| FDSE | 1 |  |  |
| FDRE | 1 |  | 1 |
| FDCE |  |  | 1 |
| LDCE |  | 1 | 1 |
| LDPE |  | 1 |  |


## CLBL[LM]_[LR].SLICE[LM]_X[01].[ABCD]*FF.ZINI

Sets GSR FF or latch value

FF
* 0: reset / initialize to 1
* 1: reset / initialize to 0

Latch
* 0: reset / initialize to 0
* 1: reset / initialize to 1

## CLBL[LM]_[LR].SLICE[LM]_X[01].[ABCD]*FF.ZRST

Set when reset signal should set storage element to 0. Specifically:

 * 0: FDRE, FDCE, and LDCE primitives
 * 1: FDPE, FDSE, and LDPE primitives

## CLBL[LM]_[LR].SLICE[LM]_X[01].[ABCD]LUT5

Whether a LUT has one or two outputs
* 0: use as LUT6 (one output)
* 1: use as LUT6_2 (two LUTs with shared inputs)

TODO: consider renaming to LUT6_2

## CLBL[LM]_[LR].SLICE[LM]_X[01].[ABCD]LUT.INIT

TBD

## CLBL[LM]_[LR].SLICE[LM]_X[01].FFSYNC

Unlike most bits, shared between all CLB FFs

 * 0: synchronous reset, specifically FDPE, FDCE, LDCE, and LDPE primitives
 * 1: asynchronous reset, specifically FDSE and FDRE primitives

## CLBL[LM]_[LR].SLICE[LM]_X[01].LATCH

Controls latch vs FF behavior for the CLB

 * 0: all storage elements in the CLB are FF's
 * 1: LUT6 storage elements are latches (LDCE or LDPE). LUT5 storage elements cannot be used

## CLBL[LM]_[LR].SLICE[LM]_X[01].CEUSEDMUX

Configure ability to drive clock enable (CE) or always enable clock
* 0: always on (CE=1)
* 1: controlled (CE=mywire)

## CLBL[LM]_[LR].SLICE[LM]_X[01].SRUSEDMUX

Configure ability to reset FF after GSR
* 0: never reset (R=0)
* 1: controlled (R=mywire)

TODO: how used when SR?

## CLBL[LM]_[LR].SLICE[LM]_X[01].CLKINV

Whether to invert the clock going into a slice.

FF:
* 0: normal clock
* 1: invert clock

Latch:
* 0: invert clock
* 1: normal clock

That is, for example, FDSE_1 will have the bit set, but LDCE_1 will have the bit clear.

Note: clock cannot be inverted at individual FF's
