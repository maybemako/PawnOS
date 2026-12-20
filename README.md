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
