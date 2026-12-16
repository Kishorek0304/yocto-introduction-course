# Kishore K Build Notes

## Project
Cross-Compiled C Application and Shared Library

## Host Architecture
x86_64 Linux (Ubuntu)

## Target Architecture
AArch64 Linux

## Toolchain
aarch64-linux-gnu-

## Build System
GNU Make

## Compilation
- main.c is compiled into main.o.
- message.c is compiled into message.o using -fPIC.
- message.o is linked into libmessage.so.
- main.o is linked against libmessage.so.

## Runtime Loader Configuration

The application uses $ORIGIN through the ELF RUNPATH.

This allows the runtime dynamic loader to search the directory
containing the executable for libmessage.so.

Both files should be kept in the same directory.

## Dependencies
- libmessage.so
- libc.so.6

## Verification
Architecture, dynamic dependencies, symbols and runtime
search path were inspected using file and readelf.

## Problems Solved
The AArch64 cross-compilation toolchain was installed and
configured successfully.
