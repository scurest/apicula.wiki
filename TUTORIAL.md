What you'll need for this tutorial

* apicula
* LowLine's [Console Tool](http://llref.emutalk.net/projects/ctool/) (requires Java)
* Blender (I'm using 2.78), or another program to open COLLADA files
* the ROM image for the game your interested in; I'll be using _Ore wa Omae o Mamoru_

I'll assume the `apicula` binary and the ROM image are located in the same folder.

## Extract

First, we'll extract a model from the ROM. Bring up Console Tool and open the ROM image.
The filesystem of the ROM will be shown. There's no way to know exactly where a model you're
looking for is located, but for _Ore wa Omae o Mamoru_, the directory structure is fairly
logical. For example, the enemy models are in `/contents/ENEMY/`. Let's extract one!

![](http://scurest.github.io/apicula/tut0.png)

This is the first boss (Boss + 0 = `B00`). The file extension is `nsbmd`, but `BMD` or `BMD0` are also
common. Also note that the "File Information" display shows "Model" in the "Type" field.

At this point you can double-click the `b00A.nsbmd` file to view the model in Console Tool.

Select "Extract" (the blue arrow) from the toolbar or the context menu to extract `b00A.nsbmd`
to the directory containing the ROM file. (Note: this will overwrite any file in this directory
with the same name without warning.)

Let's also select an animation.

![](http://scurest.github.io/apicula/tut1.png)

The extensions `nsbca`, `BCA`, or `BCA0` are common. In _Ore wa Omae o Mamoru_, every animation
is in a separate file, but in other games, one `nsbca` will often contain multiple animations.
Here, we can easily see all the animations the boss can do; walking, jumping, idling, etc.
`b00Threat.nsbca` sounds cool! Let's extract that too.

(See also [EXTRACT](https://github.com/scurest/apicula/wiki/EXTRACT) for a way to extract data files
from a ROM using apicula.)

## Viewing

There should now be two new files in the directory containing `apicula` and the ROM: `b00A.nsbmd`
and `b00Threat.nsbca`. Now we'll view them with apicula.

apicula is a command-line program, so open a terminal to the directory with your files. (Hint: on
Windows, you can do this by opening the folder in the Windows Explorer and entering `cmd` in the
address bar.)

apicula is called like

    apicula <SUBCOMMAND> <INPUT FILES> <OPTIONS>

The first subcommand is `view` or just `v`. Run the command

    apicula v b00A.nsbmd b00Threat.nsbca

A window should appear and the controls will be printed to the terminal. Use the mouse to look around
and `WASD` to move. You are initially underneath the boss; try moving around to get a better view of
him :)

![](http://scurest.github.io/apicula/tut2.png)

By default, you are shown the bind pose. Use the `O` and `P` keys to cycle through the animations.
Note that the current model and animation name are shown in the title bar.

Here's `b00Threat.nsbca`.

![](http://scurest.github.io/apicula/tut3.png)

Raar!

## Converting to COLLADA

The second subcommand is `convert` or just `c`. Run the command

    apicula c b00A.nsbmd b00Threat.nsbca -o b00A

The input files are same as before, but the extra flag `-o b00A` has been added. This tell apicula what
folder to put the COLLADA files and textures in. This folder must NOT exist beforehand, so pick a name
that doesn't exist yet.

Inside the folder `b00A` there will be two files:

* `b00A.dae`
* `b00A.png`

To open the COLLADA in Blender, bring up Blender, select **File > Import > Collada (Default) (.dae)** and
navigate to `b00A.dae`, then click **Import COLLADA**. The model should be loaded into the scene

![](http://scurest.github.io/apicula/tut4.png)

(If you don't see the textures, try setting the Viewport Shading to "Material". If this makes the textures all black, ensure that **World > Environmental Lighting** in the Properties panel is turned on.)

Clicking the play button in the Timeline will play the `b00Threat` animation.

-------

-------

-------

That's it! You can feed an arbitrary number of models and animations into apicula and have it show or
convert them in one call, but a small warning: the connection between a model, a texture, and an animation
is based on a heuristic. If the textures or animations for a different model are being applied to your
model, try passing the smallest number of files possible.
