<html><head></head><body><h1>Welcome to the JFSfuse wiki!
JFS Documentation</h1><h2>Overview</h2><p><strong>JFS (Journaled File System)</strong> is a 64-bit, extent-based, journaling filesystem originally developed by IBM. The Linux implementation was released as open source and became part of the Linux kernel.</p><p>JFS was designed around several major goals:</p><ul><li><p>fast crash recovery through metadata journaling;</p></li><li><p>scalable filesystems and large files;</p></li><li><p>extent-based file allocation;</p></li><li><p>B+ trees for file extents and large directories;</p></li><li><p>dynamic inode allocation;</p></li><li><p>efficient block allocation;</p></li><li><p>support for sparse files;</p></li><li><p>relatively compact on-disk metadata.</p></li></ul><p>JFSfuse is a Rust implementation of the JFS filesystem intended to provide access to JFS volumes through FUSE, with FreeBSD as an important target.</p><p>The original JFS documentation remains useful because it describes the filesystem's <strong>on-disk structures and algorithms</strong>, rather than merely describing the Linux kernel implementation.</p><p>The official JFS project documentation is archived at:</p><ul><li><p><a href="https://jfs.sourceforge.net/">JFS for Linux</a></p></li><li><p><a href="https://jfs.sourceforge.net/index2.html">JFS project archive and releases</a></p></li></ul><p>The SourceForge archive contains JFS and <code inline="">jfsutils</code> releases dating back to the original development versions and continuing through the 1.1.x series.</p><hr><h2>Primary JFS Documentation</h2><h3>JFS Overview</h3><p><strong>Steve Best, IBM — January 2000</strong></p><p><a href="https://jfs.sourceforge.net/project/pub/jfs.pdf">JFS Overview — PDF</a></p><p>This is the best introductory document for understanding the overall JFS architecture.</p><p>It covers:</p><ul><li><p>filesystem architecture;</p></li><li><p>logical volumes;</p></li><li><p>aggregates;</p></li><li><p>filesets;</p></li><li><p>files and directories;</p></li><li><p>inodes;</p></li><li><p>extent-based addressing;</p></li><li><p>journaling;</p></li><li><p>crash recovery;</p></li><li><p>variable block sizes;</p></li><li><p>dynamic inode allocation;</p></li><li><p>directory organization;</p></li><li><p>sparse and dense files;</p></li><li><p>filesystem limits;</p></li><li><p>filesystem creation and checking.</p></li></ul><p>The paper explains the central JFS distinction between an <strong>aggregate</strong> (the filesystem's overall allocation pool and control structures) and a <strong>fileset</strong> (the mountable filesystem hierarchy).</p><p>It also explains that JFS metadata is journaled as transactions and that recovery replays the log rather than requiring a complete filesystem scan after every crash. JFS logging is primarily concerned with metadata; ordinary file data is not fully protected by the metadata journal.</p><h3>JFS Layout</h3><p><strong>Steve Best and Dave Kleikamp, IBM — May 2000</strong></p><p><a href="https://jfs.sourceforge.net/project/pub/jfslayout.pdf">JFS Layout — PDF</a></p><p>This is the <strong>most important reference for JFSfuse's on-disk implementation</strong>.</p><p>It documents:</p><ul><li><p>partition layout;</p></li><li><p>aggregate layout;</p></li><li><p>allocation groups;</p></li><li><p>filesets;</p></li><li><p>extents;</p></li><li><p>inodes;</p></li><li><p>B+ trees;</p></li><li><p>block allocation maps;</p></li><li><p>inode allocation;</p></li><li><p>fileset allocation inodes;</p></li><li><p>regular files;</p></li><li><p>symbolic links;</p></li><li><p>directories;</p></li><li><p>ACLs;</p></li><li><p>extended attributes;</p></li><li><p>streams.</p></li></ul><p>The document explicitly describes the structures that make up a JFS aggregate, including the primary and secondary superblocks, aggregate inode tables, allocation maps, block allocation map, fsck working space, and journal.</p><p>It also documents the distinction between <strong>partition block size</strong> (the device I/O unit) and <strong>aggregate block size</strong> (the JFS allocation unit). This distinction is important for JFSfuse's FreeBSD storage layer.</p><h3>JFS Log</h3><p><strong>JFS logging and recovery</strong></p><p><a href="https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf">JFS Log — PDF</a></p><p>This document describes the JFS logging architecture and the mechanisms used to make filesystem metadata recoverable after a crash.</p><p>Topics include:</p><ul><li><p>transaction processing;</p></li><li><p>the JFS log;</p></li><li><p>transaction manager;</p></li><li><p>metadata logging;</p></li><li><p>log records;</p></li><li><p>commit processing;</p></li><li><p>log replay;</p></li><li><p>recovery;</p></li><li><p><code inline="">logredo</code>;</p></li><li><p>consistency guarantees.</p></li></ul><p>JFS uses database-style logging techniques. Metadata changes are recorded in the log so that committed filesystem operations can be reconstructed after a crash.</p><p>This document should be considered a primary reference when auditing JFSfuse's <code inline="">journal</code>, <code inline="">transaction</code>, and recovery implementations.</p><hr><h2>JFS On-Disk Model</h2><p>The basic JFS hierarchy can be represented as:</p><pre><code class="language-text">Physical device / partition
        │
        ▼
     Aggregate
        │
        ├── Superblock(s)
        ├── Aggregate inode structures
        ├── Block allocation map
        ├── Journal
        ├── Allocation groups
        │
        ▼
     Fileset
        │
        ├── Fileset allocation map
        ├── Inodes
        ├── Directories
        ├── Regular files
        ├── Symbolic links
        └── Extended attributes
</code></pre><p>The aggregate is the filesystem-wide allocation and metadata domain. A fileset provides the namespace visible to filesystem users.</p><p>The original JFS design allowed multiple filesets within an aggregate, although the early Linux JFS implementation primarily operated with a single fileset.</p><hr><h2>Blocks and Extents</h2><p>JFS uses two related block concepts:</p><h3>Partition block</h3><p>The partition block is the smallest unit of I/O supported by the underlying partition/device.</p><p>The original documentation specifies legal partition block sizes of:</p><pre><code class="language-text">512
1024
2048
4096 bytes
</code></pre><h3>Aggregate block</h3><p>The aggregate block is the unit used by JFS for filesystem allocation.</p><p>The aggregate block size can also be:</p><pre><code class="language-text">512
1024
2048
4096 bytes
</code></pre><p>but cannot be smaller than the partition block size.</p><p>This distinction is important for JFSfuse:</p><pre><code class="language-text">FreeBSD device sector
        │
        ▼
StorageGeometry
        │
        ├── sector size
        │
        ▼
JFS filesystem block
        │
        └── allocation unit
</code></pre><p>JFSfuse should not assume that the underlying device sector size and the JFS block size are identical.</p><h3>Extents</h3><p>JFS uses extent-based allocation.</p><p>An extent can be represented conceptually as:</p><pre><code class="language-text">&lt;logical offset, length, physical address&gt;
</code></pre><p>File extent information is stored in a B+ tree rooted in the inode and keyed by logical file offset.</p><p>This is the basis for JFSfuse's <code inline="">xtree</code> implementation.</p><hr><h2>B+ Trees</h2><p>B+ trees are used extensively in JFS.</p><p>Important uses include:</p><ul><li><p>regular-file extent trees;</p></li><li><p>large-directory trees;</p></li><li><p>inode allocation structures;</p></li><li><p>allocation metadata.</p></li></ul><p>The layout documentation gives detailed examples of JFS B+ tree structures and explains why they were selected for scalability and efficient extent operations.</p><p>For JFSfuse, the primary implementation areas are:</p><pre><code class="language-text">src/btree/xtree.rs
src/btree/dtree.rs
</code></pre><p>Conceptually:</p><pre><code class="language-text">                 Inode
                   │
                   ▼
              XTree root
                   │
          ┌────────┴────────┐
          ▼                 ▼
       B+ tree           B+ tree
       index nodes       leaf nodes
          │                 │
          └────────┬────────┘
                   ▼
              Extents
</code></pre><p>Directories use a different B+ tree organization keyed by filename.</p><hr><h2>Inodes</h2><p>JFS uses persistent inodes to describe:</p><ul><li><p>regular files;</p></li><li><p>directories;</p></li><li><p>symbolic links;</p></li><li><p>filesystem metadata objects.</p></li></ul><p>An inode contains the attributes needed to describe an object and provides the starting point for locating its filesystem data.</p><p>JFS dynamically allocates inode storage rather than reserving a fixed inode table for the entire filesystem. This allows the filesystem to grow its inode capacity as required.</p><p>JFSfuse's primary inode implementation is:</p><pre><code class="language-text">src/inode.rs
</code></pre><p>The inode implementation should be read together with:</p><pre><code class="language-text">src/alloc/imap.rs
src/btree/xtree.rs
src/btree/dtree.rs
src/volume.rs
</code></pre><hr><h2>Directories</h2><p>JFS has two basic directory organizations.</p><h3>Small directories</h3><p>Small directories can store directory contents directly in the inode.</p><p>This avoids separate directory block allocation and I/O for small directories.</p><h3>Large directories</h3><p>Larger directories use a B+ tree keyed by filename.</p><p>This allows directory lookup, insertion, and deletion to remain efficient as the directory grows.</p><p>JFSfuse implements the directory tree in:</p><pre><code class="language-text">src/btree/dtree.rs
</code></pre><p>Directory implementation should therefore be considered separately from the regular-file extent tree.</p><hr><h2>Block Allocation</h2><p>JFS divides aggregate space into <strong>allocation groups (AGs)</strong>.</p><p>Allocation groups are intended to improve locality and scalability by grouping related allocations while distributing unrelated allocations throughout the aggregate.</p><p>The major allocation structures include:</p><pre><code class="language-text">Aggregate
   │
   ├── Allocation groups
   │      │
   │      └── block allocation information
   │
   └── inode allocation information
</code></pre><p>JFSfuse's current allocation implementation is primarily under:</p><pre><code class="language-text">src/alloc/
    dmap.rs
    imap.rs
</code></pre><p>The original JFS documentation should be treated as the reference when validating the algorithms and on-disk representation implemented there.</p><hr><h2>Journaling and Recovery</h2><p>JFS is a journaling filesystem, but the journal primarily protects <strong>filesystem metadata</strong>.</p><p>The design can be summarized as:</p><pre><code class="language-text">Filesystem operation
        │
        ▼
    Transaction
        │
        ├── metadata changes
        │
        ▼
     JFS Log
        │
        ▼
     Commit
        │
        ▼
    filesystem
</code></pre><p>After a crash:</p><pre><code class="language-text">Filesystem
    │
    ▼
Read journal
    │
    ▼
Replay committed transactions
    │
    ▼
Restore metadata consistency
</code></pre><p>The original JFS documentation explicitly notes that ordinary file data is not logged in the same way as metadata. Therefore, successful recovery establishes filesystem structural consistency but does not imply that every user-data write was durable at the moment of a crash.</p><p>JFSfuse's corresponding implementation areas are:</p><pre><code class="language-text">src/journal/
    logmgr.rs
    recovery.rs

src/transaction.rs
</code></pre><p>The JFS Log paper should be used as the primary conceptual reference when modifying these components.</p><hr><h2>Sparse Files</h2><p>JFS supports sparse files.</p><p>A sparse file can have a logical size much larger than its physically allocated data.</p><p>For example:</p><pre><code class="language-text">logical file:

0 ──────────────── 100 MB
        │
        └── only selected blocks allocated
</code></pre><p>Reads from unallocated regions return zero-filled data.</p><p>This distinction is important when implementing:</p><ul><li><p><code inline="">read</code>;</p></li><li><p><code inline="">write</code>;</p></li><li><p><code inline="">truncate</code>;</p></li><li><p>extent lookup;</p></li><li><p><code inline="">SEEK_DATA</code>;</p></li><li><p><code inline="">SEEK_HOLE</code>;</p></li><li><p>filesystem statistics.</p></li></ul><p>JFSfuse's extent implementation must preserve the distinction between <strong>logical file size</strong> and <strong>physically allocated extents</strong>. The original JFS overview explicitly describes this behavior.</p><hr><h2>Symbolic Links</h2><p>JFS supports symbolic links.</p><p>The JFS layout documentation describes symbolic links as one of the filesystem object types represented in the on-disk format.</p><p>For JFSfuse, symbolic-link support involves:</p><pre><code class="language-text">inode
  │
  ├── object type
  ├── metadata
  └── link contents
</code></pre><p>The interaction between short symbolic links, inline inode storage, and larger link contents should be verified against the layout documentation and the Linux JFS source.</p><hr><h2>Extended Attributes and ACLs</h2><p>The JFS on-disk format includes structures for:</p><ul><li><p>access control lists;</p></li><li><p>extended attributes;</p></li><li><p>other inode-associated metadata.</p></li></ul><p>The layout paper has dedicated sections describing ACL and EA representation.</p><p>These structures are relevant to JFSfuse because FreeBSD's extended-attribute API does not necessarily use the same namespace and error conventions as Linux.</p><p>The implementation should therefore distinguish:</p><pre><code class="language-text">JFS on-disk EA representation
             │
             ▼
       JFSfuse abstraction
             │
       ┌─────┴─────┐
       ▼           ▼
    Linux FUSE   FreeBSD FUSE
</code></pre><hr><h2>Filesystem Limits</h2><p>The original JFS design is a 64-bit filesystem.</p><p>The JFS overview describes filesystem sizes and maximum file sizes as depending on the filesystem block size and metadata structures. With 4 KiB blocks, the documented theoretical maximum file size reaches the petabyte range.</p><p>For JFSfuse, actual limits are determined by several layers:</p><pre><code class="language-text">JFS on-disk limits
        │
        ▼
Rust integer types
        │
        ▼
FUSE protocol
        │
        ▼
FreeBSD VFS/FUSE
        │
        ▼
underlying device
</code></pre><p>Testing should therefore distinguish <strong>format limits</strong> from <strong>FUSE/API limits</strong>.</p><hr><h1>JFSfuse Source Map</h1><p>The following source areas correspond approximately to the structures described in the original documentation:</p>
JFS concept | JFSfuse source
-- | --
Superblock | src/types.rs, src/volume.rs
Storage/device | src/storage/
Aggregate geometry | src/storage/geometry.rs
Block allocation | src/alloc/dmap.rs
Inode allocation | src/alloc/imap.rs
Inodes | src/inode.rs
File extents | src/btree/xtree.rs
Directories | src/btree/dtree.rs
Journal | src/journal/
Transactions | src/transaction.rs
Filesystem volume | src/volume.rs
FUSE interface | src/fuse/
Filesystem checking | src/bin/jfsck.rs
Filesystem creation | src/bin/newjfs.rs
Mount program | src/bin/mount.rs

<p>The status column should eventually be changed to:</p><pre><code class="language-text">Verified
Partially implemented
Missing
Different by design
Needs testing
</code></pre><p>rather than simply assuming that the Linux implementation and JFSfuse implementation are equivalent.</p><hr><h1>Recommended Reading Order</h1><p>For someone working on JFSfuse, the documentation should be read in this order:</p><ol><li><p><strong>JFS Overview</strong></p><ul><li><p>architecture;</p></li><li><p>terminology;</p></li><li><p>journaling model;</p></li><li><p>filesets;</p></li><li><p>basic filesystem objects.</p></li></ul></li><li><p><strong>JFS Layout</strong></p><ul><li><p>superblocks;</p></li><li><p>allocation groups;</p></li><li><p>inode maps;</p></li><li><p>block maps;</p></li><li><p>extents;</p></li><li><p>XTree;</p></li><li><p>DTree;</p></li><li><p>extended attributes.</p></li></ul></li><li><p><strong>JFS Log</strong></p><ul><li><p>transactions;</p></li><li><p>log records;</p></li><li><p>commit semantics;</p></li><li><p>recovery;</p></li><li><p><code inline="">logredo</code>.</p></li></ul></li><li><p><strong>JFS Linux source</strong></p><ul><li><p>implementation-specific details;</p></li><li><p>Linux VFS integration;</p></li><li><p>ioctl behavior;</p></li><li><p>mount semantics;</p></li><li><p>error handling.</p></li></ul></li></ol><p>The first three documents describe the filesystem itself; the Linux source describes one operating-system implementation of that filesystem.</p><hr><h1>Official PDF References</h1><ul><li><p><a href="https://jfs.sourceforge.net/project/pub/jfs.pdf">JFS Overview — IBM, January 2000</a></p></li><li><p><a href="https://jfs.sourceforge.net/project/pub/jfslayout.pdf">JFS Layout — IBM, May 2000</a></p></li><li><p><a href="https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf">JFS Log — IBM/Linux Technology Center</a></p></li></ul><p>Additional historical material is available from the <a href="https://jfs.sourceforge.net/index2.html">JFS project archive</a>, including the original JFS Linux source releases and <code inline="">jfsutils</code> releases.</p><hr><h1>JFSfuse Documentation Goals</h1><p>This page is intended as an initial documentation index, not as a replacement for the original JFS specifications.</p><p>Future JFSfuse documentation should add dedicated pages for:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> JFS superblock format</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Aggregate layout</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Allocation groups</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Block allocation map / dmap</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Inode allocation map / imap</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Inode format</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> XTree format and algorithms</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> DTree format and algorithms</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Directory entry format</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Extended attributes</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> ACLs</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Symbolic links</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Sparse files</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Journaling format</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Transaction model</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Log replay / recovery</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> JFS error handling</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Linux JFS compatibility</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> FreeBSD FUSE integration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> FUSE ioctl support</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> JFS filesystem limits</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">jfsck</code> design</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">newjfs</code> filesystem creation</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> JFSfuse test strategy</p></li></ul><p>The dedicated pages should cite the original JFS documentation and, where appropriate, identify the corresponding JFSfuse source files and Linux JFS source files.</p><h2>Important implementation principle</h2><p>JFSfuse should distinguish between:</p><ol><li><p><strong>the JFS on-disk specification</strong>;</p></li><li><p><strong>the Linux JFS implementation</strong>;</p></li><li><p><strong>the FUSE interface</strong>; and</p></li><li><p><strong>FreeBSD-specific filesystem/VFS behavior</strong>.</p></li></ol><p>The original JFS documentation is authoritative for understanding the on-disk format and filesystem algorithms, but Linux-specific behavior should not automatically be treated as part of the JFS format.</p><p>This distinction is especially important for future work on ioctls, extended attributes, permissions, filesystem statistics, discard/TRIM, and other OS-facing functionality.</p></body></html># JFS Documentation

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

The official JFS project documentation is archived at:

* [[JFS for Linux](https://jfs.sourceforge.net/)](https://jfs.sourceforge.net/)
* [[JFS project archive and releases](https://jfs.sourceforge.net/index2.html)](https://jfs.sourceforge.net/index2.html)

The SourceForge archive contains JFS and `jfsutils` releases dating back to the original development versions and continuing through the 1.1.x series.

---

## Primary JFS Documentation

### JFS Overview

**Steve Best, IBM — January 2000**

[[JFS Overview — PDF](https://jfs.sourceforge.net/project/pub/jfs.pdf)](https://jfs.sourceforge.net/project/pub/jfs.pdf)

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

The paper explains the central JFS distinction between an **aggregate** (the filesystem's overall allocation pool and control structures) and a **fileset** (the mountable filesystem hierarchy).

It also explains that JFS metadata is journaled as transactions and that recovery replays the log rather than requiring a complete filesystem scan after every crash. JFS logging is primarily concerned with metadata; ordinary file data is not fully protected by the metadata journal.

### JFS Layout

**Steve Best and Dave Kleikamp, IBM — May 2000**

[[JFS Layout — PDF](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)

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

The document explicitly describes the structures that make up a JFS aggregate, including the primary and secondary superblocks, aggregate inode tables, allocation maps, block allocation map, fsck working space, and journal.

It also documents the distinction between **partition block size** (the device I/O unit) and **aggregate block size** (the JFS allocation unit). This distinction is important for JFSfuse's FreeBSD storage layer.

### JFS Log

**JFS logging and recovery**

[[JFS Log — PDF](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)

This document describes the JFS logging architecture and the mechanisms used to make filesystem metadata recoverable after a crash.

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

JFS uses database-style logging techniques. Metadata changes are recorded in the log so that committed filesystem operations can be reconstructed after a crash.

This document should be considered a primary reference when auditing JFSfuse's `journal`, `transaction`, and recovery implementations.

---

## JFS On-Disk Model

The basic JFS hierarchy can be represented as:

```text
Physical device / partition
        │
        ▼
     Aggregate
        │
        ├── Superblock(s)
        ├── Aggregate inode structures
        ├── Block allocation map
        ├── Journal
        ├── Allocation groups
        │
        ▼
     Fileset
        │
        ├── Fileset allocation map
        ├── Inodes
        ├── Directories
        ├── Regular files
        ├── Symbolic links
        └── Extended attributes
```

The aggregate is the filesystem-wide allocation and metadata domain. A fileset provides the namespace visible to filesystem users.

The original JFS design allowed multiple filesets within an aggregate, although the early Linux JFS implementation primarily operated with a single fileset.

---

## Blocks and Extents

JFS uses two related block concepts:

### Partition block

The partition block is the smallest unit of I/O supported by the underlying partition/device.

The original documentation specifies legal partition block sizes of:

```text
512
1024
2048
4096 bytes
```

### Aggregate block

The aggregate block is the unit used by JFS for filesystem allocation.

The aggregate block size can also be:

```text
512
1024
2048
4096 bytes
```

but cannot be smaller than the partition block size.

This distinction is important for JFSfuse:

```text
FreeBSD device sector
        │
        ▼
StorageGeometry
        │
        ├── sector size
        │
        ▼
JFS filesystem block
        │
        └── allocation unit
```

JFSfuse should not assume that the underlying device sector size and the JFS block size are identical.

### Extents

JFS uses extent-based allocation.

An extent can be represented conceptually as:

```text
<logical offset, length, physical address>
```

File extent information is stored in a B+ tree rooted in the inode and keyed by logical file offset.

This is the basis for JFSfuse's `xtree` implementation.

---

## B+ Trees

B+ trees are used extensively in JFS.

Important uses include:

* regular-file extent trees;
* large-directory trees;
* inode allocation structures;
* allocation metadata.

The layout documentation gives detailed examples of JFS B+ tree structures and explains why they were selected for scalability and efficient extent operations.

For JFSfuse, the primary implementation areas are:

```text
src/btree/xtree.rs
src/btree/dtree.rs
```

Conceptually:

```text
                 Inode
                   │
                   ▼
              XTree root
                   │
          ┌────────┴────────┐
          ▼                 ▼
       B+ tree           B+ tree
       index nodes       leaf nodes
          │                 │
          └────────┬────────┘
                   ▼
              Extents
```

Directories use a different B+ tree organization keyed by filename.

---

## Inodes

JFS uses persistent inodes to describe:

* regular files;
* directories;
* symbolic links;
* filesystem metadata objects.

An inode contains the attributes needed to describe an object and provides the starting point for locating its filesystem data.

JFS dynamically allocates inode storage rather than reserving a fixed inode table for the entire filesystem. This allows the filesystem to grow its inode capacity as required.

JFSfuse's primary inode implementation is:

```text
src/inode.rs
```

The inode implementation should be read together with:

```text
src/alloc/imap.rs
src/btree/xtree.rs
src/btree/dtree.rs
src/volume.rs
```

---

## Directories

JFS has two basic directory organizations.

### Small directories

Small directories can store directory contents directly in the inode.

This avoids separate directory block allocation and I/O for small directories.

### Large directories

Larger directories use a B+ tree keyed by filename.

This allows directory lookup, insertion, and deletion to remain efficient as the directory grows.

JFSfuse implements the directory tree in:

```text
src/btree/dtree.rs
```

Directory implementation should therefore be considered separately from the regular-file extent tree.

---

## Block Allocation

JFS divides aggregate space into **allocation groups (AGs)**.

Allocation groups are intended to improve locality and scalability by grouping related allocations while distributing unrelated allocations throughout the aggregate.

The major allocation structures include:

```text
Aggregate
   │
   ├── Allocation groups
   │      │
   │      └── block allocation information
   │
   └── inode allocation information
```

JFSfuse's current allocation implementation is primarily under:

```text
src/alloc/
    dmap.rs
    imap.rs
```

The original JFS documentation should be treated as the reference when validating the algorithms and on-disk representation implemented there.

---

## Journaling and Recovery

JFS is a journaling filesystem, but the journal primarily protects **filesystem metadata**.

The design can be summarized as:

```text
Filesystem operation
        │
        ▼
    Transaction
        │
        ├── metadata changes
        │
        ▼
     JFS Log
        │
        ▼
     Commit
        │
        ▼
    filesystem
```

After a crash:

```text
Filesystem
    │
    ▼
Read journal
    │
    ▼
Replay committed transactions
    │
    ▼
Restore metadata consistency
```

The original JFS documentation explicitly notes that ordinary file data is not logged in the same way as metadata. Therefore, successful recovery establishes filesystem structural consistency but does not imply that every user-data write was durable at the moment of a crash.

JFSfuse's corresponding implementation areas are:

```text
src/journal/
    logmgr.rs
    recovery.rs

src/transaction.rs
```

The JFS Log paper should be used as the primary conceptual reference when modifying these components.

---

## Sparse Files

JFS supports sparse files.

A sparse file can have a logical size much larger than its physically allocated data.

For example:

```text
logical file:

0 ──────────────── 100 MB
        │
        └── only selected blocks allocated
```

Reads from unallocated regions return zero-filled data.

This distinction is important when implementing:

* `read`;
* `write`;
* `truncate`;
* extent lookup;
* `SEEK_DATA`;
* `SEEK_HOLE`;
* filesystem statistics.

JFSfuse's extent implementation must preserve the distinction between **logical file size** and **physically allocated extents**. The original JFS overview explicitly describes this behavior.

---

## Symbolic Links

JFS supports symbolic links.

The JFS layout documentation describes symbolic links as one of the filesystem object types represented in the on-disk format.

For JFSfuse, symbolic-link support involves:

```text
inode
  │
  ├── object type
  ├── metadata
  └── link contents
```

The interaction between short symbolic links, inline inode storage, and larger link contents should be verified against the layout documentation and the Linux JFS source.

---

## Extended Attributes and ACLs

The JFS on-disk format includes structures for:

* access control lists;
* extended attributes;
* other inode-associated metadata.

The layout paper has dedicated sections describing ACL and EA representation.

These structures are relevant to JFSfuse because FreeBSD's extended-attribute API does not necessarily use the same namespace and error conventions as Linux.

The implementation should therefore distinguish:

```text
JFS on-disk EA representation
             │
             ▼
       JFSfuse abstraction
             │
       ┌─────┴─────┐
       ▼           ▼
    Linux FUSE   FreeBSD FUSE
```

---

## Filesystem Limits

The original JFS design is a 64-bit filesystem.

The JFS overview describes filesystem sizes and maximum file sizes as depending on the filesystem block size and metadata structures. With 4 KiB blocks, the documented theoretical maximum file size reaches the petabyte range.

For JFSfuse, actual limits are determined by several layers:

```text
JFS on-disk limits
        │
        ▼
Rust integer types
        │
        ▼
FUSE protocol
        │
        ▼
FreeBSD VFS/FUSE
        │
        ▼
underlying device
```

Testing should therefore distinguish **format limits** from **FUSE/API limits**.

---

# JFSfuse Source Map

The following source areas correspond approximately to the structures described in the original documentation:

| JFS concept         | JFSfuse source                  |
| ------------------- | ------------------------------- |
| Superblock          | `src/types.rs`, `src/volume.rs` |
| Storage/device      | `src/storage/`                  |
| Aggregate geometry  | `src/storage/geometry.rs`       |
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

This map should be expanded as the JFSfuse implementation is audited against the original JFS documentation.

---

# Documentation-to-Implementation Cross Reference

A useful long-term goal is to maintain a cross-reference such as:

| Documentation topic  | JFSfuse implementation           | Audit status |
| -------------------- | -------------------------------- | ------------ |
| Superblock           | `types.rs`, `volume.rs`          | Review       |
| Aggregate layout     | `volume.rs`, `alloc/`            | Review       |
| Allocation groups    | `alloc/dmap.rs`                  | Review       |
| Inode map            | `alloc/imap.rs`                  | Review       |
| Inode format         | `inode.rs`                       | Review       |
| XTree                | `btree/xtree.rs`                 | Review       |
| DTree                | `btree/dtree.rs`                 | Review       |
| Extended attributes  | `inode.rs`, `volume.rs`, `fuse/` | Review       |
| Journaling           | `journal/`                       | Review       |
| Transactions         | `transaction.rs`                 | Review       |
| Recovery/logredo     | `journal/recovery.rs`            | Review       |
| Sparse files         | `xtree.rs`, `volume.rs`          | Review       |
| Directory operations | `dtree.rs`, `volume.rs`, `fuse/` | Review       |
| Block allocation     | `dmap.rs`                        | Review       |
| Inode allocation     | `imap.rs`                        | Review       |
| Filesystem checking  | `jfsck.rs`                       | Review       |

The status column should eventually be changed to:

```text
Verified
Partially implemented
Missing
Different by design
Needs testing
```

rather than simply assuming that the Linux implementation and JFSfuse implementation are equivalent.

---

# Recommended Reading Order

For someone working on JFSfuse, the documentation should be read in this order:

1. **JFS Overview**

   * architecture;
   * terminology;
   * journaling model;
   * filesets;
   * basic filesystem objects.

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

4. **JFS Linux source**

   * implementation-specific details;
   * Linux VFS integration;
   * ioctl behavior;
   * mount semantics;
   * error handling.

The first three documents describe the filesystem itself; the Linux source describes one operating-system implementation of that filesystem.

---

# Official PDF References

* [[JFS Overview — IBM, January 2000](https://jfs.sourceforge.net/project/pub/jfs.pdf)](https://jfs.sourceforge.net/project/pub/jfs.pdf)
* [[JFS Layout — IBM, May 2000](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)
* [[JFS Log — IBM/Linux Technology Center](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)

Additional historical material is available from the [[JFS project archive](https://jfs.sourceforge.net/index2.html)](https://jfs.sourceforge.net/index2.html), including the original JFS Linux source releases and `jfsutils` releases.

---

# JFSfuse Documentation Goals

This page is intended as an initial documentation index, not as a replacement for the original JFS specifications.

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

The dedicated pages should cite the original JFS documentation and, where appropriate, identify the corresponding JFSfuse source files and Linux JFS source files.

## Important implementation principle

JFSfuse should distinguish between:

1. **the JFS on-disk specification**;
2. **the Linux JFS implementation**;
3. **the FUSE interface**; and
4. **FreeBSD-specific filesystem/VFS behavior**.

The original JFS documentation is authoritative for understanding the on-disk format and filesystem algorithms, but Linux-specific behavior should not automatically be treated as part of the JFS format.

This distinction is especially important for future work on ioctls, extended attributes, permissions, filesystem statistics, discard/TRIM, and other OS-facing functionality.