The Agon Light Tile Engine operates on tiles that are 8x8 pixels stored in RGBA2222 format (technically ABGR2222 format). 

While there are many different ways that these tiles could be created, the Agon Light Tile Editor uses a proprietary file format for loading and saving tiles. 

This format uses the ".TILE" file extension.

## Header

The .TILE file format requires a four byte header:

- Byte 0: Version - should be set to 1.
- Byte 1: Currently undefined - should be set to 0.
- Byte 2: Currently undefined - should be set to 0.
- Byte 3: Currently undefined - should be set to 0.

## Tile Data

As detailed above in the header section, the current version of the TILE file format is 1. This version is currently capable of supporting a single tile per file.

Following the header, the rest of the file comprises of 64 bytes (one byte per pixel) representing each pixel in the tile, reading from the top left to the bottom right as shown below:

```
00 01 02 03 04 05 06 07
08 09 0A 0B 0C 0D 0E 0F
10 11 12 13 14 15 16 17
18 19 1A 1B 1C 1D 1E 1F
20 21 22 23 24 25 26 27
28 29 2A 2B 2C 2D 2E 2F
30 31 32 33 34 35 36 37
38 39 3A 3B 3C 3D 3E 3F
```

