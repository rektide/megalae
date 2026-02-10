# Changing OverlayFS Layers at Runtime

Investigation into dynamic modification of overlayfs mount layers and runtime reconfiguration.

## Table of Contents
- [Overview](#overview)
- [Tech Stack Review](#tech-stack-review)
- [Capabilities and Features](#capabilities-and-features)
- [File Structure](#file-structure)
- [API Surfaces](#api-surfaces)
- [Use Examples](#use-examples)
- [Alternatives](#alternatives)
- [Discussion Questions](#discussion-questions)
- [Decision Points](#decision-points)

## Overview

This document explores whether and how overlayfs mount configurations can be modified at runtime. Specifically:

- Can lower layers be added, removed, or reordered while the filesystem is mounted?
- What are the mechanisms for rebuilding or remounting overlayfs with different configurations?
- What are the constraints and limitations of dynamic layer modification?

## Tech Stack Review

### OverlayFS
OverlayFS is a Linux kernel union filesystem that layers one filesystem on top of another. It combines directory trees rather than full filesystems, making it flexible for container image storage and similar use cases.

### mount/remount
Standard Linux system calls for mounting filesystems. `mount(2)` creates a new mount, while remounting can change mount options for existing mounts.

### fsconfig (new mount API)
Modern kernel interface (Linux 5.2+) for configuring mounts, particularly useful for complex configurations like overlayfs with many layers.

### /proc/mounts and /proc/self/mountinfo
Runtime interfaces for viewing mount information and relationships between mounts.

---

# journal - initial research on runtime overlayfs reconfiguration

## Initial Investigation

The core question: Can overlayfs layers be changed at runtime without unmounting? I'm starting by reviewing kernel documentation and understanding the fundamental constraints.

### Key Questions Being Explored
1. Does `mount -o remount` allow changing `lowerdir`?
2. What happens when you try to add/remove layers to a live mount?
3. Are there any kernel features or mount options that support dynamic layer changes?

### Reference Materials
- [Kernel OverlayFS Documentation](https://docs.kernel.org/filesystems/overlayfs.html)
- [mount(2) man page](https://man7.org/linux/man-pages/man2/mount.2.html)

---

# journal - overlayfs-tools discovery

## overlayfs-tools Repository Found

I discovered the [overlayfs-tools](https://github.com/kmxz/overlayfs-tools) repository, which provides several utilities for managing OverlayFS filesystems offline:

### Key Tools
- **fsck.overlay** - Check and repair underlying directories of overlay-filesystem
- **vacuum** - Remove duplicated files in upperdir where copy_up was done but file wasn't actually modified
- **diff** - Show list of actually changed files (difference between overlay and lowerdir)
- **merge** - Merge down changes from upperdir to lowerdir (makes upperdir empty, updates lowerdir to match overlay)
- **deref** - Copy changes from upperdir to uppernew while unfolding redirect directories and metacopy files

### Important Limitation for Runtime Modification
The README explicitly states:
> It is strongly recommend to run this program after modifing underlying directories while overlay filesystem is offline.

This confirms that **OverlayFS expects the underlying directories to be modified only when the filesystem is unmounted**. Modifying lowerdir/upperdir while mounted leads to undefined behavior.

### Key Finding: Merge Tool for Layer Changes
The `merge` tool is particularly relevant:
> merge down the changes from `upperdir` to `lowerdir`. Unlike aubrsync for AuFS which bypasses the union filesystem mechanism, overlayfs-utils emulates OverlayFS logic, which will be far more efficient. After this operation, `upperdir` will be empty and `lowerdir` will be the same as original `overlay`.

This provides a mechanism to "flatten" layers when you want to rebuild your overlay configuration - you merge upperdir into lowerdir, then unmount and remount with new layer configuration.

### Repository Location
Cloned to `.test-agent/overlayfs-tools/`

---

# journal - kernel overlayfs behavior for remount

## Can lowerdir Be Changed via Remount?

From the search results, there are conflicting reports about `remount` capabilities:

### Reports Suggesting Remount Works
- [AskUbuntu: "force upperdir overlayfs to re reread/reload lowerdir"](https://askubuntu.com/questions/132610/force-upperdir-overlayfs-to-re-reread-reload-lowerdir) claims `mount -o remount /home/student` works to reread lowerdir after removing files in lower directory
- This suggests that some changes to lowerdir contents (not the layer configuration itself) might be detected

### Reports Suggesting Remount Does NOT Work
- [ServerFault: "overlayfs: remount doesn't change parameters"](https://serverfault.com/questions/685633/overlayfs-remount-doesnt-change-parameters) indicates that remounting to change to an updated lowerdir doesn't work

### Understanding the Distinction
There are two different scenarios:

1. **Changing layer contents**: Files in lowerdir/upperdir change - overlayfs may or may not detect these changes depending on caching
2. **Changing layer configuration**: Adding/removing/reordering the lowerdir paths themselves - this appears NOT to be supported via remount

From the kernel documentation section "Changes to underlying filesystems":
> Changes to the underlying filesystems while part of a mounted overlay filesystem are not allowed. If the underlying filesystem is changed, the behavior of the overlay is undefined, though it will not result in a crash or deadlock.

This is quite explicit - changes to underlying filesystems while mounted are "not allowed."

---

# journal - overlayfs options are immutable at mount time

## Mount Options Cannot Be Changed After Mount

Based on the kernel documentation and user reports, the fundamental constraint is:

### OverlayFS Mount Options Are Set at Mount Time
- `lowerdir`, `upperdir`, `workdir` - **Cannot be changed after mount**
- Mount-time options like `redirect_dir`, `index`, `metacopy` - **Cannot be changed after mount**

### What CAN Change via Remount
From `mount(8)` man page, remount can change:
- Read-only/read-write status (`ro`/`rw`)
- Some filesystem-specific options that are explicitly designed to be remountable

### Why Layer Configuration Is Immutable
The OverlayFS in-kernel data structures (dentry caches, inode mappings, copy-up state) are built based on the layer configuration at mount time. Changing this would require:
1. Invalidating all cached dentries
2. Recomputing all inode mappings
3. Potentially dealing with files that were copied up from layers that no longer exist

This is a fundamental design decision - the layer graph is part of the superblock state and isn't designed to be mutable.

### Implications
To change the layer configuration, you must:
1. **Unmount** the overlayfs
2. Optionally: Merge upperdir changes into a lower layer (using tools like overlayfs-tools)
3. **Remount** with new layer configuration

---

# journal - alternatives and workarounds

## Approaches for Dynamic Layer Changes

Given that overlayfs layers cannot be changed at runtime, what are the alternatives?

### 1. Unmount/Remount Cycle
The straightforward approach:
```
# Unmount existing overlay
umount /merged

# Optionally merge upperdir changes into a lower layer
overlay merge -l /lower -u /upper

# Remount with new layer configuration
mount -t overlay overlay -olowerdir=/newlower1:/newlower2:/lower,upperdir=/upper,workdir=/work /merged
```

**Pros**: Simple, reliable
**Cons**: Service interruption, requires filesystem be unmountable

### 2. Nested OverlayFS (Stacking)
Mount new overlay on top of existing one:
```
# Original overlay
mount -t overlay overlay -olowerdir=/lower1:/lower2,upperdir=/upper1,workdir=/work1 /merged1

# New overlay on top
mount -t overlay overlay -olowerdir=/newlayer:/merged1,upperdir=/upper2,workdir=/work2 /merged2
```

**Pros**: No unmount of base layers, can add layers dynamically
**Cons**: Performance degradation with many layers, complexity

### 3. Bind Mounts and Multiple Overlays
Use bind mounts to expose different layer combinations:
```
# Mount base layers once
mount -t overlay overlay -olowerdir=/layer1:/layer2 /base

# Create different combinations with upper layers
mount -t overlay overlay -olowerdir=/base:/config1,upperdir=/upper1,workdir=/work1 /variant1
mount -t overlay overlay -olowerdir=/base:/config2,upperdir=/upper2,workdir=/work2 /variant2
```

**Pros**: Can provide different views without changing base overlay
**Cons**: Still requires mount/unmount for new combinations

### 4. Symbolic Links in Lowerdir
Change what lowerdir points to via symlinks:
```
# Setup
ln -s /actual_layer1 /current/layer1

# Mount with symlink
mount -t overlay overlay -olowerdir=/current/layer1:/current/layer2,upperdir=/upper,workdir=/work /merged

# Change layers (while unmounted)
umount /merged
ln -sf /actual_layer3 /current/layer1
mount -t overlay overlay -olowerdir=/current/layer1:/current/layer2,upperdir=/upper,workdir=/work /merged
```

**Pros**: Can quickly switch between pre-configured layers
**Cons**: Still requires unmount/remount, symlink management complexity

### 5. Using Data-Only Layers (Kernel 6.8+)
Use `::` separator for data-only layers:
```
mount -t overlay overlay -olowerdir=/l1:/l2:/l3::/do1::/do2 /merged
```

Data-only layers can be dynamically added via the new mount API:
```
fsconfig(fs_fd, FSCONFIG_SET_STRING, "datadir+", "/do1", 0);
fsconfig(fs_fd, FSCONFIG_SET_STRING, "datadir+", "/do2", 0);
```

**Pros**: More flexible layer composition, better for read-heavy workloads
**Cons**: Only available with kernel 6.8+, requires new mount API

---

# journal - file structure and internal organization

## OverlayFS Directory Structure

### Mount-Time Structure
```
/merged/           # Mounted overlay filesystem (union view)
  ├── upper/        # Upper layer (read-write changes)
  ├── lower/        # Lower layer(s) (read-only base)
  └── work/         # Work directory (required for upperdir)
```

### Extended Attributes Used by OverlayFS
OverlayFS uses several extended attributes to track state:

| Attribute | Location | Purpose |
|-----------|----------|---------|
| `trusted.overlay.whiteout` | Upper layer files | Marks file as deleted from lower |
| `trusted.overlay.opaque` | Upper layer directories | Marks directory as opaque (hides lower content) |
| `trusted.overlay.redirect` | Upper layer directories | Stores original path when directory was renamed |
| `trusted.overlay.impure` | Upper layer directories | Indicates directory contains copied-up files |
| `trusted.overlay.origin` | Upper layer files | Stores file handle of lower origin |
| `trusted.overlay.metacopy` | Upper layer files | Indicates only metadata was copied up |
| `trusted.overlay.upper` | Index entries | File handle of upper directory (NFS export) |

### Data-Only Layer Structure (Kernel 6.8+)
```
mount -t overlay overlay -olowerdir=/l1:/l2::/do1::/do2 /merged
```

- `/l1`, `/l2` - Normal lower layers (can provide metadata and data)
- `/do1`, `/do2` - Data-only layers (can only provide file data)

### Lower Layer Stacking Order
```
lowerdir=/layer1:/layer2:/layer3

Layer 1 (top):    /layer1  ← highest priority
Layer 2 (middle):  /layer2
Layer 3 (bottom):  /layer3  ← lowest priority
```

Files are searched top-to-bottom. Upperdir is above all lower layers.

---

# journal - API surfaces for overlayfs management

## System Call Interfaces

### 1. mount(2) - Traditional Mount API
```c
int mount(const char *source, const char *target,
         const char *filesystemtype, unsigned long mountflags,
         const void *data);
```

**Example:**
```bash
mount -t overlay overlay \
  -olowerdir=/lower1:/lower2:/lower3,upperdir=/upper,workdir=/work \
  /merged
```

### 2. fsopen/fsconfig/fsmount - New Mount API (Kernel 5.2+)
```c
int fsopen(const char *fs_name, unsigned int flags);
int fsconfig(int fs_fd, unsigned int cmd, const char *key,
             const void *value, int aux);
int fsmount(int fs_fd, unsigned int mount_flags,
            unsigned int mount_attrs);
```

**Example:**
```c
int fs = fsopen("overlay", FSOPEN_CLOEXEC);
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/layer1", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/layer2", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/layer3", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "upperdir", "/upper", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "workdir+", "/work", 0);
fsconfig(fs, FSCONFIG_CMD_CREATE, NULL, NULL, 0);
int mnt = fsmount(fs, FSMOUNT_CLOEXEC, 0);
move_mount(mnt, "", AT_FDCWD, "/merged", MOVE_MOUNT_F_EMPTY_PATH);
```

**Advantages for Many Layers:**
- Can add layers incrementally without hitting single-page buffer limit
- Supports layers with colons in paths via `lowerdir+`
- Better separation of configuration steps

### 3. remount(2) - Changing Mount Options
```c
int mount(const char *source, const char *target,
         const char *filesystemtype, unsigned long mountflags,
         const void *data);
```

With `MS_REMOUNT` flag, can change **some** options but NOT `lowerdir`, `upperdir`, or `workdir`.

**What CAN change:**
- `ro` / `rw` - Read-only/read-write status
- `sync` / `async` - Synchronous/asynchronous writes
- Some filesystem-specific flags

**What CANNOT change:**
- `lowerdir` - Lower layer paths
- `upperdir` - Upper layer path
- `workdir` - Work directory path

## Runtime Query Interfaces

### /proc/mounts
Lists mounted filesystems in simple format:
```
overlay /merged overlay rw,relatime,lowerdir=/l1:/l2,upperdir=/u,workdir=/w 0 0
```

### /proc/self/mountinfo
More detailed mount information including propagation:
```
1234 1233 0:72 / /merged rw,relatime shared:2 - overlay overlay rw,lowerdir=/l1:/l2,upperdir=/u,workdir=/w
```

### Extended Attribute APIs
```c
getxattr()
setxattr()
listxattr()
removexattr()
```

Used to query and manipulate overlayfs-specific attributes.

---

# journal - container runtime handling of layers

## How Docker/containerd Manage Layers

### Docker's Layer Management
Docker uses overlayfs2 storage driver with these constraints:

1. **Layers are immutable once image is built**
2. **Container layers (upperdir) are ephemeral**
3. **No runtime layer switching** - must rebuild image to change layers

### Docker's Workflow for "Changing" Layers
When you want different layers:

```dockerfile
# Build image with certain layers
FROM base:latest
RUN apt-get install package1

# If you want different package1 layer:
FROM base:latest
RUN apt-get install package2  # Creates new image, doesn't modify existing
```

### Container Runtime Layer Model
Container runtimes (Docker, containerd, CRI-O) all follow the same pattern:

```
Image Layer 1 (lowerdir layer3)
Image Layer 2 (lowerdir layer2)
Image Layer 3 (lowerdir layer1)
Container Layer (upperdir)
```

**Key Point**: The image layer stack is fixed at container creation time. To change it, you must:
1. Stop container
2. Remove container
3. Build/pull new image with different layers
4. Start new container

### Why No Runtime Layer Changes?
From architectural standpoint:

1. **Image immutability** - Container images are designed to be immutable build artifacts
2. **Reproducibility** - Same image ID should always produce identical filesystem
3. **Layer verification** - Content-addressable storage (SHA digests) requires stable layer graph
4. **Security** - Runtime layer switching could bypass image verification

### containerd's Snapshotter Model
containerd's overlayfs snapshotter creates:
```
/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/
├── 1/fs    # Lower layer 1
├── 2/fs    # Lower layer 2
├── 3/fs    # Lower layer 3
└── 4/fs    # Upper layer (container)
```

Each snapshot has its own directory. The overlay mount is assembled at container start:
```
lowerdir=3/fs:2/fs:1/fs,upperdir=4/fs,workdir=4/work
```

Again, **no runtime layer switching** - layers are fixed at container start.

---

# journal - alternative union filesystems

## Comparison with Other Union Filesystems

### AuFS (Another UnionFS)
**Status**: Merged into Linux kernel in 2014, later removed

**Key Difference from OverlayFS:**
- AuFS supported more flexible layer manipulation
- Better NFS compatibility
- More mature at the time

**Still Available**: Out-of-tree patches exist, but OverlayFS is now preferred

### UnionFS-FUSE
**Implementation**: Userspace union filesystem

**Pros:**
- More flexible (userspace changes don't require kernel rebuild)
- Can support more advanced features
- Easier to develop and test

**Cons:**
- Performance penalty (userspace vs kernel)
- May have different semantics than kernel overlayfs

### MergerFS
**Implementation**: Userspace filesystem that merges multiple directories

**Pros:**
- Simple configuration
- No overlayfs-specific semantics
- Can change configuration at runtime

**Cons:**
- Not a true union filesystem (different semantics)
- Doesn't handle whiteouts like overlayfs

### btrfs Subvolumes + Snapshots
**Implementation**: btrfs snapshot mechanism

**Pros:**
- Copy-on-write at filesystem level
- Can create snapshots of any subvolume
- Native compression and deduplication

**Cons:**
- Requires btrfs filesystem
- Different model from overlayfs layering

### EROFS (Enhanced Read-Only File System)
**Status**: In kernel since 5.4

**Use Case**: Compressed read-only images, often used in Android

**Pros:**
- Designed for read-only images
- Better compression than squashfs
- Supports multiple device addressing

**Cons:**
- Read-only (needs overlayfs for writes)
- Different use case from dynamic layering

---

## File Structure

### OverlayFS Directory Layout

```
/mount-point/              # Overlay filesystem mount (merged view)
/upper/                   # Upper layer (read-write)
  ├── .wh.*              # Whiteout files
  ├── file1              # Modified/copied-up files
  └── dir1/
    └── .wh..opq         # Opaque directory marker
/lower1/                  # First lower layer (read-only)
/lower2/                  # Second lower layer (read-only)
/work/                    # Work directory (same filesystem as upper)
  └── work/
```

### Extended Attributes (xattrs)

On upper layer files and directories:

```bash
# View overlayfs attributes
getfattr -d -m trusted.overlay /upper/somefile

# Common attributes:
# trusted.overlay.whiteout - Marks deleted file
# trusted.overlay.opaque    - Marks opaque directory
# trusted.overlay.redirect   - Renamed directory target
# trusted.overlay.impure     - Contains copied-up items
# trusted.overlay.origin     - Lower layer file handle
# trusted.overlay.metacopy   - Metadata-only copy
```

---

## API Surfaces

### Mount Options

| Option | Required | Changeable via Remount | Description |
|--------|----------|------------------------|-------------|
| `lowerdir` | Yes | **No** | Lower layer path(s), colon-separated |
| `upperdir` | Optional | **No** | Upper layer path |
| `workdir` | With upperdir | **No** | Work directory (same FS as upper) |
| `index` | No | No | Enable NFS export support |
| `redirect_dir` | No | No | Enable directory redirects |
| `metacopy` | No | No | Enable metadata-only copy-up |
| `userxattr` | No | No | Use user.overlay.* namespace |
| `volatile` | No | No | Disable syncs for volatile mounts |

### System Calls

```c
// Mount overlayfs
mount("overlay", "/mountpoint", "overlay", 0,
       "lowerdir=/l1:/l2:/l3,upperdir=/upper,workdir=/work");

// Remount (can only change rw/ro, not layers)
mount("overlay", "/mountpoint", "overlay", MS_REMOUNT,
       "ro");  // Change to read-only

// New mount API (kernel 5.2+)
int fs = fsopen("overlay", FSOPEN_CLOEXEC);
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/l1", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/l2", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/l3", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "upperdir", "/upper", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "workdir+", "/work", 0);
fsconfig(fs, FSCONFIG_CMD_CREATE, NULL, NULL, 0);
int mnt = fsmount(fs, FSMOUNT_CLOEXEC, 0);
```

### Runtime Query

```bash
# View mount info
cat /proc/self/mountinfo | grep overlay

# View overlayfs attributes
getfattr -d -m "trusted.overlay.*" /path/to/upper

# Check for data-only layers (kernel 6.8+)
# Look for :: separators in mount options
grep -o 'lowerdir=[^,]*' /proc/self/mountinfo | head -1
```

---

## Use Examples

### Basic OverlayFS Mount

```bash
# Create directories
mkdir -p /upper /lower /work /merged

# Populate lower
echo "base content" > /lower/file.txt

# Mount overlay
mount -t overlay overlay \
  -olowerdir=/lower,upperdir=/upper,workdir=/work \
  /merged

# Verify
cat /merged/file.txt  # Shows "base content"
echo "new content" > /merged/file.txt  # Copies up to upper
cat /merged/file.txt  # Shows "new content"
cat /upper/file.txt   # Also shows "new content"
cat /lower/file.txt   # Still shows "base content"
```

### Multiple Lower Layers

```bash
# Create multiple layers
mkdir -p /l1 /l2 /l3 /u /w /m

# Each layer can have a file
echo "layer3" > /l3/base.txt
echo "layer2" > /l2/base.txt
echo "layer1" > /l1/base.txt

# Mount with 3 lower layers
mount -t overlay overlay \
  -olowerdir=/l1:/l2:/l3,upperdir=/u,workdir=/w \
  /m

# Layer 1 wins (topmost lower)
cat /m/base.txt  # Shows "layer1"
```

### Read-Only Overlay (No Upper Layer)

```bash
# Mount without upperdir/workdir = read-only
mount -t overlay overlay \
  -olowerdir=/layer1:/layer2:/layer3 \
  /merged

# Cannot write
echo "test" > /merged/test.txt  # Permission denied
```

### Using overlayfs-tools to Merge Changes

```bash
# After using overlay, merge upper into lower
./overlay merge -l /lower -u /upper

# This flattens the overlay:
# - upperdir becomes empty
# - lowerdir matches what merged view was

# Then you can remount with different base
umount /merged
# Prepare new lower layers
mount -t overlay overlay \
  -olowerdir=/newbase:/lower,upperdir=/upper,workdir=/work \
  /merged
```

---

## Capabilities and Features

### Core Capabilities

| Feature | Description | Requirements |
|---------|-------------|--------------|
| Multiple Lower Layers | Stack multiple read-only layers | Kernel 4.0+ |
| Data-Only Layers | Layers that only provide file data | Kernel 6.8+ |
| Metadata-Only Copy-Up | Copy only metadata initially, data on write | Kernel 4.19+ with metacopy |
| Redirect Directories | Rename directories without copying content | Kernel 4.6+ |
| NFS Export | Export overlay via NFS | Kernel 4.16+ with index |
| User Xattrs | Use user.overlay.* instead of trusted.* | Kernel 5.11+ |
| Layer Spec via FD | Specify layers via file descriptors | Kernel 6.13+ |

### Layer Limits

| Limit Type | Value | Notes |
|------------|-------|-------|
| Traditional API | ~60 layers | Limited by 4KB mount buffer |
| New API (fsconfig) | 128+ layers | Can specify layers incrementally |
| Docker overlay2 | 125 base layers | Software limit |
| Kernel Max | No fixed limit | Practical limit depends on path length |

### Performance Characteristics

| Operation | Cost |
|-----------|-------|
| File lookup | O(number of layers) |
| Copy-up | One-time cost per modified file |
| Metacopy | Defer copy until data modification |
| Directory merge | Merge at readdir, cached per file handle |

---

## Discussion Questions

1. **Layer Immutability**: Why did kernel developers decide lowerdir/upperdir should be immutable at mount time? What would be required to make them changeable?

2. **Use Case Alignment**: What types of applications actually need to change overlay layers at runtime? Is this an anti-pattern for the way overlayfs is designed?

3. **Performance Trade-offs**: If dynamic layer changes were supported, what would be the performance implications for dentry caching, inode management, and file lookups?

4. **Alternatives Assessment**: For use cases requiring dynamic layer composition, would a different architecture (e.g., microservices, feature flags) be more appropriate than overlayfs?

5. **Container Philosophy**: Container runtimes deliberately don't support layer changes. Does this reflect a design principle that should be respected, or is it a limitation worth working around?

6. **State Management**: If you could change layers at runtime, how would you handle copy-up state? What happens to files copied up from a layer that's then removed?

---

## Decision Points

### When to Accept Immutability

**Accept that layers cannot change at runtime when:**

- Using container runtimes (Docker, containerd) that expect immutable layers
- Building reproducible systems where layer graph represents build artifacts
- Following cloud-native best practices for immutability

### When to Use Unmount/Remount Pattern

**Use unmount/remount cycle when:**

- Occasional layer reconfiguration is acceptable
- Service interruption is tolerable
- Simplicity is preferred over complexity
- Working with traditional overlayfs use cases

### When to Consider Nested OverlayFS

**Consider nesting when:**

- Need to add layers without unmounting base layers
- Temporary layer additions only
- Performance impact of deeper layer stack is acceptable

### When to Look Beyond OverlayFS

**Consider alternatives when:**

- True dynamic layer composition is a hard requirement
- Need to frequently change layer composition at runtime
- Application architecture could be redesigned to avoid layer changes
- Union filesystem semantics aren't actually needed (e.g., just need path redirection)

### When to Use overlayfs-tools

**Use overlayfs-utils when:**

- Need to merge upperdir changes into lower layers
- Want to "flatten" an overlay before reconfiguration
- Need to understand overlayfs state via fsck
- Working offline with overlayfs directories

---

## Summary of Findings

### Core Answer to Original Question

**Can overlayfs layers be changed at runtime?**

**No.** OverlayFS mount options including `lowerdir`, `upperdir`, and `workdir` are set at mount time and cannot be changed via remount. The kernel documentation explicitly states that changes to underlying filesystems while mounted are "not allowed" and result in undefined behavior.

### Supported Approaches

1. **Unmount/Remount**: Standard pattern - unmount, optionally merge changes with overlayfs-tools, remount with new configuration
2. **New Mount API (fsconfig)**: Better for many layers, but still requires unmount/remount
3. **Data-Only Layers (kernel 6.8+)**: More flexible layer composition, but layers are still fixed at mount time
4. **Nested OverlayFS**: Add layers dynamically by stacking new overlay mounts
5. **Offline Tools**: overlayfs-tools provides merge/diff/vacuum for managing overlay state offline

### Key Constraints

- Layer graph is part of kernel superblock state and designed to be immutable
- Copy-up state, dentry caching, and inode mappings depend on stable layer configuration
- Runtime changes to lowerdir/upperdir contents may or may not be detected (caching)
- Container runtimes assume immutable layers - changing them violates container design principles

### Reference Materials

- [Kernel OverlayFS Documentation](https://docs.kernel.org/filesystems/overlayfs.html)
- [overlayfs-tools Repository](https://github.com/kmxz/overlayfs-tools) - cloned to `.test-agent/overlayfs-tools/`
- [Docker OverlayFS Storage Driver](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)
- [mount(2) Man Page](https://man7.org/linux/man-pages/man2/mount.2.html)

---

# journal - final summary and conclusions

## Research Conclusions

### Direct Answer to the Original Question

**"Can overlayfs layers be changed at runtime?"**

**Answer: NO.**

The investigation clearly shows that:

1. **Lowerdir/upperdir/workdir are immutable at mount time** - These mount options cannot be changed via remount
2. **Kernel documentation explicitly prohibits** - "Changes to underlying filesystems while part of a mounted overlay filesystem are not allowed"
3. **No supported mechanism for runtime layer changes** - The overlayfs kernel design intentionally makes layer configuration part of the immutable superblock state

### What "Changing Layers" Means

There are two different interpretations:

**Interpretation 1: Changing layer paths** (adding/removing/reordering lowerdir)
- **NOT supported** - Requires unmount/remount
- This is what the question likely meant

**Interpretation 2: Changing layer contents** (files in lowerdir/upperdir)
- **Not supported, unreliable** - May or may not be detected due to caching
- Leads to undefined behavior
- overlayfs-tools explicitly recommends running offline

### Why This Design Decision?

Based on research findings:

1. **Kernel state complexity**: Dentry caches, inode mappings, copy-up state all depend on stable layer graph
2. **Performance**: Making layers mutable would require expensive cache invalidation
3. **State management**: What happens to files copied up from removed layers?
4. **Simplicity**: Immutability enables predictable behavior and simpler implementation

### Rebuild Pattern (How to Actually "Change" Layers)

```bash
# 1. Unmount
umount /merged

# 2. Option A: Merge upperdir into lowerdir (using overlayfs-tools)
overlay merge -l /lower -u /upper

# 2. Option B: Save upperdir contents elsewhere
cp -a /upper/. /saved-upper/

# 3. Remount with new layer configuration
mount -t overlay overlay \
  -olowerdir=/newlayer1:/newlayer2:/lower,upperdir=/upper,workdir=/work \
  /merged

# 4. If using Option A: Restore saved upperdir contents
cp -a /saved-upper/. /upper/
```

### When Is This a Problem?

The immutability constraint becomes problematic when:

1. **Frequent layer reconfiguration** needed during operation
2. **Zero-downtime required** - unmount/remount causes service interruption
3. **Large upperdir** - merging takes time, extended downtime
4. **Many consumers** - coordinating unmount/remount across many mounts

### Alternative Architectures to Consider

Instead of trying to make overlayfs dynamic, consider:

1. **Feature flags** - Enable/disable functionality via configuration, not filesystem layers
2. **Microservices** - Separate services can be updated independently
3. **Dynamic linking** - Load different libraries/modules at runtime
4. **Configuration overlays** - Use configuration management instead of filesystem layering
5. **UnionFS-FUSE** - Userspace union filesystem (but with performance penalty)

### Final Recommendation

**Don't fight overlayfs design.** If you need dynamic layer changes at runtime:

1. **Question the requirement** - Is layer composition really the right abstraction?
2. **Use unmount/remount** - Accept the downtime and complexity
3. **Consider alternative architectures** - Maybe you don't need overlayfs at all
4. **Use overlayfs-tools** - For offline layer management and merging

OverlayFS is designed for **immutable layered composition**, not **dynamic runtime reconfiguration**.

---

## Alternatives

### UnionFS-FUSE

**Userspace union filesystem** - Can potentially support runtime reconfiguration, but with performance overhead.

**When to consider**: When you absolutely need dynamic layer changes and can accept performance penalty.

### MergerFS

**Userspace merge filesystem** - Simple path merging without overlayfs semantics.

**When to consider**: When you just need to combine directories, not full union filesystem behavior.

### btrfs Snapshots

**Copy-on-write snapshots** - Different model but allows flexible version management.

**When to consider**: When you can use btrfs as underlying filesystem.

### Application-Level Abstractions

**Feature flags, plugin systems, dynamic loading** - May be better than filesystem-level solutions.

**When to consider**: When the "layers" are actually application features, not filesystem contents.
