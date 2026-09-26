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

* [[JFS for Linux](https://jfs.sourceforge.net/)](https://jfs.sourceforge.net/)
* [[JFS project archive and releases](https://jfs.sourceforge.net/index2.html)](https://jfs.sourceforge.net/index2.html)

The archive contains the original JFS documentation, source releases, and `jfsutils` releases.

---

## Primary Documentation

### JFS Overview

**Steve Best, IBM — January 2000**

[[Read JFS Overview (PDF)](https://jfs.sourceforge.net/project/pub/jfs.pdf)](https://jfs.sourceforge.net/project/pub/jfs.pdf)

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

[[Read JFS Layout (PDF)](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)](https://jfs.sourceforge.net/project/pub/jfslayout.pdf)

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

[[JFS Log and Recovery Documentation (PDF)](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)](https://jfs.sourceforge.net/project/pub/jfslog/jfslog.pdf)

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

JFSfuse should not assume that the device