# Compilation

Rust is an **ahead-of-time (AOT) compiled language**, meaning that Rust source code is translated into native machine code before execution.

A processor cannot directly understand Rust source code. It executes machine instructions specific to its CPU architecture.

The Rust compiler (`rustc`) is responsible for translating Rust source code into machine code.

## The Build Process

When executing the following command, Cargo manages the entire build process.

```
cargo build
```

|Component|Responsibility|
|---|---|
|Cargo|Manages dependencies and coordinates the build process|
|Compiler (`rustc`)|Checks and translates source code into machine code|
|Object Files|Contain compiled code and unresolved references|
|Linker|Combines compiled code and required libraries|
|Executable|The final program that can be executed by the operating system|

## Compiler

The Rust compiler performs several operations before generating machine code.

- Syntax checking
- Type checking
- Ownership and borrowing checks
- Code optimization
- Machine code generation

If the compiler detects an error, compilation fails and no new executable is generated.

Rust uses LLVM as its default compiler backend to optimize code and generate machine instructions for different CPU architectures.

## Object Files

Object files contain compiled machine code that has not yet been fully linked into an executable.

Consider a project with the following structure.

```
src/
├── main.rs
├── temperature.rs
└── display.rs
```

The compiler may generate multiple object files containing different parts of the compiled program.

```
object_1.o
object_2.o
object_3.o
```

The exact number of object files depends on the compiler configuration and does not necessarily correspond to the number of source files.

Object files can contain references to functions or variables defined elsewhere.

## Linker

A linker combines object files and required libraries into a final executable or library.

Consider the following simplified example.

```
fn main() {
    let temperature = get_temperature();
    display_temperature(temperature);
}
```

The functions `get_temperature()` and `display_temperature()` may be implemented in separate modules.

If their compiled implementations reside in different object files, the linker resolves the references between them.

### Linker Responsibilities

- Combining object files
- Resolving references between functions and variables
- Linking required libraries
- Generating the final executable or library

### Common Linkers

|Linker|Description|
|---|---|
|`ld`|Traditional GNU linker|
|`lld`|LLVM's linker|
|`rust-lld`|Version of LLD distributed with Rust|
|`link.exe`|Microsoft linker commonly used on Windows|

## Static and Dynamic Linking

There are two common ways of linking external libraries.

### Static Linking

Required library code is included in the executable during the build process.

**Advantages**

- Fewer external runtime dependencies
- Easier deployment
- Greater independence from installed system libraries

**Disadvantages**

- Potentially larger executable
- Library updates generally require rebuilding the application

### Dynamic Linking

The executable references shared libraries that are loaded at runtime.

**Advantages**

- Potentially smaller executables
- Libraries can be shared between applications
- Compatible libraries can be updated independently

**Disadvantages**

- Required libraries must be available on the target system
- Incompatible library versions can cause runtime errors

## Build Profiles

Cargo provides different build profiles that control how a program is compiled.

### Development Build

```
cargo build
```

The default development profile prioritizes compilation speed and debugging.

The resulting executable is located in:

```
target/debug/
```

### Release Build

```
cargo build --release
```

The release profile enables compiler optimizations to improve runtime performance.

The resulting executable is located in:

```
target/release/
```

|Property|Development|Release|
|---|---|---|
|Compilation time|Usually faster|Usually slower|
|Runtime performance|Less optimized|Highly optimized|
|Debug information|Enabled by default|Disabled by default|
|Integer overflow checks|Enabled by default|Disabled by default|
|Primary purpose|Development and debugging|Deployment|

## Comparison to Java

Java typically compiles source code into bytecode, which is executed by the Java Virtual Machine (JVM).

Rust typically compiles source code directly into native machine code for a specific target platform.

|Property|Java|Rust|
|---|---|---|
|Compiler|`javac`|`rustc`|
|Build tools|Maven / Gradle|Cargo|
|Compilation output|Bytecode|Native machine code|
|Runtime environment|JVM|No Rust installation required|
|Portability|Platform-independent bytecode|Platform-specific executable|
|Memory management|Garbage collection|Ownership and borrowing|