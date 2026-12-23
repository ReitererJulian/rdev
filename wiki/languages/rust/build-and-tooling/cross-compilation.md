# Cross-Compilation

Cross-compilation is the process of compiling a program on one platform for execution on another platform.

The computer performing the compilation is called the **host**, while the platform for which the program is compiled is called the **target**.

Cross-compilation is particularly useful when developing software for embedded systems, servers and devices with limited computing resources.

## Host and Target

Consider the following development environment.

|Property|Host|Target|
|---|---|---|
|Device|Laptop|Raspberry Pi Zero W|
|Operating system|Windows|Raspberry Pi OS|
|CPU architecture|x86_64|ARMv6|
|Architecture width|64-bit|32-bit|

By default, Rust compiles programs for the platform on which the compiler is running.

```
cargo build
```

Running this command on a Windows machine typically generates a Windows executable (`.exe`).

A Raspberry Pi running Linux cannot directly execute this program because its CPU architecture, operating system and executable format differ.

Cross-compilation allows the compiler to generate an executable specifically for the Raspberry Pi.

## CPU Architectures

A CPU architecture defines the machine instructions and other fundamental behavior supported by a processor.

Different architectures use different instruction sets.

|Architecture|Description|Example|
|---|---|---|
|`x86_64`|64-bit x86 architecture|Modern Intel and AMD computers|
|`armv6`|Older 32-bit ARM architecture|Raspberry Pi Zero W|
|`armv7`|32-bit ARM architecture|Original Raspberry Pi 2 Model B|
|`aarch64`|64-bit ARM architecture|Raspberry Pi 5, Apple Silicon|
|`riscv64`|64-bit RISC-V architecture|RISC-V development boards|

Even when two devices run the same operating system, their executables may be incompatible because of different CPU architectures.

## Target Triples

Rust uses **target triples** to describe the platform for which a program should be compiled.

A target triple typically follows this structure.

```
<architecture>-<vendor>-<operating_system>-<environment>
```

Despite the name, a target triple can contain more than three components.

### Example

```
arm-unknown-linux-musleabihf
```

|Component|Meaning|
|---|---|
|`arm`|ARM architecture, specifically ARMv6 for this target|
|`unknown`|No specific vendor defined|
|`linux`|Target operating system|
|`musl`|C standard library implementation|
|`eabi`|Embedded Application Binary Interface|
|`hf`|Hard-float calling convention|

### Common Rust Targets

|Target Triple|Platform|
|---|---|
|`x86_64-pc-windows-msvc`|64-bit Windows|
|`x86_64-unknown-linux-gnu`|64-bit Linux with glibc|
|`x86_64-unknown-linux-musl`|64-bit Linux with musl|
|`arm-unknown-linux-musleabihf`|ARMv6 Linux with musl|
|`armv7-unknown-linux-gnueabihf`|ARMv7 Linux with glibc|
|`aarch64-unknown-linux-gnu`|64-bit ARM Linux|
|`aarch64-apple-darwin`|Apple Silicon macOS|

## Application Binary Interface (ABI)

An Application Binary Interface defines how compiled software components interact at the binary level.

It specifies conventions such as:

- How arguments are passed to functions
- How return values are handled
- How CPU registers are used
- How data is aligned in memory
- How compiled components interact with each other

An ABI allows separately compiled components to communicate correctly.

### Hard Float

The `hf` suffix in `eabihf` indicates a hard-float ABI.

This means that floating-point arguments and return values can be passed using dedicated floating-point registers.

Compiled libraries must use compatible calling conventions to work together correctly.

## musl and glibc

`musl` and `glibc` are implementations of the C standard library used on Linux systems.

They provide fundamental functionality required by many native programs, including interfaces for system calls, memory allocation and file operations.

Even Rust programs can depend on parts of the C standard library.

|Property|glibc|musl|
|---|---|---|
|Common usage|General-purpose Linux distributions|Lightweight systems and static deployment|
|Size|Generally larger|Generally smaller|
|Static linking|Possible, with limitations|Well suited|
|Example|Arch Linux, Debian|Alpine Linux|

One advantage of using a musl target is that it commonly allows Rust programs to be compiled into statically linked executables.

This can simplify deployment because the target system does not need to provide a matching version of the C standard library.

External native dependencies may still require additional configuration.

## Managing Compilation Targets

Rustup is Rust's toolchain manager. It manages Rust compiler versions, components and compilation targets.

### List Installed Targets

```
rustup target list --installed
```

### List Available Targets

```
rustup target list
```

### Install a Target

```
rustup target add arm-unknown-linux-musleabihf
```

This command downloads the Rust standard library compiled for the specified target architecture.

It allows the compiler to use standard library functionality such as `std::fs` and `std::io` when compiling for that platform.

Additional linkers or native libraries may still be required depending on the target.

### Remove a Target

```
rustup target remove arm-unknown-linux-musleabihf
```

## Configuring a Linker

When cross-compiling, the default linker on the host system may be unable to generate executables for the target platform.

For example, the default Windows MSVC linker cannot produce ARMv6 Linux executables.

Rust provides a linker called `rust-lld`, which is based on LLVM's LLD linker and supports multiple target architectures.

A target-specific linker can be configured through Cargo.

### Project Structure

```
node-watch/
├── .cargo/
│   └── config.toml
├── src/
│   └── main.rs
├── Cargo.toml
└── Cargo.lock
```

### `.cargo/config.toml`

```
[target.arm-unknown-linux-musleabihf]
linker = "rust-lld"
```

This configuration instructs Cargo to use `rust-lld` whenever the project is compiled for the specified ARMv6 target.

Other compilation targets remain unaffected.

### Cargo.toml vs. config.toml

|File|Purpose|
|---|---|
|`Cargo.toml`|Defines package metadata, dependencies and build profiles|
|`.cargo/config.toml`|Configures Cargo behavior, compilation targets, linkers and aliases|
|`Cargo.lock`|Records resolved dependency versions|

## Advantages of Cross-Compilation

- Faster compilation on more powerful development machines
- Reduced CPU and memory usage on the target device
- No Rust development environment required on the target device
- Simplified deployment of native applications
- Support for multiple operating systems and CPU architectures from a single development environment

## Limitations

- Additional target-specific configuration may be required.
- Native dependencies may require external cross-compilers.
- Hardware-specific functionality must be tested on the target device.
- Not every Rust crate supports every compilation target.
- The target operating system must support the generated executable and its runtime requirements.