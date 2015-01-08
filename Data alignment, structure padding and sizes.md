# Data alignment, structure padding and sizes

## Alignment

Data alignment refers to the act of aligning data on memory to be easier to fetch by the CPU.

A modern CPU fetches data from memory in multiples of *word* sized chunks. The word size is dependent on the platform. For a 64-bit platform, it would be 8-bytes, meaning that the CPU would fetch data in multiples of 8.

The storage for data does not normally start at arbitrary byte addresses in memory. Aligning data in memory to be in multiples of word size helps the read performance. For example, consider the following stack allocations:

```rust
let a = 0u8; // 1-byte.
let b = true; // 1-byte.
let bigvalue = 0u64; // 8-bytes.
```

If you don't know anything about data alignment, you might assume that these values would occupy a continuous span of 10-bytes in memory. This is not the case.

To continue with our journey, we're going to use the following function to print the memory addresses of our data:

```rust
fn address_of<T>(ptr: &T) -> uint {
    unsafe {
        mem::transmute(ptr)
    }
}
```

It will simply transmute (treat the given value as something else, unsafely) the given pointer to its value (address).

Now back to our example:

```rust
let a = 0u8; // 1-byte.
let b = true; // 1-byte.
let bigvalue = 0u64; // 8-bytes.

// :x modified makes it print in hex.
println!("{:x}, {:x}, {:x}", address_of(&a), address_of(&b), address_of(&bigvalue));
```

This prints the following on my 64-bit machine:

```
4dff417, 4dff416, 4dff408
```

Let me visualize these results manually:

```
0x4dff417 //     a        (u8)   1-byte
0x4dff416 // -1  b        (bool) 1-byte
0x4dff408 // -14 bigvalue (u64)  8-bytes
```

The way stack allocations work depends on the ABI (Application Binary Interface). Most stack allocations *grow downwards*, which is the case here. Therefore, the `bigvalue` we allocated has the lowest memory address.

The difference between our `a` and `b` addresses is -1. This means that these two values, in fact, are consecutively located in memory. However, the difference between `b` and `bigvalue` addresses is a whopping -14! Since a `u64` takes 8-bytes, there is 6-bytes of extra space between the two.

This all becomes clearer once we model this visually. Note: this represents a 64-bit machine with a word size of 8-bytes:

```
*--------*--------*
|ab000000|bigvalue*
*--------*--------*
```
*Note: I'm representing these boxes from left-to-right for clarity, even though stack allocations grow downwards.*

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

This would still maintain equal read performance in terms of having to fetch only one word of data.

However, on many CPU architectures, it is less efficient (or even impossible) to load a `u16` from an odd memory address, or a `u32` from an address that isn't a multiple of 4, and so on. In fact, we can take a look at how the following is represented in memory:

```rust
let a = 0u8; // 1-byte.
let b = 0u16; // 2-bytes.
let c = 0u32; // 4-bytes.
```

The memory addresses for me were:

```
0x465fb27 (73792295)
0x465fb24 (73792292)
0x465fb20 (73792288)

*--------*
|a0bbcccc|
*--------*
```

As you can see, the `b` value with an alignment of 2 had some 1-byte padding in front of it. `c` has an alignment of 4 and it so happened to perfectly fall in position 73792288, which is divisible by its alignment — 73792288 % 4 == 0.

Rust provides a way to get the alignment of a struct or any type with its [min_align_of()](http://doc.rust-lang.org/std/mem/fn.min_align_of.html).

## Structure padding

The alignment for structures requires more attention. So far we know how alignments work for scalar values, but the alignment for a struct, is the alignment of its widest scalar member. The reason for this is to ensure all the members are aligned for fast access by use of trailing padding.

Consider the following struct:

```rust
struct Foo {
    a: u32, // 4-bytes.
    b: u32, // 4-bytes.
    c: u16, // 2-bytes.
}
```

The alignment of this struct is 4, because `a` and `b` have the widest alignment, of 4. Without them, the alignment would be 2 due to `c`.

Take a guess how much is the size of this struct?

It is not 10-bytes. It's 12-bytes. Why is this? Earlier I mentioned something about trailing padding on structs. Structs receive padding at the end based on its alignment. Our struct here has the alignment of 4, therefore the memory layout will look like this:

```
*--------*--------*
|aaaabbbb|cc00    |
*--------*--------*
```

So what happens in reality is that our `a` and `b` values align perfectly and so does `c`, but we also receive 2-bytes of padding at the end of the struct. This comes from the fact that our struct had an alignment of 4, so we had to add trailing padding due to `c` being too small.

The purpose of this trailing padding is that if you have an array of structs, we are guaranteed each of these structs are aligned in memory. A struct that is aligned is one with all its fields aligned, and this will indeed hold true if we had two of these structs in an array:

```
*--------*--------*--------*--------*
|aaaabbbb|cc00aaaa|bbbbcc00|        |
*--------*--------*--------*--------*
```

Rust provides a way to get the size of a struct (or any type for that matter) with its [size_of()](http://doc.rust-lang.org/std/mem/fn.size_of.html).

## Optimizing memory usage

There are ways you can fine-tune your program in terms of memory use. In C (and increasingly in Rust) programs, people may shuffle the order of struct fields to optimize memory use. Consider the following struct:

```rust
struct Foo {
    a: u8; // 1-byte.
    b: u64; // 8-bytes.
    c: u16; // 2-bytes.
}
```

We end up with this memory layout:

```
*--------*--------*--------*
|a0000000|bbbbbbbb|cc000000|
*--------*--------*--------*
```

Taking total of 24-bytes of memory. If we shift `b` field to be the first:

```rust
struct Foo {
    b: u64; // 8-bytes.
    a: u8; // 1-byte.
    c: u16; // 2-bytes.
}
```

We end up with this memory layout:

```
*--------*--------*
|bbbbbbbb|a0cc0000|
*--------*--------*
```

Which is taking 16-bytes of memory. That's a 33% drop in memory use! Consider a million of these structs in an array, it will make the difference between a night and a day.

For certain types of applications such as operating systems or memory-constrained embedded systems, it may be critical to adjust the way we allocate data on memory.

Something you might ask is that why do compilers not reorder our struct fields for us? In case of C, the language was originally designed for writing operating systems and other code close to the metal. An automatic reorder would interfere with a systems programmer's ability to lay out structs to match the byte and bit-level layouts of memory-mapped device control blocks.

In case of Rust, the reason is probably, because it's a safer choice to not reorder them -- or at least, because the language is still in its infancy and it has not been considered a priority. Things might change with Rust, however.

## Packing data

While reordering your struct can help minimizing the memory footprint, there are other techniques you might want to use as well.

### Bitflags

Let's say you want to have a few boolean fields. Each of these consume one byte of memory and therefore it may be a better idea to encode those booleans as bitflags.

Rust has a special macro called [bitflags!](http://doc.rust-lang.org/std/macro.bitflags!.html), which generates a struct that holds a set of C-style bitmask flags (`struct foo { int bitfield:1, int another: 31 }`).

Here's an example:

```rust
bitflags! {
    flags MyFlags: u8 {
        const FLAG_A = 0b00000001,
        const FLAG_B = 0b00000010,
        const FLAG_C = 0b00000100,
        const FLAG_ABC = FLAG_A.bits | FLAG_B.bits | FLAG_C.bits,
    }
}
```

The size of this `MyFlags` struct equals to 1, and gives you the opportunity to encode several booleans (or other data) more efficiently.

The STL `std::vector<bool>` is actually encoded in bits rather than bytes. Rust learnt from this mistake and did not follow it, but instead provided the `Bitv` and `BitvSet` types. You should prefer `Bitv` instead of bitflags where possible.

### pack()

In most C compilers, you can define a pragma that alters how a struct is packed/aligned. For example, a `#pragma pack(2)` would force any struct member with an alignment greater than 2, to become 2.

For example:

```c
#include <stddef.h>
#include <stdio.h>

struct S {
   int i; // 4-bytes.
   short j; // 2-bytes.
   double k; // 8-bytes.
};

#pragma pack(2)
struct T {
   int i;
   short j;
   double k;
};

int main() {
   printf("%d ", offsetof(S, i));
   printf("%d ", offsetof(S, j));
   printf("%d\n", offsetof(S, k));

   printf("%d ", offsetof(T, i));
   printf("%d ", offsetof(T, j));
   printf("%d\n", offsetof(T, k));
}
```

Would output:

```
0 4 8
0 4 6
```

Because it forces the alignment for double to be 2 instead of the usual 8. This means that the struct will be packed more tightly, but you will give up read performance.

Rust only supports a simple flag without parameters at this point:

```rust
struct Simple {
    a: u32, // 4-bytes.
    b: u16, // 2-bytes.
    c: u32, // 4-bytes.
}

#[repr(packed)]
struct Simple2 {
    a: u32, // 4-bytes.
    b: u16, // 2-bytes.
    c: u32, // 4-bytes.
}
```

The memory layouts look like this:

```
*--------*--------*
|aaaabb00|cccc    |
*--------*--------*

*--------*--------*
|aaaabbcc|cc      |
*--------*--------*
```

This is because Rust is forcing the alignment to be 1 (i.e. no alignment), as if you specified `pack(1)` in C.

## CPU caches

### Cache locality

To achieve *cache locality*, you need to ensure your data accesses fit within a *cache line* — a block of memory used to transfer data between the memory and the CPU cache. When a CPU has cached a block of data from memory, it will keep track of its memory location and this record is called a *tag*.

Cache lines usually come in sizes of 32-, 64-, and 128-bytes starting at some aligned address. To improve cache locality, What you want to do is to ensure the related and co-accessed struct fields are grouped together. For example, if you need to frequently access two struct fields, each of them separated far away from each other (let's say by 100-bytes), you wouldn't be well aligned for cache hits.

While reordering struct fields may help in terms of memory use, beware of your data access patterns and do not accidentally trade cache hits for less memory, unless that is what you actually want.

### Cache line bouncing

Another thing to be aware of is *cache line bouncing* in multi-threaded environments. If you are parallely writing to a struct, you should make sure your writes go to different cache lines. This helps minimizing expensive bus traffic.

Let's consider this example:

```rust
struct Foo {
    a: u32,
    b: u32,
}
```

Let's assume for a second that we have two threads A and B. Let's say that A only uses the `a` field, and B only uses the `b` field. This leads to poor performance if both threads write to their respective memory locations, because this forces the cache line to always be in the exclusive state of the MESI protocol in the L1 data cache of each CPU core (*cache coherency*).

You can fix this performance issue by adding enough padding between the struct fields. You need enough padding to ensure both fields fall within their own cache lines (which usually is 64-bytes). Rust provides no way to retrieve the size of the cache lines in the system.

When trying to reduce cache line bouncing, and improving memory usage while increasing cache locality, it can prove to be very hard. In fact, in most cases it's all about experimenting and finding the right balance.