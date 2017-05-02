apicula understands three kinds of Nitro containers

* NSBMD — container for models, textures, and palettes
* NSBTX — container for textures and palettes
* NSBCA — container for skeletal animations

apicula can search a file, such as a ROM, and extract all of these container files it can find in it using the command

    apicula x <FILE TO SEARCH> -o <OUTPUT DIR>

If you're lucky, you can extract all the models from a game with this command.

It works by looking for an offset in the input file that can begin a container file, trying to read it in, and if it succeeds, copying the block of data into a file in the output directory. It will also make a mild attempt to decompress data, but generally it works best if the data is stored raw.

This is useful for games which use archive formats that extraction tools, like Console Tool, don't understand (for example, _Rune Factory_) because it doesn't require understanding the format of the game data at all. On the other hand, this won't be able to find files that are non-trivially compressed, while a dedicated extraction tool may be able to (for example, Console Tool can extract the archive files in _Kingdom Hearts: 358/2 Days_).

---------

Also, a quick heads-up about memory dumps:

You might have realized that you can also use a memory dump as the input file for extraction to try to find all the models used at a particular point in gameplay. (You can generate a memory dump using the Memory Viewer of DeSmuME on Windows, or on other operating systems by connecting to DeSmuME's gdb stub and using `dump binary memory dump.mem 0x0 0x4000000`.) IME, this is _not_ usually a good idea. The texture and palette section of a BMD in memory is usually overwritten (although MDL and JNT data seems to be okay), and apicula will somewhat ungracefully crash if the texture data is corrupt. However, it doesn't always fail, and you can get some data out this way, so this could be useful if you can't figure out how to extract a file from the ROM.