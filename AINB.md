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
| 0x0c | 4 | The amount of entry point commands. This is covered in the [commands section](https://github.com/RyanBrown2/nin-io/wiki/AINB#entry-point-commands). |
| 0x10 | 4 | The amount of execution commands. This is covered in the [commands section](https://github.com/RyanBrown2/nin-io/wiki/AINB#execution-commands). |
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
After the header, the file contains two lists of commands. The first list contains entry point commands, and the second list contains execution commands.
Entry point commands are the beginning of command chains. They called outside of the file. Execution commands make up the body of command chains. The entry point commands will call them, as well as other execution commands.

## Entry Point Commands
| Offset | Size | Description |
| --- | --- | --------- |
| 0x00 | 4 | String List reference. |
| 0x04 | 16 | Globally Unique Identifier (GUID) |
| 0x14 | 4 | Index of the execution command to call. |

## Execution Commands
| Offset | Size | Description |
| --- | --- | --------- |
| 0x00 | 2 | Unsure, seems like this might indicate the type of the command body. |
| 0x02 | 2 | This is the index of the command. |
| 0x06 | 2 | Unsure, seems like this might be related to what the command returns. |
| 0x08 | 4 | String List reference. |
| 0x0c | 4 | Unsure, might by a UID for the command. (Commands that have the same name usually have the same value here) |
| 0x14 | 4 | Address that points to the command body. |
| 0x2c | 16 | Globally Unique Identifier (GUID) |

# Command Body
The base command body is 0xa4 bytes long, and references parameters. In addition, command bodies can have a table at the end for calling other execution commands. The parameters section discusses a table subsection and a structure subsection. The table subsection can have up to six tables. At the start of the command body, there are six key-value pairs. The first pair corresponds to the first table, the second corresponds to the second table, and so on. After these six key-value pairs, there are 12 more that represent the same thing but for the structure subsection.

# Parameters
This section contains parameters for the elements. Seems like there are a couple different subsections. In the header of the file, there are references to the beginning of each subsection.

## Table Section
This section contains a table of data. The section starts with six addresses followed by the data. These six addresses point to the beginning of a table. Not every ainb file will use all six tables. When this happens, addresses will be repeated.

Entries in the table are 12 bytes long. The first four bytes are the string tag. The next four bytes seem to always be null. The last four bytes are usually zero, but occasionally they will hold a value.

## Structure Section
This section starts with 12 addresses. The Structure section can have up to 12 different subsections, these addresses will point to the beginning of each subsection. However, it is common for ainb files to have less than 12 subsections.

The different section contain entries. Each entry starts with an offset into the string table. While not always, entries can reference a command by its index.

## Section 3
_TODO_ unsure of this section, sometimes has a function, more analyzing needs to be done

# String List
Each ainb file has a "string list". In byml files, the strings are stored in a string table node, which contains the number of strings, a list of each string length, followed a list of null terminated strings. In ainb files, there is only the list of null terminated strings. When a string is referenced, use the offset from the beginning of the list to the first character of the string.