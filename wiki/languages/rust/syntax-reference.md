# Rust Syntax Reference

| Syntax | Meaning | Example |
|---|---|---|
| `fn` | Declare a [function](./basics/functions.md) | `fn main() {}` |
| `()` | List parameters or pass arguments | `fn greet(name: &str) {}`, `greet("Pi")` |
| `{}` | Group code in a block | `let x = { 5 + 10 };` |
| `;` | End a statement and discard any expression result | `a + b;` |
| `->` | Specify the return type | `fn add(a: i32, b: i32) -> i32 { a + b }` |
| `return` | Return a value explicitly | `return a + b;` |
| `!` | Call a macro | `println!("Hello, world!");` |
| `{x}` | Insert a value into formatted text | `println!("Value: {x}");` |
| `let` | Declare a [variable](./basics/variables-and-mutability.md) or shadow a name | `let x = 5; let x = x + 1;` |
| `mut`, `=` | Allow changes and assign a value | `let mut x = 5; x = 6;` |
| `:` | Specify a [data type](./basics/data-types.md) | `let port: u16 = 8080;` |
| `_`, `u8` | Separate digits or specify a literal’s type | `1_000`, `255u8` |
| `+`, `-`, `*`, `/`, `%` | Add, subtract, multiply, divide or find the remainder | `10 % 3` gives `1` |
| `==`, `!=` | Check for equality or inequality | `number != 0` |
| `<`, `<=`, `>`, `>=` | Compare two values | `temperature >= 80` |
| `+=`, `-=` | Add or subtract and store the result | `counter += 1;` |
| `'A'`, `"A"` | Character and string literals | `let letter = 'A'; let text = "A";` |
| `(a, b)`, `.0` | Group values in a tuple or read its first element | `let pair = (5, true); let x = pair.0;` |
| `let (a, b)` | Destructure a tuple | `let (x, online) = pair;` |
| `()` | Unit value | `{ 5 + 10; }` gives `()` |
| `[T; N]`, `[value; N]` | Array type and repeated value | `let numbers: [i32; 5] = [0; 5];` |
| `[i]`, `.get(i)` | Read by index or get `None` if out of bounds with `.get` | `numbers[0]`, `numbers.get(5)` |
| `vec!`, `.push()` | Create a vector and append a value | `let mut v = vec![1, 2]; v.push(3);` |
| `if`, `else if`, `else` | Choose a [branch](./basics/control-flow.md) based on conditions | `let status = if online { "Online" } else { "Offline" };` |
| `loop` | Repeat until explicitly stopped | `loop { break; }` |
| `while` | Repeat while a condition is true | `while n > 0 { n -= 1; }` |
| `for ... in` | Visit each item in a collection or range | `for n in 1..4 { println!("{n}"); }` |
| `break` | Exit a loop, optionally giving a `loop` a value | `break counter * 2;` |
| `continue` | Skip the rest of this iteration | `if n == 0 { continue; }` |
| `'label:` | Name a loop for `break` or `continue` | `'outer: loop { break 'outer; }` |
| `..` | Create a range that excludes the end value | `1..4` gives 1, 2, 3 |
| `.rev()` | Iterate in reverse order | `(1..4).rev()` gives 3, 2, 1 |

[Rust overview](./README.md)
