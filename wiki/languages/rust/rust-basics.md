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

### Shadowing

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

#### Shadowing vs. Mutability

Shadowing is useful when transforming a value while keeping the same variable name. Unlike mutability, it allows the data type to change and preserves immutability by default. Mutability should be used when an existing value needs to change repeatedly during program execution.

Unlike `mut`, shadowing creates a new variable binding instead of modifying an existing one. This also allows the variable type to change.

```rust
let value = "42";                  // &str
let value = value.parse::<i32>().unwrap(); // i32
```

This would not be possible using `mut`, because a mutable variable cannot change its type.

|Shadowing (`let`)|Mutability (`mut`)|
|---|---|
|Creates a new variable binding|Modifies an existing variable|
|Can change the data type|Cannot change the data type|
|Respects scopes|Modifies the original variable|
|Remains immutable by default|Allows further modifications|

Shadowing is particularly useful when transforming or converting data without introducing unnecessary variable names.

For example, in the Pi Monitor project:

```rust
let output = Command::new("hostname")
    .output()
    .expect("Failed to execute process");

let output = String::from_utf8_lossy(&output.stdout);
```

Here, `output` initially represents the process result and is then shadowed by its converted text representation.

## Data Types

Every value in Rust is of a certain data type, which tells Rust what kind of data is being specified so that it knows how to work with that data.

Keep in mind that Rust is a statically typed language, which means that it must know the types of all variables at compile time.

In most cases, Rust uses type inference to determine the data type automatically. If the type cannot be inferred, an explicit type annotation is required.

```rust
let age = 18;       // Inferred type: i32
let age: u32 = 18;  // Explicit type annotation

let number: u32 = "42".parse().expect("Invalid number");
```

Rust distinguishes between two categories of primitive data types:

- Scalar Types - represent a single value.
    
- Compound Types - combine multiple values into a single type.
    

## Scalar Types

Rust has four primary scalar types: integers, floating-point numbers, booleans and characters.

### Integers

Integers represent whole numbers without decimal places.

Rust distinguishes between **signed** (`i`) and **unsigned** (`u`) integers:

- Signed integers can represent negative and positive numbers.
    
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

### Integer Overflow

Integer overflow occurs when a calculation produces a value outside the range of its data type.

For example, `u8` can only store values between 0 and 255.

By default, Rust handles overflow differently depending on the build profile:

- **Debug:** The program panics.
    
- **Release:** The value wraps around (e.g. 255 + 1 becomes 0).
    

Instead of relying on this behavior, Rust provides methods to explicitly handle overflow.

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

### **Floating-Point Types**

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

### Boolean

The `bool` type represents either `true` or `false` and occupies one byte.

```rust
let online = true;
let running: bool = false;
```

Booleans are primarily used in conditions and control flow.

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

Compound types group multiple values into a single value. Rust has two primitive compound types: tuples and arrays.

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

An empty tuple is called the **unit type** and is represented by `()`.

It is commonly used as the return type of functions that do not return a meaningful value, similar to `void` in Java.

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

This prevents access to invalid memory locations.

#### Arrays vs. Vectors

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

## Printing and Formatting

## Functions

## Control Flow

### If / Else

### Match

### Loops

## Strings

## Arrays and Vectors

## Syntax Reference