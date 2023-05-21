# XOZ Format

 - **Author:** Martin Di Paola
 - **Status:** Draft
 - **Version:** 1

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

The present RFC describes the $\color{teal}{\textsf{.xoz}}$ format and which modifications to
Xournal++ source code are required to integrate
the new format and which may be delayed for a future version.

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

## Objects

Strokes, images, texts as well embedded files are named $\color{brown}{\textsf{objects}}$.

An $\color{brown}{\textsf{object}}$ has three parts:

 - a $\color{brown}{\textsf{object descriptor}}$
 - zero or more $\color{brown}{\textsf{continuations}}$
 - zero or more $\color{brown}{\textsf{data blocks}}$

The $\color{brown}{\textsf{object descriptor}}$ is the only required piece of information that
describes the object.

For cases where the $\color{brown}{\textsf{descriptor}}$ is not enough or additional metadata
is added, the $\color{brown}{\textsf{descriptor}}$ can be
continued or extended with a $\color{brown}{\textsf{continuation}}$.

$\color{brown}{\textsf{Continuations}}$ always live in the same $\color{brown}{\textsf{stream}}$
where its $\color{brown}{\textsf{object descriptor}}$ lives.

An $\color{brown}{\textsf{object}}$ may require much more space that its $\color{brown}{\textsf{descriptor}}$ can offer
to store its data. This is stored in $\color{brown}{\textsf{data blocks}}$.

## Streams

A $\color{brown}{\textsf{stream}}$ is a ordered sequence of $\color{brown}{\textsf{object descriptors}}$ and their
$\color{brown}{\textsf{continuations}}$.

All the $\color{brown}{\textsf{objects}}$ belongs to one and only one $\color{brown}{\textsf{stream}}$.

A $\color{brown}{\textsf{stream}}$ has two components:

 - a $\color{brown}{\textsf{stream descriptor}}$
 - zero or more $\color{brown}{\textsf{data blocks}}$

The $\color{brown}{\textsf{data blocks}}$ of a $\color{brown}{\textsf{stream}}$ contains the ordered sequence of
$\color{brown}{\textsf{object descriptors}}$ and their $\color{brown}{\textsf{continuations}}$.

# Specification

All the present structures in this RFC are the $\color{brown}{\textsf{structures in-disk}}$ that form the
$\color{teal}{\textsf{.xoz}}$ file.

They are:

 - aligned to 1 byte
 - numbers are in little endian

## Data Block

$\color{brown}{\textsf{Data blocks}}$ are the basic unit of allocated space to be used. With the
exception of the $\color{brown}{\textsf{trailer}}$, anything is stored in a $\color{brown}{\textsf{data block}}$.

The $\color{teal}{\textsf{.xoz}}$ file is divided into blocks of some fixed size: 1KB but other
power of 2 greater than 1KB could be used.

Each $\color{brown}{\textsf{data block}}$ allocated and in use is assigned to an $\color{brown}{\textsf{object}}$,
$\color{brown}{\textsf{stream}}$ or other structure.

A $\color{teal}{\textsf{.xoz}}$ file may be larger than the sum of the in-use blocks: the
library may had allocated more blocks which remain free.

The administration of the $\color{brown}{\textsf{data blocks}}$ is in charge of the
$\color{brown}{\textsf{block allocator}}$.

The mechanisms of the $\color{brown}{\textsf{block allocator}}$ are not part of this RFC.

### Block Number 0

The block number 0 is a special one and it cannot be accessed, pointed
to, reused or freed.

It is exclusively used to store the $\color{brown}{\textsf{header}}$ and other important
main structures: $\color{brown}{\textsf{free map}}$, $\color{brown}{\textsf{free ids}}$ and the $\color{brown}{\textsf{layout}}$.

```cpp
struct xoz_hdr_t {
    uint8_t magic[4];   // "XOZ" followed by NUL

    uint8_t blk_sz_order;

    uint64_t repo_sz;
    uint64_t trailer_sz;

    uint32_t blk_total_cnt;
    uint32_t blk_init_cnt;
};
```

### Free Map

The $\color{brown}{\textsf{block allocator}}$ needs to know which blocks are in-use and which are
free.

The $\color{brown}{\textsf{free map}}$ contains a snapshot of the block usage so the
$\color{brown}{\textsf{block allocator}}$ is not required to scan the entire file and detect
heuristically which blocks are free and which aren't.

```cpp
struct free_blk_map_t {
    uint32_t next_blk_nr;

    uint16_t free_blks_extcnt;
    struct extent_t free_blks_exts[/* free_blks_extcnt */];
};
```

The $\color{teal}{\textsf{next}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ is the block number of the next block that expands
and continues the $\color{brown}{\textsf{free map}}$. If it is zero, no more blocks
are needed to complete the $\color{brown}{\textsf{free map}}$.

$\color{teal}{\textsf{free}\textunderscore \textsf{blks}\textunderscore \textsf{extcnt}}$ counts how many entries the following $\color{teal}{\textsf{free}\textunderscore \textsf{blks}\textunderscore \textsf{exts}}$
array has.
Note that this $\color{teal}{\textsf{free}\textunderscore \textsf{blks}\textunderscore \textsf{extcnt}}$ is $\color{teal}{\textsf{uint16}\textunderscore \textsf{t}}$ and not $\color{teal}{\textsf{uint8}\textunderscore \textsf{t}}$ as it is
defined in $\color{teal}{\textsf{struct ext}\textunderscore \textsf{arr}\textunderscore \textsf{t}}$.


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
    uint8_t extcnt;
    struct extent_t exts[/* extcnt */];
}
```

The $\color{teal}{\textsf{extcnt}}$ is $\color{brown}{\textsf{fixed}}$ at the moment of the creation, so the size of
$\color{teal}{\textsf{struct ext}\textunderscore \textsf{arr}\textunderscore \textsf{t}}$ is known.

It is possible to $\color{brown}{\textsf{pre-allocate}}$ more blocks than the required, just
having a larger $\color{brown}{\textsf{extent}}$ or an extra $\color{brown}{\textsf{extent}}$ in the array.

This enables room for growing at the expense of wasting unused space.

Therefore the exact byte count/size/length of useful data is defined
elsewhere and dependent of the type of the $\color{brown}{\textsf{object}}$ , $\color{brown}{\textsf{stream}}$ or
similar.

A $\color{teal}{\textsf{blk}\textunderscore \textsf{nr}}$ and $\color{teal}{\textsf{blk}\textunderscore \textsf{cnt}}$ of zeros means that that $\color{brown}{\textsf{extent}}$ is inactive.
Because $\color{teal}{\textsf{extcnt}}$ says how many entries the $\color{teal}{\textsf{exts}}$ array has, this is the
only way to signal that an entry (an $\color{brown}{\textsf{extent}}$) should be skipped.

### Page index



## Object

Any object share a common header:

```cpp
struct obj_hdr_t {
    uint16_t type; // bits: <DCRR RRTT TTTT TTTT>
    uint32_t id;
};
```

Each object is identified uniquely by its $\color{teal}{\textsf{id}}$.

The most significant bits of $\color{teal}{\textsf{type}}$ have a special purposes:

 - The MSB says if the object is alive (0) or dead (1)
 - The next bit says if the object is an ordinary
object (0) or if it is a $\color{brown}{\textsf{continuation}}$ (1).
 - The next 4 bits are reserved.
 - The remaining 10 bits encode the type of the object.


The $\color{teal}{\textsf{type}}$ of an object defines how to interpret the rest of the fields
of $\color{teal}{\textsf{struct obj}\textunderscore \textsf{hdr}\textunderscore \textsf{t}}$ and possibly the bytes $\color{brown}{\textsf{after}}$ the structure.

$\color{teal}{\textsf{.xoz}}$ supports different types of objects which are defined below.


### Stroke Objects

The stroke objects are defined as:

```cpp
struct desc_stroke_t {
    struct obj_hdr_t;
    uint32_t color_rgba;

    struct ext_arr_t;
};
```

Data blocks pointed by the extents store the following:

```cpp
struct data_stroke_t {
    uint16_t flags;  // bits: <FFFF CCCC PPPP TTTT>
    uint32_t pointcnt;
    float coords[/* (2 * pointcnt + 1) or (3 * pointcnt - 1) */];
};
```

 - bits 0 to 3 (mask 0x000F) encode the $\color{brown}{\textsf{tool}}$ used to draw the stroke:
currently $\color{teal}{\textsf{pen}}$ (0), $\color{teal}{\textsf{highlighter}}$ (1) and $\color{teal}{\textsf{eraser}}$ (2). The bit pattern $\color{teal}{\textsf{1111}}$
(15) is reserved.

 - bits 4 to 7 (mask 0x00F0) encode the style or $\color{brown}{\textsf{pattern}}$ of the stroke:
currently $\color{teal}{\textsf{solid}}$ (0), $\color{teal}{\textsf{dot}}$ (1), $\color{teal}{\textsf{dashdot}}$ (2), $\color{teal}{\textsf{dash}}$ (3). The bit
pattern $\color{teal}{\textsf{1110}}$ (14) means that it is a $\color{brown}{\textsf{custom style/pattern}}$ and it is defined
in the $\color{brown}{\textsf{continuation}}$ $\color{teal}{\textsf{struct cont}\textunderscore \textsf{stroke}\textunderscore \textsf{pattern}\textunderscore \textsf{t}}$. The bit pattern $\color{teal}{\textsf{1111}}$ (15) is reserved.

 - bits 8 to 11 (mask 0x0F00) encode the $\color{brown}{\textsf{cap-style}}$ of the stroke:
currently $\color{teal}{\textsf{butt}}$ (0), $\color{teal}{\textsf{round}}$ (1) and $\color{teal}{\textsf{square}}$ (2). The bit pattern $\color{teal}{\textsf{1111}}$
(15) is reserved.

 - bits 12 to 17 (mask 0xF000) encode the $\color{brown}{\textsf{fill transparency}}$ of the stroke: it is
interpreted as an $\color{teal}{\textsf{uint8}\textunderscore \textsf{t}}$ number with 1 being a fill nearly transparent
and 255 a fill fully opaque. The bit pattern $\color{teal}{\textsf{0000}}$ (0) means no fill at
all.

**TODO:** explain about the continuations for a stroke to define
$\color{brown}{\textsf{custom}}$ style patterns.

### Resources

Resources are objects that can be $\color{brown}{\textsf{referenced}}$ by zero, one
or more objects.

```cpp
struct resource_t {
    struct obj_hdr_t hdr;
    uint32_t refcnt;

    uint8_t extcnt;
    struct extent_t exts[/* extcnt */];
};
```

The $\color{teal}{\textsf{refcnt}}$ field tracks how many other objects are referencing this
resource.

This RFC does not mandates what to do with a resource with a $\color{teal}{\textsf{refcnt}}$
of zero.

The application may decide to delete the resource to release space
**but** it may also delete data that the user may not be
able to recover later.



```cpp
struct res_font_t {
};
```


## Object's Continuations

As said any object may require more information or be extended in
someway beyond what its $\color{brown}{\textsf{descriptor}}$ offer.

An $\color{brown}{\textsf{object continuation}}$ is an structure that looks like an ordinary
object but with the most significant bit of $\color{teal}{\textsf{type}}$ field set to 1.

The $\color{teal}{\textsf{id}}$ of $\color{teal}{\textsf{struct obj}\textunderscore \textsf{hdr}\textunderscore \textsf{t}}$ is reinterpreted not as the $\color{teal}{\textsf{id}}$ of the
continuation but the $\color{teal}{\textsf{id}}$ of the object that this continuation is
extending.

#### More Extents

The $\color{brown}{\textsf{continuation}}$ adds $\color{teal}{\textsf{extcnt}}$ additional extents to the object. The
interpretation of the data blocks is up to the original object.

```cpp
struct cont_more_extents_t {
    struct obj_hdr_t;

    uint8_t extcnt;
    struct extent_t exts[/* extcnt */];
};
```

If an $\color{brown}{\textsf{object descriptor}}$ has a $\color{teal}{\textsf{struct ext}\textunderscore \textsf{arr}\textunderscore \textsf{t}}$ with an $\color{teal}{\textsf{extcnt}}$
of 2, let's say $\color{teal}{\textsf{[A, B]}}$, if a following $\color{teal}{\textsf{struct cont}\textunderscore \textsf{more}\textunderscore \textsf{extents}\textunderscore \textsf{t}}$
adds 3 additional extents $\color{teal}{\textsf{[C, D, E]}}$, then the $\color{brown}{\textsf{data blocks}}$ of the object
are described by the extents $\color{teal}{\textsf{[A, B, C, D, E]}}$, in that order.

More than one $\color{teal}{\textsf{struct cont}\textunderscore \textsf{more}\textunderscore \textsf{extents}\textunderscore \textsf{t}}$ can be used to extend
the same $\color{brown}{\textsf{object}}$.


#### Stroke's Non-Standard Pattern

A $\color{brown}{\textsf{stroke}}$ may be draw using a non-standard pattern. This pattern is
defined as a array of $\color{teal}{\textsf{valuecnt}}$ values which interpretation is
based on $\color{teal}{\textsf{pattern}\textunderscore \textsf{type}}$ and it is up to the application.

```cpp
struct cont_stroke_pattern_t {
    struct obj_hdr_t;

    uint8_t pattern_type;
    uint8_t valuecnt;
    float values[/* valuecnt */];
};
```

#### Audio Attachment

**TODO:** this requires more thought

Any object can have one or more audio attached. On user request,
Xournal++ can then play it.

```cpp
struct cont_audio_attach_t {
    struct obj_hdr_t;

    uint32_t iobj_audio;
};
```


## Stream

### Stream Descriptor

```cpp
struct desc_stream_t {
    uint32_t last_blk_nr;
    uint16_t offset;

    uint8_t extcnt; // extcnt >= 2
    struct extent_t exts[/* extcnt */];
};
```

The $\color{teal}{\textsf{last}\textunderscore \textsf{blk}\textunderscore \textsf{nr}}$ and $\color{teal}{\textsf{offset}}$ indicate the block and offset within of
the last entry added to the $\color{brown}{\textsf{stream}}$ so it is not required to scan
entirely.

On load, the library may read the next few bytes and check that they are
zeros just to confirm it is at the end of the $\color{brown}{\textsf{stream}}$.

The $\color{teal}{\textsf{extcnt}}$ of a $\color{brown}{\textsf{stream}}$ should be equal or greater than 2. This makes
room for at least 2 entries in the array $\color{teal}{\textsf{exts}}$ even if they are zero'd
so the $\color{brown}{\textsf{stream}}$ can grow and add more $\color{brown}{\textsf{data blocks}}$ without requiring
changes in its $\color{brown}{\textsf{descriptor}}$.



### Reordering

The application is in its own right to reorder the $\color{brown}{\textsf{objects}}$ of
a $\color{brown}{\textsf{stream}}$, this RFC does not put any restriction on that.

The restrictions on the reordering are for any possible reordering
that the $\color{brown}{\textsf{library}}$ may do (not the application).

Let be a $\color{brown}{\textsf{stream}}$ with two objects $\color{teal}{\textsf{A}}$ and $\color{teal}{\textsf{B}}$ where $\color{teal}{\textsf{A}}$ and $\color{teal}{\textsf{B}}$
are $\color{brown}{\textsf{object descriptors}}$ or the first $\color{teal}{\textsf{struct desc}\textunderscore \textsf{moved}\textunderscore \textsf{downstream}\textunderscore \textsf{t}}$
$\color{brown}{\textsf{descriptors}}$.

If $\color{teal}{\textsf{A}}$ is before than $\color{teal}{\textsf{B}}$
(schematically $\color{teal}{\textsf{[.. A .. B ..]}}$), then the library guarantee that if a
reordering happen, the $\color{brown}{\textsf{relative order}}$ between the objects
$\color{brown}{\textsf{will not change}}$.

In other words, $\color{teal}{\textsf{A}}$ will still be before $\color{teal}{\textsf{B}}$.

For $\color{brown}{\textsf{continuations}}$ something similar applies: if an object $\color{teal}{\textsf{A}}$ has 2
$\color{brown}{\textsf{continuations}}$ $\color{teal}{\textsf{a1}}$ and $\color{teal}{\textsf{a2}}$ and $\color{teal}{\textsf{a1}}$ is before $\color{teal}{\textsf{a2}}$, then the library
guarantees that if a reordering happen, $\color{teal}{\textsf{A}}$ will still be before $\color{teal}{\textsf{a1}}$
and $\color{teal}{\textsf{a1}}$ will still be before $\color{teal}{\textsf{a2}}$
(schematically $\color{teal}{\textsf{[.. A .. a1 .. a2..]}}$)

The library also must guarantee that any $\color{brown}{\textsf{continuation}}$ of an $\color{brown}{\textsf{object}}$
appear after the $\color{brown}{\textsf{object descriptor}}$ or after its first
$\color{teal}{\textsf{struct desc}\textunderscore \textsf{moved}\textunderscore \textsf{downstream}\textunderscore \textsf{t}}$ $\color{brown}{\textsf{descriptor}}$.

These rules guarantee that when the library read the $\color{brown}{\textsf{stream}}$ in order
it will find first or the $\color{brown}{\textsf{object descriptor}}$ or its `struct
desc_moved_downstream_t` $\color{brown}{\textsf{descriptor}}$ and only then its continuations.

The relative order preserved can be used by the application to encode
the rendering order for example.

### Compaction

The library should track how many $\color{brown}{\textsf{zombies objects}}$ a $\color{brown}{\textsf{stream}}$ has (dead but not
removed), how many $\color{brown}{\textsf{zero'd holes}}$ has (dead objects that were removed)
and how many bytes are not reclaimed.

This not reclaimed space comes from space wasted in $\color{brown}{\textsf{zombies}}$ and
$\color{brown}{\textsf{zero'd holes}}$ inside the $\color{brown}{\textsf{stream}}$ but also comes from the $\color{brown}{\textsf{data blocks}}$ of dead
objects and from their $\color{brown}{\textsf{continuations}}$.

If the $\color{brown}{\textsf{stream}}$ grows beyond certain threshold, the library may do a $\color{brown}{\textsf{compaction}}$:
a full scan and rewrite of the $\color{brown}{\textsf{stream}}$.

This RFC does not defines exactly how or when.


# Backwards Compatibility

The new $\color{teal}{\textsf{.xoz}}$ is not backward compatible and it cannot be read by
previous versions of Xournal++.

$\color{teal}{\textsf{.xoz}}$-aware versions of Xournal++ should be able to read $\color{teal}{\textsf{.xopp}}$ so a
migration from $\color{teal}{\textsf{.xopp}}$ to $\color{teal}{\textsf{.xoz}}$ can be made by Xournal++ without any
user intervention (except upgrading Xournal++).

It may be theoretically possible to write $\color{teal}{\textsf{.xopp}}$ files in such a way
that a $\color{teal}{\textsf{.xoz}}$ is embedded inside.

$\color{teal}{\textsf{.xoz}}$-non-aware versions of Xournal++ would read/write $\color{teal}{\textsf{.xopp}}$ files
as usual ignoring the $\color{teal}{\textsf{.xoz}}$ content; $\color{teal}{\textsf{.xoz}}$-aware would require to read
once the modifications in the $\color{teal}{\textsf{.xopp}}$ part and translate them to the $\color{teal}{\textsf{.xoz}}$
on loading.

None of this was thoroughly thought-out however: this RFC does not
explore this any further and it should not be considered for granted
that it may be implemented in the future.

# Security Implications

The proposed $\color{teal}{\textsf{.xoz}}$ does not introduce any additional security
implication with respect the current $\color{teal}{\textsf{.xopp}}$ format.

We should take care and defenses against possible
malicious $\color{teal}{\textsf{.xoz}}$ files:

 - any $\color{teal}{\textsf{size}}$/$\color{teal}{\textsf{length}}$-like fields may trigger the parser to
reserve huge amount of memory for "very large" objects.
 - objects have references to other objects, the parser should protect
itself against recursive cycles.

# Integration Roadmap

The author proposes the following milestones

 1) Implement a working $\color{teal}{\textsf{.xoz}}$ library (but perhaps not fully optimized)
 2) Refactor $\color{teal}{\textsf{LoadHandler}}$ and $\color{teal}{\textsf{SaveHandler}}$ to delegate everything to a
    $\color{teal}{\textsf{.xopp}}$ library. $\color{teal}{\textsf{LoadHandler}}$ and $\color{teal}{\textsf{SaveHandler}}$ will still
    load/save an entire $\color{teal}{\textsf{.xopp}}$ file but most of the code will be behind
    the library
 3) Integrate $\color{teal}{\textsf{.xoz}}$ library and make it accessible from $\color{teal}{\textsf{LoadHandler}}$
    and $\color{teal}{\textsf{SaveHandler}}$.

With milestone 3, Xournal++ will be able to read and write both $\color{teal}{\textsf{.xopp}}$
and $\color{teal}{\textsf{.xoz}}$ files. Being still $\color{teal}{\textsf{.xopp}}$ the default but the user will
allowed to change it.

We can configure the save-on-crash and backup systems to write both
$\color{teal}{\textsf{.xopp}}$ and $\color{teal}{\textsf{.xoz}}$ just in case.

When we have confidence, we can change the default to $\color{teal}{\textsf{.xoz}}$.

This is the most sensible phase as it requires the user to upgrade
their Xournal++ versions and start migrating the files.

People may have different devices with different versions and they may
not be able to upgrade all of them. If an user has a single pre-$\color{teal}{\textsf{.xoz}}$
version, the user will probably not want to switch to $\color{teal}{\textsf{.xoz}}$.

Adoption of $\color{teal}{\textsf{.xoz}}$ will take time so releasing a Xournal++ version with
support fo $\color{teal}{\textsf{.xoz}}$ as soon as possible is important.

In the meantime, we can work on a better integration. After milestone 3
Xournal++ still loads and saves the entire $\color{teal}{\textsf{.xoz}}$ file, not taking
advantage of the random access and in-place writing.

The next milestones would be:

 4) Design a $\color{brown}{\textsf{page management (PM)}}$ layer on top of $\color{teal}{\textsf{.xoz}}$: Xournal++ will
 assume that all the pages are loaded in memory (as today) but it will
 not.
 On request, the PM will load the page from $\color{teal}{\textsf{.xoz}}$; on memory pressure
 or timeout the PM will offload the page saving it on disk.
 5) Implement and integrate the page management.

The last milestones are the ones that will enable Xournal++ to take full
advantage of $\color{teal}{\textsf{.xoz}}$ and they can be developed in the meantime the users
slowly upgrade and migrate to $\color{teal}{\textsf{.xoz}}$.

# How to Teach This

Once $\color{teal}{\textsf{.xoz}}$ gets integrated and a $\color{teal}{\textsf{.xoz}}$-aware Xournal++ version gets released,
we should document in the webpage about the new format.

Users having at least one pre-$\color{teal}{\textsf{.xoz}}$ version should stick to $\color{teal}{\textsf{.xopp}}$
format until they can upgrade.

$\color{teal}{\textsf{.xoz}}$-aware Xournal++ versions will be able to convert $\color{teal}{\textsf{.xopp}}$ files
into $\color{teal}{\textsf{.xoz}}$.

Xournal++ developers and contributors that wants to know more about the
library are encouraged to read this RFC.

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

This is how PDF works but as explained in the previous section, this
strategy generates too large files and forces the application to wait
for reading the entire file on open.

The append-only journal-like strategy is applied to $\color{brown}{\textsf{streams}}$ to get
most of the benefices but with bounded defects.

# Open Issues / Questions

## Block Size

Larger block size means much smaller and fewer $\color{brown}{\textsf{extents}}$, useful for
storing large embedded files, like images.

On the other hand it means more wasted space due internal fragmentation.
This is specially true for small objects like texts.

The author believes that a block size of 1KB is the sweet spot but more
experimentation is required.

Sub-block allocation is possible too to mitigate the internal
fragmentation (but trading it with external fragmentation).

## Block Alignment

This RFC does not mandate the begin of a block to be aligned to any
particular number. When the $\color{teal}{\textsf{.xoz}}$ starts at the begin of the file, each
block will be naturally aligned to its size.

Should we check this?

## Inline Data

For $\color{brown}{\textsf{small objects}}$ like texts, it may be better to store the data
within the $\color{brown}{\textsf{descriptor}}$ or one of its $\color{brown}{\textsf{continuation}}$ to avoid
fragmentation.

By how much?

## Reference Count

Global objects have a reference count to know if it is safe to deleted
or not.

Should the non-global objects have a reference count too?

The author couldn't think in a use-case to justify it but the PDF format
apparently allows to do it.

## Minimum Extent Count for Stream

This RFC proposes a minimum of 2 $\color{brown}{\textsf{extents}}$ to hold all the
$\color{brown}{\textsf{data blocks}}$ of a $\color{brown}{\textsf{stream}}$ with the expectation to be enough
and avoid any reallocation or expansion.

Will be this enough?

## Stream-Local Objects' IDs

The RFC uses object ids that are unique globally: all the objects of all
the streams including global objects have an unique id.

This requires 32 bits (but possibly fewer bits are ok).

Should $\color{brown}{\textsf{objects}}$ living in a $\color{brown}{\textsf{stream}}$ have an id unique within that $\color{brown}{\textsf{stream}}$
but not globally?

We may save 1 byte or 2 per object.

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

## Infinite Pages

$\color{teal}{\textsf{.xoz}}$ does not handle in any way this but it should be.

## Merge of $\color{teal}{\textsf{.xoz}}$ Files

There are a few tickets and tools of users merging $\color{teal}{\textsf{.xopp}}$ files for
different reasons:

 - [issue #2816](https://github.com/xournalpp/xournalpp/issues/2816)
 - [xopp-merger-app](https://github.com/MrPancakes39/xopp-merger-app)
 - [xoppmerge](https://github.com/sergeigribanov/xoppmerge)
 - [xopp-merger-GUI](https://github.com/afonsosousah/xopp-merger-GUI/blob/main/Form1.cs)
 - [XOPP_Functions](https://github.com/Leonardo0101/XOPP_Functions)
 - [xopp-merger-cli](https://github.com/MrPancakes39/xopp-merger-cli)

Other users had created tools to manipulate the data inside $\color{teal}{\textsf{.xopp}}$:
 - [extract_formulas](https://github.com/Lautron/xopp2latex/blob/master/extract_formulas.py)

$\color{teal}{\textsf{.xoz}}$ probably should handle this case or at least not block other
solutions.

## $\color{teal}{\textsf{.xoz}}$ Embedded in a PDF

The $\color{teal}{\textsf{.xoz}}$ format will support embed PDF what if we do the other way around:
that $\color{teal}{\textsf{.xoz}}$ be embedded $\color{brown}{\textsf{into}}$ a PDF.

The author thinks that it is possible to do it:

 - contrary to popular belief, the PDF can be updated so a $\color{teal}{\textsf{.xoz}}$ could
be added and eventually updated.
 - the $\color{teal}{\textsf{.xoz}}$ format does not hardcode any file offset: anything is in
terms of block numbers and offsets within the block.

It is not clear if worth it but it should be possible.

## Compression

A compression could be applied to the $\color{brown}{\textsf{data blocks}}$ of a $\color{brown}{\textsf{object}}$ based on its $\color{brown}{\textsf{type}}$.

The same compression context could be reused to compress $\color{brown}{\textsf{text objects}}$
from the same $\color{brown}{\textsf{stream}}$ so it can be achieved better compression ratios
compared with compressing each $\color{brown}{\textsf{text object}}$ separately.

For binary embedded files the library
could try to compress it once and if the compression ratio worth it, it
may decide to leave it compressed or not, trading off space by CPU time.

What compression algorithm(s) use, if any, it open to research.

## Transformations

Currently on a rotation or scale, Xournal++ computes the final stroke's points
or image and save it as is as a new stroke/image.

It could be possible with the new $\color{teal}{\textsf{.xoz}}$ format to add transformations:
the strokes/images are stored without any rotation/scale applied and
such transformation is annotated.

The application would apply such transformation each time the object is
read.

Would be this useful? We can avoid rewriting the whole stroke/image on a
simple rotation/scape. More over we can preserve the original data and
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

The author consideres that this must be resolved and taken into account
before releasing the file format.

# Forward and Backward Compatibility

This RFC mandates that certain bits across certain structures are
reserved for future uses. $\color{brown}{\textsf{Continuations}}$ is a mechanism to add or patch
an $\color{brown}{\textsf{object}}$.

Older version of Xournal++ (but aware of the new $\color{teal}{\textsf{.xoz}}$ format) should
safely fallback.

Is this enough?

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






The implementation is an $\color{brown}{\textsf{append-only}}$ stream:

 - modification of $\color{brown}{\textsf{object descriptors}}$ is allowed if they can be do it
   $\color{brown}{\textsf{in-place}}$ (without requiring displacements)
 - deletion of $\color{brown}{\textsf{object descriptors}}$ is achieved marking $\color{brown}{\textsf{in-place}}$
   the deletion (see $\color{teal}{\textsf{struct obj}\textunderscore \textsf{hdr}\textunderscore \textsf{t}}$) or overwriting the
   $\color{brown}{\textsf{descriptors}}$ with zeros.
 - modifications that cannot be done $\color{brown}{\textsf{in-place}}$ or via $\color{brown}{\textsf{continuations}}$,
   the original $\color{brown}{\textsf{descriptor}}$ is replaced with a
   $\color{teal}{\textsf{struct desc}\textunderscore \textsf{moved}\textunderscore \textsf{downstream}\textunderscore \textsf{t}}$
   and the modified $\color{brown}{\textsf{descriptor}}$ is appended at the end of the $\color{brown}{\textsf{stream}}$

The library may run a $\color{brown}{\textsf{compaction}}$ if detects that a significant
amount of space can be recovered.

# Rationale

## Object and Stream Descriptors

The reason behind having separated the $\color{brown}{\textsf{descriptor}}$ from the $\color{brown}{\textsf{object}}$'s
or $\color{brown}{\textsf{stream}}$'s main body is because we can store there attributes
that are likely to be changed.

To mention a few examples:

 - strokes' and texts' color
 - strokes', texts' and images' position (x and y)

Having them in a $\color{brown}{\textsf{descriptor}}$ allow to do only a $\color{brown}{\textsf{tiny update in-place}}$
with the possibility of modifying several $\color{brown}{\textsf{descriptors}}$ of the
same $\color{brown}{\textsf{stream}}$ all at once (because they would be probably in the
same $\color{brown}{\textsf{stream}}$'s $\color{brown}{\textsf{data block}}$).

If these attributes where in a $\color{brown}{\textsf{data block}}$, would require an additional
lookup (from the $\color{brown}{\textsf{descriptor}}$ to the $\color{brown}{\textsf{data block}}$) and would definitely
require accessing and modifying several blocks.

## Append-only Streams

Xournal++ has only a few object types:

 - stroke
 - text
 - image
 - teximage
 - embedded file

All of them, except text, are of fixed size: once known the size will
not change.

This allows to allocate the exact count of $\color{brown}{\textsf{data blocks}}$ and $\color{brown}{\textsf{extents}}$
required and having the $\color{brown}{\textsf{descriptor}}$ of a fixed size
(see $\color{teal}{\textsf{struct desc}\textunderscore \textsf{stroke}\textunderscore \textsf{t}}$ for an example).

Nothing needs to be expanded so everything can be consecutively written
without padding and without worrying to reserve some slack space for
growing.

The library would require to read the entire $\color{brown}{\textsf{stream}}$ once and optionally
build an $\color{brown}{\textsf{index}}$ for direct random access to each $\color{brown}{\textsf{object descriptor}}$.

And keeping the index updated, where the indexed entries don't move,
is much simpler.

Such index enables modifications of common attributes like color
and position to be done $\color{brown}{\textsf{in-place}}$.

The author believes that most of the changed done by the users
are mostly creation of new objects and modification such translations
of existing ones. For this an $\color{brown}{\textsf{append-only}}$ structure fits well.

On deletion, deleted $\color{brown}{\textsf{objects}}$ are marked or zero'd leaving $\color{brown}{\textsf{"holes"}}$
in the $\color{brown}{\textsf{stream}}$ which will not be filled until a $\color{brown}{\textsf{stream compaction}}$.

The $\color{brown}{\textsf{append-only}}$ implementation trades off speed by space (wasted
in fragmentation).

The author believes that this use case is less frequent than
the rest and the benefits and simplicity of the $\color{brown}{\textsf{append-only}}$ implementation
compensate the temporal fragmentation.

## Moved downstream

For text objects the thing may be different: they may grow or shrink in size
and they are small enough to not be worth of spending $\color{brown}{\textsf{full data blocks}}$
on them.

In this case it may be better to store the text inside the $\color{brown}{\textsf{descriptor}}$
(aka $\color{brown}{\textsf{inline data}}$) but it is an open question yet.

A general solution is to replace the $\color{brown}{\textsf{text descriptor}}$ with a special
$\color{brown}{\textsf{descriptor}}$ that signals that the object was moved downstream:
$\color{teal}{\textsf{struct desc}\textunderscore \textsf{moved}\textunderscore \textsf{downstream}\textunderscore \textsf{t}}$.

Then, the modified (and possibly larger) $\color{brown}{\textsf{text object}}$ is appended at
the end of the $\color{brown}{\textsf{stream}}$.

This $\color{brown}{\textsf{preserves}}$ the original ordering of the objects in the $\color{brown}{\textsf{stream}}$.

