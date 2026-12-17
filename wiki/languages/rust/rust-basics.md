# Rust Basics

File names with more than one word should use an underscore to seperate the words, such as `hello_world.rs`.

## Hello World

```rust
fn main() {
    println!("Hello, world!");
}
```

Lets look at this code:

- `fn main() {}` is a special type of function. Its always the first code that runs in every executable rust file.
- `println!("Hello, world!");` this line prints the text to the screen, but there is one important detail. The `!` after `println` means that it calls a `Rust macro` instead of a function. 

## Variables and Mutability

By default, variables are immutable. This is one of the ways Rust helps you to write your code in a way that takes advantage of the safety and easy concurrency that Rust offers. However, you still have the option to make your variables mutable.

When a variable is immutable, once a value is bound to a name, you can’t change that value.

```rust
fn main() {
    let x = 5;
    println!("The value of x is: {x}");
    x = 6;
    println!("The value of x is: {x}");
}
```

Running this code, you will receive an error message regarding an immutability error.

It’s important that we get compile-time errors when we attempt to change a value that’s designated as immutable, because this very situation can lead to bugs.

But mutability can be very useful and can make code more convenient to write. Although variables are immutable by default, you can make them mutable by adding `mut` in front of the variable name.

```rust
fn main() {
    let mut x = 5;
    println!("The value of x is: {x}");
    x = 6;
    println!("The value of x is: {x}");
}
```

## Data Types

## Printing and Formatting

## Functions

## Control Flow

### If / Else

### Match

### Loops

## Strings

## Arrays and Vectors

## Syntax Reference