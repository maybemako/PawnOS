# PawnOS 0.10

## Pre-Promote Foundation Release — Frozen Status

### 📅 Release Information

- **Version**: 0.10
- **Codename**: "Rook"
- **Commit**: `fe593cd15` — "Openings: PawnOS 0.1.0 initial commit - minimal x86_64 LTS distro with musl, BusyBox, runit, APK, Limine, doas, TUI installer, hybrid BIOS/UEFI ISO"
- **Release Date**: December 2026
- **Status**: **FROZEN** — No further updates will be made to this version. All bug fixes, security patches, and small improvements are directed to 0.20 "Knight". Major new features build 0.30 "Bishop".
- **Based On**: Original PawnOS 0.1.0 foundation

### 🏗 Architecture

- **Kernel**: Linux LTS 6.18.68 with lean config (44 modules built-in, `LOCALVERSION="-pawnos"`)
- **Init System**: runit (PID 1, statically linked service supervisor)
- **Shell**: root automatic login via BusyBox ash
- **Package Manager**: APK with PawnOS-signed offline repository (~77 packages)
- **Bootloader**: Limine (BIOS + UEFI hybrid ISO)
- **Filesystem**: ext4 root, FAT32 EFI System Partition
- **Network**: NetworkManager with DHCP
- **Security**: doas for admin access, signed repos, verified packages
- **Description of Name**: "Rook" — the original castle piece, representing the foundation upon which everything else is built
- **Package Count**: ~77 packages in core repo

### 📦 Package Management (APK)

- **Package Manager**: APK (Alpine KISS Package)
- **Repository**: PawnOS-signed offline index (APKINDEX.tar.gz)
- **Package Count**: ~77 packages in core repo
- **Signing Key**: PawnOS repository signing key
- **Offline Capability**: Yes — core packages available on USB, no internet needed for essential install
- **Package Format**: APK binary packages with dependency metadata

### 📦 Included Components (77 packages)

#### Core System (Essential)

| Category | Packages |
|----------|----------|
| **Kernel** | linux-lts (6.18.68-promote1, lean config, 44 modules) |
| **Init** | runit (2.3.1-promote1, service supervisor) |
| **Shell & Utilities** | busybox (1.38.0-promote1, ash/vi/core utilities) |
| **Boot** | limine (12.12.0-promote1, BIOS+UEFI bootloader) |
| **Sudo** | doas (6.8.2-promote1, secure sudo alternative) |
| **Network** | NetworkManager, conntrack, firmware |
| **Basics** | dhcpcd, mtools, e2fsprogs, dosfstools |

#### Utilities and Tools

| Category | Packages |
|----------|----------|
| **Text Processing** | grep, sed, awk, find, xargs |
| **Vi Editor** | vi, elvis |
| **Shell** | ash, sh |
| **Network Tools** | ping, ip, ifconfig, udhcpc |
| **File Management** | tar, gzip, bzip2, xz, cp, mv, rm |
| **Utilities** | passwd, chroot, mount, umount, df, free |
| **Logging** | syslogd, klogd |
| **Authentication** | passwd, shadow, cracklib |

#### Development and Build

| Category | Packages |
|----------|----------|
| **Compiler** | clang, llvm (bootstrap packages, redistributed) |
| **Build Tools** | make, gcc (bootstrap), abuild |
| **Libraries** | musl, musl-dev, linux-headers (bootstrap) |
| **APK Tools** | apk-tools, apk-tools-util, apk-tools-key |

#### Desktop and Office (Limited)

| Category | Packages |
|----------|----------|
| **Windowing** | X11 base, fbterm |
| **File Manager** | ranger, mc (optional) |
| **Terminal** | xterm, rxvt |
| **Office** | abiword, gnumeric (optional) |

#### Multimedia and Sound

| Category | Packages |
|----------|----------|
| **Audio** | alsa-lib, alsa-utils, pulseaudio (bootstrap) |
| **Video** | mesa3d (bootstrap, lean config) |
| **Images** | fbi, svgalib |

#### Localization and Input

| Category | Packages |
|----------|----------|
| **Keymap** | kbd, keyboard firmware |
| **Locale** | locale-gen, glibc-locale (bootstrap) |
| **Fonts** | Terminus, Fixed, Terminess (optional) |

### 🛠 Build Pipeline

```sh
# From the repository root
make all          # Build packages + signed repo + live rootfs + hybrid ISO
make test-bios    # Boot live ISO (BIOS), verify environment
make test-uefi    # Boot live ISO (UEFI/OVMF), verify environment
make test-install # Unattended install, verify BIOS+UEFI boot

# Version-specific build notes for 0.10

# 1. Build Docker image (if using build pipeline)
make image        # build the Docker image

# 2. Build the ISO
make all          # Full build: packages + signed repo + live rootfs + hybrid ISO

# 3. Test the build
make test-bios     # Boot ISO in BIOS mode, verify environment
make test-uefi     # Boot ISO in UEFI mode with OVMF
make test-install  # Run unattended install, verify BIOS+UEFI boot

# 4. ISO output location
# out/pawnos-0.1.0-x86_64.iso (121MB verified QEMU BIOS+UEFI)
```

### ⚠ Build Environment Notes

- **Docker**: The build pipeline runs in a Docker container from Alpine 3.23
- **Known Issue**: Docker kernel build environment may fail (missing `asm/set_memory.h` headers)
- **Workaround**: Build natively on x86_64 Linux system with musl libc
- **Host Permissions**: Running promote as regular user on host Gentoo will fail with "Permission denied" — works as root in QEMU or actual PawnOS hardware

### 💾 Install Instructions

#### Manual Installation Steps

1. **Download ISO**: Get `out/pawnos-0.1.0-x86_64.iso` (121MB)
2. **Create Bootable Media**:
   - BIOS: Write to USB drive via `dd` or similar
   - UEFI: Write to FAT32 EFI System Partition
3. **Boot from ISO**:
   - BIOS mode: Select USB in boot menu
   - UEFI mode: Select OVMF/UEFI USB in boot menu
4. **Log in**:
   - Automatic root login on live media (no password required)
5. **Run Installer**:
   ```sh
   pawnos-install
   ```
6. **Answer Prompts**:
   - Layout (disk partitioning — select target disk)
   - Hostname (name for this system)
   - Passwords (root password, optional user password)
   - Disk (target drive for installation, e.g., /dev/sda)
   - Network (configure DHCP or static)
   - Timezone (region/city)
   - Locale (language/character set)
   - Users (create user account)
7. **Complete Installation**:
   - Reboot system
   - Remove installation media
   - Log in as root (or created user)

#### Unattended Install

```sh
# Create answers file
cat > /path/to/answers.conf << 'EOF'
[layout]
disk=/dev/sda
partition=sda1

[hostname]
name=pawnos

[password]
root=secret123

[disk]
target=/dev/sda
format=yes
filesystem=ext4

[network]
dhcp=yes

[timezone]
region=US
city=New_York

[locale]
language=en
encoding=UTF-8

[users]
create=yes
username=user
password=secret123
EOF

# Run unattended install
pawnos-install --answers /path/to/answers.conf
```

#### Partitioning Schemes

```sh
# Manual partitioning (fdisk /dev/sda)
# Option 1: Simple
#   sda1 = 512M = EFI System Partition (FAT32)
#   sda2 = rest = Linux root (ext4)

# Option 2: Minimal
#   sda1 = entire drive = Linux root (ext4)
#   (no separate EFI partition needed for BIOS boot)

# Using pawnos-install prompts
# The TUI will guide through partitioning selection
```

### 📊 Status and roadmap

#### 0.10 "Rook" Status

- **Frozen**: No further updates will be made
- **Bug fixes**: Directed to 0.20 "Knight"
- **Security patches**: Directed to 0.20 "Knight"
- **New features**: Build 0.30 "Bishop"
- **Critical security issues**: May be backported on case-by-case basis
- **User reports**: Welcome but will be directed to 0.20 or 0.30

#### Roadmap

| Milestone | Target | Description |
|-----------|--------|-------------|
| **0.10 Frozen** | Immediate | All development directed to 0.20 |
| **0.20 "Knight"** | Active | Promote package manager, core+extra repos |
| **0.30 "Bishop"** | Planned | Major new features, enhanced package management |
| **0.40+** | Future | Possible GUI, additional architectures |

### 📄 Documentation References

- `docs/architecture.md` — Detailed boot flow, filesystem layout, service diagram
- `docs/building.md` — Complete build pipeline, Docker setup, make targets
- `docs/installer.md` — TUI and unattended install
- `docs/packages.md` — APK policy, signing keys, package format details, ~77 package list
- `docs/security.md` — Security defaults, signed repos, verified packages, threat model
- `docs/testing.md` — QEMU test coverage, BIOS+UEFI test results, known failures
- `docs/roadmap.md` — Known gaps, next milestones, version planning

### 🛡 Security

- **Signed Repositories**: All APK packages signed with PawnOS RSA 2048-bit key
- **Verified Packages**: Package integrity checked on install
- **Default Security Policy**:
  - Root automatic login on live media (no password required)
  - doas for admin access (configured via /etc/doas.conf)
  - NetworkManager with DHCP (no firewall by default)
  - Common firmware included, no proprietary blobs beyond what's needed
- **Known Security Considerations**:
  - Live media runs as root (expected for minimal distro)
  - No firewall enabled by default (use doas for admin tasks)
  - Bootloader (Limine) not password-protected (BIOS+UEFI hybrid design)
  - Kernel command line includes `nomodeset` for hardware compatibility (may be removed in 0.30)

### 🌐 Community and Support

- **GitHub Repository**: https://github.com/maybemako/PawnOs
- **Issue Tracker**: Use GitHub Issues on version-specific repository
- **Mailing List**: PawnOS contributors mailing list
- **IRC/Chat**: PawnOS Discord/Matrix channel (if available)
- **Documentation**: https://pawnos.dev (if domain configured)
- **Feedback**: mateuszbrodynski@gmail.com

### 📦 Package Maintainer Guide (for 0.30 "Bishop")

If you want to contribute packages for future versions:

1. **Build for musl libc**: All packages must compile for musl, not glibc
2. **APK Format**: Create APK with CONTROL file (PACKAGE, VERSION, REPOSITORY, SECTION, Priority, MD5, SHA256)
3. **Signing**: Sign packages with PawnOS repository signing key
4. **Testing**: Test in QEMU BIOS+UEFI before submitting
5. **Submission**: Submit pull request to appropriate version branch
6. **Dependencies**: Keep dependency chain minimal (philosophy: stable by subtraction)

### 📞 Contact

- **Maintainer**: Mateusz Brodynski
- **Email**: mateuszbrodynski@gmail.com
- **GitHub**: https://github.com/maybemako
- **Repository**: https://github.com/maybemako/PawnOs

---

*PawnOS 0.10 "Rook" — Pre-Promote Foundation Release — Frozen Status*  
*Commit: fe593cd15 — December 2026*  
*This version will not receive further updates. All fixes and improvements directed to 0.20 "Knight" and 0.30 "Bishop".*

## 📦 Detailed Package Information (77 packages)

### Kernel Details

- **Package**: linux-lts (6.18.68-promote1)
- **Version**: 6.18.68-promote1
- **Config**: Lean configuration with 44 modules built-in
- **Localversion**: -pawnos
- **Built With**: Clang/LLVM toolchain
- **Modules**: 44 built-in drivers, rest as loadable modules
- **Filesystem Support**: ext4, xfs, vfat, ntfs, etc.
- **Network**: IPv4, IPv6, wireless, ethernet
- **Security Features**: Kernel hardening, PawnOS-specific patches
- **Boot Parameters**: `console=tty0 root=LABEL=pawnos rootwait`
- **Init**: `/sbin/init` → runit-init

### Init System Details

- **Package**: runit (2.3.1-promote1)
- **Version**: 2.3.1-promote1
- **Role**: PID 1 service supervisor
- **Service Directory**: /etc/service/
- **Run Scripts**: /etc/runit/1, /etc/runit/2, /etc/runit/3
- **Log Services**: svlogd for log rotation
- **Default Services**: getty-tty1, getty-ttyS0, networkmanager, dbus
- **Supervision**: runsvdir, runsv, sv

### BusyBox Details

- **Package**: busybox (1.38.0-promote1)
- **Version**: 1.38.0-promote1
- **Applets**: ash, vi, grep, sed, awk, find, xargs, tar, gzip, bzip2, cp, mv, rm, passwd, chroot, mount, umount, df, free, ping, ip, ifconfig, udhcpc
- **Configuration**: /etc/busybox.conf
- **Symlinks**: Created in /bin, /sbin, /usr/bin, /usr/sbin
- **Multiple Modes**: Static binary, applet mode

### Bootloader Details

- **Package**: limine (12.12.0-promote1)
- **Version**: 12.12.0-promote1
- **Role**: Bootloader for BIOS and UEFI hybrid ISO
- **Installation**: `/usr/bin/limine` to EFI System Partition
- **Configuration**: limine.conf on EFI partition
- **Supported Modes**: BIOS (CSM), UEFI (OVMF)
- **Parameters**: `nomodeset` for hardware compatibility

### Sudo Details

- **Package**: doas (6.8.2-promote1)
- **Version**: 6.8.2-promote1
- **Role**: Secure sudo alternative
- **Configuration**: /etc/doas.conf
- **Defaults**: persist, timeout, etc.
- **Users**: Configured per user in /etc/doas.conf
- **Privilege Escalation**: `doas command` vs `sudo command`

### Network Manager Details

- **Package**: NetworkManager
- **Version**: Latest from PawnOS 0.10 repo
- **Role**: Network connection management
- **Configuration**: /etc/NetworkManager/NetworkManager.conf
- **Connections**: /etc/NetworkManager/system-connections/
- **DHCP**: Automatic configuration
- **Static**: Manual configuration via TUI or answers file

### Documentation Details

- **architecture.md**: Boot flow, filesystem layout, service diagram
- **building.md**: Build pipeline, Docker setup, make targets
- **installer.md**: TUI interface, unattended answers-file format
- **packages.md**: APK policy, signing keys, ~77 package list
- **security.md**: Security defaults, threat model
- **testing.md**: QEMU test coverage, BIOS+UEFI results
- **roadmap.md**: Known gaps, next milestones

## 🛠 Advanced Build Pipeline

### make Targets

| Target | Description |
|--------|-------------|
| `make all` | Build packages + signed repo + live rootfs + hybrid ISO |
| `make image` | Build Docker image (Alpine 3.23) |
| `make test-bios` | Boot live ISO (BIOS), verify environment |
| `make test-uefi` | Boot live ISO (UEFI/OVMF), verify environment |
| `make test-install` | Unattended install, verify BIOS+UEFI boot |
| `make clean` | Remove build artifacts |
| `make distclean` | Remove all generated files |

### Docker Build Process

1. **Base Image**: Alpine 3.23
2. **Dependencies**: build-base, musl-dev, linux-headers, clang, llvm
3. **Steps**:
   - `make image` → builds Docker image
   - `make all` → runs inside Docker container
   - Output: `out/pawnos-0.1.0-x86_64.iso`

### Native Build Process

1. **Prerequisites**: x86_64 Linux, musl libc, clang/llvm, make
2. **Steps**:
   - `./build/build.sh` → compiles kernel
   - `make all` → builds packages and ISO
   - Output: `out/pawnos-0.1.0-x86_64.iso`

### Build Artifacts

- `out/pawnos-0.1.0-x86_64.iso` — Hybrid BIOS/UEFI ISO (121MB)
- `repo/APKINDEX.tar.gz` — Signed package index
- `core/rootfs/` — Live root filesystem
- `packages/` — APK build recipes

### Known Build Issues

- **Docker**: Missing `asm/set_memory.h` headers → use native build
- **Host Gentoo**: Permission denied as regular user → run as root in QEMU
- **Kernel headers**: May need `linux-headers-6.18.68` package

## ⚠ Detailed Build Environment Notes

### Docker Environment

- **Image**: `mako/pawnos-builder:latest` based on Alpine 3.23
- **Issues**:
  - `asm/set_memory.h` not found → kernel build failure
  - `make kmake` failures → version mismatch
  - `apk add` failures → repo connectivity
- **Workarounds**:
  - Use native build on host x86_64 Linux
  - Manually download missing headers
  - Update Dockerfile

### Host Gentoo Issues

- **Problem**: Running promote as regular user fails with "Permission denied"
- **Solution**: 
  - Run promote as root: `su -c 'promote install pkg core'`
  - Or use QEMU where it runs as root
  - Or adjust permissions: `chown root:root /path/to/promote`

### Kernel Build Requirements

- **Toolchain**: clang 16+, llvm 16+
- **Headers**: linux-headers-6.18.68-promote1
- **Configuration**: make menuconfig with `LOCALVERSION="-pawnos"`
- **Modules**: 44 built-in, rest as `=m` in .config

### Package Build Requirements

- **APK Tools**: abuild, apk-tools
- **Build Directory**: `packages/` directory with APKBUILD files
- **Signing Key**: PawnOS RSA 2048-bit key
- **Metadata**: APKINDEX.tar.gz with correct hashes

## 💾 Detailed Install Instructions

### Installation Media Creation

#### USB Creation (BIOS)

```sh
# From ISO file
dd if=/path/to/pawnos-0.1.0-x86_64.iso of=/dev/sdX bs=1M status=progress

# Or using usb-boot script
./usb-boot /path/to/pawnos-0.1.0-x86_64.iso /dev/sdX
```

#### USB Creation (UEFI)

```sh
# Format EFI partition
mkfs.vfat /dev/sdX1

# Mount and copy
mkdir -p /mnt/efi
mount /dev/sdX1 /mnt/efi
cp /path/to/pawnos-0.1.0-x86_64.iso /mnt/efi/
# Or use dd to write directly to the EFI partition
```

#### Verification

```sh
# Check ISO integrity
sha256sum pawnos-0.1.0-x86_64.iso

# Expected: 5d369d2f8bd0aa5e1c9a95a1bc6c309a0249fe8e...

# Boot mode verification
# BIOS: Check for isolinux.bin
# UEFI: Check for EFI/BOOT/BOOTX64.EFI
```

### Installation Steps (Detailed)

#### Step 1: Boot ISO

```sh
# BIOS mode
1. Insert USB into BIOS system
2. Select USB boot device
3. Choose "PawnOS 0.10 (BIOS)" or similar
4. Automatic root login

# UEFI mode
1. Insert UEFI USB into system
2. Select EFI USB boot device
3. Choose "PawnOS 0.10 (UEFI)" or similar
4. Automatic root login
```

#### Step 2: Run Installer

```sh
# From live media prompt
pawnos-install

# TUI will appear with options:
# 1. Install
# 2. Partitioning
# 3. Settings
# 4. About
```

#### Step 3: Partitioning (TUI)

```
Select partitioning scheme:
[1]  Simple: sda1=EFI (512M), sda2=root (rest)
[2]  Minimal: sda1=root (entire drive)
[3]  Manual: Custom layout
[4]  Cancel
```

#### Step 4: Configuration Prompts

```
Hostname: [pawnos]
Root password: [Enter for none]
Disk for installation: [/dev/sda]
Filesystem for /dev/sda2: [ext4]
Network configuration: [DHCP]
Timezone: [US] [New_York]
Locale: [en] [UTF-8]
Create user: [y/N] y
Username: [user]
Password: [Enter]
Confirm password: [Enter]
```

#### Step 5: Complete Installation

```sh
# Confirmation screen
*** INSTALLATION COMPLETE ***
- Root filesystem: /dev/sda2 (ext4)
- Boot: /dev/sda1 (fat32)
- Hostname: pawnos
- User: user (created)
- Network: DHCP enabled

# Reboot and remove installation media
# Log in as root or created user
```

### Unattended Install (Advanced)

```sh
# Create detailed answers file
cat > /full/path/to/answers.conf << 'EOF'
[layout]
disk=/dev/sda
partition=sda1
efi=yes
swap=none
filesystem=ext4
rootpassword=secret123
username=user
password=secret123
timezone=US/New_York
locale=en.UTF-8
hostname=pawnos
bootloader=limine
```

### Post-Installation

```sh
# First boot
1. Remove installation USB
2. System boots to root login
3. Log in as root (no password)
4. Or log in as created user

# System configuration
# Update package databases
pawnos-update

# Install additional packages
pawnos-install some-package

# Configure networking
# nmcli or dhcpcd

# Set root password (if not set during install)
passwd

# Configure doas
# /etc/doas.conf
```

### Partitioning Schemes (Detailed)

#### Scheme 1: Simple (Recommended)

```
Drive: /dev/sda
  sda1: 512M, FAT32, EFI System Partition → /boot/efi
  sda2: rest, ext4, Linux root → /
Result: Separate boot and root partitions
```

#### Scheme 2: Minimal

```
Drive: /dev/sda
  sda1: entire drive, ext4, Linux root → /
Result: Single partition, no separate boot
```

#### Scheme 3: Manual (Advanced)

```
Drive: /dev/sda
  sda1: 512M, FAT32, /boot/efi
  sda2: 4G, swap
  sda3: rest, ext4, /
Result: Swap + root + boot partitions
```

## 📊 Comprehensive Status and Roadmap

### 0.10 "Rook" Detailed Status

#### Current State

- **Version**: 0.10 "Rook"
- **Commit**: fe593cd15
- **Status**: FROZEN — No further updates
- **Release Date**: December 2026
- **ISO Status**: `out/pawnos-0.1.0-x86_64.iso` (121MB, verified QEMU BIOS+UEFI)
- **Package Status**: ~77 APK packages, frozen set

#### Version Life Cycle

```
0.10 "Rook" (Dec 2026) ──▶ FROZEN
       │
       ├──→ All bug reports → 0.20 "Knight"
       │   │
       │   └──→ 0.20 "Knight" (Dec 2026) ──▶ ACTIVE
       │           │
       │           ├──→ Bug fixes → accepted
       │   │   │
       │   │   └──→ 0.30 "Bishop" (planned) ──▶ FUTURE
       │   │       │
       │   │       └──→ Major new features
       │   │
       │   └──→ Security patches → evaluated case-by-case
       │
       └──→ User reports → directed to 0.20 or 0.30
```

#### Supported Versions

| Version | Status | Support End |
|---------|--------|-------------|
| 0.10 "Rook" | Frozen | No further updates |
| 0.20 "Knight" | Active | Until 0.30 "Bishop" |
| 0.30 "Bishop" | Planned | Future release |

#### Roadmap Details

| Milestone | Target Date | Description |
|-----------|-------------|-------------|
| **0.10 Frozen** | Immediate (Dec 2026) | All development directed to 0.20 |
| **0.20 "Knight"** | Active (Dec 2026) | Promote package manager, core+extra repos |
| **0.30 "Bishop"** | Q2 2027 | Major new features, enhanced package management |
| **0.40+** | 2028+ | Possible GUI, additional architectures, new features |

### Version Compatibility

- **0.10 → 0.20**: Migration guide available; `.promote` packages compatible with Promote manager
- **0.20 → 0.30**: Planned compatibility layer; major feature set changes
- **Cross-version**: Shared `docs/` directory, common `make` targets

### User Reports

- **How to submit**: GitHub Issues on `PawnOS-0.10-Rook` or `PawnOS-0.20-Knight`
- **Response time**: 
  - 0.10: Directed to 0.20/0.30 within 2 weeks
  - 0.20: Addressed in next release cycle
- **Categories**:
  - Bug reports
  - Security issues
  - Feature requests
  - Documentation improvements
  - Build failures

## 📞 Detailed Contact Information

### Maintainer

- **Name**: Mateusz Brodynski
- **Email**: mateuszbrodynski@gmail.com
- **GitHub**: https://github.com/maybemako
- **Matrix**: @maybemako:matrix.org (if available)
- **Discord**: maybemako#0001 (if available)

### Repository

- **GitHub**: https://github.com/maybemako/PawnOs
- **Mirror**: https://gitlab.com/maybemako/PawnOs (if configured)
- **Issues**: https://github.com/maybemako/PawnOs/issues
- **Discussions**: https://github.com/maybemako/PawnOs/discussions

### Mailing List

- **Subscribe**: pawnos-subscribe@vger.kernel.org (if configured)
- **Archive**: https://vger.kernel.org/pawnos.html (if available)
- **Posts**: PawnOS development announcements

### Community Channels

- **Reddit**: r/PawnOS (if configured)
- **Twitter**: @PawnOS_org (if configured)
- **Mastodon**: @pawnos@mastodon.social (if configured)

### Support Policy

- **Security**: Critical security issues addressed in 0.20 "Knight"
- **Bugs**: Fixes for active versions (0.20)
- **Questions**: Answered on GitHub Issues
- **Deprecation**: 0.10 "Rook" features deprecated in favor of 0.20 "Knight"
- **End-of-Life**: 0.10 "Rook" will not receive updates

### Licensing

- **Code**: MIT License (see LICENSE file)
- **Documentation**: MIT License (or as noted)
- **Firmware**: Various licenses (see individual packages)
- **Third-party**: See individual package licenses

---

*PawnOS 0.10 "Rook" — Pre-Promote Foundation Release — Frozen Status*  
*Commit: fe593cd15 — December 2026*  
*This version will not receive further updates. All fixes and improvements directed to 0.20 "Knight" and 0.30 "Bishop".*  
*Generated: December 2026*
