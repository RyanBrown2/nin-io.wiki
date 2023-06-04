This section is about .ainb files and the way they are formatted when it comes to hex data.

# File Header
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x00 | 3 | Seemingly just the letters "AIB". It is worth noting that .asb files seem to have a similar structure, however they have "ASB" in this section instead. |
| 0x03 | 1 | Points to the beginning of the `Header Address Table` |
| 0x04 | 2 | Unsure, seemingly always has the value 0x407 |
| 0x0c | 4 | The amount of "Type A Data Blocks". This is covered in the [data block section](https://github.com/RyanBrown2/File-Parser/wiki/AINB#data-blocks). |
| 0x10 | 4 | The amount of "Type B Data Blocks". This is covered in the [data block section](https://github.com/RyanBrown2/File-Parser/wiki/AINB#data-blocks). |
| 0x14 | 4 | Unsure, has some correlation to the amount of data in the file. (i.e., as this value increases, the file size seems to increase, too) |

## Header Address Table
This section seems to always start at the address 0x20. It has addresses that point to various positions in the file. There seems to be many repeated addresses. Still haven't worked everything for this part of the file.
Note: there is another address table near the end of the file, so I am calling this the "header address table". Once I fully figure this out I might rename it.
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x00 | 4 | This is the address that comes right after the last data block. |
| 0x04 | 4 | This is the address that points to the beginning of the `String List`|
| 0x04 | 4 | This is the address that points 4 bytes before the string list. Still not sure of what the purpose of this is, will discuss in the `String List` section.|

The last 4 bytes in this table are at the address 0x70.

## Data Blocks
Right after the `header address table` is the section containing data blocks.

#### What are data blocks?
When examining the hex data of ainb files, I noticed a reoccurring pattern where there was multiple pieces of 16 byte data near the top of the file. I noticed that the spacing between these pieces of data actually had a pattern, and that the surrounding data was actually relevant. 

To begin, there seem to be two different "types" of data blocks. I'll be referring to these as type A and B. Type A blocks always come before the type b blocks. The number of type A blocks is explicitly stated in the file header. Type A blocks are 24 bytes long.
| Offset | Size | Description |
| --- | --- | --------- |
| 0x00 | 4 | Unknown 1, still unsure was this data represents. |
| 0x04 | 16 | The 16 byte data chunk. |
| 0x14 | 4 | Unknown 2, still unsure what this data represents. |

Moving on to type B blocks, if these will come right after all the type A blocks. They are 60 bytes long.
| Offset | Size | Description |
| --- | --- | --------- |
| 0x02 | 2 | This is the index of the block. As multiple blocks are stacked together, the value will increase by one. |
| 0x14 | 4 | This is an address, not sure where it points yet. |
| 0x2c | 16 | The 16 byte data chunk. |

Going back to the header address table, the first address in the table points to right after all the data blocks.

# Footer
At the end of every ainb file, just before the string list, there is a footer that contains data. The footer is made up of several sections. In the header of the file, there are references to the beginning of each section.

I'm still in the process of determining the structure of the data in each section. Once I figure out how everything in the footer is structured, I'll begin figuring out what the data represents.

## Table Section
This section contains a table of data. The section starts with six addresses followed by the data. These six addresses point to different locations within the data.

## Section Two
This section seems to represent some sort of structure. The section starts with 12 addresses, followed by data. Similar to the table section, these addresses point to places in the data. However, this section seems to represent some sort of data structure. The section repeats the data `ff ff 00 00`. In addition, it these sequences are almost always paired together. Right before `ff ff 00 00`, there is a four byte number. Usually there are two instances of each number, but there are some exceptions that I'm still figuring out.

# String List
Each ainb file has a "string list". In byml files, the strings are stored in a string table node, which contains the number of strings, a list of each string length, followed a list of null terminated strings. In ainb files, there seems to only be the list of null terminated strings.