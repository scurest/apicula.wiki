# NSBMD
### Nitro - 3D Model

NSBMD is used to store 3D model polygon data, and optionally texture/palette data as well.

This page will detail the byte structure format of the NSBMD filetype.


| **Type**        | **Offset**        | **Size** | **Value**                | **Description**                                                     |
|-----------------|-------------------|----------|--------------------------|---------------------------------------------------------------------|
| Magic Stamp     | 0x0000            | 4        | 0x424D4430               | 'BMD0' is the Magic file identifier. Stands for "Basic Model Data". |
| Constant        | 0x0004            | 4        | 0x0001FEFF or 0x0002FEFF |                                                                     |
| File Size       | 0x0008            | 4        |                          |                                                                     |
| Header Size     | 0x000C            | 2        | 16                       |                                                                     |
| Section Amount  | 0x000E            | 2        | 1 or 2                   | If this equals 1, there is no texture data section.                 |
| Section Offsets | 0x0010, 0x0014, etc | 4        |                          | 'Section Amount' tells how many section offsets there are.        |

# WIP