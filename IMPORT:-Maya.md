# Importing: Maya common issues


### Animations aren't imported properly/at all

The default Maya COLLADA importer apparently cannot handle multiple animations.
You can either:
- Use the [Autodesk FBX Converter](https://www.autodesk.com/developer-network/platform-technologies/fbx-converter-archives) to convert the DAE to an FBX file, and import animations from the FBX.

See [this page from the autodesk website](https://knowledge.autodesk.com/support/maya-lt/learn-explore/caas/CloudHelp/cloudhelp/2017/ENU/MayaLT/files/GUID-9D68FF1A-B73F-4AD8-AE97-1CDCC07AE496-htm.html)

- Work around this by using [Inferry's DAE splitter](https://www.vg-resource.com/thread-30547-post-634261.html#pid634261) to split a DAE file with multiple animations
into multiple DAEs with one animation each.

See [#9](https://github.com/scurest/apicula/issues/9).



### Textures don't mirror/wrap properly

Again, Maya's COLLADA importer doesn't correctly handle the `MIRROR` wrapping mode.
You can set this manually from the Hypershade window, by selecting the "place2dTexture" node for that texture, and checking the appropriate "Wrap U/V" and "Mirror U/V" checkboxes
Here's an example:
![Texture mirroring example](img/mirroring-example-maya.png)

See [this post](https://www.vg-resource.com/thread-30547-post-639624.html#pid639624).


### Vertex colors don't work

This is more of a COLLADA issue. The vertex colors are there but there's no
(good) way to describe how the vertex colors should affect rendering. Here's an
example without, then with vertex colors.

![Vertex color effect example](img/vertex-color-example-maya.png)

The output color should be the component-wise product of the vertex color and
the color sampled from the texture (ie. the same as old-school GL). You can get
this in Blender with a material like this (where the Material node is the
default material you get after importing):

![Maya nodes for vertex colors](img/vertex-color-nodes-maya.png)

# WIP