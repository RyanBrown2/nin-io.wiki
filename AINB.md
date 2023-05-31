This section is about .ainb files

# Header
| Offset | Description |
| --- | ----------- |
| 0x00 | Seemingly just the letters "AIB" |
| 0x03 | Might have something to do with string table at the end of file. Going to reference this as `String Table Header` |
| 0x04 | Unsure |
| 0x05 | Unsure |

# String Table
Each ainb file has a "string table", seemingly similar to the string table in byml files.

## String Table Header
The address of this is pointed to in the file header.
| Offset | Size | Description |
| --- | ---- | ----------- |
| 0x00 | 4 | Seems to be pointing to the end of some data |
| 0x04 | 4 | The address of the string table |
| 0x08 | 4 | Unsure, seems to always be the address minus 4 |
| 0x0c | 4 | Seems to be the beginning of some sort of table |

I've noticed that this "header" seems to always seems to start at the address `20`, not sure when it stops.

## String Table
This seems kinda similar to the string table in byml file.


***
# 8 bit value table
![image](https://github.com/RyanBrown2/File-Parser/assets/49622956/d3be5890-cdb7-47e5-83ea-e0527ea9bd4c)
