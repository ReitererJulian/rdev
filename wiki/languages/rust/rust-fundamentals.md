# Rust Fundamentals

Rust is a general-purpose programming language that focuses on performance, type safety, concurrency and memory safety.
Rust provides structs, enums, traits, and methods as alternatives to traditional object-oriented programming, without relying on classes or inheritance.

Unlike languages such as Java and Python, Rust does not rely on a garbage collector to manage memory. Rust uses ownership and borrowing to manage memory safely.

Rust combines the low-level control and performance of languages like C and C++ with modern programming concepts and strong compile-time safety guarantees.

## Why should you use Rust?

Rust was designed to solve common problems in systems programming without sacrificing performance or control over hardware.

Its main advantages are:

- **Performance** - Rust compiles directly to native machine code and provides performance comparable to C and C++.
- **Memory Safety** - The ownership system and borrow checker prevent common memory-related errors in safe Rust.
- **No Garbage Collector** - Memory is managed through ownership rules, avoiding garbage collection pauses.
- **Concurrency** - Rust prevents data races in safe code through its type system and ownership rules.
- **Low Runtime Overhead** - Rust applications do not require a separate virtual machine or interpreter.
- **Reliability** - Many programming errors are detected at compile time rather than at runtime.
- **Modern Tooling** - Cargo provides dependency management, compilation, testing and project management through a single tool.

## What is Rust used for?

Rust is particularly useful for applications where performance, reliability, security and resource efficiency are important.

|Area|Examples|
|---|---|
|Systems Programming|Operating systems, drivers and system services|
|CLI Tools|Terminal applications and system utilities|
|Networking|Network services, proxies and protocol implementations|
|Cybersecurity|Security tools, packet analysis and secure software|
|Backend Development|REST APIs, web servers and distributed systems|
|Embedded Systems|Microcontrollers, IoT and hardware control|
|Game Development|Game engines and performance-critical components|
|Desktop Applications|Native and cross-platform applications|
|WebAssembly|High-performance applications running in web browsers|

## Rust compared to other languages

|Feature|Rust|Java|Python|
|---|---|---|---|
|Typing|Static|Static|Dynamic|
|Execution|Native machine code|JVM|Interpreter (typically)|
|Garbage Collector|No|Yes|Yes|
|Performance|Very high|High|Lower|
|Memory Control|High|Limited|Limited|
|Learning Curve|Steep|Moderate|Low|
|Main Strength|Performance and safety|Large-scale applications|Simplicity and rapid development|

## When should you use Rust?

Rust is a good choice when:

- Performance and low resource consumption are important.
- Direct access to operating system functionality or hardware is required.
- Developing native applications or command-line tools.
- Building reliable, long-running services.
- Memory safety and safe concurrency are important requirements.

However, Rust is not always the best choice. Languages like Python are often more suitable for small scripts, automation and rapid prototyping, while Java provides a mature ecosystem for large business applications.

The choice of programming language should depend on the requirements of the project rather than the language itself.

## Disadvantages

- Steep learning curve, especially ownership and borrowing.
- Potentially long compilation times.
- More complex development compared to higher-level languages.
- Smaller ecosystem in some application areas.
- Strict compiler rules can slow down initial development.

---

## File Names

Rust source files end in `.rs`. Use lowercase letters and separate words with underscores, as in `hello_world.rs`.

## Hello World

Save this program in `main.rs`.

```rust
fn main() {
    println!("Hello, world!");
}
```

- `fn` declares a [function](./basics/functions.md). A Rust program starts in `main`.
- The parentheses `()` after `main` are empty because it takes no parameters.
- The braces `{}` surround the function body.
- `println!("Hello, world!");` prints the text followed by a new line. The `!` tells you that `println!` is a macro.

## Compilation

Rust is an `ahead-of-time (AOT) compiled language`, meaning that the source code is compiled into machine code before the program is executed.

To compile a Rust source file, use the Rust compiler `rustc`:

```bash
rustc main.rs
```

The compiler checks the source code for errors and generates a binary executable.

After compilation, you have two files:

|File|Description|
|---|---|
|`main.rs`|Rust source code|
|`main`|Compiled executable (`main.exe` on Windows)|

The compiled binary can be executed directly:

```bash
./main
```

Unlike Python or Java, the executable does not require a separate interpreter or virtual machine. It can run without Rust being installed, as long as the target architecture, operating system and required system libraries are compatible.

## Cargo

Cargo is Rust's build system and package manager.
It simplifies project management by compiling source code,
downloading and building dependencies, running tests and
managing build configurations.

### Cargo.toml

Cargo uses the `Cargo.toml` file to store project metadata,
dependencies and build configurations.

After creating an empty Rust project, it looks something like this:

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
edition = "2024"

[dependencies]
```

| Property | Description |
|---|---|
| `name` | Name of the package |
| `version` | Current version of the package |
| `edition` | Rust language edition used by the project |
| `dependencies` | External libraries required by the project |

### Building a Project

To build a Rust project, use:

```bash
cargo build
```

During the build process, Cargo:

1. Reads the project configuration from `Cargo.toml`.
2. Resolves the required dependency versions.
3. Downloads missing dependencies.
4. Compiles dependencies that need to be built.
5. Compiles the project's source code using `rustc`.
6. Links the compiled code into an executable for a binary project.

The generated executable is stored in:

```text
target/debug/hello_cargo
```

Cargo reuses previously compiled dependencies and unchanged
build artifacts whenever possible, reducing subsequent build times.

### Debug vs. Release

Cargo provides two common build profiles:

| Profile | Command | Purpose |
|---|---|---|
| Debug | `cargo build` | Development and debugging |
| Release | `cargo build --release` | Optimized production builds |

Release builds generally take longer to compile but produce
more optimized executables.

The release executable is stored in `target/release/`.

### Important Cargo Commands

| Command | Description |
|---|---|
| `cargo new` | Create a new project |
| `cargo build` | Compile the project and its dependencies |
| `cargo run` | Build and execute the project |
| `cargo check` | Check for compilation errors without producing an executable |
| `cargo build --release` | Create an optimized build |
| `cargo add` | Add a dependency |
| `cargo update` | Update resolved dependency versions |
| `cargo test` | Run tests |
| `cargo fmt` | Format source code |
| `cargo clippy` | Analyze code and suggest improvements |
| `cargo clean` | Remove generated build artifacts |

[Rust overview](./README.md)
