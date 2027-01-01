---
icon: material/ampersand
hide:
    - footer
---

# :material-ampersand: Ownership { .lbrown }

## Ownership { .yellow }

- each value has a owner (variable)
- there can be only one owner
- when the owner goes out of scope, value will be dropped

### Simple data types

integers, floats, bools, chars have all the `Copy` trait, which means the compiler copies the value, rather then moving it. So a code like this is valid.

```rust
let x = 5;
let y = x; // y gets a copy of 5
println!("{x} , {y}");
```

While complex types like Strings don't have the `Copy` trait, but have the `Drop` trait, which means assigning values means the values are moving their owners.

```rust
let s1 = String::from("Rust");
let s2 = s1;
// error, because s1 value is moved to s2
println!("{s1} , {s2}");
```

Functions work the same way, if we pass in e.g. a String the input variable now owns the String.

## References & Borrowing { .yellow }

- there can be N immutable references to a variable
- there can be 1 mutable reference to a variable
- mutable and immutable references cannot share a life cycle

```rust
let mut s = String::from("Rust");
let r1 = &s; // imutable ref
// we can add a println!("{r1}"); here to "kill" the r1 reference
// code would then compile, references die after last use
let r2 = &mut s; // mutable ref
// error r1 and r2 share the same life cycle
```

Passing by reference to functions works the same, this is called "borrowing", where the function borrows the value.

```rust
let s = String::from("Rust");
foo(&s); // pass by reference (borrow)
let mut s = String::from("Crab");
boo(&mut s); // pass by mutable reference (borrow)
```

## Slice { .yellow }

Lets you reference a contiguous sequence of elements in a collection.

```rust
let s = "Hello World";
// [start..end+1]
let sl3 = &s[3..7];
let sl1 = &s[..5]; // short for 0..5
let sl2 = &s[6..]; // short for 6..last+1
```
