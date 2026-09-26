# JFS Documentation

## Overview

**JFS (Journaled File System)** is a 64-bit, extent-based, journaling filesystem originally developed by IBM. The Linux implementation was released as open source and became part of the Linux kernel.

JFS was designed around several major goals:

* fast crash recovery through metadata journaling;
* scalable filesystems and large files;
* extent-based file allocation;
* B+ trees for file extents and large directories;
* dynamic inode allocation;
* efficient block allocation;
* support for sparse files;
* relatively compact on-disk metadata.

JFSfuse is a Rust implementation of the JFS filesystem intended to provide access to JFS volumes through FUSE, with FreeBSD as an important target.

The original JFS documentation remains useful because it describes the filesystem's **on-disk structures and algorithms**, rather than merely describing the Linux kernel implementation.

## Official JFS Documentation

The official JFS project documentation is archived at:

* [JFS for Linux](https://jfs.sourceforge.net/)
* [JFS project archive and releases](https://jfs.sourceforge.net/index2.html)

The archive contains the original JFS documentation, source releases, and `jfsutils` releases.

---

## Primary Documentation

### JFS Overview

**Steve Best, IBM — January 2000**

[Read JFS Overview (PDF)](https://jfs.sourceforge.net/project/pub/jfs.pdf)

This is the best introductory document for understanding the overall JFS architecture.

It covers:

* filesystem architecture;
* logical volumes;
* aggregates;
* filesets;
* files and directories;
* inodes;
* extent-based addressing;
* journaling;
* crash recovery;
* variable block sizes;
* dynamic inode allocation;
* directory organization;
* sparse and dense files;
* filesystem limits;
* filesystem creation and checking.

The paper explains the central JFS distinction between an **aggregate** and a **fileset**.

An aggregate is the filesystem-wide allocation and control domain. A fileset provides a filesystem namespace within an aggregate.

The document also explains the JFS journaling model and its emphasis on metadata recovery.

### JFS Layout

**Steve Best and Dave Kleikamp, IBM — May 2000**

[Read JFS Layout (PDF)](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)

This is the **most important reference for JFSfuse's on-disk implementation**.

It documents:

* partition layout;
* aggregate layout;
* allocation groups;
* filesets;
* extents;
* inodes;
* B+ trees;
* block allocation maps;
* inode allocation;
* fileset allocation inodes;
* regular files;
* symbolic links;
* directories;
* ACLs;
* extended attributes;
* streams.

The layout document should be used as the primary reference when auditing JFSfuse's on-disk structures.

### JFS Log

[JFS Log and Recovery Documentation (PDF)](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)

This document describes the JFS logging architecture and mechanisms used to make filesystem metadata recoverable after a crash.

Topics include:

* transaction processing;
* the JFS log;
* transaction manager;
* metadata logging;
* log records;
* commit processing;
* log replay;
* recovery;
* `logredo`;
* consistency guarantees.

It should be considered a primary reference when auditing:

```text
src/journal/
src/transaction.rs
```

---

## JFS Architecture

The basic JFS hierarchy can be represented as:

```text
Physical device / partition
        |
        v
     Aggregate
        |
        +-- Superblock(s)
        +-- Aggregate inode structures
        +-- Block allocation map
        +-- Journal
        +-- Allocation groups
        |
        v
     Fileset
        |
        +-- Fileset allocation map
        +-- Inodes
        +-- Directories
        +-- Regular files
        +-- Symbolic links
        +-- Extended attributes
```

JFS was designed to support multiple filesets within an aggregate, although the Linux JFS implementation normally operates with a single fileset.

---

## Blocks and Extents

JFS distinguishes between the device's physical I/O unit and the filesystem's allocation unit.

### Partition Block

The partition block is the smallest I/O unit supported by the underlying partition or device.

The original JFS documentation describes partition block sizes of:

```text
512
1024
2048
4096 bytes
```

### Aggregate Block

The aggregate block is the allocation unit used by JFS.

The aggregate block size may be:

```text
512
1024
2048
4096 bytes
```

but cannot be smaller than the partition block size.

This distinction is important to JFSfuse:

```text
FreeBSD device
      |
      v
StorageGeometry
      |
      +-- device sector size
      |
      v
JFS filesystem block
      |
      +-- filesystem allocation unit
```

JFSfuse should not assume that the device sector size and JFS filesystem block size are identical.

### Extents

JFS uses extent-based allocation.

Conceptually, an extent describes:

```text
logical offset
length
physical address
```

Regular-file extent information is maintained using an XTree B+ tree.

This is the basis of:

```text
src/btree/xtree.rs
```

---

## B+ Trees

JFS uses B+ trees for several important filesystem structures.

Important examples include:

* regular-file extent trees;
* large-directory trees;
* inode allocation structures;
* allocation metadata.

JFSfuse contains two particularly important B+ tree implementations:

```text
src/btree/xtree.rs
src/btree/dtree.rs
```

Conceptually:

```text
                 Inode
                   |
                   v
              XTree root
                   |
          +--------+--------+
          |                 |
          v                 v
       B+ tree           B+ tree
       index nodes       leaf nodes
          |                 |
          +--------+--------+
                   |
                   v
                Extents
```

Directories use a different B+ tree organization keyed by filename.

See:

* [JFS Overview](https://jfs.sourceforge.net/project/pub/jfs.pdf)
* [JFS Layout](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)

---

## Inodes

JFS uses persistent inodes to describe:

* regular files;
* directories;
* symbolic links;
* filesystem metadata objects.

An inode contains the attributes needed to describe an object and provides the starting point for locating its filesystem data.

JFS dynamically allocates inode storage rather than reserving a fixed inode table for the entire filesystem.

JFSfuse's primary inode implementation is:

```text
src/inode.rs
```

It should be considered together with:

```text
src/alloc/imap.rs
src/btree/xtree.rs
src/btree/dtree.rs
src/volume.rs
```

---

## Directories

JFS has two basic directory organizations.

### Small Directories

Small directories can store directory contents directly in the inode.

This avoids separate directory block allocation for small directories.

### Large Directories

Larger directories use a B+ tree keyed by filename.

This allows directory lookup, insertion, and deletion to remain efficient as the directory grows.

JFSfuse implements the directory tree in:

```text
src/btree/dtree.rs
```

Directory handling should therefore be considered separately from regular-file XTree handling.

---

## Block Allocation

JFS divides aggregate space into **allocation groups (AGs)**.

Allocation groups improve locality and scalability by grouping related allocations while distributing unrelated allocations throughout the aggregate.

The major allocation structures include:

```text
Aggregate
   |
   +-- Allocation groups
   |      |
   |      +-- block allocation information
   |
   +-- inode allocation information
```

JFSfuse's allocation implementation is primarily under:

```text
src/alloc/
    dmap.rs
    imap.rs
```

The original JFS documentation should be used when validating the algorithms and on-disk representation implemented by these modules.

---

## Journaling and Recovery

JFS is a journaling filesystem, with the journal primarily protecting filesystem metadata.

The basic model is:

```text
Filesystem operation
        |
        v
    Transaction
        |
        +-- metadata changes
        |
        v
      JFS Log
        |
        v
      Commit
        |
        v
    Filesystem
```

After a crash:

```text
Filesystem
    |
    v
Read journal
    |
    v
Replay committed transactions
    |
    v
Restore metadata consistency
```

The JFS documentation distinguishes metadata journaling from ordinary file data. Successful journal recovery therefore establishes filesystem structural consistency but does not mean that every user-data write was necessarily durable at the instant of a crash.

JFSfuse's corresponding implementation is:

```text
src/journal/
    logmgr.rs
    recovery.rs

src/transaction.rs
```

The [JFS Log documentation](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf) should be used as the primary conceptual reference when modifying these components.

---

## Sparse Files

JFS supports sparse files.

A sparse file can have a logical size much larger than its physically allocated data.

For example:

```text
Logical file:

0 -------------------------------- 100 MB
       |                    |
       |                    |
       allocated            hole
```

Reads from unallocated regions return zero-filled data.

This distinction is important for:

* `read`;
* `write`;
* `truncate`;
* extent lookup;
* `SEEK_DATA`;
* `SEEK_HOLE`;
* filesystem statistics.

JFSfuse must preserve the distinction between **logical file size** and **physically allocated extents**.

---

## Symbolic Links

JFS supports symbolic links.

The JFS layout documentation describes symbolic links as one of the filesystem object types represented in the on-disk format.

JFSfuse symbolic-link handling involves:

```text
inode
  |
  +-- object type
  +-- metadata
  +-- link contents
```

The interaction between short symbolic links, inline inode storage, and larger link contents should be verified against both the layout documentation and the Linux JFS implementation.

---

## Extended Attributes and ACLs

The JFS on-disk format includes structures for:

* access control lists;
* extended attributes;
* inode-associated metadata.

The layout document contains dedicated descriptions of ACL and extended-attribute representation.

This is important for JFSfuse because Linux and FreeBSD expose extended attributes through different APIs and namespace conventions.

The architecture should therefore distinguish:

```text
JFS on-disk EA representation
             |
             v
       JFSfuse abstraction
             |
       +-----+-----+
       |           |
       v           v
    Linux FUSE   FreeBSD FUSE
```

---

## Filesystem Limits

JFS is a 64-bit filesystem.

The documented limits depend on:

* filesystem block size;
* extent representation;
* inode structures;
* allocation structures;
* addressing limits.

The theoretical JFS limits should not automatically be treated as the practical limits of JFSfuse.

The effective limit is determined by several layers:

```text
JFS on-disk limits
        |
        v
Rust integer types
        |
        v
FUSE protocol
        |
        v
FreeBSD VFS/FUSE
        |
        v
Underlying device
```

Testing should distinguish **JFS format limits** from **FUSE/API limits**.

---

# JFSfuse Source Map

| JFS concept         | JFSfuse source                  |
| ------------------- | ------------------------------- |
| Superblock          | `src/types.rs`, `src/volume.rs` |
| Storage/device      | `src/storage/`                  |
| Device geometry     | `src/storage/geometry.rs`       |
| Aggregate geometry  | `src/volume.rs`                 |
| Block allocation    | `src/alloc/dmap.rs`             |
| Inode allocation    | `src/alloc/imap.rs`             |
| Inodes              | `src/inode.rs`                  |
| File extents        | `src/btree/xtree.rs`            |
| Directories         | `src/btree/dtree.rs`            |
| Journal             | `src/journal/`                  |
| Transactions        | `src/transaction.rs`            |
| Filesystem volume   | `src/volume.rs`                 |
| FUSE interface      | `src/fuse/`                     |
| Filesystem checking | `src/bin/jfsck.rs`              |
| Filesystem creation | `src/bin/newjfs.rs`             |
| Mount program       | `src/bin/mount.rs`              |

---

# Documentation-to-Implementation Cross Reference

A long-term goal should be to maintain a detailed cross-reference between the original JFS documentation and JFSfuse.

| Documentation topic  | JFSfuse implementation           | Status |
| -------------------- | -------------------------------- | ------ |
| Superblock           | `types.rs`, `volume.rs`          | Review |
| Aggregate layout     | `volume.rs`, `alloc/`            | Review |
| Allocation groups    | `alloc/dmap.rs`                  | Review |
| Inode map            | `alloc/imap.rs`                  | Review |
| Inode format         | `inode.rs`                       | Review |
| XTree                | `btree/xtree.rs`                 | Review |
| DTree                | `btree/dtree.rs`                 | Review |
| Directory entries    | `btree/dtree.rs`, `volume.rs`    | Review |
| Extended attributes  | `inode.rs`, `volume.rs`, `fuse/` | Review |
| Journaling           | `journal/`                       | Review |
| Transactions         | `transaction.rs`                 | Review |
| Recovery/logredo     | `journal/recovery.rs`            | Review |
| Sparse files         | `xtree.rs`, `volume.rs`          | Review |
| Directory operations | `dtree.rs`, `volume.rs`, `fuse/` | Review |
| Block allocation     | `dmap.rs`                        | Review |
| Inode allocation     | `imap.rs`                        | Review |
| Filesystem checking  | `jfsck.rs`                       | Review |

Suggested future status values:

* `Verified`
* `Partially implemented`
* `Missing`
* `Different by design`
* `Needs testing`

---

# Recommended Reading Order

For someone working on JFSfuse:

1. **JFS Overview**

   * architecture;
   * terminology;
   * journaling model;
   * aggregates and filesets;
   * filesystem objects.

2. **JFS Layout**

   * superblocks;
   * allocation groups;
   * inode maps;
   * block maps;
   * extents;
   * XTree;
   * DTree;
   * extended attributes.

3. **JFS Log**

   * transactions;
   * log records;
   * commit semantics;
   * recovery;
   * `logredo`.

4. **Linux JFS source**

   * implementation-specific details;
   * Linux VFS integration;
   * ioctl behavior;
   * mount semantics;
   * error handling.

The first three documents describe the filesystem itself. The Linux source describes one operating-system implementation of that filesystem.

---

# Official PDF References

* [JFS Overview — IBM, January 2000](https://jfs.sourceforge.net/project/pub/jfs.pdf)
* [JFS Layout — IBM, May 2000](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)
* [JFS Log — IBM/Linux Technology Center](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)

Additional historical material is available from the [JFS project archive](https://jfs.sourceforge.net/index2.html), including JFS Linux source releases and `jfsutils` releases.

---

# JFSfuse Documentation Goals

Future JFSfuse documentation should add dedicated pages for:

* [ ] JFS superblock format
* [ ] Aggregate layout
* [ ] Allocation groups
* [ ] Block allocation map / dmap
* [ ] Inode allocation map / imap
* [ ] Inode format
* [ ] XTree format and algorithms
* [ ] DTree format and algorithms
* [ ] Directory entry format
* [ ] Extended attributes
* [ ] ACLs
* [ ] Symbolic links
* [ ] Sparse files
* [ ] Journaling format
* [ ] Transaction model
* [ ] Log replay / recovery
* [ ] JFS error handling
* [ ] Linux JFS compatibility
* [ ] FreeBSD FUSE integration
* [ ] FUSE ioctl support
* [ ] JFS filesystem limits
* [ ] `jfsck` design
* [ ] `newjfs` filesystem creation
* [ ] JFSfuse test strategy

---

# Implementation Principle

JFSfuse should distinguish between:

1. **the JFS on-disk specification**;
2. **the Linux JFS implementation**;
3. **the FUSE interface**; and
4. **FreeBSD-specific filesystem/VFS behavior**.

The original JFS documentation is authoritative for understanding the on-disk format and filesystem algorithms, but Linux-specific behavior should not automatically be treated as part of the JFS format.

This distinction is particularly important for:

* ioctls;
* extended attributes;
* permissions;
* filesystem statistics;
* discard/TRIM;
* filesystem locking;
* FUSE behavior;
* error handling;
* mount semantics.

## Primary References

* [JFS project](https://jfs.sourceforge.net/)
* [JFS Overview (PDF)](https://jfs.sourceforge.net/project/pub/jfs.pdf)
* [JFS Layout (PDF)](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)
* [JFS Log (PDF)](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)
* [JFS project archive](https://jfs.sourceforge.net/index2.html)
