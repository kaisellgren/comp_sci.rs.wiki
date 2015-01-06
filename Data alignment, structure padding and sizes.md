# Data alignment, structure padding and sizes

## Alignment

Data alignment refers to the act of aligning data on memory to be easier to fetch by the CPU.

A CPU fetches data from memory X word sizes at once. The word size is dependent on the platform. For a 64-bit platform, it would be 8-bytes, meaning that the CPU would fetch data in multiples of 8.

The storage for data does not normally start at arbitrary byte addresses in memory. Aligning data in memory to be in multiples of word size helps the read performance. For example, consider the following stack allocations:

```rust
let a = 0u8; // 1-byte.
let b = true; // 1-byte.
let bigvalue = 0u64; // 8-bytes.
```

Had you not learnt anything about data alignment, you might assume that these values would occupy a continuous span of 10-bytes in memory. This is not the case.

To continue with our journey, we're going to print the memory addresses of our data, but to do so, we need to cast our values to raw pointers (either `*const` or `*mut` in Rust):

```rust
let a = 0u8; // 1-byte.
let b = true; // 1-byte.
let bigvalue = 0u64; // 8-bytes.

println!("{}, {}, {}", &a as *const u8, &b as *const bool, &bigvalue as *const u64);
```

This prints the following on my 64-bit machine:

```
0x4dff417, 0x4dff416, 0x4dff408
```

Let me visualize these results manually:

```
0x4dff417 //     a        (u8)   1-byte
0x4dff416 // -1  b        (bool) 1-byte
0x4dff408 // -14 bigvalue (u64)  8-bytes
```

The way stack allocations work depends on the ABI. Most stack allocations *grow downwards*, which is the case here. Therefore, the `bigvalue` we allocated has the lowest memory address.

The difference between our `a` and `b` addresses is -1. This means that these two values, in fact, are consecutively located in memory. However, the difference between `b` and `bigvalue` addresses is a whopping -14! Since a `u64` takes 8-bytes, there is 6-bytes of extra space between the two.

This all becomes clearer once we model this visually. Note: this represents a 64-bit machine with a word size of 8-bytes:

```
*--------*--------*
|ab000000|bigvalue*
*--------*--------*
```

Each box here represents a word, i.e. 8-bytes on a 64-bit machine. The first two values fit well within the first box, but our `bigvalue` is located under the second box/word. Zeroes represent arbitrary bytes used as padding to achieve this alignment.

And without padding, our situation would look like this:

```
*--------*--------*
|abbigval|ue      *
*--------*--------*
```
And in this case, `bigvalue` would have a -8 offset relatively to `b` (instead of -14), which means that accessing our `bigvalue` requires CPU to read 2 words instead of 1.

Intermediate cases with data alignment such as this are possible:

```
*--------*--------*
|00a00b00|bigvalue*
*--------*--------*
```

Because this would still retain equal read performance.

If you'd like to use less memory, you can always swap the values in code:

```rust
let bigvalue = 0u64; // 8-bytes.
let a = 0u8; // 1-byte.
let b = true; // 1-byte.
```

Now we end up with this memory layout:

```
*--------*--------*
|bigvalue|ab      *
*--------*--------*
```

And we're using 6-bytes less memory.

For certain types of applications, it may be necessary to adjust the way we allocate data on memory to avoid superfluous padding and thus unnecessary use of memory.

However, adjusting a few scalar values in your Rust programs is not probably going to yield any significant memory savings, but things get more interesting when we apply these ideas to data structures.

## Structure padding

Struct sizes are power of 2.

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