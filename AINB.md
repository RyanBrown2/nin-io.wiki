This section is about .ainb files and the way they are formatted when it comes to hex data.
Overall, ainb files are split up into five sections:
1. [File Header](https://github.com/RyanBrown2/nin-io/wiki/AINB#file-header)
2. [Data Head](https://github.com/RyanBrown2/nin-io/wiki/AINB#data-head)
3. [Data Body](https://github.com/RyanBrown2/nin-io/wiki/AINB#data-body)
4. [Data Foot](https://github.com/RyanBrown2/nin-io/wiki/AINB#data-foot)
5. [String List](https://github.com/RyanBrown2/nin-io/wiki/AINB#string-list)

# File Header
The file header has two main parts. The first part contains some basic information relating to the amount of data in the file. The second part contains addresses that point to various parts of the file. All offsets show here are relative to the start of the file header, not to the start of each part.
## Part One
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x00 | 3 | Seemingly just the letters "AIB". It is worth noting that .asb files seem to have a similar structure, however they have "ASB" in this section instead. |
| 0x03 | 1 | Address pointing to the beginning of part two, it seems to always be 0x20. |
| 0x04 | 2 | Unsure, seemingly always has the value 0x407 |
| 0x0c | 4 | The amount of "Type A Data Blocks". This is covered in the [data block section](https://github.com/RyanBrown2/File-Parser/wiki/AINB#data-blocks). |
| 0x10 | 4 | The amount of "Type B Data Blocks". This is covered in the [data block section](https://github.com/RyanBrown2/File-Parser/wiki/AINB#data-blocks). |
| 0x14 | 4 | Unsure, has some correlation to the amount of data in the file. (i.e., as this value increases, the file size seems to increase, too) |

## Part Two
There are a lot of repeated values here. 
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x20 | 4 | This is the address that comes right after the last data block. |
| 0x24 | 4 | This is the address that points to the beginning of the String List. |
| 0x28 | 4 | This is the address that points 4 bytes before the string list. |

Next are addresses that relate to the Data Foot. There is a lot of repetition.
* Beginning of Data Foot
  * This address points to the start of the Data Foot section.
  * This address is stored at the following locations: `0x2c, 0x3c, 0x40`
  * Also the beginning of the Data Foot - Table Section

* Beginning of Data Foot - Structure Section
  * The Data Foot has a subsection that appears to represent some sort of structure.
  * This address is stored at the following locations: `0x34`


# Data Head
This is the beginning of the file's data. This section is made of data blocks.

## Data Blocks
When examining the hex data of ainb files, I noticed a reoccurring pattern where there was multiple pieces of 16 byte data near the top of the file. I noticed that the spacing between these pieces of data actually had a pattern, and that the surrounding data was actually relevant. 

To begin, there seem to be two different "types" of data blocks. I'll be referring to these as type A and B. Type A blocks always come before the type b blocks. The number of type A blocks is explicitly stated in the file header. Type A blocks are 24 bytes long.
| Offset | Size | Description |
| --- | --- | --------- |
| 0x00 | 4 | String List reference. |
| 0x04 | 16 | The 16 byte data chunk. |
| 0x14 | 4 | Unknown 2, still unsure what this data represents. |

Moving on to type B blocks, if these will come right after all the type A blocks. They are 60 bytes long.
| Offset | Size | Description |
| --- | --- | --------- |
| 0x00 | 2 | Unsure, seems like this might potentially be a "block" type. |
| 0x02 | 2 | This is the index of the block. As multiple blocks are stacked together, the value will increase by one. |
| 0x06 | 2 | Unknown, usually zero but not always. |
| 0x08 | 4 | String List reference. |
| 0x0c | 4 | 4 byte data chunk. |
| 0x14 | 4 | This is an address, not sure where it points yet. |
| 0x2c | 16 | The 16 byte data chunk. |

If the unknown at `0x00` is not zero, the block will not have the 4 byte data chunk. From what I've noticed, this usually happens when the block is related to an event (i.e., there is event in the string name).

# Data Body
This section contains entries that are referenced by the blocks in the Data Head. The base size of these entries is 0xa4, but the entry can contain an array at the end which will make it larger.

# Data Foot
At the end of every ainb file, just before the string list, there is a footer that contains data. The footer is made up of several sections. In the header of the file, there are references to the beginning of each section.

I'm still in the process of determining the structure of the data in each section. Once I figure out how everything in the footer is structured, I'll begin figuring out what the data represents.

## Table Section
This section contains a table of data. The section starts with six addresses followed by the data. These six addresses point to different locations within the data.

## Structure Section
This section seems to represent some sort of structure. The section starts with 12 addresses, followed by data. Similar to the table section, these addresses point to places in the data. However, this section seems to represent some sort of data structure. The section repeats the data `ff ff 00 00`. In addition, it these sequences are almost always paired together. Right before `ff ff 00 00`, there is a four byte number. Usually there are two instances of each number, but there are some exceptions that I'm still figuring out.

## Section 3
_TODO_ unsure of this section, sometimes has a function, more analyzing needs to be done

# String List
Each ainb file has a "string list". In byml files, the strings are stored in a string table node, which contains the number of strings, a list of each string length, followed a list of null terminated strings. In ainb files, there is only the list of null terminated strings. When a string is referenced, the position of the last character relative to the beginning of the String List is given.
Example:
Say we have the string list: `word1 word2 word3 word4`. To reference `word3`, you would use the value `18`.