This is a summary of the information emitted by the `apicula info` subcommand. This is rather technical and probably not of interest to most people, but it will help you understand how apicula decides which animations and textures to apply to a model.

## Models

    Model 0

Gives the index (starting from 0) in the list of all the models found.

      Name: example

Gives the name the model was given in the Nitro file.

      Found In: example.nbmd

The path of the file this model was found in. This will be one of the arguments you gave on the command line.

      Up Scale: 4.0
      Down Scale: 0.25

Used by certain rendering command; shouldn't be interesting to users. (Typically reciprocals.)

      Num Meshes: 2

Number of meshes in the model. You will get this many meshes when you convert to COLLADA.

      Num Objects: 12

The number of _object matrices_. These comprise a library of matrices that are used during rendering. A model is animated by varying their value over time.

By default, apicula uses the heuristic that an animation can only be applied to a model when they both have the same value in this field. You can lift this limitation with the `--apply-any-animation` flag if your animations are being found but not applied to your model

      Num Materials: 2

Number of materials. Typically the same as the number of meshes.

      Objects:
        Object 0: "Root"
        Object 1: "Spine"
        Object 2: "LLeg"
        ...

The names of the object matrices. Typically normal bone names (eg. LLeg, LFoot, RArm, RHand, etc. for humanoids).

      Materials:
        Material 0:
          Texture Name: "example texture"
          Palette Name: "example palette"

Gives the names of the texture and palette for this material, if any. These are actually stored in the model file.

          Using Texture Id: 0
          Using Palette Id: 0

These give the actual index of the texture and palette that will be used (eg. here the texture listed below as `Texture 0` would be used). These are not stored in the model file, apicula computes them. The algorithm for finding the texture is this (palettes are similar):

1. if there is exactly one texture with the given name, we use that (this is ideal case)
2. if there are multiple textures with the given name, we prefer the first one (ie. with the lowest id) that was found in the same file as this model
3. if there are multiple textures with the given name but none were from the same file, we prefer the first one

          Culling Mode: Cull Backfacing

Whether to cull backfacing or frontfacing triangles when using this material. See [here](https://www.khronos.org/opengl/wiki/Face_Culling) for info about culling.

------

## Textures

------

## Palettes

------

## Animations

