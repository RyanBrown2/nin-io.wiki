This section is about .ainb files and the way they are formatted when it comes to hex data.
Overall, ainb files are split up into five sections:
1. [File Header](https://github.com/RyanBrown2/nin-io/wiki/AINB#file-header)
2. [Commands](https://github.com/RyanBrown2/nin-io/wiki/AINB#commands)
3. [Command Body](https://github.com/RyanBrown2/nin-io/wiki/AINB#command-body)
4. [Parameters](https://github.com/RyanBrown2/nin-io/wiki/AINB#parameters)
5. [String List](https://github.com/RyanBrown2/nin-io/wiki/AINB#string-list)

# File Header
The file header has two main parts. The first part contains some basic information relating to the amount of data in the file. The second part contains addresses that point to various parts of the file. All offsets show here are relative to the start of the file header, not to the start of each part.
## Part One
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x00 | 3 | Seemingly just the letters "AIB". It is worth noting that .asb files seem to have a similar structure, however they have "ASB" in this section instead. |
| 0x03 | 1 | Address pointing to the beginning of part two, it seems to always be 0x20. |
| 0x04 | 2 | Unsure, seemingly always has the value 0x407 |
| 0x0c | 4 | The amount of "Type A command arrays". This is covered in the [commands section](https://github.com/RyanBrown2/File-Parser/wiki/AINB#commands). |
| 0x10 | 4 | The amount of "Type B command arrays". This is covered in the [commands section](https://github.com/RyanBrown2/File-Parser/wiki/AINB#commands). |
| 0x14 | 4 | Unsure, has some correlation to the amount of data in the file. (i.e., as this value increases, the file size seems to increase, too) |

## Part Two
There are a lot of repeated values here. 
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x20 | 4 | This is the address that comes right after the last byte array. |
| 0x24 | 4 | This is the address that points to the beginning of the String List. |
| 0x28 | 4 | This is the address that points 4 bytes before the String List. |

Next are addresses that relate to the Parameter Section. There is a lot of repetition.
* Beginning of Parameter Section
  * This address points to the start of the Parameter section.
  * This address is stored at the following locations: `0x2c, 0x3c, 0x40`
  * Also the beginning of the first subsection (parameter table).

* Beginning of Parameter Section - Structure Section
  * The Parameter Section has a subsection that appears to represent some sort of structure.
  * This address is stored at the following locations: `0x34`


# Commands
This is the beginning of the file's data.

## Command Byte Array
_Note_: These arrays seem to represent commands.

To begin, there seem to be two different "types" of byte arrays. I'll be referring to these as type A and B. Type A arrays always come before the type B arrays. The number of type A and B arrays are explicitly stated in the file header. Type A arrays are 24 bytes long.
| Offset | Size | Description |
| --- | --- | --------- |
| 0x00 | 4 | String List reference. |
| 0x04 | 16 | The 16 byte data chunk. |
| 0x14 | 4 | Unknown 2, still unsure what this data represents. |

Moving on to type B arrays, if these will come right after all the type A arrays. They are 60 bytes long.
| Offset | Size | Description |
| --- | --- | --------- |
| 0x00 | 2 | Unsure, seems like this might potentially be a "array" type. |
| 0x02 | 2 | This is the index of the array. As multiple arrays are stacked together, the value will increase by one. |
| 0x06 | 2 | Unknown, usually zero but not always. |
| 0x08 | 4 | String List reference. |
| 0x0c | 4 | 4 byte data chunk. |
| 0x14 | 4 | This is an address, not sure where it points yet. |
| 0x2c | 16 | The 16 byte data chunk. |

If the unknown at `0x00` is not zero, the array will not have the 4 byte data chunk.

# Command Body
This section contains entries that are referenced by the arrays in the Data Head. The base size of these entries is 0xa4, but the entry can contain an array at the end which will make it larger. More analysis needs to be done, but when an entry has a table, the entries usually line up with the commands inputs.

# Parameters
This section contains parameters for the elements. Seems like there are a couple different subsections. In the header of the file, there are references to the beginning of each subsection.

## Table Section
This section contains a table of data. The section starts with six addresses followed by the data. These six addresses point to different locations within the data.

## Structure Section
This section starts with 12 addresses. The Structure section can have up to 12 different subsections, these addresses will point to the beginning of each subsection. However, it is common for ainb files to have less than 12 subsections.

The different section contain entries. Each entry starts with an offset into the string table. While not always, entries can reference a command by its index.

## Section 3
_TODO_ unsure of this section, sometimes has a function, more analyzing needs to be done

# String List
Each ainb file has a "string list". In byml files, the strings are stored in a string table node, which contains the number of strings, a list of each string length, followed a list of null terminated strings. In ainb files, there is only the list of null terminated strings. When a string is referenced, use the offset from the beginning of the list to the first character of the string.