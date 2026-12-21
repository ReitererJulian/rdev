# Ownership

Ownership is Rust’s most unique feature and has deep implications for the rest of the language. It enables Rust to make memory safety guarantees without needing a garbage collector, so it’s important to understand how ownership works.

_Ownership_ is a set of rules that govern how a Rust program manages memory.
All programs have to manage the way they use a computer’s memory while running.
Some languages use a `garbage collector`, in other languages you must allocate and free memory yourself.

Rust uses 

## Stack and Heap

The stack and heap are two areas of memory used by a program during execution. They differ in how memory is allocated, accessed and released.

Understanding both is important for understanding Rust's ownership system.

### Stack

The stack follows the **LIFO (Last In, First Out)** principle. The last item added is the first one removed.

When a function is called, a new stack frame is created. When the function finishes, its stack frame is removed and the memory becomes available again.

The stack is typically used for local data with a known, fixed size.

```rust
let age: i32 = 18;
let temperature: f64 = 42.5;
let online: bool = true;
let numbers = [1, 2, 3, 4, 5];
```

**Characteristics**

- Fast memory allocation and deallocation
- Limited memory capacity
- Each thread has its own stack
- Memory is automatically reclaimed when a function returns

### Heap

The heap is used for dynamic memory allocation, especially when the required amount of memory is unknown at compile time or can change during runtime.

```
let mut name = String::from("Julian");
name.push_str(" Reiterer");
```

Since a `String` can grow during runtime, its text data is stored on the heap.

**Characteristics**

- Dynamic memory allocation
- More flexible memory capacity
- Allocation is generally slower than on the stack
- Can be shared between threads
- Managed through Rust's ownership system

### How Stack and Heap Work Together

Consider the following example:

```rust
let name = String::from("Hello");
```

A `String` consists of three main components:

- **Pointer** — The memory address of the allocated data.
- **Length** — The number of bytes currently used.
- **Capacity** — The number of bytes currently allocated.

```
         STACK                         HEAP
    ┌───────────────┐
    │ name: String  │
    ├───────────────┤         ┌───┬───┬───┬───┬───┐
    │ Pointer ──────┼────────►│ H │ e │ l │ l │ o │
    │ Length: 5     │         └───┴───┴───┴───┴───┘
    │ Capacity: 5   │
    └───────────────┘
```

The metadata of a local `String` is typically stored on the stack, while the actual text data is stored on the heap.

If the string grows beyond its current capacity, additional memory must be allocated.

When the owner goes out of scope, Rust automatically calls `drop` to release the associated resources.

## Ownership Rules

Ownership is a set of rules that determines how Rust manages memory. These rules are checked by the compiler at compile time.

Rust follows three fundamental ownership rules:

1. Every value has an owner.
2. A value can only have one owner at a time.
3. When the owner goes out of scope, the value is dropped, unless ownership has been transferred.

These rules allow Rust to manage memory safely without requiring a garbage collector.

## Variable Scope

A scope defines the region of a program in which a variable is valid and accessible.

In Rust, scopes are commonly defined using curly brackets `{}`.

```
fn main() {
    // name is not accessible yet

    {
        let name = String::from("Julian");

        println!("{name}");
    } // name goes out of scope and is dropped

    // name is no longer accessible
}
```

When a variable goes out of scope, Rust automatically drops its value if it still owns it. For types such as `String`, this also releases the allocated heap memory.

## The String Type

Rust distinguishes between string literals and owned strings.

```
let name = "Julian";               // &str
let name = String::from("Julian"); // String
```

String literals are stored directly in the compiled binary and are immutable.

An owned `String` stores its text data on the heap and can grow or shrink during runtime.

```
let mut message = String::from("Hello");

message.push_str(", World!");

println!("{message}");
```

|`&str`|`String`|
|---|---|
|Borrowed string slice|Owned string|
|References existing text|Owns its text buffer|
|Cannot modify text through this reference|Can be modified when mutable|
|Does not own the underlying allocation|Manages its heap allocation|

## Memory and Allocation

When creating a non-empty `String`, Rust requests memory from the allocator at runtime.

```
{
    let name = String::from("Julian");
    // Heap memory is allocated
}
// Heap memory is released
```

Rust automatically performs cleanup when the owner goes out of scope. This process is called **dropping** a value.

Types can implement the `Drop` trait to define custom cleanup behavior.

|Language|Memory management|
|---|---|
|C|Manual allocation and deallocation|
|Java|Garbage Collection|
|Python|Reference counting and garbage collection in CPython|
|Rust|Ownership and automatic dropping|

## Move Semantics

Assigning a value from one variable to another can transfer ownership. This is called a **move**.

Consider the following example:

```
let s1 = String::from("Hello");
let s2 = s1;
```

A `String` consists of three main components:

- **Pointer** — Points to the allocated heap memory.
- **Length** — Number of bytes currently used.
- **Capacity** — Number of bytes allocated.

### Before the Move

```
         STACK                    HEAP
    ┌───────────────┐
    │ s1            │
    ├───────────────┤
    │ Pointer ──────┼────────► [ H e l l o ]
    │ Length: 5     │
    │ Capacity: 5   │
    └───────────────┘
```

### After the Move

```
         STACK                    HEAP
    ┌───────────────┐
    │ s1            │
    │ INVALID       │
    └───────────────┘

    ┌───────────────┐
    │ s2            │
    ├───────────────┤
    │ Pointer ──────┼────────► [ H e l l o ]
    │ Length: 5     │
    │ Capacity: 5   │
    └───────────────┘
```

The heap data is not duplicated. Instead, ownership is transferred from `s1` to `s2`.

The original variable becomes invalid and can no longer be used.

```
let s1 = String::from("Hello");
let s2 = s1;

println!("{s1}"); // Compiler error
println!("{s2}"); // Valid
```

Compiler error:

```
error[E0382]: borrow of moved value: `s1`
```

### Why does Rust invalidate the original variable?

If both variables independently owned the same heap allocation, both would attempt to release the same memory when going out of scope.

This would result in a **double free**, a memory safety error that can cause memory corruption.

By transferring ownership and invalidating the original variable, Rust ensures that only one owner is responsible for releasing the allocation.

## Scope and Assignment

When an existing variable is assigned a new value, its previous value is dropped.

```
let mut name = String::from("Julian");

name = String::from("Max");

println!("{name}");
```

The heap memory previously used by `"Julian"` is automatically released during reassignment.

## Clone

If two independent copies of a `String` are required, the `.clone()` method can be used.

```
let s1 = String::from("Hello");
let s2 = s1.clone();

println!("{s1}");
println!("{s2}");
```

Both variables remain valid because each owns a separate heap allocation.

```
         STACK                    HEAP
    ┌───────────────┐
    │ s1            │
    │ Pointer ──────┼────────► [ H e l l o ]
    └───────────────┘

    ┌───────────────┐
    │ s2            │
    │ Pointer ──────┼────────► [ H e l l o ]
    └───────────────┘
```

Cloning a `String` requires additional memory and processing time because the underlying text data must be duplicated.

Use `.clone()` when an independent copy is actually needed.

## Copy

Some types implement the `Copy` trait, allowing their values to be copied automatically during assignment.

```
let x = 5;
let y = x;

println!("{x}"); // 5
println!("{y}"); // 5
```

Both variables remain valid and contain independent copies of the value.

```
        STACK
    ┌───────────┐
    │ x = 5     │
    ├───────────┤
    │ y = 5     │
    └───────────┘
```

Common types that implement `Copy` include:

- Integer types (`i32`, `u64`, etc.)
- Floating-point types (`f32`, `f64`)
- Booleans (`bool`)
- Characters (`char`)
- Tuples and arrays containing only `Copy` types

```
let a = (10, 20);                   // Copy
let b = (10, String::from("Hi"));   // Move
```

Whether a value is copied or moved depends on whether its type implements the `Copy` trait.