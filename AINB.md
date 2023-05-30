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
| Offset | Description |
| --- | ----------- |
| 0x00 | Unsure |
| 0x04 | The address of the string table |

I've noticed that this "header" seems to always seems to start at the address `20`, and I think is stops just before `40'. There is a bit of repeated data throughout this header.

## String Table
This seems kinda similar to the string table in byml file.