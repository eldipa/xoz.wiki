# RFC: Specification of Segment, Extent and Block Size

 - **Author:** Martin Di Paola
 - **Status:** Draft
 - **Version:** 3

### Summary of changes

Changed in version 3:

 - the array of extents is named a $\color{brown}{\textsf{segment}}$
 - bit $\color{teal}{\textsf{more}}$ removed: the count of extents in the segment must be
   found somewhere else (not specified in this RFC)
 - bit $\color{teal}{\textsf{near}}$ added: if 0, the $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ is built as in version 2; if 1,
   the $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ is built as an offset with respect the previous extent in the
   segment.
 - $\color{teal}{\textsf{lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ and $\color{teal}{\textsf{hi}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ swapped places
 - point to block 0 is reserved.
 - removed $\color{brown}{\textsf{unallocated extents}}$

Changed in version 2:

 - reduced the maximum size of inline data from 512 bytes to 64 bytes.
 - the inline data no longer must be a multiple
of 2 and this saves 1 byte of metadata when the data size is an
odd number.

# Abstract

The $\color{teal}{\textsf{.xoz}}$ file is divided in blocks of a fixed size. In these blocks
the data of $\color{brown}{\textsf{strokes}}$, $\color{brown}{\textsf{images}}$ and other $\color{brown}{\textsf{objects}}$ is stored.

An $\color{brown}{\textsf{extent}}$ is a sequence of contiguous blocks belonging to the same object.

A $\color{brown}{\textsf{segment}}$ is a sequence of $\color{brown}{\textsf{extents}}$ belonging to the same object.

An $\color{brown}{\textsf{object descriptor}}$ then points to one or more blocks which may
or may not be contiguous indexed by one or more $\color{brown}{\textsf{extents}}$.

This RFC specifies the $\color{teal}{\textsf{struct extent}\textunderscore \textsf{t}}$, how blocks are
indexed by an $\color{brown}{\textsf{extent}}$, how they assemble a $\color{brown}{\textsf{segment}}$
and the possible sizes that the blocks and $\color{brown}{\textsf{extent}}$
should/may have.

# Extents

An $\color{brown}{\textsf{extent}}$ defines a contiguous range of blocks:

```cpp
struct extent_t {
    uint16_t {
        uint suballoc   : 1;    // mask 0x8000
        uint smallcnt   : 4:    // mask 0x7800
        uint near       : 1;    // mask 0x0400
        uint lo_blk_nr  : 10;   // mask 0x03ff
    };

    /* present if:
        - not (suballoc == 1 && inline == 1)
        - and near == 0
    */
    uint16_t {
        uint hi_blk_nr  : 16;   // mask 0xffff
    }

    /* present if smallcnt == 0 */
    uint16_t blk_cnt;
};
```

$\color{teal}{\textsf{suballoc}}$ and $\color{teal}{\textsf{smallcnt}}$ control how the rest of the fields
may be interpreted:

 - $\color{teal}{\textsf{suballoc = 0}}$ and $\color{teal}{\textsf{smallcnt = 0}}$: $\color{teal}{\textsf{uint16}\textunderscore \textsf{t blk}\textunderscore \textsf{cnt}}$ **is** present;
the $\color{brown}{\textsf{extent}}$ has $\color{teal}{\textsf{blk}\textunderscore \textsf{cnt}}$ blocks and $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ is the number of the first.
The structure's size is 6 bytes.

 - $\color{teal}{\textsf{suballoc = 0}}$ and $\color{teal}{\textsf{smallcnt > 0}}$: $\color{teal}{\textsf{uint16}\textunderscore \textsf{t blk}\textunderscore \textsf{cnt}}$ is **not** present;
the $\color{brown}{\textsf{extent}}$ has $\color{teal}{\textsf{smallcnt}}$ blocks and $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ is the number of the first.
The structure's size is 4 bytes.

 - $\color{teal}{\textsf{suballoc = 1}}$ and $\color{teal}{\textsf{smallcnt = 0}}$: $\color{teal}{\textsf{uint16}\textunderscore \textsf{t blk}\textunderscore \textsf{cnt}}$ **is** present;
the $\color{brown}{\textsf{extent}}$ has 1 block only pointed by $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$. This block is
subdivided into 16 sub-blocks: $\color{teal}{\textsf{blk}\textunderscore \textsf{cnt}}$ acts as a $\color{brown}{\textsf{bitmap}}$ that
indicates which sub-blocks are allocated.
The structure's size is 6 bytes.

The case with $\color{teal}{\textsf{suballoc = 1}}$ and $\color{teal}{\textsf{smallcnt > 0}}$ is special:
it turns the $\color{teal}{\textsf{struct extent}\textunderscore \textsf{t}}$ into an $\color{brown}{\textsf{inline data buffer}}$
and the extent does **not** point to any block.

In all of other cases, the extent points either to a single block
or to the first block of the extent.

$\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ is this 26 bits block pointer constructed from $\color{teal}{\textsf{lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$
and, if $\color{teal}{\textsf{near = 0}}$, from $\color{teal}{\textsf{hi}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ as explained below.

## Block number

If $\color{teal}{\textsf{near = 0}}$, the $\color{teal}{\textsf{hi}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ **is** present and the $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ is formed
by $\color{teal}{\textsf{lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ (10 LSB) and $\color{teal}{\textsf{hi}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ (16 MSB), both as
unsigned numbers.

If $\color{teal}{\textsf{near = 1}}$, the $\color{teal}{\textsf{hi}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ is **not** present and $\color{teal}{\textsf{lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$
is interpreted as $\color{brown}{\textsf{2-complement signed offset}}$ respect the previous extent
in the $\color{brown}{\textsf{segment}}$.

Let $\color{teal}{\textsf{prev}}$ and $\color{teal}{\textsf{cur}}$ be the previous and current extents
and let $\color{teal}{\textsf{len}}$ be the length
in blocks of the given extent (implicit 1 if the extent is
suballoc'd).

Then $\color{teal}{\textsf{cur.blk}\textunderscore \textsf{nr}}$ is defined as:

 - if $\color{teal}{\textsf{cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr > 0}}$ (strictly positive), the $\color{teal}{\textsf{cur.blk}\textunderscore \textsf{nr}}$ is
   $\color{teal}{\textsf{prev.blk}\textunderscore \textsf{nr + prev.len + cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr - 1}}$

   In other words, $\color{teal}{\textsf{cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ counts $\color{brown}{\textsf{forward}}$ how many blocks
   $\color{brown}{\textsf{after the end}}$ of the previous $\color{teal}{\textsf{prev}}$ extent (minus 1)
   the current $\color{teal}{\textsf{cur}}$ extent $\color{brown}{\textsf{begins}}$ (and $\color{teal}{\textsf{cur.len}}$ blocks follows).

   $\color{teal}{\textsf{cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr = 1}}$ means the current extent immediately follows
   the previous.

 - if $\color{teal}{\textsf{cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr < 0}}$ (strictly negative), the $\color{teal}{\textsf{cur.blk}\textunderscore \textsf{nr}}$ is
   $\color{teal}{\textsf{prev.blk}\textunderscore \textsf{nr + cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr - cur.len + 1}}$

   In other words, $\color{teal}{\textsf{cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ counts $\color{brown}{\textsf{backward}}$ how many blocks
   $\color{brown}{\textsf{from the begin}}$ of the previous $\color{teal}{\textsf{prev}}$ extent the current $\color{teal}{\textsf{cur}}$
   extents $\color{brown}{\textsf{ends}}$ (and $\color{teal}{\textsf{cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr - cur.len}}$ marks the begin).

   $\color{teal}{\textsf{cur.lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr = -1}}$ means the current extent immediately precedes
   the previous.

In either case computing $\color{teal}{\textsf{cur.blk}\textunderscore \textsf{nr}}$ must not wraparound, neither overflow
nor underflow. If such happen it should be considered a corruption or
a bad state.

If the current extent is the first in the segment, $\color{teal}{\textsf{prev.blk}\textunderscore \textsf{nr}}$ and
$\color{teal}{\textsf{prev.len}}$ should be assumed to be zero.

The $\color{teal}{\textsf{blk}\textunderscore \textsf{nr = 0}}$ is **not** valid block numbers and it is reserved.
In other words, no extent can point to the block 0.

### Rationale - $\color{teal}{\textsf{near}}$ bit

With 26 bits long, $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ requires at least 4 bytes.

But most of the extents are close each other to improve locality so it
is expected to find extents with very similar $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$.

Encoding a $\color{brown}{\textsf{relative}}$ $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ for extents that are $\color{brown}{\textsf{near}}$ each other
should require less bits.

Taking into a count the direction (forward / backward), the 10 bits
$\color{brown}{\textsf{signed}}$ number $\color{teal}{\textsf{lo}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ allows to encode $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ within
the range of +/- 2^9 = 512 blocks using only 2 bytes.

The expected most common case is of an object which data size is
larger than a block size and not multiple of it.

In this scenario 2 extents (at least) will be allocated: the first to
store an integer number of blocks, the second to point to a single block
for suballocation.

Without the $\color{teal}{\textsf{near}}$ bit, the second extent would require 6 bytes. But if
the block for suballocation is near, with $\color{teal}{\textsf{near = 1}}$ it would require 4
bytes.


# Extent as Inline Data

The combination $\color{teal}{\textsf{suballoc = 1}}$ and $\color{teal}{\textsf{smallcnt > 0}}$ turns
the $\color{brown}{\textsf{extent}}$ into a plain array of 2-bytes words
for $\color{brown}{\textsf{inline data}}$.

This applies **only** to the **last** $\color{teal}{\textsf{struct extent}\textunderscore \textsf{t}}$ of the
$\color{brown}{\textsf{segment}}$.

The $\color{teal}{\textsf{struct extent}\textunderscore \textsf{t}}$ can then be seen as:

```cpp
struct extent_t /* inline data mode */ {
    uint16_t {
        uint suballoc   : 1;    // mask 0x8000 (MUST BE SET TO 1)
        uint inline     : 1;    // mask 0x4000 (MUST BE SET TO 1)
        uint size       : 6;    // mask 0x3f00
        uint end        : 8;    // mask 0x00ff
    };

    uint8_t raw[/* size or size - 1 */];
};
```

The bits $\color{teal}{\textsf{suballoc}}$ and $\color{teal}{\textsf{inline}}$ **must** be set to 1 ($\color{teal}{\textsf{inline}}$ set to 1
ensures that $\color{teal}{\textsf{smallcnt > 0}}$).

$\color{teal}{\textsf{size}}$ is the count of bytes of user data inline'd which may be zero.

If $\color{teal}{\textsf{size}}$ is an even number (including zero), $\color{teal}{\textsf{raw}}$ has $\color{teal}{\textsf{size}}$ bytes;
of $\color{teal}{\textsf{size}}$ is an odd number, $\color{teal}{\textsf{raw}}$ has $\color{teal}{\textsf{size - 1}}$ bytes.

In both cases, the byte $\color{teal}{\textsf{end}}$ contains the $\color{brown}{\textsf{last byte}}$
of the user data and $\color{teal}{\textsf{raw}}$ the rest (with $\color{teal}{\textsf{raw[0]}}$ being the first byte
of the user data).

If $\color{teal}{\textsf{size}}$ is zero, $\color{teal}{\textsf{raw}}$ is empty (zero bytes length) and
the value of $\color{teal}{\textsf{last}}$ is zero.

These rules guarantees that the size of $\color{teal}{\textsf{struct extent}\textunderscore \textsf{t}}$ is
always a multiple of 2:

 - $\color{teal}{\textsf{2 + size}}$ bytes if $\color{teal}{\textsf{size}}$ is even
 - $\color{teal}{\textsf{2 + size - 1}}$ bytes if $\color{teal}{\textsf{size}}$ is odd

Note that the maximum $\color{brown}{\textsf{inline data}}$ size may be capped by the maximum
size of the $\color{brown}{\textsf{object descriptor}}$ that has this $\color{brown}{\textsf{extent}}$ (if applies).

### Rationale - Inline Data

Small $\color{brown}{\textsf{strokes}}$ and $\color{brown}{\textsf{texts}}$ require little space and even
a single full block is too much.

Allowing to store the data within the $\color{brown}{\textsf{object descriptor}}$
should reduce the internal fragmentation.

Because $\color{brown}{\textsf{descriptors}}$ mostly live in $\color{brown}{\textsf{streams}}$ and these
are mostly append-only, it is not expected to be copying/moving
the descriptors frequently so storing a lot of data should
not introduce a significant performance problem.

The maximum size of the $\color{brown}{\textsf{inline data}}$ is 64 bytes but it is expected
to keep much less and larger data should be stored in
a fully dedicated $\color{brown}{\textsf{data block}}$ to keep the $\color{brown}{\textsf{object descriptor}}$
small.

<!--![stream_ext_frag](https://github.com/eldipa/xoz/assets/2665522/e3601aa5-6011-4bba-bfc1-b58adef18541)-->

# Invariants of the $\color{teal}{\textsf{struct extent}\textunderscore \textsf{t}}$

The $\color{teal}{\textsf{struct extent}\textunderscore \textsf{t}}$ has some invariants:

 - it has always a size multiple of 2:
    - if it is not $\color{brown}{\textsf{inline data}}$ then its size can be 2, 4 or 6 bytes
    - otherwise its size is 2, 4 or any multiple of 2.
 - the first 2 bytes ($\color{teal}{\textsf{uint16}\textunderscore \textsf{t}}$) are always enough to decode the rest
   of the structure.
 - $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ are 26 bits long.

# Sub-Block Allocation

A block may be marked as for sub-allocation: it is split into 16
parts (or sub-blocks) that can be allocated for different $\color{brown}{\textsf{objects}}$.

An $\color{teal}{\textsf{struct extent}\textunderscore \textsf{t}}$ may have $\color{teal}{\textsf{suballoc = 1}}$ and $\color{teal}{\textsf{smallcnt = 0}}$
to indicate that its $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ points to a block for sub-allocation.

The $\color{teal}{\textsf{uint16}\textunderscore \textsf{t blk}\textunderscore \textsf{cnt}}$ acts as a $\color{brown}{\textsf{bitmap}}$ that
indicates which sub-blocks are allocated for the $\color{brown}{\textsf{extent}}$.

### Rationale - Sub-Block Allocation

The $\color{brown}{\textsf{objects}}$ are not expected to have a size multiple of
the block size so the last allocated block will certainly
have unused space ( $\color{brown}{\textsf{internal fragmentation}}$ ).

There will be $\color{brown}{\textsf{half block size}}$ per object on average.

Using small block sizes (~256 bytes) reduce the
$\color{brown}{\textsf{internal fragmentation}}$ but require larger
extents to index large data like $\color{brown}{\textsf{images}}$ and $\color{brown}{\textsf{fonts}}$ (~1mb).

To keep using large block sizes (~1kb), the last part
of the data should be stored **not** in a
$\color{brown}{\textsf{fully dedicated block}}$ but instead in a **shared** one.

Hence the idea of divide a block into 16 sub-blocks
that can be allocated independently.

![subblk_share](https://github.com/eldipa/xoz/assets/2665522/a149d909-b5e7-422f-b50d-2f6dade66a7c)

The internal fragmentation will $\color{brown}{\textsf{half of sub-block size}}$
per object on average.

The shared/divided block may still have more unused space
in the form of unallocated sub-blocks ( $\color{brown}{\textsf{external fragmentation}}$ )

![subblk_frag](https://github.com/eldipa/xoz/assets/2665522/74c2b137-b5a9-4cf9-a590-fcb9d7292688)

With more objects stored in a $\color{teal}{\textsf{.xoz}}$,
the author expects the $\color{brown}{\textsf{external fragmentation}}$
due $\color{brown}{\textsf{sub-block allocation}}$ is much lesser
that the $\color{brown}{\textsf{internal fragmentation}}$ when only full blocks
are used.

But the trade off between $\color{brown}{\textsf{internal}}$ and $\color{brown}{\textsf{external fragmentation}}$
exists.

# Segment

A $\color{brown}{\textsf{segment}}$ is an ordered sequence of $\color{brown}{\textsf{extents}}$ belonging to the same
object.

```cpp
struct segment_t {
    struct extent_t exts[/* specified somewhere else */];
}
```

The count of $\color{brown}{\textsf{extents}}$ is specified somewhere else and it can be zero
( $\color{brown}{\textsf{empty segment}}$ ).

If for some reason the $\color{brown}{\textsf{segment}}$ cannot be empty but
there is not block allocated, then the $\color{brown}{\textsf{segment}}$ should
have a single $\color{brown}{\textsf{inline data}}$ with $\color{teal}{\textsf{size}}$ and $\color{teal}{\textsf{end}}$ set
to 0.

This effectively makes the $\color{brown}{\textsf{segment}}$ "no" empty.

If the length of the $\color{brown}{\textsf{segment}}$ cannot be specified somewhere else,
an $\color{brown}{\textsf{inline data}}$ with $\color{teal}{\textsf{size}}$ and $\color{teal}{\textsf{end}}$ set to 0 can be used
as end-of-segment marker as an inline is always the last element
of a $\color{brown}{\textsf{segment}}$.

# Proposed block size and inline data limit

The author proposes a $\color{brown}{\textsf{block size}}$ of 512 or 1024 bytes with
$\color{brown}{\textsf{sub-block allocation}}$ enabled.

With 512 bytes blocks:

 - an single $\color{brown}{\textsf{extent}}$ can then describe $\color{brown}{\textsf{objects}}$ of size 8KB
   (using $\color{teal}{\textsf{smallcnt}}$ - 4 bits) and 32MB (using $\color{teal}{\textsf{blk}\textunderscore \textsf{cnt}}$ - 16 bits).
 - a single $\color{brown}{\textsf{sub-block}}$ (1/16 th of a block) can store up to 32 bytes.
 - the $\color{teal}{\textsf{.xoz}}$ has a theoretical limit of 2^26 = 64M blocks, $\color{brown}{\textsf{32GB in total}}$.

With 1024 bytes blocks:

 - an single $\color{brown}{\textsf{extent}}$ can then describe $\color{brown}{\textsf{objects}}$ of size 16KB
   (using $\color{teal}{\textsf{smallcnt}}$ - 4 bits) and 64MB (using $\color{teal}{\textsf{blk}\textunderscore \textsf{cnt}}$ - 16 bits).
 - a single $\color{brown}{\textsf{sub-block}}$ (1/16 th of a block) can store up to 64 bytes.
 - the $\color{teal}{\textsf{.xoz}}$ has a theoretical limit of 2^26 = 64M blocks, $\color{brown}{\textsf{64GB in total}}$.

It is expected that most of the objects' data can be stored in two
$\color{brown}{\textsf{extents}}$: one for storing a integer number of blocks, the other storing
the fractional part in an extent for suballocation.

The (soft) limit for the $\color{brown}{\textsf{inline data}}$ is between 32 and 64 bytes.
Probably a limit larger than the 1/16 th of a block is not worth.
The author does not have a strong opinion on this.

The author proposes these numbers ( $\color{brown}{\textsf{block size}}$ and
$\color{brown}{\textsf{inline data limit}}$ ) based on some simulation and statistics obtained
from real $\color{teal}{\textsf{.xopp}}$ files.

The simulation shows that the overhead ( $\color{brown}{\textsf{descriptors}}$ ), unused space
( $\color{brown}{\textsf{internal}}$ and $\color{brown}{\textsf{external fragmentation}}$ ) is between 10% and 15%
and objects inlined are between 1% and 5%.

Note: The simulation was made for the version 1 of this RFC where the limit
size of the $\color{brown}{\textsf{inline data}}$ was 512 bytes. Version 2 reduced this to 64
bytes.

![file_overhead_tradeoffs](https://github.com/eldipa/xoz/assets/2665522/fb8695df-523f-4d64-ae03-cfecf87b79f4)

The figure shows on the x-axis the ratio between the estimated $\color{teal}{\textsf{.xoz}}$ file
and the raw-uncompressed user data (extracted from a $\color{teal}{\textsf{.xopp}}$ file).

Values closer to 1 means zero overhead.

The figure does **not** compare $\color{teal}{\textsf{.xoz}}$ with $\color{teal}{\textsf{.xopp}}$ files.

Different block sizes ($\color{teal}{\textsf{blk}\textunderscore \textsf{sz}}$) and
different inline data limit (with 0 meaning that no-inline was made)
($\color{teal}{\textsf{max}\textunderscore \textsf{inline}\textunderscore \textsf{allowed}}$) where tried.

In all the cases, the sub-block allocation was enabled.

![obj_inlined](https://github.com/eldipa/xoz/assets/2665522/d4ef7bf4-a43b-48aa-b60a-7ade8de5b37a)

The figure shows on the x-axis the ratio between the inlined objects
and total count of objects.

For the simulation, objects smaller than the $\color{teal}{\textsf{max}\textunderscore \textsf{inline}\textunderscore \textsf{allowed}}$ were
fully inlined, while objects larger were not inlined.

The figure shows that only a small fraction of objects can be inlined
for $\color{brown}{\textsf{inline data limit}}$ of 32 and 64 bytes. Larger limits allow
more objects to be inlined but the first figure shows that this
generates more fragmentation and larger $\color{teal}{\textsf{.xoz}}$ files in general.
<!--
![blk_sz_frag](https://github.com/eldipa/xoz/assets/2665522/c419ec5a-8a8a-46ad-ae1b-6ec8913b331f)
-->

# Copyright/License

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.
