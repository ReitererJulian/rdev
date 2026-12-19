# Control Flow

Control flow determines which parts of a program run and how often they run.

## If Expressions

An `if` expression runs a block of code when its condition is `true`. If the condition is `false`, Rust runs the optional `else` block or skips to the next statement.

```rust
let temperature = 75;

if temperature > 80 {
    println!("Temperature is too high");
} else {
    println!("Temperature is normal");
}
```

### Boolean Conditions

The condition must evaluate to a `bool`. Rust does not automatically convert integers to `true` or `false`.

```rust
let number = 3;

if number { // Compiler error: expected bool, found integer
    println!("Nonzero");
}
```

To check whether a number is different from zero, use `!=`.

```rust
let number = 3;

if number != 0 {
    println!("Nonzero");
}
```

### Multiple Conditions

Use `else if` to check multiple conditions in order. Rust runs the first block whose condition is `true` and skips the remaining checks.

```rust
let temperature = 75;

if temperature >= 80 {
    println!("Critical");
} else if temperature >= 60 {
    println!("Warning");
} else {
    println!("Normal");
}
```

At 75°C, the program prints `Warning`. At 85°C, both conditions would be true, so checking the higher temperature first matters.

### If Expressions in Let Statements

Since `if` is an expression, you can assign its result to a variable.

```rust
let online = true;
let status = if online { "Online" } else { "Offline" };

println!("{status}"); // Online
```

Each block supplies its value through its [last expression](./functions.md). Leave off the semicolon after `"Online"` and `"Offline"`. The semicolon after the closing brace ends the `let` statement.

Both branches must produce compatible types because Rust needs to know the variable's type at compile time.

```rust
let online = true;
let number = if online { 5 } else { "six" }; // Compiler error: integer and &str
```

## Loops

Rust provides three ways to repeat a block of code: `loop`, `while` and `for`.

### Loop

A `loop` repeats until you explicitly exit it. You can stop this example in the terminal with `Ctrl+C`.

```rust
loop {
    println!("again!");
}
```

### Break and Continue

| Keyword | Behavior |
|---|---|
| `break` | Exits the current loop |
| `continue` | Skips the rest of the current iteration and starts the next one |
| `return` | Exits the current function |

### Returning Values from Loops

A `loop` can produce a value. Put the value after `break` to pass it out of the loop.

```rust
let mut counter = 0;

let result = loop {
    counter += 1;

    if counter == 10 {
        break counter * 2;
    }
};

println!("{result}"); // 20
```

Each iteration adds 1 to the [mutable counter](./variables-and-mutability.md). When it reaches 10, `break counter * 2;` ends the loop and gives it the value `20`. The semicolon after `}` ends the assignment to `result`.

### Loop Labels

In nested loops, `break` and `continue` apply to the innermost loop by default. A label starts with a single quote and lets you choose which loop to exit or continue.

```rust
'outer: loop {
    loop {
        break 'outer;
    }
}

println!("Done");
```

Here, `break 'outer;` exits both loops. A plain `break;` would only exit the inner loop, so the outer loop would start again.

### While Loops

A `while` loop checks its condition before each iteration. If the condition is already `false` at the start, the body never runs.

```rust
let mut number = 3;

while number != 0 {
    println!("{number}");
    number -= 1;
}

println!("LIFTOFF!");
```

### For Loops

A `for` loop runs once for each item in a collection. For example, Pi Monitor could print each temperature reading in an array.

```rust
let temperatures = [42.5, 48.2, 51.3];

for temperature in temperatures {
    println!("{temperature}");
}
```

With a manual index and a fixed condition like `while index < 3`, changing the array length could cause you to skip readings or access an [out-of-bounds index](./data-types.md). A `for` loop visits each reading without a separate counter.

### Ranges

Use a range to repeat code a fixed number of times. The range `1..4` includes the start value and excludes the end value.

```rust
for number in 1..4 {
    println!("{number}");
}
```

Use `.rev()` to count down without a mutable variable.

```rust
for number in (1..4).rev() {
    println!("{number}");
}

println!("LIFTOFF!");
```

| Expression | Values |
|---|---|
| `1..4` | 1, 2, 3 |
| `(1..4).rev()` | 3, 2, 1 |

## Loop Comparison

| Feature | `loop` | `while` | `for` |
|---|---|---|---|
| Use case | Repeat until an explicit exit | Repeat while a condition is true | Visit each item in a collection or range |
| Stops when | You exit the loop | The condition becomes false | No items remain |
| Supports `break` and `continue` | Yes | Yes | Yes |
| Supports `break` with a value | Yes | No | No |

[Syntax reference](../syntax-reference.md) · [Rust overview](../README.md)
