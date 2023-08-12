# File Sections
Ainb files have several different sections. I have changed the order of the sections on the wiki to help make things easier to understand.
At the end of the wiki, there is a list of the section in the proper order that they appear in files.
* [FileHeader](https://github.com/RyanBrown2/ainb/wiki#file-header)
* [StringList](https://github.com/RyanBrown2/ainb/wiki#string-list)
* [Parameters](https://github.com/RyanBrown2/ainb/wiki#parameters)
* [BYML/BGYML Data](https://github.com/RyanBrown2/ainb/wiki#bymlbgyml-data)
* [Command Heads](https://github.com/RyanBrown2/ainb/wiki#command-heads)
* [Command Bodies](https://github.com/RyanBrown2/ainb/wiki#command-bodies)

# File Header
The file header contains data describing different aspects of the file. It includes command counts as well as where different sections of the file start.
| Offset | Size | Description |
| --- | --- | ----------- |
| 0x00 | 4 | Seemingly just the letters "AIB ". It is worth noting that .asb files seem to have a similar structure, however they have "ASB " in this section instead. |
| 0x0c | 4 | The amount of entry point commands. This is covered in the [commands section](https://github.com/RyanBrown2/nin-io/wiki/AINB#entry-point-commands). |
| 0x10 | 4 | The amount of execution commands. This is covered in the [commands section](https://github.com/RyanBrown2/nin-io/wiki/AINB#execution-commands). |
| 0x20 | 4 | Address right after the last command. |
| 0x24 | 4 | Address that points to the beginning of the String List. |
| 0x28 | 4 | This is the address that points 4 bytes before the String List. |
| 0x2c | 4 | Beginning of parameter table |
| 0x30 | 4 | |
| 0x34 | 4 | Beginning of parameter structure section |
| 0x38 | 4 | End of command parameter section |
| 0x3c | 4 | Beginning of a subsection in parameter section, comes before everything else, commonly unused |
| 0x40 | 4 | Beginning of overall parameter section |
| 0x44 | 4 | Function section start |
| 0x48 | 4 |  |
| 0x4c | 4 |  |
| 0x50 | 4 |  |
| 0x54 | 4 | seemingly always null |
| 0x58 | 4 | seemingly always null |
| 0x5c | 4 | Function section end |
| 0x60 | 4 | String List offset for the second string. The first string is the file name |
| 0x64 | 4 | File category: AI=0, Logic=1, Sequence=2 |
| 0x68 | 4 |  |
| 0x6c | 4 |  |
| 0x70 | 4 |  |

# String List
Each ainb file has a "string list", located at the end of the file. In byml files, the strings are stored in a string table node, which contains the number of strings, a list of 
each string length, followed a list of null terminated strings. In ainb files, there is only the list of null terminated strings. When a string is referenced, use the offset from
the beginning of the list to the first character of the string.

# Parameters
There are seemingly six different types of parameters: `int`, `boolean`, `float`, `string`, `vector3`, and `user-defined`. For the `user-defined` type, the type name will be included in the parameter data.
Note: any time that parameters are referenced, the order is `int` params first, then `boolean`, then `float`, then `string`, then `vector3`, then `udt` (user-defined type).

## Internal Parameter Section
This section can contain up to six subsections. Once for each parameter type. More research needs to be done, but these parameters don't seem to be used as command parameters.

| Offset | Size | Description |
| --- | --- | ----------- |
| 0x00 | 4 | String offset for the name |
| 0x04 | 4 | Null |
| 0x0c | 4 | Value |

## Command Parameter Section
There are 12 parameters lists in this section, two for each type. Given a type, one of the lists contains command inputs and the other contains command outputs. For input lists, each entry also contains a reference to a command via index.

# BYML/BGYML Data
Only AI files seem to have data in this section. This section specifies references to gdyml/bgyml and gyml/byml files. There is a header that is 0x30 long. When this section is empty, the header won't have any data.

This section has six different subsections, one for each type (`int`, `boolean`, `float`, `string`, `vector3`, and `user-defined`). There is an "entry" in the header for each type. Each entry follows the format:
| Offset | Size | Description |
| --- | --- | --------- |
| 0x00 | 2 | The number of entries in the section |
| 0x02 | 2 | The starting index |
| 0x04 | 4 | The relative allocation offset of the section |

After the header, there is a list of variables that are likely defined in byml/bgyml files.

Then there is empty space, likely allocated for storing values from the byml/bgyml files.

At the end of this section, there is a list of byml/bgyml file references. Each reference is 16 bytes long. More analysis needs to be done about how these references work.

# Command Heads
After the header, the file contains two lists of command heads.
The first list contains entry point commands, and the second list contains execution commands.
Entry point commands are the beginning of command chains. They called outside of the file. Execution commands make up the body of command chains.
The entry point commands will call them, as well as other execution commands.
Note: Logic files do not seem to have entry point commands.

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
| 0x02 | 4 | This is the index of the command. |
| 0x06 | 2 | Unsure, seems like this might be related to what the command returns. |
| 0x08 | 4 | String List reference. |
| 0x0c | 4 | Unsure, might by a UID for the command. (Commands that have the same name usually have the same value here) |
| 0x14 | 4 | Address that points to the command body. |
| 0x20 | 2 | Unsure, often zero |
| 0x22 | 2 | Unsure, often zero |
| 0x2c | 16 | Globally Unique Identifier (GUID) |

# Command Bodies
Each execution command has a pointer to a command body.
The command body contains references to both internal and command parameters. References to parameters include two 4-byte numbers.
The first number is the index of the parameter, and the second number is a value. The command body starts with references to internal commands.
Think of this like a table. The table has six entries. Each entry represents a different type.
The first entry will have an index to an `int` parameter, the second entry will have an index to a `boolean` parameter, and so on.
After this table, there is another for the command parameters. This table is similar, except that there are 12 entries. 
The first is `int` input, the second is `int` output, the third is `bool` input, and so on.

## Call Table
The command body can also have a call table at the end. The base length of a command body is 0xa4. The call table entries will come after this. 
The call table has a header that is 20 bytes long. The header is the last 20 bytes of the 0xa4 body. 
It seems that this header potentially contains 10 entries, each 2 bytes long.
The first number in each header entry represents a table entry count. The second number potentially represents an index.
Each entry in the call table will specify a string and the index of a command to call.

More research needs to be done for the call table header and the entry strings.

***

# Section Order
The order of the sections in Ainb files is:
1. [FileHeader](https://github.com/RyanBrown2/ainb/wiki#file-header)
2. [Command Heads](https://github.com/RyanBrown2/ainb/wiki#command-heads)
3. [BYML/BGYML Data](https://github.com/RyanBrown2/ainb/wiki#bymlbgyml-data)
4. [Command Bodies](https://github.com/RyanBrown2/ainb/wiki#command-bodies)
5. [Parameters](https://github.com/RyanBrown2/ainb/wiki#parameters)
6. [StringList](https://github.com/RyanBrown2/ainb/wiki#string-list)