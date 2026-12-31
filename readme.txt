                                FAST WIPER

                The free space wiping tool by Popov Evgeniy Alekseyevich

                           Version 1.6.9
System requirements.

Operating system: Microsoft Windows 2000 or higher.

The program description.

This program lets you wipe the storage free space. It will be wiped by zero bytes.
The deleted files can't be recovered with special software after finishing wiping the free space.
This software is a console/text interface program.
It takes a drive letter (for example, C) as the command-line argument.

License.

This program is distributed under the GNU GENERAL PUBLIC LICENSE (version 2 or later) terms.

The file system compatibility.

This program can't correctly work with FAT and FAT32.

Exit codes.

0: The operation was successfully completed.
1: Can't create the temporary file.
2: Can't get the current offset.
3: The number of written bytes is invalid: 0.
4: Can't write data.
5: Can't synchronize data.
6: Can't allocate memory.
7: Can't destroy the temporary file.
8: Can't decode a command-line argument.
9: The drive letter is invalid.
10: Can't create the temporary directory.
11: Can't destroy the temporary directory.
12: Can't get the disk free space.
13: The target disk is full.
14: The command-line arguments are invalid.

The source code.

The code was compiled under Open Watcom.
But you can compile it under any modern C compiler.

Note for MINGW-w64 and TDM-GCC users.

Don't forget to link your program with libkernel32.a.

Version history.

0.1: The initial version.
0.2: The small changes.
0.3: The new command-line argument has been added.
0.4: The small changes. The first public version.
0.5: The memory usage has been reduced.
0.6-0.7: The small changes.
0.7.0.1: The documentation has been updated.
0.7.1-0.7.4: The small changes.
0.7.5: A minor bug has been fixed.
0.7.6-0.8: The small changes.
0.8.1: A small bug has been fixed.
0.8.2: The small changes.
0.8.2.1: The project file has been updated.
0.8.3-0.8.9: The small changes.
0.9: The source code was recompiled under Open Watcom V2 Fork.
0.9.1-0.9.2: The small changes.
0.9.2.1: The documentation has been updated.
0.9.3-0.9.5: The small changes.
0.9.6: The memory usage has been reduced.
0.9.7: A command-line option has been changed.
0.9.8-0.9.9: The small changes.
1.0: A minor bug has been fixed.
1.0.1-1.0.3: The small changes.
1.0.4: Visual C++ support has been improved.
1.0.5-1.0.7: The small changes
1.0.8: A small bug has been fixed.
1.0.9: Tiny C Compiler support has been added.
1.1: The small changes.
1.1.0.1: The documentation has been updated.
1.1.1: The small changes.
1.1.1.1-1.1.1.2: The documentation has been updated.
1.1.2: The source code was recompiled under Tiny C Compiler.
1.1.3-1.1.5: The small changes.
1.1.5.1: The documentation has been updated.
1.1.6: The small changes.
1.1.6.1: The documentation has been updated.
1.1.7: A small bug has been fixed.
1.1.8-1.2.2: The small changes.
1.2.3-1.2.4: The wiping process has been improved.
1.2.5-1.2.7: The small changes.
1.2.8-1.2.9: The wiping process has been improved.
1.3-1.3.2: The error handling has been improved.
1.3.3-1.3.5: The small changes.
1.3.6: A minor bug has been fixed.
1.3.7-1.4: The small changes.
1.4.1: The wiping process has been improved.
1.4.2: The small changes.
1.4.3: The wiping process has been improved.
1.4.4: The small changes.
1.4.5-1.4.6: The wiping process has been improved.
1.4.7: The wiping process has been changed.
1.4.8: The small changes.
1.4.9: The error handling has been improved.
1.5: The small changes.
1.5.1: A minor bug has been fixed.
1.5.2: The small changes.
1.5.3: A minor bug has been fixed.
1.5.4-1.5.5: The small changes.
1.5.6: The error handling has been improved.
1.5.7-1.5.9: The small changes.
1.6: The wiping process has been improved.
1.6.1: The small changes.
1.6.1.1: The documentation has been updated.
1.6.2: The small changes.
1.6.3: The wiping process has been improved.
1.6.4: The small changes.
1.6.5-1.6.7: The wiping process has been improved.
1.6.8: Open Watcom support has been improved.
1.6.9: The small changes.