<META http-equiv=Content-Type content="text/html; charset=iso-8859-1">
<html>
<body>
<h1>Nitro Studio Files Specification</h1>

<h2>Current status</h2>
<p><i>This specification is far from complete, and it may contain errors, since it is the result of reverse-engineering.</i>

<ul>
	<li>11 August 2007 - First published by kiwi.ds@gmail.com</li>
	<li>16 April 2019 - Published on the apicula github wiki</li>
</ul></p>

---


<table width=100% bgcolor=#d0d0d0><tr><td>
<h2>Tables of Contents</h2>
</td></tr></table>

<p><a href="#intro">0. Introduction</a></p>
<ul>
	<li>0.1 Terminology</li>
	<li>0.2 NDS Standard File Header</li>
</ul></p>
<p><a href="#nsbmd">1. NSBMD</a></p>
<ul>
	<li>1.1 'MDL0' Block</li>
	<li>1.2 'TEX0' Block</li>
</ul></p>


---

<table width=100% bgcolor=#d0d0d0><tr><td>
<h2><a name="intro">0. Introduction</a></h2>
</td></tr></table>

Most 3D models found in Nintendo DS games use the following set of Nitro files:
- NSBMD (Nitro Model), which stores polygon models.
- NSBTX (Nitro Texture), which stores texture image and palette data.
- NSBCA (Nitro Character Animation), which stores skeletal animation data.
- NSBTP (Nitro Texture Pattern anim), which stores texture-change animations.
- NSBTA (Nitro Texture Animation), which stores UV-change animations.
- NSBMA (Unknown)
- NSBVA (Unknown)

<h3>0.1 Terminology</h3>
File format is explained in C-style struct declaration.
The following types of variables are used:

```c
s8	1 byte	// signed char
s16	2 bytes	// signed short
s32	4 bytes	// signed long
u8 	1 byte	// unsigned char
u16	2 bytes	// unsigned short
u32	4 bytes	// unsigned long
```

<h3>0.2 NDS Standard File Header</h3>
Many files (besides sound-related) found in DS ROMs share this header structure:

```c
typedef struct	tagNdsStdFile
{
    s8	type[4];	// i.e. 'SDAT', or 'BMD0','BTX0','BCA0', etc...
    u32	magic;		// is either 0x0001FEFF or 0x0002FEFF, this stamp makes sure the file isn't corrupt
    u32	file_size;	// Size of this file (including this struct)
    u16	size;		// Size of this structure (always 16)
    u16 block_amount;	// Amount of Blocks
}		NDSSTDF;
```

<p>After this NDSSTDF header structure, there is <b>block_amount</b> of u32 offsets in sequence.
These <b>block_offset</b>s are 4 bytes each.</p>


---

<table width=100% bgcolor=#d0d0d0><tr><td>
<h2><a name="nsbmd">1. NSBMD Format</a></h2>
</td></tr></table>

<p>It has one or two blocks - 'MDL0' and 'TEX0'.</p>
<p>'MDL0' block is almost always at offset 0x14 (depending on how many <b>block_offset</b>s there are)</p>
<p>This block is followed by a 'TEX0' block, if there is one.</p>

<h3>1.1 'MDL0' Block</h3>

Assume there are 2 Models


<pre style="tab-size:4; -o-tab-size:4; -moz-tab-size:4;">
Offset  Size    Description
------  ----    --------------------------

<b>'MDL0' Block</b>
0x00    4   'MDL0' Model block stamp
0x04    4   block size

--- <b>Model</b>

    --- <b>Header</b>
        0x08    1   dummy 0
        0x09    1   Amount of objects
        0x0a    2   Size of this <b>Header</b>

        --- <b>Unknown Section</b>
            --- <b>Sub-Header</b>
                0x0c    2   Size of this <b>Sub-Header</b>, always = 8
                0x0e    2   Size of this <b>Unknown Section</b>
                0x10    4   Constant = 0x0000017f (useless)
            --- <b>Unknown Data</b> ( x Amount of objects )
                0x14    4   Unknown (useless)
                0x18    4   "
                ...

        --- <b>Data Section: Offset</b>
            --- <b>Sub-Header</b>
                0x1c    2   Size of each <b>Data</b> entry, always = 4
                0x1e    2   Size of this <b>Data Section</b>
            --- <b>Data</b> ( x Amount of objects )
                0x20    4   Points to <b>Model 1</b>, Offset is relative to <b>'MDL0' Block</b>, see below
                0x24    4   "
                ...

        --- <b>Name Section</b> ( x Amount of objects )
            0x28    16  Name of Model
            0x38    16  "
            ...

    --- <b>Model 1</b> (All offsets are relative to Sub-Header i.e. 0x48)
        0x48    4   Size of <b>Model 1</b> (including this 4 bytes)
        0x4c    4   Offset of <b>Additional Model Data</b>
        0x50    4   Offset of <b>Texture & Palette Offset</b>
        0x54    4   Offset of Begin of <b>Display List</b>
        0x58    4   Offset of End of <b>Display List</b>
        0x5c    1
        0x5d    1
        0x5e    1
        0x5f    1   <b>No. of Object</b>
        0x60    1   <b>No. of Material</b>
        0x61    1   <b>No. of Polygon</b>
        0x62    10  Unknown
        0x6c    2   No. of Vertices
        0x6e    2   No. of Polygons
        0x70    2   No. of Triangles
        0x72    2   No. of Quads
        0x74    2   Bounding box X (signed 4.12 Fixed Point)
        0x76    2   Bounding box Y 
        0x78    2   Bounding box Z
        0x7a    2   Bounding box Width ( signed 4.12 Fixed Point)
        0x7c    2   Bounding box Height
        0x7e    2   Bounding box Depth
        0x80    4   Runtime use
        0x84    4   Runtime use

        --- <b>Object</b>
            --- <b>Object Header</b>
                0x00    1   dummy 0
                0x01    1   <b>No. of Object</b>
                0x02    2   Size of <b>Object Header</b>

            --- <b>Unknown Section</b>
                --- <b>Sub-Header</b>
                    0x04    2   Size of <b>Sub-Header</b>
                    0x06    2   Size of <b>Unknown Section</b>
                    0x08    4   Constant = 0x0000017f (useless)
                --- <b>Unknown Data</b> ( x No. of Object )
                    0x1c    4   Unknown (useless)
                    0x20    4   "
                    0x24    4   "
                    ...

            --- <b>Data Section: Offset</b>
                --- <b>Sub-Header</b>
                    0x00    2   Size of each <b>Data</b>, always = 4
                    0x02    2   Size of <b>Data Section</b>
                --- <b>Data</b> ( x No. of Object )
                    0x04    4   Points to <b>Object Definition</b>, Offset is relative to <b>Object</b>, see below
                    0x08    4   "
                    0x0c    4   "
                    ...
            --- <b>Name Section</b> ( x No. of Object )
                0x00    16  Name of Object
                0x04    16  "
                0x08    16  "
                ...
            --- <b>Object Definition</b> ( x No. of Object )
                In each definition:
                0x00    1   Transform Flag
                0x01    3   Unknown

                        7.......0
                Transform Flag: <b>nnnn psrt</b>

                t:  if set, Translation = Identity (No Translation)
                    if = 0, Translation Factors (x, y, z) 12 bytes follow. Each is signed 4.12 fixed point number.

                r:  if set, Rotation = Zero (No Rotation)
                    if = 0, then depends on p bit.

                s:  if set, Scale = Identity (No Scale)
                    if = 0, then ??

                p:  if set, Pivot exists.
                        2 Values (A, B) 4 bytes follow. Each is signed 4.12 fixed point number.
                        <b>nnnn</b> = Pivot No. (0..8)
                        0:  | 1  0  0|  1:  | 0  1  0|  2:  | 0  0  1|
                            | 0  A  B|      | A  0  B|      | A  B  0|
                            | 0  B -A|      | B  0 -A|      | B -A  0|

                        3:  | 0  A  B|  4:  | A  0  B|  5:  | A  B  0|
                            | 1  0  0|      | 0  1  0|      | 0  0  1|
                            | 0  B -A|      | B  0 -A|      | B -A  0|

                        6:  | 0  A  B|  7:  | A  0  B|  8:  | A  B  0|
                            | 0  B -A|      | B  0 -A|      | B -A  0|
                            | 1  0  0|      | 0  1  0|      | 0  0  1|

                    if = 0, then ??

        --- <b>Bone / Skeleton Definition</b>
            Each definition consists of 1 Command Byte + Parameters. Each Parameter is 1 byte.

            Cmd  Para  Desc
            0x06    3  Object ID, Parent ID, dummy 0
            0x26    4  Object ID, Parent ID, dummy 0, Stack ID
            0x46    4  "
            0x66    5  Object ID, Parent ID, dummy 0, Stack ID, Restore ID

            0x00    0  Nop
            0x01    0  End of Bone / Skeleton Definition
            0x02    1  ??
            0x03    1  ??
            0x07    1  ??
            0x08    1  ??
            0x09    8  ??

            0x0b    0  BEGIN (indicate begin of Polygon/Materal pairing)
            0x2b    0  END (indicate end of Polygon/Materal pairing)

            These are Material/Polygon pairing commands, 4 bytes.
            The lower nibble of 2nd Paramter must be 5.
            0x04    3  Material ID, 05, Polygon ID
            0x24    3  "
            0x44    3  "

        --- <b>Texture & Palette Offset</b>
            0x00    2   Offset of <b>Texture Section</b> (relative to <b>Texture & Palette Offset</b>)
            0x02    2   Offset of <b>Palette Section</b> (relative to <b>Texture & Palette Offset</b>)

        --- <b>Material</b>
            --- <b>Material Header</b>
                0x00    1   dummy 0
                0x01    1   <b>No. of Material</b>
                0x02    2   Size of <b>Material Header</b>

            --- <b>Unknown Section</b>
                --- <b>Sub-Header</b>
                    0x04    2   Size of <b>Sub-Header</b>
                    0x06    2   Size of <b>Unknown Section</b>
                    0x08    4   Constant = 0x0000017f (useless)
                --- <b>Unknown Data</b> ( x No. of Material )
                    0x1c    4   Unknown (useless)
                    0x20    4   "
                    0x24    4   "
                    ...

            --- <b>Data Section: Offset</b>
                --- <b>Sub-Header</b>
                    0x00    2   Size of each <b>Data</b>, always = 4
                    0x02    2   Size of <b>Data Section</b>
                --- <b>Data</b> ( x No. of Material )
                    0x04    4   Points to <b>Material Definition</b>, Offset is relative to <b>Material</b>, see below
                    0x08    4   "
                    0x0c    4   "
                    ...

            --- <b>Name Section</b> ( x No. of Material )
                0x00    16  Name of Material
                0x04    16  "
                0x08    16  "

            --- <b>Texture Section</b>
                0x00    1   dummy 0
                0x01    1   <b>No. of Texture</b>
                0x02    2   Size of <b>Texture Header</b>

                --- <b>Unknown Section</b>
                    --- <b>Sub-Header</b>
                        0x04    2   Size of <b>Sub-Header</b>
                        0x06    2   Size of <b>Unknown Section</b>
                        0x08    4   Constant = 0x0000017f (useless)
                    --- <b>Unknown Data</b> ( x No. of Texture )
                        0x1c    4   Unknown (useless)
                        0x20    4   "
                        0x24    4   "
                        ...

                --- <b>Data Section: Material/Texture pairing</b>
                    --- <b>Sub-Header</b>
                        0x00    2   Size of each <b>Data</b>, always = 4
                        0x02    2   Size of <b>Data Section</b>
                    --- <b>Data</b> ( x No. of Object )
                        0x04    2   Offset of <b>Matching Data</b> (relative to <b>Texture & Palette Offset</b>)
                        0x06    1   No. of associated Material (a texture can be paired up with more than one material)
                        0x07    1   dummy 0

                        0x08    2   Offset of <b>Matching Data</b>
                        0x0a    1   No. of associated Material
                        0x0b    1   dummy 0

                        0x0c    2   Offset of <b>Matching Data</b>
                        0x0e    1   No. of associated Material
                        0x0f    1   dummy 0

                        ...

                --- <b>Name Section</b> ( x No. of Texture )
                    0x00    16  Name of Texture
                    0x04    16  "
                    0x08    16  "
                    ...

            --- <b>Palette Section</b>
                0x00    1   dummy 0
                0x01    1   <b>No. of Palette</b>
                0x02    2   Size of <b>Palette Header</b>

                --- <b>Unknown Section</b>
                    --- <b>Sub-Header</b>
                        0x04    2   Size of <b>Sub-Header</b>
                        0x06    2   Size of <b>Unknown Section</b>
                        0x08    4   Constant = 0x0000017f (useless)
                    --- <b>Unknown Data</b> ( x No. of Object )
                        0x1c    4   Unknown (useless)
                        0x20    4   "
                        0x24    4   "
                        ...

                --- <b>Data Section: Material/Texture pairing</b>
                    --- <b>Sub-Header</b>
                        0x00    2   Size of each <b>Data</b>, always = 4
                        0x02    2   Size of <b>Data Section</b>
                    --- <b>Data</b> ( x No. of Object )
                        0x04    2   Offset of <b>Matching Data</b> (relative to <b>Texture & Palette Offset</b>)
                        0x06    1   No. of associated Material (a palette can be paired up with more than one material)
                        0x07    1   dummy 0

                        0x08    2   Offset of <b>Matching Data</b>
                        0x0a    1   No. of associated Material
                        0x0b    1   dummy 0

                        0x0c    2   Offset of <b>Matching Data</b>
                        0x0e    1   No. of associated Material
                        0x0f    1   dummy 0

                        ...

                --- <b>Name Section</b> ( x No. of Palette )
                    0x00    16  Name of Palette
                    0x04    16  "
                    0x08    16  "
                    ...

            --- <b>Material Definition</b> ( x No. of Material )
                Usually 48 bytes for each material

        --- <b>Polygon</b>
            --- <b>Polygon Header</b>
                0x00    1   dummy 0
                0x01    1   <b>No. of Polygon</b>
                0x02    2   Size of <b>Polygon Header</b>

            --- <b>Unknown Section</b>
                --- <b>Sub-Header</b>
                    0x04    2   Size of <b>Sub-Header</b>
                    0x06    2   Size of <b>Unknown Section</b>
                    0x08    4   Constant = 0x0000017f (useless)
                --- <b>Unknown Data</b> ( x No. of Polygon )
                    0x1c    4   Unknown (useless)
                    0x20    4   "
                    0x24    4   "
                    ...

            --- <b>Data Section: Offset</b>
                --- <b>Sub-Header</b>
                    0x00    2   Size of each <b>Data</b>, always = 4
                    0x02    2   Size of <b>Data Section</b>
                --- <b>Data</b> ( x No. of Polygon )
                    0x04    4   Points to <b>Polygon Definition</b>, Offset is relative to <b>Polygon</b>, see below
                    0x08    4   "
                    0x0c    4   "
                    ...

            --- <b>Name Section</b> ( x No. of Polygon )
                0x00    16  Name of Polygon
                0x04    16  "
                0x08    16  "
                ...

            --- <b>Polygon Definition</b> ( x No. of Polygon )
                0x00    4
                0x04    4
                0x08    4   Points to <b>Display List</b>, Offset is relative to <b>Polygon Definition</b>, see below
                0x0c    4   Size of Display List

                0x10    4
                0x14    4
                0x18    4   Points to <b>Display List</b>
                0x1c    4   Size of Display List

                ...

            --- <b>Display List</b>
                The Display List is actually packed geometry command. See <a href="http://www.akkit.org/info/gbatek.htm#ds3dvideo">DStek</a> for more info.

    --- <b>Model 2</b>
        ...
</pre>