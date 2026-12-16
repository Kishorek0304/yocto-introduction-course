# HW01 - Cross-Compiled C Application and Shared Library

## Overview
This project demonstrates cross-compilation of a C application
and a shared library for the AArch64 target architecture.

## Files
- main.c: Application entry point.
- message.c: Shared library implementation.
- message.h: Function declaration.
- Makefile: Cross-compilation and linking rules.
- libmessage.so: AArch64 shared library.
- hello: AArch64 executable.
- build.log: Build output and compiler information.
- notes.md: Technical notes.
- verification.log: ELF verification results.
- verification.txt: Reproduction commands.

## Build

    export CROSS_COMPILE=aarch64-linux-gnu-
    make clean
    make

## Verification

    file hello libmessage.so
    aarch64-linux-gnu-readelf -d hello
    aarch64-linux-gnu-readelf -Ws hello
    aarch64-linux-gnu-readelf -Ws libmessage.so

## Runtime library path

The application uses $ORIGIN so the dynamic loader can
locate libmessage.so in the executable's directory.
