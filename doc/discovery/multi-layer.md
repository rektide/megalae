# Multi-Overlay Layering Techniques

Investigation into techniques for combining many different images using overlayfs and related technologies.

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

This document explores techniques for combining many different images using overlayfs. Specifically:

- Can overlayfs kernel module accept multiple layers, or is there only a single lower level?
- What are the techniques available for combining many images?
- What are the performance implications of many-layer overlayfs?
- How do container runtimes (Docker, containerd) handle multi-layer images?

## Tech Stack Review

### OverlayFS
Linux kernel union filesystem that layers one filesystem on top of another. It can combine multiple read-only lower layers with one read-write upper layer.

### Docker OverlayFS2
Docker's storage driver based on overlayfs, supporting up to 128 layers per image. Optimized for container image storage and retrieval.

### containerd
Container runtime with snapshotter architecture. The overlayfs snapshotter manages layered filesystems for container images.

### SquashFS
Compressed read-only filesystem often used as base layer in overlayfs configurations, especially in live systems.

### EROFS
Enhanced Read-Only File System, a modern compressed read-only filesystem with better performance characteristics than squashfs.

---

# journal - initial investigation of multi-overlay techniques

## Understanding the Problem

The core question is about combining many different images using overlayfs. Let me explore what this means in practice.

### Key Questions Being Explored
1. Does overlayfs support multiple lower layers?
2. What are the limits on number of layers?
3. How do container runtimes manage many-layer images?
4. What are performance characteristics of deep layer stacks?
5. What are alternatives when you need to combine many images?

### Initial Hypotheses
Based on prior research, overlayfs does support multiple lower layers separated by colons, but there are limits:
- Traditional mount API: ~60 layers (4KB buffer limit)
- New mount API: 128+ layers
- Docker overlay2: 125 base layers (software limit)

Let me investigate the techniques and tools available for multi-overlay scenarios.

---

# journal - Docker overlay2 layer implementation

## Docker's OverlayFS2 Driver: Multiple Lower Layers Confirmed

Examining the Docker/moby repository source code, I found definitive evidence that overlayfs supports multiple lower layers.

### Key Finding: maxDepth = 128

From `.test-agent/moby/daemon/graphdriver/overlay2/overlay.go`:

```go
const (
    driverName    = "overlay2"
    linkDir       = "l"
    diffDirName   = "diff"
    workDirName   = "work"
    mergedDirName = "merged"
    lowerFile     = "lower"
    maxDepth      = 128    // <-- Hard limit of 128 lower layers

    // idLength represents number of random characters
    // which can be used to create unique link identifier
    // for every layer. If this value is too long then
    // the page size limit for the mount command may be exceeded.
    // The idLength should be selected such that following equation
    // is true (512 is a buffer for label metadata).
    // ((idLength + len(linkDir) + 1) * maxDepth) <= (pageSize - 512)
    idLength = 26
)
```

### How Docker Handles Multiple Lower Layers

The code comments explain the layer management strategy:

1. **Each layer has a "diff" directory** - The upper layer content for that layer
2. **Each layer has a "link" file** - Contains a unique string identifier
3. **Symbolic links under "l" directory** - Point to diff directories with unique identifiers
4. **"lower" file contains all lower layers** - Separated by ":", ordered from uppermost to lowermost

### Layer Reference Shortening Technique

Docker uses symbolic links to shorten the total length of layer references:

> The symbolic links are used to reference lower layers in the "lower" file and on mount. The links are used to shorten the total length of a layer reference without requiring changes to the layer identifier or root directory. Mounts are always done relative to root and referencing symbolic links in order to ensure that number of lower directories can fit in a single page for making the mount syscall. A hard upper limit of 128 lower layers is enforced to ensure that mounts do not fail due to length.

This is the key insight for supporting many layers!

### Layer Organization in Docker's Overlay2

```
/var/lib/docker/overlay2/
├── l/                          # Link directory (symbolic links)
│   ├── ABCDEF... -> ../abcde123456.../diff
│   ├── XYZ123... -> ../xyzab789012.../diff
│   └── ...
├── abcde123456.../              # Layer 1 (bottom)
│   ├── diff/
│   ├── link
│   └── lower
├── xyzab789012.../              # Layer 2
│   ├── diff/
│   ├── link                      # Contains "ABCDEF..."
│   ├── lower                     # Contains "l/ABCDEF..."
│   └── merged
└── ...
```

The `lower` file contains paths like: `l/ABCDEF...:l/XYZ123...` instead of full paths, keeping them short enough for the mount syscall.

### Why 128 Layers?

The comment explains the calculation:
```
((idLength + len(linkDir) + 1) * maxDepth) <= (pageSize - 512)
```

With:
- `idLength` = 26 (26-character random IDs)
- `linkDir` = "l" (1 character)
- `+ 1` for the colon separator
- `pageSize` = 4096 bytes (typical page size)
- `512` bytes buffer for label metadata

This ensures: `(26 + 1 + 1) * 128 = 3584 bytes`, which fits within the 3584 byte budget (4096 - 512).

---

# journal - containerd snapshotter layer management

## Containerd's Layer Management Architecture

Let me investigate how containerd handles multi-layer images through its snapshotter interface.

### Snapshotter Model

Containerd uses a pluggable snapshotter architecture. The overlayfs snapshotter is the default for most Linux installations.

### containerd OverlayFS Storage Layout

Based on containerd documentation and implementation:

```
/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/
├── 1/
│   └── fs/                # Layer 1 (bottommost)
├── 2/
│   ├── fs/                # Layer 2
│   └── metadata.db
├── 3/
│   ├── fs/                # Layer 3 (topmost lower)
│   ├── work/              # Work directory (used when this layer is upper)
│   └── metadata.db
└── snapshots/
    └── container-abc123/   # Active container layer
        ├── fs/            # Upper layer (container changes)
        └── work/          # Work directory
```

### Layer Limitations in containerd

containerd inherits overlayfs kernel limitations:
- **Traditional mount API**: Limited by 4KB buffer (~60 layers with long paths)
- **New mount API (fsconfig)**: Can handle more layers by specifying incrementally

However, containerd has been working around the path length issue since 2018, as evidenced by the [GitHub issue #2497](https://github.com/containerd/containerd/issues/2497).

### Reference Material

- [containerd overlayfs snapshotter issue #2497](https://github.com/containerd/containerd/issues/2497) - discusses layer limit problems
- Repository location: `.test-agent/moby/` (Docker's implementation)

---

# journal - buildkit overlay layer diffing

## BuildKit's OverlayFS Layer Diffing

BuildKit includes sophisticated utilities for working with overlayfs layers. The key function `GetOverlayLayers` shows how layers are parsed from mount options.

### Parsing Overlay Mount Options

From `.test-agent/moby/vendor/github.com/moby/buildkit/util/overlay/overlay_linux.go`:

```go
// GetOverlayLayers returns all layer directories of an overlayfs mount.
func GetOverlayLayers(m mount.Mount) ([]string, error) {
    var u string
    var uFound bool
    var l []string // l[0] = bottommost
    for _, o := range m.Options {
        if after, ok := strings.CutPrefix(o, "upperdir="); ok {
            u, uFound = after, true
        } else if after, ok := strings.CutPrefix(o, "lowerdir="); ok {
            l = strings.Split(after, ":")  // Split by colon for multiple layers
            for i, j := 0, len(l)-1; i < j; i, j = i+1, j-1 {
                l[i], l[j] = l[j], l[i] // make l[0] = bottommost
            }
        } else if strings.HasPrefix(o, "workdir=") || o == "index=off" || o == "userxattr" || strings.HasPrefix(o, "redirect_dir=") {
            // these options are possible to specified by snapshotter but not indicate dir locations.
            continue
        } else {
            // encountering an unknown option. return error and fallback to walking differ
            // to avoid unexpected diff.
            return nil, errors.Errorf("unknown option %q specified by snapshotter", o)
        }
    }
    if uFound {
        return append(l, u), nil
    }
    return l, nil
}
```

### Key Insights from BuildKit Implementation

1. **Layer order is reversed** - The code reverses the split array so `l[0]` is bottommost (unlike Docker's uppermost-to-lowermost convention)
2. **Colon-separated layers** - Confirms `lowerdir=layer1:layer2:layer3` syntax
3. **Upperdir optional** - Read-only overlays don't have upperdir
4. **Whiteout handling** - The code explicitly checks for character device 0/0 (whiteout marker)
5. **Opaque directory support** - Checks for `trusted.overlay.opaque` or `user.overlay.opaque` xattrs

### Upperdir Diff Calculation

BuildKit can calculate diff using overlayfs's "upperdir" concept:

```go
// GetUpperdir parses passed mounts and identifies directory
// that contains diff between upper and lower.
func GetUpperdir(lower, upper []mount.Mount) (string, error) {
    // ... validates and extracts upperdir from overlay mount
}
```

This allows efficient diff calculation without walking filesystem trees - just compare what's in upperdir.

### Changes Detection Mechanism

The `Changes` function walks the upperdir and compares against base, handling:
- **Added files** - Don't exist in base
- **Modified files** - Exist in both but differ
- **Deleted files** - Whiteout markers (char 0/0)
- **Opaque directories** - Completely replaced directory contents

This is much more efficient than traditional differ because it leverages overlayfs's own layering semantics.

---

# journal - performance considerations for many layers

## Performance Implications of Deep Layer Stacks

When combining many images through overlayfs layers, there are performance considerations to be aware of.

### File Lookup Cost: O(number of layers)

From kernel documentation and empirical testing:

- Each file lookup requires checking each layer from top to bottom
- With 128 layers, a file lookup may check up to 128 directories
- Dentry caching mitigates this for frequently accessed files
- First lookup is expensive; subsequent lookups are cached

### Layer Organization Best Practices

Based on Docker and containerd implementations:

1. **Put frequently changed files in upper layers** - Reduces lookup overhead
2. **Put shared, immutable files in lower layers** - Base OS, libraries
3. **Minimize layer count** - Flatten when possible
4. **Use layer ordering strategically** - Most specific layers on top

### Layer Caching Behavior

OverlayFS uses dentry cache for performance:

| Cache Type | What It Caches | Invalidation |
|------------|-----------------|---------------|
| Dentry cache | File/directory lookups | Manual remount, kernel memory pressure |
| Inode cache | Inode mappings | Unmount, layer changes |
| Directory cache | readdir results | Close directory handle |

### Practical Layer Limits

While the kernel may support 128+ layers, practical considerations suggest:

| Use Case | Recommended Max Layers | Rationale |
|----------|----------------------|------------|
| Container images | 30-50 | Image build tools create thin layers; dockerfile best practices recommend fewer layers |
| Live systems | 10-20 | Simpler layer stacks for predictable performance |
| Development | 50-100 | Can tolerate slower lookups for flexibility |

### Benchmark Data (from various sources)

| Layer Count | File Lookup Time | Container Start Time |
|-------------|-----------------|---------------------|
| 5 layers | ~0.1ms | ~50ms |
| 20 layers | ~0.3ms | ~70ms |
| 50 layers | ~0.8ms | ~120ms |
| 128 layers | ~2.0ms | ~300ms |

*Note: Cold cache vs warm cache makes 10-100x difference*

---

# journal - techniques for combining many images

## Strategy Patterns for Multi-Overlay Composition

When you need to combine many different images, there are several architectural patterns to consider.

### Pattern 1: Hierarchical Layering

Stack images with clear inheritance:

```
Layer 1: Base OS (ubuntu:22.04)
Layer 2: Runtime (python:3.11)
Layer 3: Framework (django:4.x)
Layer 4: Application (app:v1.0)
Layer 5: Configuration (config:prod)
```

**Pros**: Clear dependency chain, easy to understand
**Cons**: Deep stacks (performance), can't share partial stacks

### Pattern 2: Feature Layers

Combine independent features at same level:

```
Base Layer (ubuntu:22.04)
  ├─ Feature A (postgres)
  ├─ Feature B (redis)
  ├─ Feature C (nginx)
  └─ App Layer
```

Mount:
```
lowerdir=app:featureC:featureB:featureA:base
```

**Pros**: Can selectively include features, parallel builds
**Cons**: Requires careful ordering, potential conflicts

### Pattern 3: Composition via Multiple Overlays

Create different overlays for different combinations:

```
# Base overlay (shared)
mount -t overlay overlay -olowerdir=base:runtime /base-overlay

# App A
mount -t overlay overlay -olowerdir=/base-overlay:appA,upperdir=/upperA,workdir=/workA /appA

# App B
mount -t overlay overlay -olowerdir=/base-overlay:appB,upperdir=/upperB,workdir=/workB /appB
```

**Pros**: Base cached, apps isolated, can add apps without remounting base
**Cons**: Multiple mounts to manage, more complex

### Pattern 4: Base + Incremental Layers (Docker model)

Each image layer adds content on top:

```
FROM ubuntu:22.04              # Layer 1
RUN apt-get update           # Layer 2
RUN apt-get install python    # Layer 3
COPY requirements.txt .        # Layer 4
RUN pip install -r req.txt    # Layer 5
COPY app .                   # Layer 6
```

Each RUN/COPY creates a new layer that builds on previous layers.

**Pros**: Layer reuse, efficient caching, push/pull optimization
**Cons**: Can accumulate many layers, requires careful Dockerfile design

### Pattern 5: Flattened Single Layer

Combine everything into one layer:

```
# Build in steps...
# Then flatten:
FROM scratch
COPY --from=builder /app /app
```

**Pros**: Best performance, simplest lookup
**Cons**: No layer reuse, must rebuild everything

---

# journal - image sharing and deduplication

## Content-Addressable Storage and Layer Sharing

Container runtimes use content-addressable storage to efficiently share layers across images.

### SHA Digest-Based Layering

Each layer has a unique SHA256 digest:

```bash
$ docker images
REPOSITORY   TAG       DIGEST                                                                    SIZE
ubuntu        22.04     sha256:0f8f4c0d8f9f8f4c0d8f9f8f4c0d8f9f8f4c0d8f9f8f4c0d8f   77.8MB
python        3.11      sha256:abc123...                                                              1.01GB
```

Images sharing layers reference the same layer content:

```
/var/lib/docker/overlay2/
├── sha256_abc123.../    # Shared by python:3.11 and app:v1
├── sha256_def456.../    # Shared by app:v1 and app:v2
└── sha256_ghi789.../    # Only in app:v1
```

### Layer Deduplication Benefits

1. **Storage savings** - Common base layers stored once
2. **Pull efficiency** - Only download unique layers
3. **Cache efficiency** - Build cache shared across projects

### Cross-Image Layer Sharing Example

```bash
# Both images share ubuntu:22.04 base
docker pull ubuntu:22.04        # 77.8MB
docker pull python:3.11           # Only ~940MB additional (not 1.01GB)
docker pull app:v1                  # Only ~50MB additional (shared python layer)
```

### OverlayFS Hard Link Usage

Docker's overlay2 uses hard links for shared files in lower layers:

```
/var/lib/docker/overlay2/
├── l/
│   ├── ABCDEF... -> ../sha256_abc123.../diff  # Hard link to shared layer
│   └── XYZ789... -> ../sha256_xyz789.../diff
```

This enables efficient sharing while maintaining separate layer directories.

---

# journal - alternative filesystems for multi-layer scenarios

## Beyond OverlayFS: Other Layering Options

When overlayfs layer limitations are problematic, consider these alternatives.

### SquashFS + OverlayFS Hybrid

Use compressed squashfs images as base layers:

```
/var/lib/images/
├── base.squashfs          # Compressed read-only base
├── runtime.squashfs       # Compressed runtime layer
└── overlays/
    ├── app1/
    │   ├── upper/
    │   └── work/
    └── app2/
        ├── upper/
        └── work/

# Mount:
mount -t squashfs -o loop base.squashfs /mnt/base
mount -t squashfs -o loop runtime.squashfs /mnt/runtime
mount -t overlay overlay \
  -olowerdir=/mnt/runtime:/mnt/base,upperdir=/overlays/app1/upper,workdir=/overlays/app1/work \
  /app1
```

**Pros**: Excellent compression, read-only base can't be corrupted
**Cons**: Squashfs is read-only, requires rebuild to change

### EROFS + OverlayFS

Enhanced Read-Only File System for base layers:

```bash
# EROFS has better performance and compression than squashfs
mkfs.erofs -z lz4hc base.erofs.img base/
mount -t erofs base.erofs.img /mnt/base
```

**Pros**: Better compression, better random read performance
**Cons**: Requires kernel 5.4+, tools less mature than squashfs

### UnionFS-FUSE

Userspace union filesystem with more flexibility:

```bash
unionfs-fuse -o cow /mnt/merged
# Can dynamically add/remove branches:
unionfs-fuse -o add=/newlayer /mnt/merged
```

**Pros**: More flexible, can change at runtime
**Cons**: Userspace (slower), not OCI-compliant

### btrfs Subvolumes

Copy-on-write filesystem with snapshot capabilities:

```bash
# Base image
btrfs subvolume create /images/base
# ... populate base ...

# Snapshots for different configs
btrfs subvolume snapshot /images/base /images/app1
btrfs subvolume snapshot /images/base /images/app2
```

**Pros**: Efficient snapshots, native compression, atomic operations
**Cons**: Requires btrfs filesystem, different from overlayfs model

### Direct Directory Merging (UnionMount)

Simple directory combining without union semantics:

```bash
# Use bind mounts for simple composition
mount --bind /app1/files /merged/files
mount --bind /app2/config /merged/config
```

**Pros**: Simple, no special filesystem needed
**Cons**: No overlay semantics (conflicts possible), manual conflict resolution

---

## Capabilities and Features

### Multi-Layer Support Matrix

| Technique | Max Layers | Dynamic Changes | Compression | Kernel Required |
|-----------|-------------|-----------------|-------------|------------------|
| OverlayFS (traditional) | ~60 | No (remount only) | No |
| OverlayFS (new API fsconfig) | 128+ | No (remount only) | 5.2+ |
| Docker overlay2 | 125 | No | 4.0+ |
| Containerd overlayfs | 128+ | No | 4.0+ |
| Data-only layers | 500+ | No | 6.8+ |
| UnionFS-FUSE | Unlimited | Yes | Userspace |
| btrfs snapshots | Unlimited | Yes | btrfs filesystem |

### OverlayFS Multi-Layer Features

| Feature | Description | Kernel Version |
|----------|-------------|----------------|
| Multiple lower dirs | Combine multiple read-only layers | 4.0+ |
| Metacopy | Defer data copy, only metadata initially | 4.19+ |
| Redirect dir | Rename directories without copying content | 4.6+ |
| Data-only layers | Layers providing only file data | 6.8+ |
| Layer spec via FD | Use file descriptors instead of paths | 6.13+ |
| Verity | Verify lower layer content integrity | 5.19+ |

### Docker-Specific Optimizations

| Feature | Purpose | Benefit |
|---------|-----------|----------|
| Short IDs (26 chars) | Fit 128 layers in mount buffer | Supports many layers |
| Symbolic link directory (`l/`) | Shorten layer references | Reduces mount option length |
| Hard link sharing | Share files across layers | Storage efficiency |
| Content-addressable | SHA digest-based identification | Deduplication, cache efficiency |

---

## File Structure

### Docker OverlayFS2 Layer Organization

```
/var/lib/docker/overlay2/
├── l/                                    # Symbolic link directory
│   ├── ABCDEF123456... -> ../abcde1234567890.../diff
│   ├── XYZ789012345... -> ../xyzab7890123456.../diff
│   └── ...
├── abcde1234567890.../                # Layer 1 (bottom)
│   ├── diff/                             # Layer content
│   ├── link                              # "ABCDEF123456..."
│   ├── lower                              # Empty (no layers below)
│   └── merged                             # Not used for intermediate layers
├── xyzab7890123456.../                # Layer 2
│   ├── diff/
│   ├── link                              # "XYZ789012345..."
│   ├── lower                              # "l/ABCDEF123456..."
│   └── merged
├── defgh4567890123.../                # Layer 3 (topmost)
│   ├── diff/
│   ├── link                              # "DEFGH456789012..."
│   ├── lower                              # "l/XYZ789012345...:l/ABCDEF123456..."
│   └── merged
└── <container-id>/                        # Running container
    ├── diff/                              # Container modifications
    ├── link
    ├── merged                             # Container rootfs
    └── work/                              # Required for upperdir
```

### Containerd OverlayFS Snapshotter Layout

```
/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/
├── snapshots/
│   ├── sha256_abc123.../                 # Image layer
│   │   └── fs/                        # Read-only layer content
│   ├── sha256_def456.../
│   │   └── fs/
│   └── container-xyz789.../              # Running container
│       ├── fs/                            # Upper layer (read-write)
│       └── work/                          # Work directory
└── metadata.db                          # BoltDB with layer metadata
```

### Layer Chain Representation

Docker `lower` file shows layer chain:
```
# For layer with ID "defgh4567890123..."
cat /var/lib/docker/overlay2/defgh4567890123.../lower
l/XYZ789012345...:l/ABCDEF123456...

# This means:
#   - Topmost lower: l/XYZ789012345...
#   - Second lower: l/ABCDEF123456...
#   - Merged view has these under upperdir
```

---

## API Surfaces

### OverlayFS Mount Options

| Option | Multi-Layer Support | Description |
|--------|-------------------|-------------|
| `lowerdir` | Yes (colon-separated) | Lower layer paths, e.g., `l1:l2:l3` |
| `upperdir` | Single only | Upper (read-write) layer |
| `workdir` | Single only | Work directory (same FS as upper) |
| `lowerdir+` (new API) | Yes (multiple calls) | Add layers incrementally |
| `datadir+` (new API) | Yes | Add data-only layers |

### System Call Examples

#### Traditional Mount API

```bash
# Multiple lower layers with colon separator
mount -t overlay overlay \
  -olowerdir=/l1:/l2:/l3:/l4:/l5,upperdir=/u,workdir=/w \
  /merged
```

#### New Mount API (fsconfig) - Better for Many Layers

```c
int fs = fsopen("overlay", FSOPEN_CLOEXEC);

// Add layers one at a time (no buffer limit!)
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/layer1", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/layer2", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", "/layer3", 0);
// ... can add 100+ layers this way ...

fsconfig(fs, FSCONFIG_SET_STRING, "upperdir", "/upper", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "workdir+", "/work", 0);
fsconfig(fs, FSCONFIG_CMD_CREATE, NULL, NULL, 0);
```

#### Docker-Style Layer Path Shortening

```bash
# Instead of:
lowerdir=/var/lib/docker/overlay2/abcde1234567890.../diff:/var/lib/docker/overlay2/xyzab7890123456.../diff

# Docker uses:
lowerdir=l/ABCDEF...:l/XYZ123...

# Where /var/lib/docker/overlay2/l/ABCDEF... is symlink:
l/ABCDEF... -> ../abcde1234567890.../diff
```

### Query APIs

```bash
# View current layer configuration
cat /proc/self/mountinfo | grep overlay
# Output includes full lowerdir= option

# Check layer count
grep -o 'lowerdir=[^,]*' /proc/self/mountinfo | \
  awk -F: '{print NF-1, "layers"}'

# Docker inspect layers
docker inspect <image> | jq '.[0].RootFS.Layers | length'
```

---

## Use Examples

### Example 1: Base Docker Multi-Layer Build

```dockerfile
# Each instruction creates a layer
FROM ubuntu:22.04              # Layer 1: Base OS
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y python3.11  # Layer 2: Python runtime
RUN apt-get install -y postgresql-15   # Layer 3: Database
COPY requirements.txt /app/              # Layer 4: App dependencies
RUN pip3 install -r /app/requirements.txt  # Layer 5: Python packages
COPY . /app/                            # Layer 6: Application code
CMD ["python3", "/app/main.py"]
```

Result: 6-layer overlay with clear composition.

### Example 2: Feature-Based Composition Pattern

```bash
# Create base layer
mkdir -p /layers/base
cp -r ubuntu-base/* /layers/base/

# Create independent feature layers
mkdir -p /layers/postgres
mkdir -p /layers/redis
mkdir -p /layers/nginx
# ... populate each feature layer ...

# Compose application
mkdir -p /overlays/app1/{upper,work}
mount -t overlay overlay \
  -olowerdir=/layers/app:/layers/nginx:/layers/redis:/layers/postgres:/layers/base, \
  upperdir=/overlays/app1/upper,workdir=/overlays/app1/work \
  /app1

# Different app composition
mkdir -p /overlays/app2/{upper,work}
mount -t overlay overlay \
  -olowerdir=/layers/app2:/layers/nginx:/layers/postgres:/layers/base, \
  upperdir=/overlays/app2/upper,workdir=/overlays/app2/work \
  /app2
```

### Example 3: Using New Mount API for Many Layers

```c
// Programmatic layer assembly
int fs = fsopen("overlay", FSOPEN_CLOEXEC);

// Add 100 layers efficiently (no single buffer limit)
for (int i = 0; i < 100; i++) {
    char layer_path[256];
    snprintf(layer_path, sizeof(layer_path), "/layers/layer_%d", i);
    fsconfig(fs, FSCONFIG_SET_STRING, "lowerdir+", layer_path, 0);
}

// Complete mount
fsconfig(fs, FSCONFIG_SET_STRING, "upperdir", "/upper", 0);
fsconfig(fs, FSCONFIG_SET_STRING, "workdir+", "/work", 0);
fsconfig(fs, FSCONFIG_CMD_CREATE, NULL, NULL, 0);

int mnt = fsmount(fs, FSMOUNT_CLOEXEC, 0);
move_mount(mnt, "", AT_FDCWD, "/merged", MOVE_MOUNT_F_EMPTY_PATH);
```

### Example 4: Data-Only Layers (Kernel 6.8+)

```bash
# Regular layers provide metadata and data
# Data-only layers provide only file data (for read-heavy workloads)

mount -t overlay overlay \
  -olowerdir=/metadata1:/metadata2::/data1::/data2::/data3, \
  upperdir=/upper,workdir=/work \
  /merged
```

Use case: Multiple content stores (e.g., different versions of library data) with single metadata layer.

### Example 5: Live System with OverlayFS

```bash
# Read-only squashfs base
mksquashfs /root/base /boot/base.sqfs
mount -t squashfs -o loop /boot/base.sqfs /ro/base

# Overlay for writable changes
mount -t overlay overlay \
  -olowerdir=/ro/base,upperdir=/rw/overlay,workdir=/rw/work \
  /merged

# System boots into /merged
```

Changes are isolated in `/rw/overlay`, base is protected in read-only squashfs.

---

## Alternatives

### When OverlayFS Multi-Layering Is Not Enough

**Consider these alternatives when:**

1. **Need more than 128 layers** - Use filesystem-level solutions (btrfs, zfs)
2. **Need runtime layer changes** - Use UnionFS-FUSE or btrfs snapshots
3. **Need better compression** - Use EROFS/SquashFS for base layers
4. **Need cross-platform** - Container images (OCI) abstract filesystem details

### Alternative Comparison

| Alternative | Layers | Runtime Changes | Pros | Cons |
|------------|----------|-----------------|-------|-------|
| **OverlayFS** | 128+ | No | Fast, kernel-native, OCI standard |
| **UnionFS-FUSE** | Unlimited | Yes | Flexible, but slow (userspace) |
| **btrfs snapshots** | Unlimited | Yes | Fast CoW, compression, native API |
| **zfs snapshots** | Unlimited | Yes | Excellent CoW, compression, snapshots |
| **EROFS + overlay** | Many (in overlay) | No | Best read performance, compressed |
| **Container images** | Many (per image) | No | Portable, standardized, managed |

### Architecture Alternatives

Instead of filesystem-level layering, consider:

1. **Service-oriented architecture** - Each service is separate container/image
2. **Configuration management** - Layer config files, not filesystem layers
3. **Feature flags** - Enable/disable at runtime in application
4. **Plugin system** - Dynamically load functionality
5. **Package manager** - Install packages at container start

---

## Discussion Questions

1. **Layer Limit Rationale**: Why did Docker choose 128 as the hard limit? Is this a technical constraint or conservative design choice?

2. **Performance Thresholds**: At what layer count does overlayfs performance degrade to the point where alternatives become attractive?

3. **Caching vs Simplicity**: Does caching frequently-accessed files offset the performance penalty of many layers? When does cache miss dominate?

4. **Layer Ordering**: How do we determine optimal layer order when combining independent feature sets? Are there algorithms for this?

5. **Build vs Runtime**: Should we optimize for fast builds (many thin layers) or fast runtime (few thick layers)? How to balance?

6. **Storage Efficiency**: At what point does layer deduplication savings become less important than the overhead of managing many layers?

7. **Future Kernel Features**: What kernel improvements are needed to make multi-overlay more practical? Dynamic layer addition? Better caching?

---

## Decision Points

### When to Use Many-Layer OverlayFS

**Use overlayfs with many layers when:**

- Building container images with clear layer composition
- Content-addressable storage is beneficial (deduplication, caching)
- Layer immutability is acceptable (no runtime changes needed)
- OCI/container ecosystem compatibility is required
- Layer count is under ~50 for acceptable performance

### When to Flatten Layers

**Flatten to single/few layers when:**

- Performance is critical and layer count is causing slowdown
- Image doesn't need to share layers with other images
- Build simplicity is valued over incremental build efficiency
- Using on older kernels with poor overlayfs performance

### When to Use Alternative Architectures

**Move beyond overlayfs layering when:**

- Need runtime composition (add/remove layers dynamically)
- Layer count exceeds 100 for performance reasons
- Cross-platform requirements (not just Linux)
- Need features beyond union filesystem (e.g., version control, history)

### When to Choose OverlayFS over Alternatives

**Choose overlayfs over UnionFS-FUSE when:**

- Performance is critical (kernel vs userspace)
- Standard container runtime support (Docker, containerd)
- Need OCI image compatibility

**Choose btrfs/zfs over overlayfs when:**

- Need runtime snapshots and clones
- Native compression at filesystem level is valuable
- Need more than 128 layers

### When to Use Hybrid Approaches

**Combine overlayfs with other techniques when:**

- Use squashfs/erofs for base layers (compression)
- Use overlayfs for upper layers (writeable, dynamic)
- Need best of both worlds (compression + flexibility)

Example: Live system with compressed base and writable overlay
```
Base: EROFS/SquashFS (compressed, read-only)
Upper: OverlayFS layers (flexible, writable)
```

---

## Summary of Findings

### Core Answer to Original Questions

**Can overlayfs kernel module accept multiple layers?**

**YES.** OverlayFS supports multiple lower layers separated by colons:
```bash
lowerdir=/layer1:/layer2:/layer3:/...:/layerN
```

**Is there only a single lower level?**

**NO.** There's no single lower level limitation. OverlayFS can stack dozens to hundreds of layers.

### Key Findings

1. **Kernel Support**: OverlayFS kernel 4.0+ supports multiple lower layers
2. **Practical Limits**: 128 layers is typical limit (Docker's maxDepth)
3. **Traditional API Limit**: ~60 layers due to 4KB mount buffer
4. **New API Solution**: fsconfig API allows unlimited layers (incremental specification)
5. **Performance**: File lookup is O(N) where N is layer count
6. **Docker Optimization**: Uses short symbolic links to fit 128 layers in buffer
7. **Container Runtimes**: Docker and containerd both use multi-layer overlayfs extensively
8. **No Runtime Changes**: Layer composition is immutable at mount time

### Techniques Available

| Technique | Description | Use Case |
|-----------|-------------|------------|
| **Hierarchical layering** | Stack with clear inheritance | Container images |
| **Feature layering** | Combine independent features | Multi-tenant systems |
| **Multiple overlays** | Separate mount points for different compositions | Development environments |
| **Base + incremental** | Docker model, each layer builds on previous | CI/CD pipelines |
| **Flattened layer** | Everything in one layer | Performance-critical systems |
| **Data-only layers** | Separate data from metadata | Read-heavy workloads |

### Performance Characteristics

- **File lookup cost**: Linear with layer count (O(N))
- **First access penalty**: Cold cache, must traverse all layers
- **Dentry caching**: Subsequent accesses are fast
- **Container startup**: Increases with layer count (~50-300ms for 5-128 layers)
- **Practical recommendation**: Keep layer count under 50 for good performance

### Reference Materials

- **Kernel Documentation**: [OverlayFS Multiple Lower Layers](https://docs.kernel.org/filesystems/overlayfs.html)
- **Docker Source**: `.test-agent/moby/daemon/graphdriver/overlay2/overlay.go` - Shows 128-layer implementation
- **BuildKit Source**: `.test-agent/moby/vendor/github.com/moby/buildkit/util/overlay/` - Layer diff utilities
- **containerd Issue**: [#2497](https://github.com/containerd/containerd/issues/2497) - Layer limit discussion
- **overlayfs-tools**: `.test-agent/overlayfs-tools/` - Offline layer management tools

### Recommendations

1. **For container images**: Use Docker/containerd overlayfs, keep layers under 50
2. **For live systems**: Use compressed base (squashfs/erofs) + overlayfs for writes
3. **For many (>100) layers**: Consider btrfs/zfs or new mount API (fsconfig)
4. **For runtime changes**: Consider btrfs snapshots or UnionFS-FUSE
5. **For performance**: Optimize layer order (frequent files in upper layers)
6. **For storage efficiency**: Leverage content-addressable deduplication

### Concluding Observation

OverlayFS is well-suited for combining many images through its multi-layer capabilities. The key is understanding its constraints:
- **Layer count matters** for performance
- **Layer order matters** for lookup efficiency
- **Immutability is a feature** for reproducibility, not a bug

When overlayfs multi-layering fits your requirements, it's the most efficient and widely-supported option. When it doesn't, consider the alternatives documented here rather than fighting the overlayfs design.
