This section is about .ainb files and the way they are formatted when it comes to hex data.

# File Header
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x00 | 3 | Seemingly just the letters "AIB". It is worth noting that .asb files seem to have a similar structure, however they have "ASB" in this section instead. |
| 0x03 | 1 | Points to the beginning of the `Header Address Table` |
| 0x04 | 2 | Unsure, seemingly always has the value 0x407 |
| 0x0c | 4 | The amount of "Type A Data Blocks". What a "Type A Data Block" actually is will be covered later. |
| 0x10 | 4 | Unsure, has some correlation to the amount of data in the file. (i.e., as this value increases, the file size seems to increase, too) |
| 0x14 | 4 | Unsure, has some correlation to the amount of data in the file. (i.e., as this value increases, the file size seems to increase, too) |

## Header Address Table
This section seems to always start at the address 0x20. It has addresses that point to various positions in the file. There seems to be many repeated addresses. Still haven't worked everything for this part of the file.
Note: there is another address table near the end of the file, so I am calling this the "header address table". Once I fully figure this out I might rename it.
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x00 | 4 | This is the address that comes right after the header section. |
| 0x04 | 4 | This is the address that points to the beginning of the `String List`|
| 0x04 | 4 | This is the address that points 4 bytes before the string list. Still not sure of what the purpose of this is, will discuss in the `String List` section.|

The last 4 bytes in this table are at the address 0x70.

## Data Blocks
Right after the `header address table` is the section containing data blocks.

# String List
Each ainb file has a "string list". In byml files, the strings are stored in a string table node, which contains the number of strings, a list of each string length, followed a list of null terminated strings. In ainb files, there seems to only be the list of null terminated strings.