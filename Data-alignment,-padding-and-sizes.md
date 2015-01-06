# Data alignment, padding and sizes

## Alignment

Data alignment refers to the act of aligning data on memory to be easier to fetch by the CPU.

A CPU fetches data from memory X word sizes at once. The word size is dependent on the platform. For a 64-bit platform, it would be 8-bytes, meaning that the CPU would fetch data in multiples of 8.

The storage for data does not normally start at arbitrary byte addresses in memory. Aligning data in memory to be in multiples of word size helps the read performance. For example, inserting 4-bytes of data at position 7 with a word size of 8 would make the CPU fetch two blocks of data (0-7 and 8-15). By aligning the data at position 8 would ensure the CPU has to fetch only one block of data (8-15).

## Padding

Consider the following stack allocations:

```rust
let foo = 0u8;
let bar = true;
let baz = u64;
```

Had you not learnt anything about data alignment, you might assume that these values would occupy a continuous span of bytes in memory. This is not the case. To continue our journey, we're going to print the memory addresses of our data, but to do so, we need to cast our values to raw pointers (either `*const` or `*mut*` in Rust):

```rust
let foo = &0u8 as *const u8;
let bar = &true as *const bool;
let baz = &0u64 as *const u64;

println!("{}, {}, {}", foo, bar, baz);
```

This prints the following on my 64-bit machine:

```
0x465f413, 0x465f407, 0x465f3f0
```

## Rust functionality

Rust provides functionality for dealing with data alignment. The most common functions are [align_of](http://doc.rust-lang.org/std/mem/fn.align_of.html) and [min_align_of](http://doc.rust-lang.org/std/mem/fn.min_align_of.html).

Here's an example:

```rust
struct Foo {
    a: u16, // 2-bytes.
    b: u16, // 2-bytes.
}

fn main() {
    println!("size_of(): {}, align_of(): {}, min_align_of(): {}",
        mem::size_of::<Foo>(),
        mem::align_of::<Foo>(),
        mem::min_align_of::<Foo>(),
    );
}
```

This is how it would output on a 64-bit platform:

```
size_of(): 4, align_of(): 8, min_align_of(): 2
```

**size_of()**

For primitive types like `u8`, etc. the size is self-explanatory. However, for structs the size depends on TODO
The size is always in multiples of 2. For example, a struct that has a logical size of 12 (like three u32's) would still require a size of 16, the remaining 4-bytes would be considered data padding.

**align_of()**

The alignment on a 64-bit platform is naturally 8-bytes.

**min_align_of()**