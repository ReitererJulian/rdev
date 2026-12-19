# Variables and Mutability

## Variable Declaration

Use `let` to declare a variable. In `let x = 5;`, the name `x` gets the value `5`. Rust can usually infer the [data type](./data-types.md) from the value.

## Immutability

Variables are immutable by default. Once you give a variable a value, you cannot assign another value to it.

```rust
fn main() {
    let x = 5;
    println!("The value of x is: {x}");
    x = 6;
    println!("The value of x is: {x}");
}
```

This example fails to compile at `x = 6;`. Catching accidental changes at compile time helps prevent bugs, especially in concurrent code.

## Mutability

If the value needs to change, add `mut` before the variable name.

```rust
fn main() {
    let mut x = 5;
    println!("The value of x is: {x}");
    x = 6;
    println!("The value of x is: {x}");
}
```

## Shadowing

Shadowing allows you to declare a new variable with the same name as an existing variable using the `let` keyword.

The new variable shadows the previous one, meaning that Rust uses the new variable whenever its name is referenced.

```rust
fn main() {
    let x = 5;

    let x = x + 1; // x is now 6

    {
        let x = x * 2;
        println!("{x}"); // 12
    }

    println!("{x}"); // 6
}
```

Shadowing respects scopes. The variable declared inside the inner scope only exists within that scope. Once the scope ends, the outer variable becomes accessible again.

## Shadowing vs. Mutability

Use shadowing to transform a value and keep the same name. Each `let` creates a new binding, so the type can change. Use `mut` when you need to update the same variable repeatedly.

```rust
let value = "42";                  // &str
let value = value.parse::<i32>().unwrap(); // i32
```

Here, the first `value` is text and the second is an integer. Assigning the integer directly to a mutable text variable would fail because its type is fixed.

|Shadowing (`let`)|Mutability (`mut`)|
|---|---|
|Creates a new variable binding|Modifies an existing variable|
|Can change the data type|Cannot change the data type|
|An inner binding hides the outer one until the block ends|Changes to the outer variable remain after the block ends|
|Remains immutable by default|Allows further modifications|

## Pi Monitor Example

```rust
use std::process::Command;

let output = Command::new("hostname")
    .output()
    .expect("Failed to execute process");

let output = String::from_utf8_lossy(&output.stdout);
```

Here, `output` initially represents the process result and is then shadowed by its converted text representation.

[Rust overview](../README.md)
