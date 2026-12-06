# Homework 01: ARM64 Cross-Compiled C Application

## 1. Project Overview

This project demonstrates cross-compilation of a C application for an ARM64 (AArch64) Linux target using an AArch64 GNU toolchain on an Ubuntu x86-64 host machine.

The application uses a custom shared library (`libmessage.so`) to demonstrate dynamic linking in Linux.

### Objectives

- Understand cross-compilation.
- Compile C source files into object files.
- Create a position-independent shared library.
- Link an application against a custom shared library.
- Understand ELF binary structure.
- Inspect dynamic dependencies and exported symbols.

## 2. Project Structure

```text
02-cross-compiled-c-app/
│
├── main.c
├── message.c
├── message.h
├── Makefile
├── main.o
├── message.o
├── libmessage.so
├── hello
├── build.log
└── README.md
```

## 3. Source Code Description

| File | Description |
|---|---|
| `main.c` | Application entry point; calls print_message(). |
| `message.h` | Declares the print_message() function. |
| `message.c` | Implements print_message() using printf(). |
| `Makefile` | Automates cross-compilation and linking. |
| `libmessage.so` | Custom ARM64 shared library. |
| `hello` | Final ARM64 executable. |

## 4. Cross-Compilation Toolchain

The project uses the AArch64 GNU cross-compilation toolchain.

**Compiler:**

```bash
aarch64-linux-gcc
```

**Target architecture:**

```text
ARM64 / AArch64
```

**Host environment:**

```text
Ubuntu Linux x86-64
```

## 5. Build Instructions

Navigate to the project directory:

```bash
cd 02-cross-compiled-c-app
```

Clean previous build files:

```bash
make clean
```

Build the application:

```bash
make
```

The build generates:

- `main.o`
- `message.o`
- `libmessage.so`
- `hello`

## 6. Important GCC Compiler Flags

| Flag | Description |
|---|---|
| `-c` | Compiles source code into an object file without linking. |
| `-fPIC` | Generates Position Independent Code, required for shared libraries. |
| `-shared` | Generates a shared library (.so). |
| `-L` | Specifies the directory to search for libraries during linking. |
| `-l` | Specifies the library to link against. |
| `-Wl,-rpath` | Passes the runtime library search path option to the linker. |

### Understanding Dynamic Linking

The application links against `libmessage.so` rather than including its implementation directly inside the executable.

The runtime library path is configured using:

```bash
-Wl,-rpath,'$ORIGIN'
```

`$ORIGIN` tells the dynamic loader to search for shared libraries relative to the executable's location.

## 7. ELF Binary Verification

The `file` command verifies the generated binary architecture:

```bash
file hello libmessage.so main.o message.o
```

Expected architecture:

```text
ELF 64-bit LSB, ARM aarch64
```

## 8. Inspect Dynamic Dependencies

Command:

```bash
aarch64-linux-readelf -d hello
```

Expected dependencies:

```text
Shared library: [libmessage.so]
Shared library: [libc.so.6]
```

This confirms that the executable dynamically depends on the custom shared library and the standard C library.

Check the runtime library path:

```bash
aarch64-linux-readelf -d hello | grep -E 'NEEDED|RPATH|RUNPATH'
```

Expected:

```text
(RPATH) Library rpath: [$ORIGIN]
```

## 9. Symbol Verification

Inspect the exported function in the shared library:

```bash
aarch64-linux-nm -D libmessage.so | grep print_message
```

Expected:

```text
00000000000005c0 T print_message
```

`T` indicates that the function is defined in the text section of the shared library.

## 10. Disassembly Inspection

Inspect the executable's machine instructions:

```bash
aarch64-linux-objdump -d hello
```

To locate the function call:

```bash
aarch64-linux-objdump -d hello | grep -A5 -B5 print_message
```

## 11. Runtime Execution

The generated executable targets ARM64 Linux.

It can be executed on compatible ARM64 Linux hardware, such as Raspberry Pi 4 running a compatible 64-bit Linux environment.

Keep the executable and shared library in the same directory when using the configured `$ORIGIN` RPATH.

Execute on the target:

```bash
./hello
```

Expected output:

```text
Hello from a shared library!
```

Note: An ARM64 executable cannot normally be executed directly on an x86-64 Ubuntu host without an appropriate emulator.

## 12. Key Learning Outcomes

Through this assignment, the following Embedded Linux concepts were explored:

1. Cross-compilation from x86-64 to ARM64.
2. Compilation and generation of object files.
3. Position Independent Code (PIC).
4. Creation of shared libraries.
5. Dynamic linking.
6. ELF binary inspection.
7. Runtime library dependencies.
8. Symbol inspection using `nm`.
9. Machine-code inspection using `objdump`.
10. Runtime library lookup using RPATH.

---

**Assignment:** Introduction to Embedded Linux / Yocto Project

**Homework:** 01 – Cross-Compiled C Application

**Target Architecture:** ARM64 (AArch64)