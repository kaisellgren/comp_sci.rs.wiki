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
And in this case, `bigvalue` would have a -8 offset relatively to `b` (instead of -14), which means that accessing our `bigvalue` would require the CPU to read 2 words instead of 1.

Intermediate cases with data alignment such as this are possible:

```
*--------*--------*
|00a00b00|bigvalue*
*--------*--------*
```

Because this would still retain equal read performance in terms of having to fetch only one word of data.

However, on many CPU architectures, it is less efficient (or even impossible) to load a `u16` from an odd memory address, or a `u32` from an address that isn't a multiple of 4, and so on. In fact, we can take a look at how the following is represented in memory:

```rust
let a = 0u8; // 1-byte.
let b = 0u16; // 2-bytes.
let c = 0u32; // 4-bytes.
```

The memory addresses for me were:

```
0x53ffb2e (88079150)
0x53ffb2c (88079148)
0x53ffb2a (88079146)

*--------*
|a0bbcccc|
*--------*
```

As you can see, the `b` value with an alignment of 2 had some 1-byte padding in front of it. `c` has an alignment of 4 and it so happened to perfectly fall in position 4 (divisible by its alignment).

## Structure padding

The alignment for structures requires more attention. So far we know how alignments work for scalar values, but the alignment for a struct, is the alignment of its widest scalar member. The reason for this is to ensure all the members are aligned for fast access by use of trailing padding.

Consider the following struct:

```rust
struct NotSoSimple {
    a: u16, // 2-bytes.
    b: u32, // 4-bytes.
    c: u32, // 4-bytes.
}
```

The alignment of this struct is 4, because `b` and `c` have the widest alignment, of 4. Without them, the alignment would be 2.

Take a guess how much is the size of this struct?

It is not 10-bytes. It's 16-bytes. Why is this? Earlier I mentioned something about trailing padding on structs. Structs receive padding at the end based on its alignment. Our struct here has the alignment of 8, therefore the memory layout will look like this:

```
*--------*--------*
|aabbbb00|cccc0000|
*--------*--------*
```

So what happens in reality is that not only do we get 2-bytes worth padding between `b` and `c`, but we also receive a whopping 4-bytes of padding at the end of the struct.

The purpose of this trailing padding of structs is that if you have an array of structs, we are guaranteed each of these structs are aligned in memory. A struct that is aligned is one with all its fields aligned.

## Optimizing memory usage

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

And we're using 6-bytes less memory without sacrificing read performance.

For certain types of applications, it may be necessary to adjust the way we allocate data on memory to avoid superfluous padding and thus unnecessary use of memory.

However, adjusting a few scalar values in your Rust programs is not probably going to yield any significant memory savings, but things get more interesting when we apply these ideas to data structures.

## Rust functionality

Rust provides functionality for dealing with data alignment. The most common functions are [align_of](http://doc.rust-lang.org/std/mem/fn.align_of.html) and [min_align_of](http://doc.rust-lang.org/std/mem/fn.min_align_of.html).

Here's an example:
