# systemd-run-layers

Research on systemd-run options for allowing additional mounts or sysext's to be in the target's filesystem.

# Journal - Initial investigation setup

Created research file and cloned systemd repository to `.test-agent/systemd/` for reference material.

Launched agent to review systemd-run tech stack.

Research complete. Document includes:
- Tech stack review of systemd-run, sysext, confext, and related components
- Detailed documentation of mount/extension options (ExtensionImages=, ExtensionDirectories=, MountImages=, BindPaths=, TemporaryFileSystem=, etc.)
- Extension-release file format and compatibility checking
- Comparison of system-wide vs per-unit extensions
- Practical examples for common use cases
- Decision points and trade-offs
- Discussion questions for implementation planning
- Alternatives and related technologies
- Reference links and source code locations

## Tech Stack Review

### Overview
The systemd-run tool provides sophisticated mechanisms for running commands in isolated environments with layered filesystem capabilities. This review covers the key technologies and components that enable mount/layering functionality.

---

### Core Components

#### systemd-run
**Purpose**: Create and run transient scope or service units with specified commands

**What it's known for**:
- Running commands in managed, detached execution environments
- Creating transient `.service` or `.scope` units dynamically
- Support for timers, paths, and socket-activated services
- Powerful isolation and resource control options

**Key options for layering**:
- `--root-directory=PATH` or `-R`: Set root directory for executed processes
- `--same-root-dir`: Use the root directory of systemd-run process itself
- `--working-directory=PATH` or `-d`: Set working directory relative to root
- `--property=KEY=VALUE` or `-p`: Set arbitrary unit properties

**Implementation location**: `src/run/run.c` (127KB C source)

---

### System Extensions (systemd-sysext)

**Purpose**: Dynamically extend `/usr/` and `/opt/` directory hierarchies at runtime without persistent modifications

**What it's known for**:
- Adding debug/development tools to immutable OS images
- Overriding OS resources with newer versions temporarily
- Runtime extension of read-only base images

**Key capabilities**:
- Uses overlayfs to merge extension images with host hierarchies
- Supports directory-based, disk image (.raw), and GPT partition formats
- Extension images searched in `/etc/extensions/`, `/run/extensions/`, `/var/lib/extensions/`
- Version compatibility enforced via `/usr/lib/extension-release.d/extension-release.*` files
- Can work with symlinks, Verity authentication, and encryption

**Commands**: `status`, `merge`, `unmerge`, `refresh`, `list`

**Implementation location**: `src/sysext/sysext.c` (124KB C source with extensive overlayfs handling)

---

### Configuration Extensions (systemd-confext)

**Purpose**: Dynamically extend `/etc/` directory hierarchy at runtime

**What it's known for**:
- Runtime reconfiguration of OS services without system reboot
- Swapping configuration parameter values dynamically
- Clean configuration layering - old configs disappear when image is removed

**Key capabilities**:
- Similar to sysext but operates only on `/etc/`
- Merged hierarchy mounted with `nosuid` and `noexec` by default
- Images searched in `/run/confexts/`, `/var/lib/confexts/`, `/usr/lib/confexts/`, `/usr/local/lib/confexts/`
- Version matching via `/etc/extension-release.d/extension-release.*` files
- Uses `CONFEXT_LEVEL` for version compatibility

**Implementation**: Shares infrastructure with systemd-sysext

---

### systemd-mount

**Purpose**: Create and manage transient mount and automount points

**What it's known for**:
- Scheduling mount operations through systemd service manager
- Automatic dependency handling (parent mounts, filesystem checks)
- Support for auto-mounting with idle timeouts

**Key options**:
- `--tmpfs` or `-T`: Create temporary filesystem
- `--automount=BOOL`: Create automount point instead of regular mount
- `--discover`: Probe mount source for metadata
- `--bind-device`: Bind mount unit lifetime to backing device

**Implementation location**: `src/mount/mount-tool.c` (61KB C source)

---

### Portable Services (portablectl)

**Purpose**: Attach, detach, or inspect portable service images

**What it's known for**:
- Bundling multiple services/units together
- Transferring complete service stacks between systems
- Service-level sandboxing with profiles

**Key capabilities**:
- Images can be directory trees, btrfs subvolumes, or raw disk images (.raw)
- Attaching copies unit files and adds `RootDirectory=` or `RootImage=` settings
- Security profile drop-ins for isolation
- Image policies for verity/signed/encrypted validation
- A/B versioning support with underscore notation

**Commands**: `list`, `attach`, `detach`, `reattach`, `inspect`, `is-attached`, `read-only`, `remove`, `set-limit`

**Implementation locations**:
- `src/portable/portable.c` (109KB C source)
- `src/portable/portablectl.c` (58KB C source)

---

### Layering and Isolation Mechanisms

#### OverlayFS

**Purpose**: Kernel filesystem for merging multiple directory layers

**What it's known for**:
- Layered filesystem combining multiple read-only and writable layers
- Docker/podman container storage backend
- Copy-on-write (COW) semantics

**In systemd context**:
- Used by systemd-sysext to merge extension images with host
- Supports lowerdir (read-only layers), upperdir (writable layer), workdir
- Can create ephemeral or persistent overlays
- Version checking prevents incompatible layers

**Implementation**: Extensive overlayfs handling in `src/sysext/sysext.c` including:
- `OverlayFSPaths` structure for managing layered paths
- `mount_overlayfs()` function for creating overlay mounts
- Mutable mode support with write routing directories
- Support for ephemeral, import, and ephemeral-import modes

#### RootDirectory / RootImage

**Purpose**: Change the root filesystem for service processes

**What it's known for**:
- Running processes in chroot-like or pivot-root environments
- Running services from disk images or container images
- Creating isolated execution contexts

**RootDirectory=**:
- Takes a directory path relative to host root
- Uses `pivot_root()` or `chroot()` system call
- Works with `MountAPIVFS=` to mount API filesystems

**RootImage=**:
- Takes a block device node or regular file
- Mounts filesystem from disk image
- Supports GPT partition tables and UAPI Discoverable Partitions Specification
- Can use Verity for integrity verification
- Can use dm-verity encryption

**Related options**:
- `RootImageOptions=`: Mount options for disk images
- `RootHash=`: dm-verity root hash for integrity
- `RootVerity=`: dm-verity data file path
- `RootEphemeral=`: Run in ephemeral copy of root directory/image

#### Mount Namespaces

**Purpose**: Create isolated mount hierarchies per unit

**What it's known for**:
- Each unit gets its own view of the filesystem
- Changes in one namespace don't affect others
- Essential for containerization

**In systemd context**:
- Managed through `MountAPIVFS=yes` option
- Creates private `/proc/`, `/sys/`, `/dev/`, `/run/` inside namespace
- `BindReadOnlyPaths=` for read-only bind mounts
- `BindPaths=` for writable bind mounts
- Mount propagation via `/run/systemd/propagate/` mechanism

**Implementation**: `src/core/namespace.c` (165KB C source with extensive namespace handling)

#### Mutability Modes

**Purpose**: Control whether merged hierarchies are writable

**Available modes**:
1. **no**: Force immutable mode (default)
2. **auto**: Enable mutable mode only if write routing directories exist
3. **yes**: Force mutable mode, create write routing directories
4. **import**: Immutable mode but merge write routing contents into host
5. **ephemeral**: Mutable mode with ephemeral write routing (discarded on unmerge)
6. **ephemeral-import**: Mutable with ephemeral writes but import existing contents

**Write routing locations**:
- `/var/lib/extensions.mutable/usr/` for `/usr/` writes
- `/var/lib/extensions.mutable/opt/` for `/opt/` writes
- `/var/lib/extensions.mutable/etc/` for `/etc/` writes
- Can use symlinks to route writes back to base directories

---

### Supporting Technologies

#### Image Policy

**Purpose**: Control which images are acceptable for mounting

**What it's known for**:
- Security validation for disk images
- Support for Verity signatures, encryption, and plain images
- Prevents downgrading security by image replacement

**Default policies**:
- RootImagePolicy: `root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:...`
- ExtensionImagePolicy: `root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent`

#### Extension Images

**Supported formats**:
- Plain directories or btrfs subvolumes
- Disk images with GPT partition labels (UAPI.2 Discoverable Partitions Spec)
- Disk images without partition table (naked filesystem: erofs, squashfs, ext4)

**Search paths for sysext**:
- `/etc/extensions/`
- `/run/extensions/`
- `/var/lib/extensions/`
- `/.extra/sysext/` (in initrd, populated by systemd-stub from ESP)

**Search paths for confext**:
- `/run/confexts/`
- `/var/lib/confexts/`
- `/usr/lib/confexts/`
- `/usr/local/lib/confexts/`

#### Verity and Encryption

**Purpose**: Provide integrity and confidentiality for images

**What it's known for**:
- dm-verity for read-only integrity verification
- dm-crypt for encryption
- PKCS7 signatures for root hash verification
- Kernel keyring and TPM2 support

**Usage in systemd**:
- Verity data embedded in images or in separate `.verity` files
- Root hashes in `.roothash` files or extended attributes
- Signatures in `.roothash.p7s` files
- Kernel config requirements: `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG`

---

### Key Source Files

| Component | Source File | Lines | Purpose |
|-----------|-------------|-------|---------|
| systemd-run | `src/run/run.c` | ~127,000 | Main systemd-run implementation |
| systemd-sysext | `src/sysext/sysext.c` | ~124,000 | System extension with overlayfs support |
| systemd-mount | `src/mount/mount-tool.c` | ~61,000 | Transient mount/automount tool |
| Portable services | `src/portable/portable.c` | ~109,000 | Portable service image handling |
| Portable control | `src/portable/portablectl.c` | ~58,000 | Portable service CLI |
| Namespace setup | `src/core/namespace.c` | ~165,000 | Mount/user/UTS namespace creation |
| Mount utilities | `src/shared/mount-util.c` | ~92,000 | Shared mount-related functions |
| Core mount | `src/core/mount.c` | ~93,000 | .mount unit handling |

---

### Relationships Between Components

```
systemd-run
    ├── Uses RootDirectory= / RootImage= for filesystem isolation
    ├── Creates mount namespaces via MountAPIVFS=
    │   └── Can mount overlayfs for layering
    ├── Can use ExtensionImage= for per-unit extensions
    └── Interacts with systemd-sysext for system-wide extensions
        ├── Uses overlayfs for merging layers
        ├── Supports sysext (/usr, /opt) and confext (/etc)
        ├── Provides mutable modes for write handling
        └── Uses image policy for security validation

portablectl
    └── Manages portable service images
        ├── Attaches with RootDirectory=/RootImage= directives
        ├── Provides sandboxing profiles
        └── Similar image format support to sysext
```

---

### Use Case Summary

| Use Case | Recommended Approach | Key Technologies |
|----------|-------------------|-------------------|
| Run command with custom root | `systemd-run --root-directory=PATH` | RootDirectory, namespaces |
| Add debug tools to immutable OS | System extension image in `/var/lib/extensions/` | systemd-sysext, overlayfs |
| Runtime configuration update | Config extension image in `/var/lib/confexts/` | systemd-confext, overlayfs |
| Bundle multiple services | Portable service image (.raw) | portablectl, RootImage |
| Ephemeral writable root | `RootEphemeral=yes` with systemd-run | btrfs snapshots/reflinks |
| Auto-mounted removable media | `systemd-mount --discover --automount` | systemd-mount, udev integration |

---

# Journal - systemd-run mount and extension options

Researched systemd-run options for additional mounts and sysext support in systemd source code and documentation.

## Key systemd-run unit directives for mounts and extensions:

### ExtensionImages=
Mounts disk images (block device or loopback file) and sets up OverlayFS on target hierarchies:
- **sysext images**: Overlay on `/usr/` and `/opt/`
- **confext images**: Overlay on `/etc/`
- Format: `source:options` (optional colon for mount options)
- Can prefix with `-` to ignore non-existent sources
- Images listed first to last → overlay layers bottom to top
- Requires `extension-release.*` files in images for version compatibility
- Mount option `x-systemd.relax-extension-release-check` disables name matching check
- Works with notify-reload service type for dynamic confext updates

Example syntax:
```
ExtensionImages=/path/to/image.raw:ro
ExtensionImages=/path/to/image1.raw /path/to/image2.raw
ExtensionImages=-/optional/image.raw
```

### ExtensionDirectories=
Similar to ExtensionImages but uses directories instead of disk images:
- Sets up read-only OverlayFS on `/usr/`, `/opt/` (sysext) or `/etc/` (confext)
- Format: `directory-path` (whitespace-separated list)
- Can prefix with `-` to ignore non-existent directories
- Requires `extension-release.*` files in directories
- Requires kernel v5.11+ for user namespace support

Example:
```
ExtensionDirectories=/var/lib/extensions/my-sysext
ExtensionDirectories=/run/extensions/debug-tools
```

### MountImages=
Mounts disk images to specific destination paths:
- Format: `source:destination[:options]`
- Source: block device or loopback file
- Destination: path where to mount
- Options: mount options for the image
- Can specify partition-specific options with colon-separated tuples
- Can prefix with `-` to ignore non-existent sources
- Escapes colons in paths with `\:`

Example:
```
MountImages=/data/myimage.raw:/mnt/data:ro
MountImages=/dev/loop0:/opt/app
```

### BindPaths= and BindReadOnlyPaths=
Creates unit-specific bind mounts:
- Format: `source[:destination[:option]]`
- Destination and option are optional (default to same as source)
- Options: `rbind` or `norbind`
- Can prefix with `-` to ignore non-existent sources
- Implies `PrivateMounts=` (creates mount namespace)
- Particularly useful with `RootDirectory=`/`RootImage=`

Example:
```
BindPaths=/host/path:/container/path
BindReadOnlyPaths=/readonly/path
BindPaths=-/optional/path
```

## Implementation details from source code:
- Main systemd-run: `src/run/run.c`
- Extension/mount handling: `src/core/namespace.c`
- Extensive overlayfs management with OverlayFSPaths structure
- Extension images first mounted to `/run/systemd/unit-extensions/`
- Overlay lowerdir constructed from extension sources

Reference documentation:
- systemd.exec(5) - ExtensionImages, ExtensionDirectories, MountImages, BindPaths
- systemd-run(1) - main command-line tool

## Additional mount-related options

### TemporaryFileSystem=
Creates tmpfs mounts on specified paths:
- Format: `path[:options]` (colon-separated, optional mount options)
- Default mount options: `nodev,strictatime,mode=0755`
- Options like `size=10%` or `ro` can be specified
- Creates new file system namespace
- Useful for hiding files while exposing specific paths via bind mounts

Example:
```
TemporaryFileSystem=/var:ro
TemporaryFileSystem=/tmp:size=100M
```

### ReadOnlyPaths=, ReadWritePaths=, InaccessiblePaths=, ExecPaths=, NoExecPaths=
Controls access to filesystem paths within namespaces:
- Space-separated list of paths relative to host's root
- Can prefix with `-` to ignore non-existent paths
- Can prefix with `+` to make relative to unit's root directory
- `ReadWritePaths=`: Full read/write access
- `ReadOnlyPaths=`: Read-only access (writing refused)
- `InaccessiblePaths=`: Makes paths inaccessible
- `ExecPaths=`: Allows execution within path
- `NoExecPaths=`: Prevents execution within path
- Nesting possible (e.g., ReadWritePaths inside ReadOnlyPaths)

Example:
```
ReadOnlyPaths=/etc /usr
ReadWritePaths=/var/lib/myapp
InaccessiblePaths=/home /root
```

### PrivateTmp=
Creates private /tmp and /var/tmp namespaces:
- Takes boolean or `disconnected` as argument
- Isolates temporary files from other processes
- Files removed after service stops
- `disconnected` implied when DynamicUser= enabled

Example:
```
systemd-run -p PrivateTmp=yes command
```

## Using these options with systemd-run

All mount-related options can be passed to systemd-run using the `-p` or `--property` flag:
```
systemd-run -p ExtensionImages=/path/to/image.raw command
systemd-run -p MountImages=/image.raw:/mnt/data command
systemd-run -p BindPaths=/host/path:/container/path command
systemd-run -p ExtensionDirectories=/var/lib/extensions/my-ext command
systemd-run -p TemporaryFileSystem=/var:ro command
systemd-run -p ReadOnlyPaths=/etc /usr command
systemd-run -p PrivateTmp=yes command
```

### Combining options
Multiple properties can be specified:
```
systemd-run -p ExtensionImages=/ext.raw -p BindPaths=/data:/app/data command
systemd-run -p RootImage=/os.raw -p ExtensionImages=/debug.raw command
```

### Example scenarios

1. **Add sysext to a running service**:
```
systemd-run -p ExtensionImages=/var/lib/extensions/debug-tools.raw my-service
```

2. **Mount additional data image**:
```
systemd-run -p MountImages=/data.img:/data:ro -p ReadOnlyPaths=/data command
```

3. **Create isolated environment with specific bind mounts**:
```
systemd-run -p PrivateTmp=yes -p BindReadOnlyPaths=/dev/log command
```

4. **Layer multiple extensions** (order matters - first to last = bottom to top):
```
systemd-run -p ExtensionImages=/base.raw /tools.raw /debug.raw command
```

5. **Hide most of /var but expose specific path**:
```
systemd-run -p TemporaryFileSystem=/var:ro -p BindReadOnlyPaths=/var/lib/myapp command
```

6. **Use directory-based extensions**:
```
systemd-run -p ExtensionDirectories=/run/extensions/my-ext command
```

# Journal - extension-release file format and compatibility

Extension images (both sysext and confext) require metadata files for compatibility checking.

## Extension-release file locations

**sysext images**:
- Location: `/usr/lib/extension-release.d/extension-release.IMAGE`
- Purpose: Identify sysext and verify compatibility with base OS
- Overlay targets: `/usr/` and `/opt/`

**confext images**:
- Location: `/etc/extension-release.d/extension-release.IMAGE`
- Purpose: Identify confext and verify compatibility with base OS
- Overlay targets: `/etc/`

## Extension-release file format

Extension-release files use the same syntax as os-release with specific fields:

### Required compatibility fields:
- `ID=`: Must match host ID or be in host ID_LIKE
- `VERSION_ID=`: Must match host VERSION_ID (if SYSEXT_LEVEL/CONFEXT_LEVEL not present)
- `SYSEXT_LEVEL=` (sysext): Extension support level (preferred over VERSION_ID)
- `CONFEXT_LEVEL=` (confext): Extension support level (preferred over VERSION_ID)

### Optional identification fields (with SYSEXT_ prefix):
- `SYSEXT_ID=myext`: Identifies the extension itself
- `SYSEXT_VERSION_ID=1.2.3`: Extension version

### Example sysext extension-release file:
```
ID=fedora
VERSION_ID=32
SYSEXT_ID=my-debug-tools
SYSEXT_VERSION_ID=1.0
```

### Example confext extension-release file:
```
ID=debian
VERSION_ID=12
CONFEXT_LEVEL=5
CONFEXT_ID=my-config
CONFEXT_VERSION_ID=1.2
```

## Compatibility checking rules

When mounting an extension image/directory:
1. Extension `ID=` must match host `ID=` OR be in host `ID_LIKE=`
2. Either `SYSEXT_LEVEL=`/`CONFEXT_LEVEL=` must match host level
   OR `VERSION_ID=` must match host `VERSION_ID=` (if level not present)
3. This prevents merging incompatible ABI/API layers

## File naming conventions

The `IMAGE` part of `extension-release.IMAGE` filename must exactly match:
- The image file name with suffix removed (for disk images)
- The directory name (for directory-based extensions)

Example:
- Image: `/path/to/debug-tools.raw` → extension-release file: `extension-release.debug-tools`
- Directory: `/var/lib/extensions/my-sysext` → extension-release file: `extension-release.my-sysext`

## Relaxing filename matching check

Mount option `x-systemd.relax-extension-release-check` can be added to disable strict filename matching:
```
ExtensionImages=/path/to/image.raw:x-systemd.relax-extension-release-check
```

## Image policy for extensions

`ExtensionImagePolicy=` controls which images are acceptable for extension mounting.

Default policy accepts:
```
root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent
```

This means extensions can be:
- verity-verified images
- signed images  
- encrypted images
- unprotected (plain) images
- absent (optional - non-existent sources ignored)

Image policy can be customized using `-p ExtensionImagePolicy=...` with systemd-run.

## Related man pages

- os-release(5) - Full specification of os-release and extension-release formats
- systemd-sysext(8) - System extension management tool
- systemd.image-policy(7) - Image policy specification

# Journal - System-wide vs per-unit extensions

There are two approaches to using system extensions with systemd:

## System-wide extensions (systemd-sysext/systemd-confext)

**How it works**:
- Activates extensions globally for the entire system
- Runs as a service: `systemd-sysext.service` (activated before `basic.target`)
- All services see the merged extensions

**Commands**:
```bash
systemd-sysext [status|merge|unmerge|refresh|list]
systemd-confext [status|merge|unmerge|refresh|list]
```

**Search paths for sysext**:
- `/etc/extensions/` - Can mask extensions with lower priority
- `/run/extensions/` - For runtime extensions
- `/var/lib/extensions/` - Primary installation location
- `/.extra/sysext/` - In initrd (populated by systemd-stub)

**Search paths for confext**:
- `/run/confexts/` - Runtime extensions
- `/var/lib/confexts/` - Primary installation location
- `/usr/lib/confexts/` - Read-only system extensions
- `/usr/local/lib/confexts/` - Local extensions

**Image formats**:
1. Plain directories or btrfs subvolumes
2. Disk images with GPT partition table (UAPI.2 spec)
3. Naked filesystem images (erofs, squashfs, ext4) without partition table

**Activation**:
- Automatic on boot if service enabled
- All extensions automatically merged (no enable/disable mechanism)
- Can mask extensions by creating empty directory with same name in `/etc/extensions/`

**Mutability modes**:
- `disabled` (default): Force immutable, writes rejected
- `auto`: Enable mutability only if write routing dirs exist in `/var/lib/extensions.mutable/`
- `enabled`: Force mutable, create write routing dirs automatically
- `import`: Immutable but merge write routing contents into host
- `ephemeral`: Mutable with ephemeral writes (discarded on unmerge)
- `ephemeral-import`: Mutable with ephemeral writes but import existing contents

**Write routing directories** (for mutable modes):
- `/var/lib/extensions.mutable/usr/` → `/usr/` writes
- `/var/lib/extensions.mutable/opt/` → `/opt/` writes
- `/var/lib/extensions.mutable/etc/` → `/etc/` writes

**Use cases**:
- Adding debug tools to immutable OS images
- Updating `/etc/` configuration without modifying base system
- Extension of read-only base systems

**Limitations**:
- Extensions are global (all services affected)
- Cannot target specific services
- Not suitable for earliest boot (runs after filesystems mounted)
- Cannot ship system services or sysusers definitions

## Per-unit extensions (ExtensionImages=/ExtensionDirectories=)

**How it works**:
- Extensions specific to individual service units
- Merged only for that unit's processes
- Other services unaffected

**Usage via systemd-run**:
```bash
systemd-run -p ExtensionImages=/path/to/image.raw command
systemd-run -p ExtensionDirectories=/var/lib/extensions/my-ext command
```

**Image formats**: Same as system-wide (directories, disk images, naked filesystems)

**Per-unit search**: Extensions specified explicitly on unit, not auto-discovered

**Use cases**:
- Service-specific tools/libraries
- Development/debugging extensions for specific services
- Testing extensions without affecting other services
- Per-service configuration overrides

**Advantages**:
- Targeted - only affects specified unit
- Service isolation
- Can test different extension combinations per service
- No system-wide impact

**Limitations**:
- Must specify extensions per unit
- No automatic discovery of extension images
- More configuration overhead for many services

## Key differences

| Aspect | System-wide (sysext/confext) | Per-unit (ExtensionImages/Directories) |
|---------|------------------------------|----------------------------------------|
| Scope | All services | Single service unit |
| Discovery | Automatic from search dirs | Explicit per unit |
| Configuration | Service enable/disable | Unit property setting |
| Mutability | 6 modes (disabled/auto/enabled/import/ephemeral/ephemeral-import) | Read-only overlays only |
| Reload support | systemd-sysext refresh | notify-reload service type (confext only) |
| Write routing | `/var/lib/extensions.mutable/` | N/A (read-only) |
| Masking | Empty dir in `/etc/extensions/` | Just remove from unit config |
| Boot timing | Before `basic.target` | When unit starts |
| Use case | Global tools, base OS extension | Service-specific extensions |

## Choosing the right approach

**Use system-wide sysext when**:
- Extension should be available to all services
- Debugging tools for entire system
- Base OS needs extension on immutable image
- Want automatic discovery/activation

**Use per-unit extensions when**:
- Service needs specific version of tools
- Testing extensions without affecting system
- Service isolation required
- Different services need different extensions

**Combined usage**:
Can use both together - system-wide extensions for common tools, per-unit extensions for service-specific needs. Per-unit extensions will layer on top of system-wide extensions based on overlay order.

# Journal - Examples and practical usage

## Practical examples

### Example 1: Adding debug tools to a specific service
```bash
# Create sysext image with debug tools
mkfs.ext4 /path/to/debug-tools.raw
mount -o loop /path/to/debug-tools.raw /mnt
# Add tools to /mnt/usr/bin/ and create extension-release file
umount /mnt

# Run service with debug tools extension
systemd-run -p ExtensionImages=/path/to/debug-tools.raw my-application
```

### Example 2: Service-specific configuration via confext
```bash
# Create confext directory with service config
mkdir -p /var/lib/confexts/my-service-config/etc/my-service
cat > /var/lib/confexts/my-service-config/etc/extension-release.d/extension-release.my-service-config << EOF
ID=debian
VERSION_ID=12
CONFEXT_LEVEL=5
EOF

# Add config files to the directory

# Run service with config extension
systemd-run -p ExtensionDirectories=/var/lib/confexts/my-service-config my-service
```

### Example 3: Isolated environment with data image
```bash
# Create data image
mkfs.ext4 /path/to/data.raw
mount -o loop /path/to/data.raw /mnt
mkdir -p /mnt/data
umount /mnt

# Run with data image mounted read-only
systemd-run -p RootImage=/os.raw \
           -p MountImages=/path/to/data.raw:/data:ro \
           -p ReadOnlyPaths=/data \
           my-app
```

### Example 4: Combining multiple extensions
```bash
# Layer extensions - first listed is bottom of stack
systemd-run -p ExtensionImages=/base-tools.raw /dev-tools.raw /debug-tools.raw my-app
```

### Example 5: Ephemeral /tmp with specific bind mount
```bash
systemd-run -p PrivateTmp=yes \
           -p BindReadOnlyPaths=/dev/log \
           my-service
```

### Example 6: Hide /var but expose specific paths
```bash
systemd-run -p TemporaryFileSystem=/var:ro \
           -p BindReadOnlyPaths=/var/lib/myapp \
           -p ReadWritePaths=/var/lib/myapp/data \
           my-app
```

### Example 7: System-wide sysext management
```bash
# List installed extensions
systemd-sysext list

# Check merge status
systemd-sysext status

# Merge extensions (activate)
systemd-sysext merge

# Refresh after adding/removing extensions
systemd-sysext refresh

# Unmerge (deactivate)
systemd-sysext unmerge

# Merge with mutable mode
systemd-sysext --mutable=enabled merge
```

# Journal - Decision points and trade-offs

## Decision: System-wide vs per-unit extensions

**Factors to consider**:
- Scope: Who needs access to the extension?
- Lifecycle: When should extension be activated?
- Isolation: Should other services be affected?
- Performance: Is the overhead acceptable?

**Decision matrix**:
```
Extension needed by all services? → YES → System-wide sysext/confext
                                   ↓ NO
                                    ↓
Extension specific to one service? → YES → Per-unit ExtensionImages/Directories
                                   ↓ NO
                                    ↓
Multiple services, different extensions? → YES → Per-unit per service
                                       ↓ NO
                                        ↓
Testing/experimentation? → YES → Per-unit (isolated)
                           ↓ NO
                            ↓
Production deployment? → System-wide with proper planning
```

## Decision: Image vs directory extensions

**Use disk images (.raw) when**:
- Need Verity authentication
- Want encryption
- Need GPT partition support
- Shipping to multiple systems
- Image size matters (use squashfs/erofs)

**Use directories when**:
- Development/testing
- Dynamic content
- No need for verification/encryption
- Simpler management

**Decision factors**:
- Security requirements (verity/signing needed?)
- Transport method (copying files vs transferring images?)
- Update frequency (images require rebuild, directories can update in place)
- Size constraints (compressed filesystems?)

## Decision: Bind mounts vs MountImages vs TemporaryFileSystem

| Use case | Recommended approach | Rationale |
|-----------|-------------------|------------|
| Access host file/directory | BindPaths= or BindReadOnlyPaths= | Simple, no image overhead |
| Provide additional data volume | MountImages= | Can use image with verification |
| Hide directory structure | TemporaryFileSystem= | Creates clean tmpfs |
| Replace directory entirely | MountImages= with destination or RootImage= | Full replacement |
| Layer content on existing | ExtensionImages=/ExtensionDirectories= | Overlay merges layers |

## Trade-offs: OverlayFS layer ordering

**Considerations**:
- First image listed = bottom layer (lowest priority)
- Last image listed = top layer (highest priority)
- Order determines file override behavior
- Changing order may change behavior

**Best practice**:
```
# Base → Tools → Debug → Overrides (top)
ExtensionImages=/base.raw /tools.raw /debug.raw /overrides.raw
```

**Risks**:
- Wrong order can cause unexpected behavior
- Adding extensions later requires understanding of existing stack
- Documentation of layer purpose becomes critical

## Decision: Mutability requirements

**Immutable extensions (default)** when:
- Extension should not be modified
- Security requirement (prevent tampering)
- Production environment
- Reproducibility needed

**Mutable extensions** when:
- Need to write to extended hierarchies
- Development/testing
- State needs persistence
- Write-back to desired location

**Mutability mode selection**:
- `disabled`: Never allow writes (safest)
- `auto`: Allow writes only if routing dirs configured
- `enabled`: Always allow writes, create routing dirs
- `ephemeral`: Allow writes, discard on unmerge (testing)
- `import`: Immutable, but merge existing writes on startup

# Journal - Discussion questions

1. **Extension compatibility**: How do we handle extensions across different OS versions or distributions? Should extensions target `ID_LIKE=` compatibility or require exact `ID=` match?

2. **Extension signing**: When is Verity/signing of extension images necessary? What's the attack model for unsigned extensions in production?

3. **Layer complexity**: At what point does having many overlay layers become problematic for performance or debugging? Is there a recommended maximum?

4. **Write routing**: For mutable extensions, should writes be routed back to host (via symlinks) or kept separate (ephemeral or routing dirs)? What are the recovery implications?

5. **Per-unit vs system-wide**: In a microservices architecture, should each service have its own extensions, or should we share common extensions via system-wide sysext?

6. **Rollback strategy**: How do we roll back extension changes? Is `unmerge` sufficient, or do we need versioned extensions?

7. **Extension discovery**: Should we rely on systemd-sysext's automatic discovery or explicitly declare extensions per service for better documentation and control?

8. **Confext vs ReadWritePaths**: When should configuration go in confext vs ReadWritePaths= directories? What about state data vs configuration?

9. **Performance impact**: What's the performance overhead of overlayfs for production workloads? Are there benchmarks for different layer counts?

10. **Extension conflicts**: How do we detect and resolve conflicts when multiple extensions try to modify the same file?

# Journal - Alternatives and related technologies

## Container runtimes (podman, docker)

**Comparison with systemd-run extensions**:
- Containers: Full OS virtualization, separate userspace
- Extensions: Layered filesystem integration with host OS

**When to use containers**:
- Need different OS distribution
- Require full isolation (network, process, etc.)
- Shipping complete application stack
- Need container orchestration (k8s, etc.)

**When to use extensions**:
- Extending same OS distribution
- Minimal isolation acceptable
- Want tools available to host and services
- Integration with systemd service management

## chroot

**Comparison**:
- chroot: Changes root directory only
- Extensions: Overlay merges hierarchies

**Extensions advantages**:
- No need to duplicate base OS files
- Multiple extensions can be layered
- Read-only base with writable extensions
- Better integration with systemd

## OverlayFS direct use

**systemd extension advantages**:
- Automatic compatibility checking (extension-release)
- Standardized search paths
- Integration with systemd service manager
- Support for image formats (verity, encryption, GPT)
- Mutability management

## UnionFS/FUSE filesystems

**systemd extensions advantages**:
- Kernel native (better performance)
- Standardized tooling
- Systemd integration
- Security features (verity, signing)

## Nix/Guix

**Comparison**:
- Nix: Functional package management, immutable store
- Extensions: Runtime layering of filesystem

**When to consider Nix**:
- Need reproducible builds
- Want package-level granularity
- Require rollback to previous configurations
- Multiple software versions simultaneously

**When to use extensions**:
- Already using systemd ecosystem
- Want to extend existing base OS
- Don't need full package manager
- Simpler deployment model

## Alternative: User namespaces with bind mounts

**systemd extension advantages**:
- Automatic overlay management
- Extension compatibility verification
- Standardized image format support
- Integration with systemd service lifecycle

# Journal - Reference links

- [systemd-sysext documentation](https://www.freedesktop.org/software/systemd/man/systemd-sysext.html)
- [systemd.exec documentation](https://www.freedesktop.org/software/systemd/man/systemd.exec.html)
- [systemd-run documentation](https://www.freedesktop.org/software/systemd/man/systemd-run.html)
- [os-release specification](https://www.freedesktop.org/software/systemd/man/os-release.html)
- [Portable Services](https://systemd.io/PORTABLE_SERVICES/)
- [UAPI Discoverable Partitions Spec](https://uapi-group.org/specifications/specs/discoverable_partitions_specification)
- [OverlayFS kernel documentation](https://www.kernel.org/doc/Documentation/filesystems/overlayfs.txt)

## Source code references

- systemd-run implementation: `src/run/run.c`
- Extension/overlay handling: `src/core/namespace.c`
- sysext implementation: `src/sysext/sysext.c`
- Mount utilities: `src/shared/mount-util.c`
- Service core: `src/core/service.c`

# Summary

This research document explores systemd-run options for allowing additional mounts or sysext's to be in the target's filesystem.

## Key Findings

### systemd-run provides multiple mechanisms for filesystem layering:

1. **ExtensionImages= / ExtensionDirectories=** - Mount disk images or directories as overlayfs layers on `/usr/`, `/opt/` (sysext) or `/etc/` (confext). Supports per-unit extensions with version compatibility checking.

2. **MountImages=** - Mount disk images to arbitrary destination paths with mount options.

3. **BindPaths= / BindReadOnlyPaths=** - Create unit-specific bind mounts from host to container namespace.

4. **TemporaryFileSystem=** - Create tmpfs mounts to hide or replace directory structures.

5. **ReadOnlyPaths= / ReadWritePaths= / InaccessiblePaths=** - Control access to filesystem paths within namespaces.

### Two approaches to extensions:

**System-wide (systemd-sysext/systemd-confext)**:
- Activates extensions globally via service before `basic.target`
- All services see merged extensions
- Auto-discovery from standard search paths
- Six mutability modes (disabled/auto/enabled/import/ephemeral/ephemeral-import)
- Write routing via `/var/lib/extensions.mutable/`

**Per-unit (ExtensionImages=/ExtensionDirectories=)**:
- Extensions specific to individual service units
- Explicit declaration per unit
- Read-only overlays only
- Better isolation and testing capabilities

### Key implementation details:

- Extensions require `extension-release.*` files for compatibility checking
- Supports multiple image formats: directories, disk images (.raw), naked filesystems
- Can use Verity/encryption for security
- Overlay layer order: first to last = bottom to top
- Per-unit extensions mount to `/run/systemd/unit-extensions/` before overlay

### Decision points:

- Use system-wide sysext for global tools and base OS extensions
- Use per-unit extensions for service-specific needs and isolation
- Use disk images when Verity/encryption needed, directories for simpler management
- Choose mutability mode based on write requirements (immutable default safest)
- Layer order is critical - document each layer's purpose

### Alternatives:

- Container runtimes (docker/podman) for full OS virtualization
- chroot for simple root directory changes
- Direct OverlayFS for manual management
- Nix/Guix for functional package management with rollbacks

This document provides comprehensive guidance for using systemd-run's mount and extension capabilities to layer filesystems in isolated execution environments.
