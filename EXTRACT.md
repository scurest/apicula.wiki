## What file types are supported?

apicula understands the following Nitro files

* `NSBMD` — container for models, and potentially textures and palettes
* `NSBTX` — container for textures and palettes
* `NSBCA` — container for skeletal animations
* `NSBTP` — [partially supported, buggy] container for texture pattern animations

They can be recognized by their first four bytes in a hex editor. "BMD0" for
NSBMDs, "BTX0" for NSBTXs, etc.


## Extracting with apicula

apicula can scan a file and extract all of the Nitro files it finds in it with

    apicula extract <FILE TO SCAN> -o <OUTPUT DIR>

Any files found will be placed in `OUTPUT_DIR`.

This just looks at every offset in a file and checks if there is a valid Nitro
file there. Any blocks in the file that have been compressed with the DS's LZ77
algorithms are also decompressed and searched.


## Ideas for finding files

### Extract from a ROM

You can often get everything from a game by just scanning the ROM

    apicula extract ROM.nds -o <OUTPUT_DIR>

### Dump the filesystem from a ROM

You can dump the filesystem off of a ROM with ndstool

    ndstool -x ROM.nds -d <DUMP_DIR>

Then look for any Nitro files. You will need to unpack/decompress any files
yourself, but you'll have the original filenames and directory structure.

### Recursively extract from a filesystem dump

As a combination of the above methods, [this Python
script](https://gist.github.com/scurest/635f2ab5fe0651bf0cc10113e50cc6e2) will
dump a ROM with ndstool, then recursively run `apicula extract` on each file,
saving anything it finds. This finds the same files as the first method, but
preserves the directory structure from the ROM's FS.

### Extract from a memory dump

You can take a memory dump while the game is running in an emulator and extract
from that. In DeSmuME, you can do this through the Memory Viewer (on Windows),
or by connecting to a gdb stub and dumping with `dump binary memory MEM_DUMP.mem 0x0
0x4000000`.

You should be able to get any models that are on-screen when you dump the
memory. Since at run-time any special compression or headers should be removed,
you might be able to extract models from a memory dump that you couldn't get
from the static ROM.

**WARNING: Extracting from memory dumps usually results in corrupted textures.**
My guess is because the memory is reused after copying texture data to VRAM.

### Et cetera

Some games may have special formats, etc. that you'll need to figure out how to
decode yourself. And of course a game may not use the NSBMD formats for models
at all!
