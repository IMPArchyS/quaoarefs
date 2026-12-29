---
icon: material/code-braces
hide:
    - footer
---

# :material-code-braces: Basics { .orange }

## Variables and data types { .yellow }

### **Data types**

Valid integers, where `isize` means e.g: 64bit OS → `isize` → `i64`

| Length                 | Signed | Unsigned |
| ---------------------- | ------ | -------- |
| 8 bit                  | i8     | u8       |
| 16 bit                 | i16    | u16      |
| 32 bit                 | i32    | u32      |
| 64 bit                 | i64    | u64      |
| 128 bit                | i128   | u128     |
| architecture dependent | isize  | usize    |

Valid floats are `f32` (float) and `f64` (double)

```rust
fn main() {
    let x: u64 = 50u64; // Rust infers types automatically or by VAL<type>
    let y: f64 = 20.0;
    let ret: bool = false;
    let tup: (u32, i32) = (10, -10); // tuples cannot be infered
    let c: char = 'R';
    let str: &str = "Hello Rust"; // string literals are type str != String
    let arr: [i32; 3] = [1, 2, 3];
    let arr2: [i32; 5] = [3; 5]; // [3,3,3,3,3] filling array with same number
    let arr3: [&str; 2] = ["lol", "foo"];
    const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3; // constants need types
}
```

### Variables

```rust
fn main() {
    // by default immutable
    let x = 100;
    x = 300; // error

    // set mutable
    let mut y = 200;
    y = 100;

    // shadowing, same name different type & value
    let spaces = "    "; // &str
    let spaces = spaces.len(); // usize
}
```

## Functions & Loops { .yellow }

### Functions

```rust
// input variables need to specify type
// output type needs to be specified
// implicit return of last expression if not used ;
fn foo(x: i32) -> i32 {
    // preemtive return
    if x > 5 {
        return x;
    }
    // return x + 5; implicitly without ;
    x + 5
}
```

### Loops

Infinite loop with break return

```rust
let mut counter = 0;
// break + statement returns the value from the loop
let result = loop {
    counter += 1;
    if counter == 10 {
        break counter * 2;
    }
};
```

Breaking loops by name

```rust
let mut count = 0;
'counting_up: loop {
    println!("count = {count}");
    let mut remaining = 10;
    loop {
        println!("remaining = {remaining}");
        if remaining == 9 {
            break;
        }
        // breaks the outer loop
        if count == 2 {
            break 'counting_up;
        }
        remaining -= 1;
    }
    count += 1;
}
println!("End count = {count}");
```

While loop

```rust
let mut number = 3;
while number != 0 {
    println!("{number}!");
    number -= 1;
}
```

for element loop

```rust
let a = [10, 20, 30, 40, 50];

// alternative is via classic indexing
for element in a {
    println!("the value is: {element}");
}
```

classic range for loop

```rust
// .rev() reverses the range
for number in (1..4).rev() {
    println!("{number}!");
}
```
