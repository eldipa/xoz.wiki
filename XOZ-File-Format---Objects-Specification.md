# XOZ File Format - Objects Specification

 - **Author:** Martin Di Paola
 - **Status:** Draft
 - **Version:** 1

### Summary of changes

None. No changes respect to the previous draft version. <code style="color : name_color">text</code>

# Abstract

A new binary format $\color{teal}{\textsf{.xoz}}$ is proposed to support Xournal++ specific
needs:

 - Random read access to data associated with a document's page
including strokes, images and other embedded files.
 - Random write access to update in-place the associated data with a
page.
 - More efficient data representation.
 - Embed arbitrary files, including but not limited to, PDF, images, audio
and fonts.

This RFC describes the $\color{brown}{\textsf{objects specification}}$ for the $\color{teal}{\textsf{.xoz}}$ file format,
which modifications to
Xournal++ source code are required to integrate it
and which may be delayed for a future version.

It describes the $\color{brown}{\textsf{what}}$ and the $\color{brown}{\textsf{why}}$ but it leaves out (most of) the $\color{brown}{\textsf{how}}$
and $\color{brown}{\textsf{when}}$.

# Motivation

Xournal++ has $\color{teal}{\textsf{.xopp}}$ as its unique
file format: a text-based XML file compressed with GZip.

The XML format does not support random access for reading nor modifications
in-place. Due its text-based nature, it require an explicit encoding to
store binary data making large files.

And compressing with GZip does not help:
While it reduces the file size, it trades space by CPU time.

Therefore Xournal++ requires to:

 - uncompress and read the entire file to load a single page.
 - compress and write the entire file even if only a single page is changed.

Users had reported in the past that $\color{teal}{\textsf{.xopp}}$ files were $\color{brown}{\textsf{"too large"}}$
or it takes $\color{brown}{\textsf{"too much time"}}$ to load them.

While read performance can be amortized in time (we don't expect a
typical user to open several files every minute), write performance is
more critical.

Xournal++ writes a backup file every 5 minutes or so for crash
recovery so even if the user does not modify the document, he/she will
pay the cost.

This translates to $\color{brown}{\textsf{disk degradation}}$ (specially for "cheap" SSDs found in
phones / tables) and $\color{brown}{\textsf{battery drain}}$.

On top of those limitations, there is interest in adding even more
data into a $\color{teal}{\textsf{.xopp}}$ like PDF and fonts, making Xournal++ files $\color{brown}{\textsf{"self-contained"}}$
but also larger due the impossibility to write binary.


# Overview

Xournal++ has the concept of $\color{brown}{\textsf{strokes}}$, $\color{brown}{\textsf{text}}$ and $\color{brown}{\textsf{images}}$. These are
specified by this RFC as $\color{brown}{\textsf{objects}}$.

$\color{brown}{\textsf{objects}}$ are grouped together in a ordered sequence called $\color{brown}{\textsf{stream}}$.

A $\color{brown}{\textsf{page}}$ does not exist as a single entity in $\color{teal}{\textsf{.xoz}}$. Instead, the
parts of a $\color{brown}{\textsf{page}}$ are represented in different places called $\color{brown}{\textsf{tiles}}$

A $\color{brown}{\textsf{tile}}$ has a $\color{brown}{\textsf{stream of objects}}$ associated with and represents
a part of a $\color{brown}{\textsf{page}}$.

Each $\color{brown}{\textsf{tile}}$ belongs to a single $\color{brown}{\textsf{layer}}$ and it has an unique location
inside.

The $\color{brown}{\textsf{tiles}}$ of a $\color{brown}{\textsf{layer}}$ are organized in
a 2 dimensional matrix or $\color{brown}{\textsf{mosaic}}$ such each $\color{brown}{\textsf{tile}}$ occupies a
single position but not necessary every location is full.

The $\color{brown}{\textsf{layer}}$ is defined then as $\color{brown}{\textsf{stream of tiles}}$.

The $\color{brown}{\textsf{stack of layers}}$ composes the whole $\color{brown}{\textsf{document}}$, the $\color{brown}{\textsf{stack of tiles}}$
for a particular location composes a single $\color{brown}{\textsf{page}}$ for the same
location.

$\color{teal}{\textsf{.xoz}}$ does not define a structure neither for a $\color{brown}{\textsf{page}}$ nor a
$\color{brown}{\textsf{stack of tiles}}$. These are convenient abstractions for the purpose of
documentation and enables a parallelism with the $\color{teal}{\textsf{.xopp}}$ concepts of
page and page's layer.


## Object Descriptors, Continuations and Data Blocks

Strokes, images, texts as well embedded files and others
are $\color{brown}{\textsf{objects}}$.

An $\color{brown}{\textsf{object}}$ has three parts:

 - a $\color{brown}{\textsf{object descriptor}}$
 - zero or more $\color{brown}{\textsf{continuations}}$
 - zero or more $\color{brown}{\textsf{data blocks}}$

The $\color{brown}{\textsf{object descriptor}}$ is the only required piece of information that
describes the object.

All the $\color{brown}{\textsf{object descriptors}}$ belongs to one and only one $\color{brown}{\textsf{stream}}$:
the $\color{brown}{\textsf{object}}$ is owned by that $\color{brown}{\textsf{stream}}$.

There are cases where a $\color{brown}{\textsf{descriptor}}$ is not enough:

 - more space is required
 - optional attributes are set
 - tags and attachments are linked

For these cases the $\color{brown}{\textsf{descriptor}}$ can be
continued or extended with a $\color{brown}{\textsf{continuation}}$.

$\color{brown}{\textsf{Continuations}}$ always live in the same $\color{brown}{\textsf{stream}}$
where its $\color{brown}{\textsf{object descriptor}}$ lives.

One exception: for performance reasons the $\color{brown}{\textsf{continuations of tiles}}$ live
inside the $\color{brown}{\textsf{stream of layers}}$, outside of the $\color{brown}{\textsf{stream}}$ where
the $\color{brown}{\textsf{tile descriptors}}$ live (out of band).

An $\color{brown}{\textsf{object}}$ may require much more space that its $\color{brown}{\textsf{descriptor}}$ or a
$\color{brown}{\textsf{continuation}}$ can offer: This is stored in $\color{brown}{\textsf{data blocks}}$.

### Rationale - Descriptors

The reason behind having separated the $\color{brown}{\textsf{descriptor}}$ from the $\color{brown}{\textsf{object}}$'s
main body is because we can store there attributes
that are likely to be changed in the $\color{brown}{\textsf{descriptor}}$ and leave the rest
outside.

To mention a few examples:

 - strokes' and texts' color
 - strokes', texts' and images' position (x and y)

A attribute modification can the be **in-place** inside the
$\color{brown}{\textsf{descriptor}}$.

Grouping all the related $\color{brown}{\textsf{descriptors}}$ in a single $\color{brown}{\textsf{stream}}$ (like all
the $\color{brown}{\textsf{objects}}$ of a $\color{brown}{\textsf{page}}$) makes possible to update several of them
**in-place** with only the $\color{brown}{\textsf{stream}}$ loaded in memory.

If these attributes where in the $\color{brown}{\textsf{objects}}$' $\color{brown}{\textsf{data blocks}}$, each
attribute modification would require an additional
lookup per $\color{brown}{\textsf{object}}$ changed (from the $\color{brown}{\textsf{descriptor}}$ to the $\color{brown}{\textsf{data block}}$).

### Rationale - Continuations

An $\color{brown}{\textsf{object}}$ may have optional attributes:

 - storing them in the $\color{brown}{\textsf{descriptor}}$ would require reserve space for
   these optional attributes for **all** the $\color{brown}{\textsf{objects}}$, not matter
   if they are used or not.
 - storing them in the $\color{brown}{\textsf{data blocks}}$ would require an additional
   lookup to read/write them.

A $\color{brown}{\textsf{continuation}}$ is an optional extension of the $\color{brown}{\textsf{object descriptor}}$:

 - only the $\color{brown}{\textsf{objects}}$ that really need these optional attributes
   will have a concrete $\color{brown}{\textsf{continuation}}$ allocated.
 - being in the same $\color{brown}{\textsf{stream}}$ that its $\color{brown}{\textsf{descriptor}}$, a $\color{brown}{\textsf{continuation}}$
   can be read/written/updated **in-place** and without an
   additional lookup.

A $\color{brown}{\textsf{continuation}}$ also enables to add more $\color{brown}{\textsf{data blocks}}$ to an $\color{brown}{\textsf{object}}$
($\color{teal}{\textsf{struct cont}\textunderscore \textsf{more}\textunderscore \textsf{extents}\textunderscore \textsf{t}}$) and attach or link $\color{brown}{\textsf{objects}}$
($\color{teal}{\textsf{struct cont}\textunderscore \textsf{audio}\textunderscore \textsf{attach}\textunderscore \textsf{t}}$).

Future $\color{teal}{\textsf{.xoz}}$ versions may expand $\color{brown}{\textsf{objects}}$ in different ways
without breaking their structure layout (maintaining compatibility,
in principle)

### Rationale - Out of Band Tile Continuations

All the $\color{brown}{\textsf{continuations}}$ leave in the same $\color{brown}{\textsf{stream}}$ where its
$\color{brown}{\textsf{descriptor}}$ leaves except for $\color{brown}{\textsf{tiles}}$.

Because the $\color{brown}{\textsf{tile descriptors}}$ has a fixed structure
($\color{teal}{\textsf{struct tile}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$) and a $\color{brown}{\textsf{stream of tiles}}$ is entirely made
of these structures, it is possible to optimize the access
using efficient simple indexes.

This RFC does not mandate the use of indexes but such may be required
as fast arbitrary-random $\color{brown}{\textsf{tile}}$ access is a critical
part to compose a specific $\color{brown}{\textsf{page}}$.

If $\color{brown}{\textsf{continuations}}$ (or other $\color{brown}{\textsf{objects}}$) would live there, indexing
may be more complex.

These $\color{brown}{\textsf{continuations}}$ then live in the $\color{brown}{\textsf{stream of layers}}$.

## Document, Layers and Tiles

$\color{brown}{\textsf{Layers}}$ define a 2-dimensional $\color{brown}{\textsf{mosaic}}$ where a $\color{brown}{\textsf{tile}}$ can be set and
hold $\color{brown}{\textsf{objects}}$.

A $\color{brown}{\textsf{document}}$ stacks one layer on top of each other: for a given
location, the stacked $\color{brown}{\textsf{tiles}}$ in that location compose a $\color{brown}{\textsf{page}}$.

Xournal++ should render the $\color{brown}{\textsf{objects}}$ inside each $\color{brown}{\textsf{tile}}$ from the bottom
of the stack to the top.

The lowest $\color{brown}{\textsf{layer}}$ (at the bottom of the stack) is the $\color{brown}{\textsf{background layer}}$
and its $\color{brown}{\textsf{tiles}}$ are $\color{brown}{\textsf{background tiles}}$ grouped in
a $\color{brown}{\textsf{stream of background tiles}}$.

This 2-dimensional mosaic defines how the tiles are located each other,
**not** how Xournal++ renders them in the UI.

Currently Xournal++ has a way to render multiple pages on the same
display, a $\color{brown}{\textsf{layout}}$. The concept of the $\color{brown}{\textsf{mosaic}}$ is **not** related.

### Rationale - No Pages but First Citizen Layers

The $\color{teal}{\textsf{.xopp}}$ file format represents each $\color{brown}{\textsf{page}}$ as a series of layers.
This is a handy representation to quickly read all the components of a
$\color{brown}{\textsf{page}}$ cross all the layers.

But this prevents to add/remove/modify a single layer, requiring
to modify **all** the pages of $\color{teal}{\textsf{.xopp}}$.

The $\color{teal}{\textsf{.xoz}}$ file format drops the $\color{brown}{\textsf{page}}$ concept and makes $\color{brown}{\textsf{layers}}$ a
first citizen $\color{brown}{\textsf{object}}$.

The render a single $\color{brown}{\textsf{page}}$, the library will have to read the multiple
$\color{brown}{\textsf{tiles}}$ in a particular location across all the $\color{brown}{\textsf{layers}}$.

While this may sound more expensive, most of the $\color{teal}{\textsf{.xopp}}$ documents from
the community has very few $\color{brown}{\textsf{layers}}$ so the cost should be minimal.

Having the $\color{brown}{\textsf{layers}}$ separately and independent each of the other may
allow to implement operations between $\color{teal}{\textsf{.xoz}}$ files like $\color{brown}{\textsf{merging}}$.

This RFC however does not go further.

### Rationale - Mosaic of Tiles

Xournal++ traditionally modeled a document as a ordered linear sequence
of pages.

If the user wanted to add a new page between, it was possible but always
preserving the same linear sequence.

If the user wanted to add more space on a side of a page or wanted pages
without limits (aka $\color{brown}{\textsf{infinite pages}}$), this was not possible.

The $\color{brown}{\textsf{layers}}$ in $\color{teal}{\textsf{.xoz}}$ model the document as a 2-dimensional $\color{brown}{\textsf{mosaic of tiles}}$.

A traditional document can still be modeled as a ordered linear
sequence: the $\color{brown}{\textsf{tiles}}$ just need to be located at a fixed column (like
$\color{teal}{\textsf{col = 0}}$)

But no hard limit is imposed: if the user wanted to add more space on a
side of a page or wanted pages without limits, more
$\color{brown}{\textsf{tiles}}$ can be added to the $\color{brown}{\textsf{layer}}$ in the direction that the user wanted.

# Specification

All the present structures in this RFC are the $\color{brown}{\textsf{structures in-disk}}$ that form the
$\color{teal}{\textsf{.xoz}}$ file.

Unless noted, by default they are:

 - aligned to 1 byte
 - with no padding
 - with integer numbers in little endian unsigned

This RFC uses $\color{teal}{\textsf{uint8}\textunderscore \textsf{t}}$ and $\color{teal}{\textsf{uint16}\textunderscore \textsf{t}}$ to denote unsigned integers of 8
and 16 bits.

When bit specification is required the RFC uses pseudo-C notation with
the bit count on the right.

Such specification is always backed by native integer aligned to 1 byte.
and the first entry are the most significant bits (MSB).

```cpp
struct some_t {
    uint32_t {
        uint a  : 10;   // 10 most significant bits
        uint b  : 22;   // next 22 bits
    };

    uint16_t c;
};
```

The structure above has 3 fields:

 - $\color{teal}{\textsf{some}\textunderscore \textsf{t.a}}$ an unsigned integer stored in the 10 MSB of a 32 bits integer
 - $\color{teal}{\textsf{some}\textunderscore \textsf{t.b}}$ an unsigned integer stored in the next 22 bits of the same 32 bits integer
 - $\color{teal}{\textsf{some}\textunderscore \textsf{t.c}}$ an unsigned integer of 16 bits.

**Note:** a library implementing this RFC should not use C/C++ bit fields.
They are not portable. Instead bit masks and shifts should be used.

## Data Blocks

$\color{brown}{\textsf{Data blocks}}$ are the basic unit of allocated space: everything
is stored in one or more $\color{brown}{\textsf{data blocks}}$ of a power-of-2 fixed size.

Each $\color{brown}{\textsf{data block}}$ allocated and in use is assigned to an $\color{brown}{\textsf{object}}$,
$\color{brown}{\textsf{stream}}$ or other structure.

How their are allocated and in which structures metadata for them
exist is out of the scope for this RFC.

### Block Extents

An $\color{brown}{\textsf{extent}}$ defines a contiguous range of blocks:

```cpp
struct extent_t {
    uint32_t blk_nr;
    uint16_t blk_cnt;
};
```

A single $\color{brown}{\textsf{extent}}$ may not be enough, most likely because it cannot be
found a single contiguous range of blocks.

To handle these cases most of the $\color{brown}{\textsf{objects}}$, $\color{brown}{\textsf{streams}}$ and similar have
an $\color{brown}{\textsf{array of extents}}$:

```cpp
struct ext_arr_t {
    uint8_t ext_cnt;
    struct extent_t exts[/* ext_cnt */];
}
```

The $\color{teal}{\textsf{ext}\textunderscore \textsf{cnt}}$ is $\color{brown}{\textsf{fixed}}$ at the moment of the creation, so the size of
$\color{teal}{\textsf{struct ext}\textunderscore \textsf{arr}\textunderscore \textsf{t}}$ is known.

It is possible to $\color{brown}{\textsf{pre-allocate}}$ more blocks than the required, just
having a larger $\color{brown}{\textsf{extent}}$ or an extra $\color{brown}{\textsf{extent}}$ in the array.

This enables room for growing at the expense of wasting unused space.

Therefore the exact byte count/size/length of useful data is defined
elsewhere.

A $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ and $\color{teal}{\textsf{blk}\textunderscore \textsf{cnt}}$ of zeros means that that $\color{brown}{\textsf{extent}}$ is inactive.
Because $\color{teal}{\textsf{ext}\textunderscore \textsf{cnt}}$ says how many entries the $\color{teal}{\textsf{exts}}$ array has, this is the
only way to signal that an entry (an $\color{brown}{\textsf{extent}}$) should be ignored.

This RFC does not define a $\color{brown}{\textsf{sub-block allocation}}$ schema for
reducing the internal fragmentation for data smaller
than the block size.


### Rationale - Extents and Data Blocks

Most of the $\color{brown}{\textsf{strokes}}$ have around 100 coordinates but some
reach 1000.

With a conservative 4 bytes per coordinate, this gives between sizes
around 400 up to 4000 bytes.

$\color{brown}{\textsf{Texts}}$ are around 10 and 100 bytes, $\color{brown}{\textsf{tex/latex images}}$ are 10 kilobytes
and $\color{brown}{\textsf{images}}$ are around 100 kilobytes and 1 MB.

This are educated guessed numbers based on
[statistics (discussions 4862)](https://github.com/xournalpp/xournalpp/discussions/4862)
calculated from some real-life $\color{teal}{\textsf{.xopp}}$ files.

In essence, $\color{teal}{\textsf{.xoz}}$ is like a tiny file system storing several tiny and
not so tiny files.

Indexing them by byte would be wasteful so the author proposes to index
by $\color{brown}{\textsf{block}}$.

Because most the data to be stored is expected to have a known fixed
size (like an image), the library can allocate a contiguous array of
blocks.

In this case, indexing them block by block is not necessary and a simple
block number plus length is enough: an $\color{brown}{\textsf{extent}}$.

The author took inspiration from the
[ext4 file system](https://en.wikipedia.org/wiki/Ext4)


## Objects

Any $\color{brown}{\textsf{object}}$ or $\color{brown}{\textsf{continuation}}$ share a common header:

```cpp
struct obj_hdr_t {
    // bit mask: <DCRR RSSS SSSS SSSS>
    uint16_t {
        uint alive    : 1;  // mask 0x8000
        uint cont     : 1;  // mask 0x4000
        uint reserved : 3;  // mask 0x3800
        uint size     : 11; // mask 0x07ff
    };

    uint32_t {
        uint type     : 10; // mask 0xffc00000
        uint id       : 22; // mask 0x003fffff
    }
};
```

The following bit field is backed by the first $\color{teal}{\textsf{uint16}\textunderscore \textsf{t}}$ integer:

 - $\color{teal}{\textsf{alive}}$ says if the object is alive (0) or dead (1) (aka, zombie)
 - $\color{teal}{\textsf{cont}}$ says if the object is an ordinary
   object (0) or if it is a $\color{brown}{\textsf{continuation}}$ (1).
 - $\color{teal}{\textsf{reserved}}$ are reserved.
 - $\color{teal}{\textsf{size}}$ says the size of the $\color{brown}{\textsf{object descriptor}}$ in words of 2 bytes.
   This imposes a limit of 2^11 = 2048 2-byte words = 4096 bytes.

This last item implies that any $\color{brown}{\textsf{object descriptor}}$ or $\color{brown}{\textsf{continuation}}$
**must** have a size multiple of 2.

Then the next $\color{teal}{\textsf{uint32}\textunderscore \textsf{t}}$ integer has two parts:

 - $\color{teal}{\textsf{type}}$ encodes the $\color{brown}{\textsf{object type}}$.
   $\color{teal}{\textsf{.xoz}}$ supports different types of objects which are defined below.
 - $\color{teal}{\textsf{id}}$ says which $\color{brown}{\textsf{object id}}$ is assigned to this $\color{brown}{\textsf{object}}$.

The field $\color{teal}{\textsf{id}}$ represents the 22-bits unique identifier of the $\color{brown}{\textsf{object}}$ being
described by the $\color{brown}{\textsf{descriptor}}$ or of the $\color{brown}{\textsf{object}}$ that the $\color{brown}{\textsf{continuation}}$
is extending/attaching to.

However the interpretation of $\color{teal}{\textsf{id}}$ may change for some special
$\color{brown}{\textsf{object types}}$ and the $\color{teal}{\textsf{id}}$ 0x000000 and 0x3fffff are reserved.

The generation and assignation of $\color{brown}{\textsf{object ids}}$ is not part of this RFC.

### Object Types (Summary)

For convenience the $\color{brown}{\textsf{object types}}$ are grouped and assigned
a subset of the 10 bits space.

Types of plain objects are in the range $\color{teal}{\textsf{0x01 - 0x0f}}$, continuations
are in the range $\color{teal}{\textsf{0x10 - 0x1f}}$ and so on.

Plain objects:

 - 0x01: $\color{brown}{\textsf{stroke object}}$
 - 0x02: $\color{brown}{\textsf{text object}}$
 - 0x03: $\color{brown}{\textsf{image object}}$
 - 0x04: $\color{brown}{\textsf{Tex/Latex image object}}$
 - 0x05: $\color{brown}{\textsf{blob object}}$
 - 0x05: $\color{brown}{\textsf{solid background object}}$

Continuations:

 - 0x10: $\color{brown}{\textsf{more extents continuation}}$
 - 0x11: $\color{brown}{\textsf{stroke pattern continuation}}$
 - 0x12: $\color{brown}{\textsf{link}}$
 - 0x13: $\color{brown}{\textsf{tag}}$
 - 0x14: $\color{brown}{\textsf{stream continuation}}$ (reserved)
 - 0x15: $\color{brown}{\textsf{tile continuation}}$ (reserved)
 - 0x16: $\color{brown}{\textsf{layer continuation}}$ (reserved)

Structural:

 - 0x00: $\color{brown}{\textsf{discard bytes object}}$.
 - 0x80: $\color{brown}{\textsf{document object}}$
 - 0x81: $\color{brown}{\textsf{tile object}}$
 - 0x82: $\color{brown}{\textsf{background tile object}}$
 - 0x83: $\color{brown}{\textsf{layer object}}$
 - 0xff: $\color{brown}{\textsf{end of stream object}}$


**Note:** The value assigned to each type is mandatory, the ranges are not.
For example, the library must not assume that $\color{teal}{\textsf{0x10 - 0x1f}}$ is the exclusive
range of $\color{brown}{\textsf{continuation}}$ types: $\color{brown}{\textsf{continuation types}}$ may exist outside
the range and $\color{brown}{\textsf{non-continuation types}}$ may exist inside the range.


### Discard Bytes Object

```cpp
struct obj_discard_bytes_desc_t {
    struct obj_hdr_t hdr;   // type: 0x00
};
```

The $\color{brown}{\textsf{discard bytes object}}$ represents a $\color{brown}{\textsf{"hole"}}$ or a $\color{brown}{\textsf{"gap"}}$.

The least 16 significant bits of $\color{teal}{\textsf{hdr.id}}$ represents the
length of the gap: how many bytes should be skipped.

The rest of the bits of $\color{teal}{\textsf{hdr.id}}$ are reserved.

### Stroke Object

The stroke objects are defined as:

```cpp
struct obj_stroke_desc_t {
    struct obj_hdr_t hdr;   // type: 0x01

    uint8_t flags;
    struct ext_arr_t exts;

    uint32_t color_rgba;
};
```

$\color{teal}{\textsf{color}\textunderscore \textsf{rgba}}$ encodes the red-green-blue-alpha color.

$\color{teal}{\textsf{flags}}$ are a reserved.

Data blocks pointed by the extents must be concatenated and
seen as a contiguous buffer from which the following structure
is read:

```cpp
struct obj_stroke_data_t {
    // bit mask: <FFFF FFFF CCCC PPPP>
    uint16_t {
        uint fill      : 8; // mask 0xff00
        uint cap_style : 4; // mask 0x00f0
        uint pattern   : 4; // mask 0x000f
    };

    uint32_t {
        uint tool      : 5;  // mask 0xf8000000
        uint enc       : 4;  // mask 0x07800000
        uint reserved  : 3;  // mask 0x00700000
        uint point_cnt : 20; // mask 0x000fffff
    };

    float coords[/* based on enc and point_cnt */];
};
```

The first $\color{teal}{\textsf{uint16}\textunderscore \textsf{t}}$ is interpreted as follows:

 - $\color{teal}{\textsf{fill}}$ encodes the $\color{brown}{\textsf{fill transparency}}$ of the stroke: it is
interpreted as an $\color{teal}{\textsf{uint8}\textunderscore \textsf{t}}$ linear scale being 1 a
fill nearly transparent and 255 a fill fully opaque.
The value 0 means no fill at all.

 - $\color{teal}{\textsf{cap}\textunderscore \textsf{style}}$ encodes the $\color{brown}{\textsf{cap-style}}$ of the stroke:
currently $\color{teal}{\textsf{butt}}$ (0), $\color{teal}{\textsf{round}}$ (1) and $\color{teal}{\textsf{square}}$ (2) are defined.
The bit pattern $\color{teal}{\textsf{1111}}$ (7) is reserved.

 - $\color{teal}{\textsf{pattern}}$ encodes the style or $\color{brown}{\textsf{pattern}}$ of the stroke:
currently $\color{teal}{\textsf{solid}}$ (0), $\color{teal}{\textsf{dot}}$ (1), $\color{teal}{\textsf{dashdot}}$ (2) and $\color{teal}{\textsf{dash}}$ (3) are
defined. The bit pattern $\color{teal}{\textsf{1110}}$ (14) means that it is a
$\color{brown}{\textsf{custom style/pattern}}$ and it is defined in the $\color{brown}{\textsf{continuation}}$
$\color{teal}{\textsf{struct cont}\textunderscore \textsf{stroke}\textunderscore \textsf{pattern}\textunderscore \textsf{t}}$. The bit pattern $\color{teal}{\textsf{1111}}$ (15) is reserved.

Then, the next $\color{teal}{\textsf{uint32}\textunderscore \textsf{t}}$ is interpreted as follows:

 - $\color{teal}{\textsf{tool}}$ encodes the $\color{brown}{\textsf{tool}}$ used to draw the stroke:
currently $\color{teal}{\textsf{pen}}$ (0), $\color{teal}{\textsf{highlighter}}$ (1) and $\color{teal}{\textsf{eraser}}$ (2) are defined.
The bit pattern $\color{teal}{\textsf{11111}}$ (31) is reserved.

 - $\color{teal}{\textsf{enc}}$ says how to interpret the coordinates in $\color{teal}{\textsf{coords}}$
($\color{brown}{\textsf{point encoding}}$, see below)

 - $\color{teal}{\textsf{reserved}}$ are reserved bits.

 - $\color{teal}{\textsf{point}\textunderscore \textsf{cnt}}$ encodes how many points form the $\color{brown}{\textsf{stroke}}$. How many
coordinates the $\color{teal}{\textsf{coords}}$ has is a combination of the $\color{teal}{\textsf{point}\textunderscore \textsf{cnt}}$
and the dimension set in $\color{teal}{\textsf{enc}}$.

Point encoding ($\color{teal}{\textsf{enc}}$):

 - 0x0: there are $\color{teal}{\textsf{2 * N + 1}}$ coordinates for a $\color{brown}{\textsf{stroke}}$ of $\color{teal}{\textsf{N}}$ points.
The last coordinate is the $\color{brown}{\textsf{uniform width}}$ of the $\color{brown}{\textsf{stroke}}$.
 - 0x1: there are $\color{teal}{\textsf{3 * N - 1}}$ coordinates for a $\color{brown}{\textsf{stroke}}$ of $\color{teal}{\textsf{N}}$ points
for a non-uniform $\color{brown}{\textsf{width}}$/$\color{brown}{\textsf{pressure}}$ $\color{brown}{\textsf{stroke}}$.

**TODO:** the $\color{brown}{\textsf{point encoding}}$ is still under review.

### Text Object

The $\color{brown}{\textsf{text objects}}$ are defined as:

```cpp
struct obj_text_desc_t {
    struct obj_hdr_t hdr;   // type: 0x02

    uint8_t flags;
    struct ext_arr_t exts;

    uint32_t color_rgba;

    float x;
    float y;

    uint32_t {
        uint font_size : 7;  // mask 0xfe000000
        uint reserved  : 3;  // mask 0x01c00000
        uint font_id   : 22; // mask 0x003fffff
    }
};
```

The 8 bits of $\color{teal}{\textsf{flags}}$ and the 3 bits of $\color{teal}{\textsf{reserved}}$ are reserved.

The $\color{teal}{\textsf{color}\textunderscore \textsf{rgba}}$ is the color of the text and $\color{teal}{\textsf{x}}$ and $\color{teal}{\textsf{y}}$ its position.

The $\color{teal}{\textsf{font}\textunderscore \textsf{size}}$ says the size of the text and $\color{teal}{\textsf{font}\textunderscore \textsf{id}}$ is the
$\color{brown}{\textsf{object id}}$ of the $\color{brown}{\textsf{font object}}$.

Data blocks pointed by the extents must be concatenated and
seen as a contiguous null-terminated UTF-8 encoded text.

### Image Object

The $\color{brown}{\textsf{image objects}}$ are defined as:

```cpp
struct obj_image_desc_t {
    struct obj_hdr_t;   // type: 0x03

    uint8_t flags;
    struct ext_arr_t exts;

    float x;
    float y;
};
```

Data blocks pointed by the extents must be concatenated and
seen as a contiguous buffer from which the following structure:

```cpp
struct obj_image_data_t {
    uint16_t flags;

    uint8_t format;
    uint32_t width;
    uint32_t height;

    uint32_t size;
    uint8_t raw[/* size */];
};
```

All the 16 bits of $\color{teal}{\textsf{flags}}$ are reserved.

The possible compressed raw representation of the image is stored
in the $\color{teal}{\textsf{raw}}$ array of $\color{teal}{\textsf{size}}$ bytes.

The $\color{teal}{\textsf{format}}$ encodes the image format and $\color{teal}{\textsf{width}}$ and $\color{teal}{\textsf{height}}$ the
image dimensions in pixels.

They may be zero however in which case the
library may try read the first bytes of $\color{teal}{\textsf{raw}}$ to deduce the missing
information.

Supported image formats are:

 - $\color{teal}{\textsf{0x00}}$: undefined
 - $\color{teal}{\textsf{0x01}}$: PNG

### Tex/Latex Image Object

The $\color{brown}{\textsf{Tex/Latex image objects}}$ (or just $\color{brown}{\textsf{teximage objects}}$) are defined as:

```cpp
struct obj_teximage_desc_t {
    struct obj_hdr_t;   // type: 0x04

    uint8_t flags;
    struct ext_arr_t exts;

    float x;
    float y;
};
```

Data blocks pointed by the extents must be concatenated and
seen as a contiguous buffer from which the following structure:

```cpp
struct obj_teximage_data_t {
    struct obj_image_data_t img;

    uint8_t texsrc[/* null terminated */];
};
```

All the 16 bits of $\color{teal}{\textsf{img.flags}}$ are reserved.

The Tex/Latex source code from which the image was generated is stored
in $\color{teal}{\textsf{texsrc}}$ as a null terminated UTF-8 encoded text.


### Blob Object

$\color{brown}{\textsf{blob objects}}$ represent arbitrary data: this can be fonts,
audio or even ZIP files.

```cpp
struct obj_blob_desc_t {
    struct obj_hdr_t;   // type: 0x05

    uint8_t flags;
    struct ext_arr_t exts;

    uint16_t flags2;
    uint32_t blob_size;
};
```

Data blocks pointed by the extents must be concatenated and
seen as a contiguous buffer from which the binary blob of
$\color{teal}{\textsf{size}}$ bytes can be read or written.

$\color{teal}{\textsf{flags}}$ and $\color{teal}{\textsf{flags2}}$ are reserved.

### Solid Background Object

```cpp
struct obj_solid_bg_desc_t {
    struct obj_hdr_t;   // type: 0x06
    uint32_t color_rgba;
    uint8_t style;

    // bit map
    uint32_t {
        uint fg_color_1_set     : 1;
        uint fg_alt_color_1_set : 1;
        uint fg_color_2_set     : 1;
        uint fg_alt_color_2_set : 1;

        uint line_width_set     : 1;
        uint margin_set         : 1;
        uint round_margin_set   : 1;
        uint raster_set         : 1;

        uint reserved           : 24;
    }
    uint8_t params[/* based on bits set */ ];
}
```

Each bit set of the bitmap adds 4 bytes to the $\color{teal}{\textsf{params}}$ array.

These 4 bytes are interpreted as $\color{teal}{\textsf{uint32}\textunderscore \textsf{t}}$ numbers for the $\color{teal}{\textsf{fg}\textunderscore \textsf{*}\textunderscore \textsf{set}}$
bits and as $\color{teal}{\textsf{float}}$ numbers for the rest of the $\color{teal}{\textsf{*}\textunderscore \textsf{set}}$ bits.


### End of Stream Object

This $\color{brown}{\textsf{object descriptor}}$ marks the end of a $\color{brown}{\textsf{stream}}$.

```cpp
struct obj_end_of_stream_desc_t {
    struct obj_hdr_t hdr;   // type: 0xff
};
```

Except $\color{teal}{\textsf{hdr.type}}$ and $\color{teal}{\textsf{hdr.size}}$, the rest of the content of $\color{teal}{\textsf{hdr}}$
is reserved.

## Object Continuations

An $\color{brown}{\textsf{object descriptor}}$ may not be enough to encode all the information.

A $\color{brown}{\textsf{continuation}}$ may be used to

 - add more room for more data.
 - attach additional objects or metadata.
 - specify optional parameters.

An $\color{brown}{\textsf{object continuation}}$ is an structure that looks like an ordinary
object but the $\color{teal}{\textsf{id}}$ of $\color{teal}{\textsf{struct obj}\textunderscore \textsf{hdr}\textunderscore \textsf{t}}$ is reinterpreted
not as the $\color{teal}{\textsf{id}}$ of the continuation but the $\color{teal}{\textsf{id}}$ of the object
that this continuation is extending.

Like any other $\color{brown}{\textsf{descriptor}}$, a $\color{brown}{\textsf{continuation}}$ must have a size
multiple of 2.

### More Extents

The $\color{brown}{\textsf{continuation}}$ adds $\color{teal}{\textsf{ext}\textunderscore \textsf{cnt}}$ additional extents to the object. The
interpretation of the data blocks is up to the original object.

```cpp
struct cont_more_extents_t {
    struct obj_hdr_t;   // type: 0x10

    uint8_t flags;
    struct ext_arr_t exts;
};
```

If an $\color{brown}{\textsf{object descriptor}}$ has a $\color{teal}{\textsf{struct ext}\textunderscore \textsf{arr}\textunderscore \textsf{t}}$ with an $\color{teal}{\textsf{ext}\textunderscore \textsf{cnt}}$
of 2, let's say $\color{teal}{\textsf{[A, B]}}$, if a following $\color{teal}{\textsf{struct cont}\textunderscore \textsf{more}\textunderscore \textsf{extents}\textunderscore \textsf{t}}$
adds 3 additional extents $\color{teal}{\textsf{[C, D, E]}}$, then the $\color{brown}{\textsf{data blocks}}$ of the object
are described by the extents $\color{teal}{\textsf{[A, B, C, D, E]}}$, in that order.

More than one $\color{teal}{\textsf{struct cont}\textunderscore \textsf{more}\textunderscore \textsf{extents}\textunderscore \textsf{t}}$ can be used to extend
the same $\color{brown}{\textsf{object}}$.


### Stroke Non-Standard Pattern

A $\color{brown}{\textsf{stroke}}$ may be draw using a non-standard pattern. This pattern is
defined as a array of $\color{teal}{\textsf{valuecnt}}$ values which interpretation is
based on $\color{teal}{\textsf{pattern}\textunderscore \textsf{type}}$ and it is up to the application.

```cpp
struct cont_stroke_pattern_t {
    struct obj_hdr_t hdr;   // type: 0x11

    uint8_t pattern_type;
    uint8_t valuecnt;
    float values[/* valuecnt */];
};
```

### Link

Any object can be $\color{brown}{\textsf{linked}}$ to another. The purpose or reason
of the link depends on the $\color{teal}{\textsf{meaning}}$ field.

```cpp
struct cont_link_t {
    struct obj_hdr_t hdr;   // type: 0x12

    uint32_t {
        uint meaning   : 5;  // mask 0xf8000000
        uint reserved  : 5;  // mask 0x07c00000
        uint obj_id    : 22; // mask 0x003fffff
    }
};
```

Defined $\color{teal}{\textsf{meaning}}$ values:

 - 0x00: play an audio on user request, $\color{teal}{\textsf{obj}\textunderscore \textsf{id}}$ must refer to a
$\color{brown}{\textsf{blob object}}$ storing an audio file.

**Note:** linking object $\color{teal}{\textsf{A}}$ to another object $\color{teal}{\textsf{B}}$ opens several questions:

 - if the$\color{teal}{\textsf{obj}\textunderscore \textsf{id}}$ is $\color{teal}{\textsf{B}}$, does it mean that $\color{teal}{\textsf{A}}$ links to $\color{teal}{\textsf{B}}$ or $\color{teal}{\textsf{B}}$
   links to $\color{teal}{\textsf{A}}$?
 - if $\color{teal}{\textsf{A}}$ is deleted, should $\color{teal}{\textsf{B}}$ being deleted? If not, what would
   be the state of the link if $\color{teal}{\textsf{obj}\textunderscore \textsf{id}}$ points to a deletes object?
 - cycles are possible, what should happen?

These questions are meant to be answered in a future RFC.

### Tag

Any object can be $\color{brown}{\textsf{tagged}}$ with some arbitrary text.

```cpp
struct cont_tag_t {
    struct obj_hdr_t hdr;   // type: 0x12

    uint8_t {
        uint meaning   : 5;  // mask 0xf8
        uint reserved  : 3;  // mask 0x07
    };
    uint8_t tag[/* null terminated */];
};
```

$\color{teal}{\textsf{tag}}$ is null-terminated UTF-8 encoded text possibly padded with an
additional zero byte to make the size of $\color{teal}{\textsf{struct cont}\textunderscore \textsf{tag}\textunderscore \textsf{t}}$ multiple
of 2.

## Stream

### Stream of Objects

A $\color{brown}{\textsf{stream}}$ is defined as:

```cpp
struct stream_desc_t {
    uint8_t reserved;
    struct ext_arr_t exts;
}; // size multiple of 2
```

The $\color{teal}{\textsf{exts.ext}\textunderscore \textsf{cnt}}$ of a $\color{brown}{\textsf{stream}}$ should be equal or greater than 2.
This makes room for at least 2 entries in the array $\color{teal}{\textsf{exts}}$ even
if they are zero'd so the $\color{brown}{\textsf{stream}}$ can grow and add more
$\color{brown}{\textsf{data blocks}}$ without requiring changes in its $\color{brown}{\textsf{descriptor}}$.

The $\color{brown}{\textsf{data blocks}}$ pointed by the same extent should be considered
a $\color{brown}{\textsf{contiguous}}$ buffer from which **complete / non-fragmented**
$\color{brown}{\textsf{object descriptors}}$ can be read.

An $\color{brown}{\textsf{object descriptor}}$ must not be fragmented and spread across
different $\color{brown}{\textsf{data blocks}}$ of **different** extents.

The $\color{brown}{\textsf{stream}}$ works as an $\color{brown}{\textsf{append-only}}$ journal: new $\color{brown}{\textsf{objects}}$
are added to the end but no $\color{brown}{\textsf{object}}$ can be removed or resized.

$\color{brown}{\textsf{Objects}}$ may be marked $\color{brown}{\textsf{in-place}}$ as deleted (become $\color{brown}{\textsf{zombie}}$),
removed or shrank leaving a $\color{brown}{\textsf{hole}}$ or may be expanded with a
$\color{brown}{\textsf{continuation}}$.

In no case the layout in disk of a $\color{brown}{\textsf{stream}}$ should change except
only during a $\color{brown}{\textsf{compaction}}$.

Hence the need to put in the $\color{brown}{\textsf{object descriptors}}$ the most likely
attributes that can change so they can be updated $\color{brown}{\textsf{in-place}}$
without affecting the layout.

When appending a new entry to the $\color{brown}{\textsf{stream}}$, if it does not fit because
it is at the end of the latest $\color{brown}{\textsf{data block}}$ of the extent, the entry
is added somewhere else and the space remaining will be wasted.

This space must be filled with a $\color{teal}{\textsf{struct obj}\textunderscore \textsf{discard}\textunderscore \textsf{bytes}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$
to describe how many bytes are left.

If no space for $\color{teal}{\textsf{struct obj}\textunderscore \textsf{discard}\textunderscore \textsf{bytes}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$ exists, pad with
zeros.

On load, the library should access the latest valid extent in $\color{teal}{\textsf{exts}}$,
load its blocks and scan from the beginning in search for the
$\color{teal}{\textsf{struct obj}\textunderscore \textsf{end}\textunderscore \textsf{of}\textunderscore \textsf{stream}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$ $\color{brown}{\textsf{descriptor}}$ that signals the end.

A $\color{brown}{\textsf{stream}}$ must have one and only one $\color{teal}{\textsf{struct obj}\textunderscore \textsf{end}\textunderscore \textsf{of}\textunderscore \textsf{stream}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$
at its end.

### Rationale - Append-Only

Xournal++ elements tend to have two parts: one that it is likely to
be modified by the user and the other that it is unlikely or even
impossible to change.

The former part tends to be a small set of known fixed-size attributes,
of only a few bytes; the latter tends to be an unknown fixed-size,
possibly large data.

For example, when an user creates a $\color{brown}{\textsf{stroke}}$, its position and
color can be changed but not the amount of points.

If an user deletes a part of a $\color{brown}{\textsf{stroke}}$ cutting it into halves,
Xournal++ models this as a full deletion of the former and the creation
of 2 independent $\color{brown}{\textsf{strokes}}$.

The points of a $\color{brown}{\textsf{stroke}}$ cannot be changed.

This suggests two different locations for the data.

Most of the $\color{brown}{\textsf{streams}}$ will represent (part of) $\color{brown}{\textsf{pages}}$ with several
$\color{brown}{\textsf{objects}}$ to be rendered (from a ~10 to ~1000 elements).


### Reordering

The application is in its own right to reorder the $\color{brown}{\textsf{objects}}$ of
a $\color{brown}{\textsf{stream}}$, this RFC does not put any restriction on that.

The restrictions on the reordering are for any possible reordering
that the $\color{brown}{\textsf{library}}$ may do (not the application).

Let be a $\color{brown}{\textsf{stream}}$ with two objects $\color{teal}{\textsf{A}}$ and $\color{teal}{\textsf{B}}$ where $\color{teal}{\textsf{A}}$ and $\color{teal}{\textsf{B}}$
are $\color{brown}{\textsf{object descriptors}}$.

If $\color{teal}{\textsf{A}}$ is before than $\color{teal}{\textsf{B}}$
(schematically $\color{teal}{\textsf{[.. A .. B ..]}}$), then the library guarantees that if a
reorder happen, the $\color{brown}{\textsf{relative order}}$ between the objects
$\color{brown}{\textsf{will not change}}$.

In other words, $\color{teal}{\textsf{A}}$ will still be before $\color{teal}{\textsf{B}}$.

For $\color{brown}{\textsf{continuations}}$ something similar applies: if an object $\color{teal}{\textsf{A}}$ has 2
$\color{brown}{\textsf{continuations}}$ $\color{teal}{\textsf{a1}}$ and $\color{teal}{\textsf{a2}}$ and $\color{teal}{\textsf{a1}}$ is before $\color{teal}{\textsf{a2}}$, then the library
guarantees that if a reorder happen, $\color{teal}{\textsf{A}}$ will still be before $\color{teal}{\textsf{a1}}$
and $\color{teal}{\textsf{a1}}$ will still be before $\color{teal}{\textsf{a2}}$
(schematically $\color{teal}{\textsf{[.. A .. a1 .. a2..]}}$)

The library also must guarantee that any $\color{brown}{\textsf{continuation}}$ of an $\color{brown}{\textsf{object}}$
appear after the $\color{brown}{\textsf{object descriptor}}$.

The relative order preserved can be used by Xournal++ to encode
the rendering order of the objects of a $\color{brown}{\textsf{page}}$.

### Compaction

$\color{brown}{\textsf{Zombie objects}}$ are $\color{brown}{\textsf{object descriptors}}$ in a $\color{brown}{\textsf{stream}}$
marked as dead but still occupying space in the $\color{brown}{\textsf{stream}}$ (in the
form of $\color{brown}{\textsf{descriptors}}$ and $\color{brown}{\textsf{continuations}}$) and space in $\color{brown}{\textsf{data blocks}}$
(pointed by the $\color{brown}{\textsf{object descriptor}}$).

The library should track how many $\color{brown}{\textsf{zombies objects}}$ a $\color{brown}{\textsf{stream}}$ has, how
many bytes in the $\color{brown}{\textsf{stream}}$ are unreclaimed and many bytes in the *data
blocks* are unreclaimed.

If the $\color{brown}{\textsf{stream}}$ grows beyond certain threshold, the library may do a $\color{brown}{\textsf{compaction}}$:
a full scan and rewrite of the $\color{brown}{\textsf{stream}}$.

The author does not think that a sophisticated mechanism is required
but some kind of minimal compaction should be implemented.

If an $\color{brown}{\textsf{zombie object}}$ is removed from the $\color{brown}{\textsf{stream}}$, all
the $\color{brown}{\textsf{continuations}}$ pointing to it **must** be removed as well.

This is because as long as the $\color{brown}{\textsf{object}}$ exists in the $\color{brown}{\textsf{stream}}$,
its $\color{brown}{\textsf{object id}}$ is still in-use and $\color{brown}{\textsf{continuations}}$ can safely
point to it because no other $\color{brown}{\textsf{object}}$ will have the same id.

When removing an $\color{brown}{\textsf{object}}$ and releasing the its $\color{brown}{\textsf{object id}}$,
a $\color{brown}{\textsf{continuation}}$ pointing to it would be ambiguous: is it
pointing to the deleted $\color{brown}{\textsf{object}}$ or is pointing to the
future-incoming new $\color{brown}{\textsf{object}}$ that by luck has the same id?

$\color{brown}{\textsf{Links}}$ between an $\color{brown}{\textsf{object}}$ and a $\color{brown}{\textsf{zombie}}$ should be handled too.

This RFC does not define exactly how or when to do the compaction
or if the compaction has to be done per extent basis, or across
all the extents, if objects from one extent should migrate
to a previous or if empty extents should be released as well
or what to do with linked objects.

### Rationale - Zombie Objects


## Tiles and Layers

### Tile Object

A $\color{brown}{\textsf{tile descriptor}}$ is a specialization of a $\color{brown}{\textsf{stream descriptor}}$
The content of the $\color{brown}{\textsf{tile}}$ is stored in the $\color{teal}{\textsf{exts}}$ extents of the $\color{brown}{\textsf{stream}}$
$\color{teal}{\textsf{content}}$.

This is where most of the $\color{brown}{\textsf{objects}}$ and $\color{brown}{\textsf{continuations}}$ will leave.

```cpp
struct tile_desc_t {
    struct obj_hdr_t hdr;   // type: 0x81
    struct stream_desc_t content;
    uint32_t row;
    uint32_t col;
};
```

The $\color{teal}{\textsf{row}}$ and $\color{teal}{\textsf{col}}$ are the location of this $\color{brown}{\textsf{tile}}$ in the
mosaic defined by the $\color{brown}{\textsf{layer}}$ that owns this $\color{brown}{\textsf{tile}}$.

### Background Tile Object

The $\color{brown}{\textsf{background tile descriptor}}$  has the following structure:

```cpp
struct bg_tile_desc_t {
    struct obj_hdr_t hdr;   // type: 0x82
    uint32_t row;
    uint32_t col;

    float width;
    float height;

    uint32_t {
        uint bg_type   : 2;  // mask 0xc0000000
        uint reserved  : 8;  // mask 0x3fc00000
        uint obj_id    : 22; // mask 0x003fffff
    }

    uint32_t index;
};
```

The supported background types ($\color{teal}{\textsf{bg}\textunderscore \textsf{type}}$) are:

 - 0x0: Image: $\color{teal}{\textsf{obj}\textunderscore \textsf{id}}$ should refer to an $\color{brown}{\textsf{image object}}$
 - 0x1: PDF: $\color{teal}{\textsf{obj}\textunderscore \textsf{id}}$ should refer to a $\color{brown}{\textsf{blob object}}$ encoding a PDF file
 - 0x2: Solid: $\color{teal}{\textsf{obj}\textunderscore \textsf{id}}$ should refer to a $\color{brown}{\textsf{solid background object}}$

The $\color{teal}{\textsf{row}}$ and $\color{teal}{\textsf{col}}$ are the location of this $\color{brown}{\textsf{tile}}$ in the
mosaic defined by the $\color{brown}{\textsf{layer}}$ that owns this $\color{brown}{\textsf{tile}}$.

The $\color{teal}{\textsf{index}}$ selects which page of the PDF file should be used
as the background. For the rest of the types, the field is
not used.

### Layer Object

A $\color{brown}{\textsf{layer}}$ is a 2-dimensional matrix or $\color{brown}{\textsf{mosaic}}$ of $\color{brown}{\textsf{tiles}}$
using a $\color{brown}{\textsf{stream of tiles}}$.

This $\color{brown}{\textsf{stream}}$ is may be a sequence of $\color{teal}{\textsf{struct tile}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$
or $\color{teal}{\textsf{struct bg}\textunderscore \textsf{tile}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$ and optionally of
$\color{brown}{\textsf{layer}}$ and $\color{brown}{\textsf{tile continuations}}$.

A location in the $\color{brown}{\textsf{mosaic}}$ may have a $\color{brown}{\textsf{tile}}$ or not:
Empty locations are possible.

The $\color{brown}{\textsf{layer descriptor}}$ is as follows:

```cpp
struct layer_desc_t {
    struct obj_hdr_t hdr;   // type: 0x83
    struct stream_desc_t tiles_stm;

    uint8_t capacity;
    char name[/* capacity */];  // UTF-8 null terminated
}
```

The $\color{teal}{\textsf{name}}$ is the optional name of this $\color{brown}{\textsf{layer}}$. It is a null terminated
UTF-8 string but more bytes may had been reserved ($\color{teal}{\textsf{capacity}}$) to pad
the structure and have a size multiple of 2.

## Document

```cpp
struct doc_desc_t {
    struct obj_hdr_t hdr;   // type: 0x80
    struct stream_desc_t layers_stm;

    // more fields
};
```

The $\color{brown}{\textsf{layers}}$ in the $\color{brown}{\textsf{stream}}$ $\color{teal}{\textsf{layers}\textunderscore \textsf{stm}}$ are ordered:
the first $\color{brown}{\textsf{layer}}$ corresponds
to the $\color{brown}{\textsf{background layer}}$ at the bottom of the stack. Subsequent
$\color{brown}{\textsf{layers}}$ follow the stack-order.

The rest of the $\color{teal}{\textsf{struct doc}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$ will be defined in a future RFC.

This includes:

 - tracking of global $\color{brown}{\textsf{objects}}$ (the ones that do not live in a tile)
such $\color{brown}{\textsf{fonts}}$, $\color{brown}{\textsf{PDF}}$ and other $\color{brown}{\textsf{"resources-like" objects}}$.
 - metadata about the document creation, history and user defined data
 - additional settings and configurations of Xournal++ like $\color{brown}{\textsf{page template}}$

# Backwards and Forwards Compatibility

The new $\color{teal}{\textsf{.xoz}}$ is not backward compatible and it cannot be read by
previous versions of Xournal++.

$\color{teal}{\textsf{.xoz}}$-aware versions of Xournal++ should be able to read $\color{teal}{\textsf{.xopp}}$ so a
migration from $\color{teal}{\textsf{.xopp}}$ to $\color{teal}{\textsf{.xoz}}$ can be made by Xournal++ without any
user intervention (except upgrading Xournal++).

The size of each $\color{brown}{\textsf{object descriptor}}$ is in the header
$\color{teal}{\textsf{struct obj}\textunderscore \textsf{hdr}\textunderscore \textsf{t}}$: the library should use this to know how many
bytes should be read or ignore.

This allow the $\color{brown}{\textsf{descriptors}}$ to grow in size in future versions
of $\color{teal}{\textsf{.xoz}}$ without breaking compatibility.

$\color{brown}{\textsf{Continuations}}$ are also a way to extend them.

A version of Xournal++ may not be able to understand completely
a higher version of $\color{teal}{\textsf{.xoz}}$ but it should be capable of ignore what
it does not understand and process the rest without trouble.

This RFC does not define the $\color{brown}{\textsf{features flags}}$ schema for $\color{teal}{\textsf{.xoz}}$.


# Security Implications

The proposed $\color{teal}{\textsf{.xoz}}$ does not introduce any additional security
implication with respect the current $\color{teal}{\textsf{.xopp}}$ format.

We should take care and defenses against possible
malicious $\color{teal}{\textsf{.xoz}}$ files:

 - any $\color{teal}{\textsf{size}}$/$\color{teal}{\textsf{length}}$-like fields may trigger the parser to
reserve huge amount of memory for "very large" objects.
 - objects have references to other objects (like a $\color{brown}{\textsf{background tile}}$
pointing to a $\color{brown}{\textsf{font object}}$), the parser should protect
itself against recursive cycles.

# How to Teach This

Once $\color{teal}{\textsf{.xoz}}$ gets integrated and a $\color{teal}{\textsf{.xoz}}$-aware Xournal++ version gets released,
we should document in the webpage about the new format.

Users having at least one pre $\color{teal}{\textsf{.xoz}}$ version of Xournal++ should stick
to $\color{teal}{\textsf{.xopp}}$ format until they can upgrade.

$\color{teal}{\textsf{.xoz}}$-aware Xournal++ versions will be able to convert $\color{teal}{\textsf{.xopp}}$ files
into $\color{teal}{\textsf{.xoz}}$.

Xournal++ developers and contributors that wants to know more about the
file format and the library are encouraged to read this RFC.

# Reference Implementation

Git repository: [https://github.com/eldipa/xoz](https://github.com/eldipa/xoz)

Currently implemented features:

 - Block allocator

# Alternative Ideas

## Use an Archive Format

Some these [archive formats](https://en.wikipedia.org/wiki/List_of_archive_formats) include:

 - $\color{teal}{\textsf{tar}}$ [manpage](https://www.gnu.org/software/tar/manual/html_node/Standard.html)
 - $\color{teal}{\textsf{zip}}$ [rfc 1952](https://datatracker.ietf.org/doc/html/rfc1952)
 - $\color{teal}{\textsf{7z}}$ [ref](https://py7zr.readthedocs.io/en/latest/archive_format.html)
 - $\color{teal}{\textsf{zpaq}}$ [ref](http://mattmahoney.net/dc/zpaq.html)


To the author's knowledge, none of these format support updating a file entry
without rewriting the archive entirely.

$\color{teal}{\textsf{zpaq}}$ and $\color{teal}{\textsf{tar}}$ allow to $\color{brown}{\textsf{append}}$ new versions of an entry but they
don't reuse the space of the former to store anything else.

For an application like Xournal++ this may be a problem.

An user could generate a Tex/Latex generated image, then delete it and
regenerate another changing the Tex/Latex source code.

For each regeneration a entirely new image would be appended to the archive
without reusing the space left by the previously deleted image.

## Journal Append-Only Format

Instead of using $\color{brown}{\textsf{data blocks}}$ and a non-trivial block allocation
schema, it would be much easier to have an append-only journal-like
file.

Creation modifications and deletions are appended to the end of the
file. On reading, the library would require to read the entire file and
discard any item that is modified later.

This is how PDF works but this
strategy generates large files and forces the application to wait
for reading the entire file on open.

The append-only journal-like strategy is applied to $\color{brown}{\textsf{streams}}$ to get
most of the benefices but with limited deficiency.

# Open Issues / Questions

## Inline Data

For $\color{brown}{\textsf{small objects}}$ like texts, it may be better to store the data
within the $\color{brown}{\textsf{descriptor}}$ or one of its $\color{brown}{\textsf{continuation}}$ to avoid
fragmentation.

By how much?

## Markdown

$\color{teal}{\textsf{struct obj}\textunderscore \textsf{text}\textunderscore \textsf{desc}\textunderscore \textsf{t}}$ has a reserved $\color{teal}{\textsf{flags}}$ field. A future
extension could interpret this to enable Markdown text.

Support for Markdown could enable a bunch of features on Xournal++:

 - rich text: [issue 4503](https://github.com/xournalpp/xournalpp/issues/4503), [issue 3659](https://github.com/xournalpp/xournalpp/issues/3659), [issue 729](https://github.com/xournalpp/xournalpp/issues/729)
 - links: [issue 4772](https://github.com/xournalpp/xournalpp/pull/4772)

Links could not be just to web resources (URL) but to internal ones like
jumping to a arbitrary page or playing an audio.

Almost everything in $\color{teal}{\textsf{.xoz}}$ has an $\color{brown}{\textsf{object id}}$ which identifies uniquely
the object so mounting anchoring and linking on top of that is possible.

However a $\color{brown}{\textsf{reference count}}$ should be taken into account so we can know
when an object is safe to be deleted or not based if other object
points/links to it.

## Minimum Extent Count for Stream

This RFC proposes a minimum of 2 $\color{brown}{\textsf{extents}}$ to hold all the
$\color{brown}{\textsf{data blocks}}$ of a $\color{brown}{\textsf{stream}}$ with the expectation to be enough
and avoid any reallocation or expansion.

Will be this enough?

## Object Zombies (not reclaimed)

$\color{brown}{\textsf{Objects}}$ are marked as destroyed or deleted in its $\color{brown}{\textsf{descriptor}}$ with a
single bit preserving the $\color{brown}{\textsf{descriptor}}$, its $\color{brown}{\textsf{continuations}}$ and
$\color{brown}{\textsf{data blocks}}$.

The library may defer any deletion in case the application wants to
$\color{brown}{\textsf{"resurrect"}}$ the object.

For how much we should avoid reclaiming the space of such *zombie
objects*?

What about the $\color{brown}{\textsf{objects}}$ which $\color{brown}{\textsf{stream}}$ is deleted? Should the $\color{brown}{\textsf{stream}}$
deletion deferred? Should be deleted but its $\color{brown}{\textsf{objects}}$ temporally
preserved (aka $\color{brown}{\textsf{orphans}}$)?

## Compression

A compression could be applied to the $\color{brown}{\textsf{data blocks}}$ of a $\color{brown}{\textsf{object}}$ based on its $\color{brown}{\textsf{type}}$.

The same compression context could be reused to compress $\color{brown}{\textsf{text objects}}$
from the same $\color{brown}{\textsf{stream}}$ so it can be achieved better compression ratios
compared with compressing each $\color{brown}{\textsf{text object}}$ separately.

For binary embedded files the library
could try to compress it once and if the compression ratio worth it, it
may decide to leave it compressed or not, trading off space by CPU time.

For $\color{brown}{\textsf{strokes}}$, how their coordinates should be encoded?
(aka $\color{brown}{\textsf{point encoding}}$)

What compression algorithm(s) use, if any, it open to research.


## Transformations

Xournal++ computes the scale or rotation of $\color{brown}{\textsf{stroke}}$'s points
or $\color{brown}{\textsf{image}}$ and save it as is as a new stroke/image.

It could be possible with the new $\color{teal}{\textsf{.xoz}}$ format to add transformations:
the strokes/images are stored without any rotation/scale applied and
such transformation is annotated.

The application would apply such transformation each time the object is
read.

Would be this useful? We can avoid rewriting the whole stroke/image on a
simple rotation/scale. More over we can preserve the original data and
revert any transformation without losing quality (raster images are
particular sensible to this).

Such transformation could be encoded as 4 numbers $\color{teal}{\textsf{[a, b, c, d]}}$:

 - $\color{teal}{\textsf{[sx, 0, 0, sy]}}$: scale the object by $\color{teal}{\textsf{sx}}$ in the $\color{teal}{\textsf{x}}$ axis and $\color{teal}{\textsf{sy}}$
    in the $\color{teal}{\textsf{y}}$ axis.
 - $\color{teal}{\textsf{[cos(q), sin(q), -sin(q), cos(q)]}}$: rotates the object by $\color{teal}{\textsf{q}}$
    degrees clockwise.
 - $\color{teal}{\textsf{[1, tan(wx), tan(wy), 1]}}$: skews the object by $\color{teal}{\textsf{wx}}$ degrees
    in the $\color{teal}{\textsf{x}}$ axis and $\color{teal}{\textsf{wy}}$ degrees in the $\color{teal}{\textsf{y}}$ axis.

Reference: 2008 PDF Reference, Section 8.3.3

## Tolerance to Failures

The current RFC does not talk about any mechanism to prevent data
corruption in case of a crash or to recover from corrupted files.

Binary format is particularly sensible: a single bit flip may render the
whole file unreadable.

The author considers that this must be resolved and taken into account
before releasing the file format.

# Previous work

People in the past tried to reduce the impact of using a text-based
format (XML):

 - Reduce the file size writing less digits in the strokes' points - [issue 1277 (merged)](https://github.com/xournalpp/xournalpp/issues/1277)
 - Encode in binary-raw format the PNG images - [issue #3416 (open)](https://github.com/xournalpp/xournalpp/issues/3416)

About the load/save time, there were also some tried to reduce them:

 - Explore different compression strategies. $\color{teal}{\textsf{zstd}}$ and $\color{teal}{\textsf{brotli}}$ are
the winners but it was shown that encoding in binary and not in text is even better - [issue 1869 (research/proposal)](https://github.com/xournalpp/xournalpp/issues/1869)
 - Per page $\color{teal}{\textsf{"was modified"}}$ flag so the saving would write to disk only
those pages which changed - [issue #2130 (proposal)](https://github.com/xournalpp/xournalpp/issues/2130)
 - Write in parallel (speed up) and/or in background (do not block the user) approaches were explored - [issue #2684 (proposal)](https://github.com/xournalpp/xournalpp/issues/2684)

There were some work on embedding other files and making $\color{teal}{\textsf{.xopp}}$
"self-contained":

 - Enable non-PNG image loading for $\color{teal}{\textsf{.xopz}}$ (but PNG was enforced for backward compatibility) - [pull request #3782 (merged)](https://github.com/xournalpp/xournalpp/pull/3782)
 - Embed PDF inside Xournal++ files - [issue #4252 (open)](https://github.com/xournalpp/xournalpp/issues/4252), [issue #4249 (open)](https://github.com/xournalpp/xournalpp/issues/4249)
 - Background images are not embedded (bug) - [issue #3845 (open)](https://github.com/xournalpp/xournalpp/issues/3845)


# Copyright/License

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.

# References

For the reader that wants to learn more about the $\color{teal}{\textsf{.xopp}}$ format,
it is fully described in [issue #2124](https://github.com/xournalpp/xournalpp/issues/2124).

The first discussions about the need of a new format and the proposed
ideas can be found in [issue #937](https://github.com/xournalpp/xournalpp/issues/937).


