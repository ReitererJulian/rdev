# Functions

## Function Declarations

The keyword `fn` lets you declare new functions.

Rust code uses `snake_case` as the conventional style for function and variable names, in which all letters are lowercase and underscores separate words.

The curly brackets tell the compiler where the function body begins and ends.

You can define a function before or after the code that calls it. The function must be visible to the caller.

## Parameters

Declare the [type](./data-types.md) of each parameter after its name. Here, `greet` takes one parameter called `name` of type `&str`.

```rust
fn greet(name: &str) {}
```

## Statements and Expressions

Rust is an **expression-based language**, which means that many operations and code blocks evaluate to a value.

Understanding the difference between statements and expressions is important, especially when working with functions and return values.

### Statements

A statement performs an action but does not produce a value that can be used in another expression.

For example, [declaring a variable](./variables-and-mutability.md) using `let` is a statement:

```rust
let x = 5;
let y = 10;
```

Since a `let` statement does not produce a value, the following code is invalid:

```rust
let x = (let y = 6); // Compiler error
```

### Expressions

An expression evaluates to a value. This value can be assigned to a variable, passed to a function or returned from a function.

```rust
5 + 6       // Evaluates to 11
```

```rust
10 > 5      // Evaluates to true
```

```rust
"Hello"     // Evaluates to a string slice
```

Expressions can also be part of statements:

```rust
let result = 5 + 6;
```

- `5 + 6` is the expression.
- `let result = 5 + 6;` is the statement.

Function calls and blocks of code can also be expressions.

### Block Expressions

Unlike in Java, a block of code surrounded by curly brackets can evaluate to a value in Rust.

```rust
let result = {
    let x = 5;
    let y = 10;

    x + y
};

println!("{result}"); // 15
```

The last expression inside the block determines its resulting value, provided it does not end with a semicolon.

### The Importance of Semicolons

Adding a semicolon after an expression discards its resulting value.

```rust
let x = {
    5 + 10
}; // x = 15
```

```rust
let x = {
    5 + 10;
}; // x = ()
```

The second block evaluates to the **unit type** `()`, which represents the absence of a meaningful value.

## Return Values

The arrow `->` introduces the return type. Here, `add` returns an `i32`.

### Implicit Return

Rust returns the value of the final expression when you leave off the semicolon.

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

### Explicit Return

You can also use `return` explicitly. Both versions give the same result.

```rust
fn add(a: i32, b: i32) -> i32 {
    return a + b;
}
```

However, adding a semicolon without using `return` causes a compiler error:

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b; // Compiler error: expected i32, found ()
}
```

[Rust overview](../README.md)
