Common issues importing into Blender

---

### There's only one animation

Blender's COLLADA importer doesn't handle multiple animations. You can work
around this by using [Inferry's DAE
splitter](https://www.vg-resource.com/thread-30547-post-634261.html#pid634261)
to split a DAE file with multiple animations into multiple DAEs with one
animation each.

See [#9](https://github.com/scurest/apicula/issues/9).

---

### Textures don't mirror/wrap properly

Again, Blender's COLLADA importer doesn't correctly handle the `MIRROR` wrapping
mode. You can set this manually under **Images** > **Image Mapping** >
**Mirror**. Here's an example

![Texture mirroring example](img/mirroring-example.png)

See [this post](https://www.vg-resource.com/thread-30547-post-639624.html#pid639624).

---

### Vertex colors don't work

This is more of a COLLADA issue. The vertex colors are there but there's no
(good) way to describe how the vertex colors should affect rendering. Here's an
example without, then with vertex colors.

![Vertex color effect example](img/vertex-color-example.png)

The output color should be the component-wise product of the vertex color and
the color sampled from the texture (ie. the same as old-school GL). You can get
this in Blender with a material like this (where the Material node is the
default material you get after importing):

![Blender nodes for vertex colors](img/vertex-color-nodes.png)

You can try running [this script](https://gist.github.com/scurest/383b40dcf619cd19c7628bfdafa9fa6b)
(from Blender's Text Editor) after importing your .dae file to automatically do
this for this all your materials.

---

### Try using glTF instead

You can also see if [glTF](https://github.com/KhronosGroup/glTF) works better
than COLLADA. You can convert to .glb with

    apicula convert <your files> --f=glb -o <out dir>

Blender (2.8+) includes a glTF importer in **File > Import > glTF 2.0**.
