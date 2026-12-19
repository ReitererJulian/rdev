# Data Types

## Type Inference and Annotations

Every value has a type that tells Rust how to work with it. Rust is statically typed, so it must know the type of every variable at compile time.

In most cases, Rust uses type inference to determine the data type automatically. If the type cannot be inferred, an explicit type annotation is required.

```rust
let age = 18;       // Inferred type: i32
let age: u32 = 18;  // Explicit type annotation

let number: u32 = "42".parse().expect("Invalid number");
```

These notes cover two groups of types.

- Scalar Types - represent a single value.
- Compound Types - combine multiple values into a single type.

## Scalar Types

Rust has four primary scalar types: integers, floating-point numbers, booleans and characters.

### Integers

Integers represent whole numbers without decimal places.

Rust distinguishes between **signed** (`i`) and **unsigned** (`u`) integers:

- Signed integers can represent negative numbers, zero and positive numbers.
- Unsigned integers can only represent zero and positive numbers.

|Size|Signed|Unsigned|Signed range|Unsigned range|
|---|---|---|---|---|
|8-bit|`i8`|`u8`|-128 to 127|0 to 255|
|16-bit|`i16`|`u16`|-32,768 to 32,767|0 to 65,535|
|32-bit|`i32`|`u32`|−2³¹ to 2³¹−1|0 to 2³²−1|
|64-bit|`i64`|`u64`|−2⁶³ to 2⁶³−1|0 to 2⁶⁴−1|
|128-bit|`i128`|`u128`|−2¹²⁷ to 2¹²⁷−1|0 to 2¹²⁸−1|

```rust
let temperature: i32 = -10;
let port: u16 = 8080;
let memory: u64 = 8_000_000_000;
```

The default integer type is `i32`.

#### Integer Literals

Rust supports different number representations.

|Representation|Example|
|---|---|
|Decimal|`1000`|
|Hexadecimal|`0xff`|
|Octal|`0o77`|
|Binary|`0b1111_0000`|
|Byte (`u8`)|`b'A'`|

Underscores can be used to improve readability. Type suffixes can specify the data type directly.

```rust
let number = 1_000_000;
let byte = 255u8;
```

#### Integer Overflow

Integer overflow occurs when a calculation produces a value outside the range of its data type.

For example, `u8` can only store values between 0 and 255.

At runtime, the default behavior depends on the [Cargo build profile](../rust-fundamentals.md).

- **Debug:** The program panics.
- **Release:** The value wraps around (e.g. 255 + 1 becomes 0).

Rust can reject obvious overflow at compile time. You can also choose how to handle overflow explicitly.

```rust
let x: u8 = 255;

x.wrapping_add(1);   // 0
x.checked_add(1);    // None
x.overflowing_add(1); // (0, true)
x.saturating_add(1); // 255
```

|Method|Behavior|
|---|---|
|`wrapping_*`|Wraps around the numeric range|
|`checked_*`|Returns `None` on overflow|
|`overflowing_*`|Returns the result and an overflow indicator|
|`saturating_*`|Stops at the minimum or maximum value|

### Floating-Point Types

Floating-point types represent numbers with fractional components.

|Type|Size|Java equivalent|
|---|---|---|
|`f32`|32 bits|`float`|
|`f64`|64 bits|`double`|

```rust
let temperature = 42.5; // f64
let usage: f32 = 24.5;
```

The default floating-point type is `f64`, which provides greater precision than `f32`.

Both types follow the IEEE 754 standard.

### Numeric Operations

Rust supports common mathematical operators.

```rust
let sum = 10 + 5;
let difference = 10 - 5;
let product = 10 * 5;
let quotient = 10 / 5;
let remainder = 10 % 3;
```

Integer division truncates the result toward zero.

```rust
let x = 5 / 2;     // 2
let y = 5.0 / 2.0; // 2.5
```

### Booleans

The `bool` type represents either `true` or `false` and occupies one byte.

```rust
let online = true;
let running: bool = false;
```

Booleans are primarily used in conditions and [control flow](./control-flow.md).

### Characters

The `char` type represents a single Unicode scalar value and occupies four bytes.

```rust
let letter = 'A';
let symbol = '€';
let emoji = '🦀';
```

Character literals use single quotes, while string literals use double quotes.

```rust
let character = 'A'; // char
let text = "A";      // &str
```

Unlike Java's `char`, Rust's `char` can represent any Unicode scalar value directly.

## Compound Types

Compound types group multiple values into a single value. Two common examples are tuples and arrays.

### Tuples

A tuple groups a fixed number of values that may have different data types.

```rust
let system: (&str, f64, bool) = ("pi-node-1", 42.5, true);
```

Individual elements can be accessed using their index.

```rust
println!("{}", system.0); // pi-node-1
println!("{}", system.1); // 42.5
println!("{}", system.2); // true
```

#### Destructuring

Destructuring allows you to extract tuple elements into separate variables.

```rust
let (hostname, temperature, online) = system;

println!("Hostname: {hostname}");
println!("Temperature: {temperature}");
```

#### Unit Type

The empty tuple `()` is the only value of the **unit type**, also written `()`.

It is commonly used as the return type of [functions](./functions.md) that do not return a meaningful value, similar to `void` in Java.

### Arrays

Arrays contain a fixed number of elements of the same data type.

```rust
let numbers = [1, 2, 3, 4, 5];
```

The array type consists of the element type and its length.

```rust
let numbers: [i32; 5] = [1, 2, 3, 4, 5];
```

An array can also be initialized with repeated values.

```rust
let numbers = [0; 5];

// Equivalent to [0, 0, 0, 0, 0]
```

#### Accessing Elements

Array indices start at zero.

```rust
let numbers = [10, 20, 30];

let first = numbers[0];
let second = numbers[1];
```

#### Bounds Checking

Rust checks whether an array index is valid. Accessing an invalid index causes the program to panic (if the compiler has not already rejected it).

```rust
let numbers = [10, 20, 30];

// Safe element access
let value = numbers.get(5); // None
```

Using `numbers[5]` would be out of bounds. With `.get(5)`, you get `None` instead of a panic. Both forms prevent invalid memory access.

### Arrays vs. Vectors

|Array|Vector|
|---|---|
|`[T; N]`|`Vec<T>`|
|Fixed length|Dynamic length|
|Stores elements inline|Stores elements on the heap|
|Length is part of the type|Length can change at runtime|

```rust
let array = [1, 2, 3];

let mut vector = vec![1, 2, 3];
vector.push(4);
```

Use arrays when the number of elements is fixed and vectors when the collection needs to grow or shrink.

## Comparison to Java

|Java|Rust|
|---|---|
|`byte`|`i8`|
|`short`|`i16`|
|`int`|`i32`|
|`long`|`i64`|
|`float`|`f32`|
|`double`|`f64`|
|`boolean`|`bool`|
|`char`|`char` (different Unicode representation)|
|`String`|`String` / `&str`|
|`int[]`|`[i32; N]` (fixed length in the type)|
|`ArrayList<Integer>`|`Vec<i32>`|
|`void`|`()`|

## Strings

To be continued.

[Rust overview](../README.md)
