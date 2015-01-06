# Data alignment, padding and sizes

Data alignment refers to the act of aligning data on memory to be easier to fetch by the CPU.

CPUs fetch data from memory X word sizes at once. The word size is dependent on the platform. For a 64-bit platform, it would be 8-bytes, meaning that the CPU would fetch data in multiples of 8.

Aligning data in memory to be in multiples of word size helps the read performance. For example, inserting 4-bytes of data at position 7 with a word size of 8 would make the CPU fetch two blocks of data (0-7 and 8-15). By aligning the data at position 8 would ensure the CPU has to fetch only one block of data (8-15).

## Rust functionality

Rust provides functionality for dealing with data alignment. The most common functions are (http://doc.rust-lang.org/std/mem/fn.align_of.html)[align_of()] and (http://doc.rust-lang.org/std/mem/fn.min_align_of.html)[min_align_of()].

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

### size_of()
The size is always in multiples of 2. For example, a struct that has a logical size of 12 (like three u32's) would still require a size of 16, the remaining 4-bytes would be considered data padding.

### align_of()
The alignment on a 64-bit platform is naturally 8-bytes.

### min_align_of()
