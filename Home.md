# What is it?  

Minibug is a simple debugger for assembly language programs. It provides a window with menu and code dissassembly. All output from the debugger and program being tested goes to same window. It is possible to run program in separate window by using the attach feature. The disassembly is for x86 (80386) code or other clones of Intel processors. It does not support 64-bit. It can display symbols but not source files.  

# Who might use it?

It is useful for learning or testing 32 bit assembler programs. Since all programs end up as assembler, it can be used to examine any program that has hung up.  

# System requirements  

Minibug needs a x86 32-bit linux system. It runs on most Intel processors.
It also requires a terminal. It may run in console but xterm is preferred.  

# Installation  

Minibug is a standalone binary. It does not need compiling or any install proceedure. Simply copy minibug to the executable path. This requires some knowledge of Linux and command line.  

# Starting minibug  

There are two ways of starting minibug. The first is by providing it a program name. The second is using the attach command. Normaly, it is started in the directory which contains assembly language program to be debugged. The assembly program can be compiled with labels built into the binary. Minibug will find the symbols and display them in the dissassembly.  

# Commands  

The minibug window provides list of keyboard commands. Press letter of command desired. If in doubt a help command is available on the h key.

# Modifying minibug  

Minibug git repository has makefile to compile minibug. If a program needed by make isn't found it will complain. The basic compiler is nasm. The standard unix linker and librarian are used.
 

