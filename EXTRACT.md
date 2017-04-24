apicula understands three kinds of Nitro files:

* MDL — model file with joints
* TEX — textures and palettes
* JNT — skeletal animation

However, although it should handle these files by themselves, they almost always occur in a container file, one of

* BMD — container for MDLs and TEXs
* BTX — container for TEXs
* BCA — container for JNTs

apicula can search a file and extract any of these container files it can find in it using the command

    apicula x <FILE TO SEARCH> -o <OUTPUT DIR>

It does this by looking for an offset in the input file that can begin a container file, trying to read it in, and if it succeeds, copying the block of data into a file in the output directory.

Particularly notable is that a whole ROM can be used as the input file to try to extract all the models from a game. This can useful for some games whose archive formats file system extractors like Console Tool can't understand (ex: _Rune Factory_). On the other hand, this won't work at all if the Nitro files are compressed, while Console Tool may be able to decompress them (ex: _Kingdom Hearts: 358/2 Days_). Try various things!

---------

Also, a quick heads-up about memory dumps:

You might have realized that you can also use a memory dump as the input file for extraction to try to find all the models used at a particular point in gameplay. (You can generate a memory dump using the Memory Viewer of DeSmuME on Windows, or on other operating systems by connecting to DeSmuME's gdb stub and using `dump binary memory dump.mem 0x0 0x4000000`.) IME, this is _not_ usually a good idea. The texture and palette section of a BMD in memory is usually overwritten (although MDL and JNT data seems to be okay), and apicula will somewhat ungracefully crash if the texture data is corrupt. However, it doesn't always fail, and you can get some data out this way, so this could be useful if you can't locate a model file in the ROM filesystem.