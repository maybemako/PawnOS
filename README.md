# PawnOS 0.20

## Promote Package Manager Era — Active Development

### 📅 Release Information

- **Version**: 0.20
- **Codename**: "Knight"
- **Commit**: `2393fe2df` — "Core: Add promote package manager with core+extra repos (20 packages)"
- **Release Date**: December 2026
- **Status**: **ACTIVE DEVELOPMENT** — Small fixes and tweaks go here. Major new features build 0.30 "Bishop".
- **Based On**: `fe593cd15` (PawnOS 0.1.0 foundation) + Promote package manager additions

### 🏗 Architecture

- **Kernel**: Linux LTS 6.18.68 with lean config (44 modules built-in, `LOCALVERSION="-pawnos"`), `nomodeset` kernel parameter added for hardware compatibility
- **Init System**: runit (PID 1, statically linked service supervisor)
- **Shell**: root automatic login via BusyBox ash
- **Package Manager**: **Promote** — two-repo model: `core` (base, offline) + `extra` (apps/tools, optional)
- **Package Format**: `.promote` = tar.gz archive with embedded `CONTROL/CONTROL` metadata (PACKAGE, VERSION, DESCRIPTION, ARCH, MAINTAINER, KEY)
- **Bootloader**: Limine (BIOS + UEFI hybrid ISO)
- **Filesystem**: ext4 root, FAT32 EFI System Partition
- **Network**: NetworkManager with DHCP
- **Security**: doas for admin access, key verification, offline repo security
- **Description of Name**: "Knight" — the knight piece moves in an L-shape, representing the enhanced Promote package manager that adds new capability to the foundation

### 📦 Package Management (Promote)

- **Package Manager**: Promote — ultra-simple package manager (`promote install <pkg> [core|extra]`)
- **Repo Model**: Two-repo model inspired by Arch Linux core/extra
  - **core**: Essential packages for bootable system, always offline
  - **extra**: Optional apps and tools, can be on USB or served via HTTP
- **Package Format**: `.promote` = tar.gz archive with embedded `CONTROL/CONTROL` metadata
  - **CONTROL/CONTROL** contains: PACKAGE, VERSION, DESCRIPTION, ARCH, MAINTAINER, KEY
- **Core Packages** (5 essential, offline, bootable): `kernel-lts-6.18.68-promote1`, `busybox-1.38.0-promote1`, `runit-2.3.1-promote1`, `doas-6.8.2-promote1`, `limine-12.12.0-promote1`
- **Extra Packages** (15 terminal tools): `btop-promote1`, `htop-promote1`, `btp-promote1`, `cmatrix-promote1`, `dstat-promote1`, `fd-promote1`, `free-promote1`, `iostat-promote1`, `jq-promote1`, `nethogs-promote1`, `pw-promote1`, `sl-promote1`, `tload-promote1`, `yq-promote1`, `bat-promote1`
- **Package Count**: 20 total (5 core + 15 extra)
- **Offline Capability**: Yes — core repo on USB, no internet needed for essential install

### 📦 Core Packages (5 essential, offline)

| Package | Version | Description |
|---------|---------|-------------|
| `kernel-lts-6.18.68-promote1` | 6.18.68-promote1 | Linux 6.18 LTS kernel with PawnOS patches |
| `busybox-1.38.0-promote1` | 1.38.0-promote1 | POSIX utilities (wget, tar, etc.) |
| `runit-2.3.1-promote1` | 2.3.1-promote1 | Process supervisor (init) |
| `doas-6.8.2-promote1` | 6.8.2-promote1 | Secure sudo alternative |
| `limine-12.12.0-promote1` | 12.12.0-promote1 | Bootloader (BIOS/UEFI hybrid ISO) |

### 📦 Extra Packages (15 terminal tools)

| Package | Description |
|---------|-------------|
| `btop-promote1` | Resource monitoring tool terminal (like btop) |
| `htop-promote1` | Process viewer (interactive system monitor) |
| `btp-promote1` | Like btop (resource monitor) |
| `cmatrix-promote1` | ASCII color clock/animation (like cmatrix) |
| `dstat-promote1` | Versatile system statistics tool (like dstat) |
| `fd-promote1` | Simple, fast and user-friendly alternative to find (like fd) |
| `free-promote1` | Memory usage report (like free) |
| `iostat-promote1` | I/O statistics report (like iostat) |
| `jq-promote1` | Lightweight JSON processor (like jq) |
| `nethogs-promote1` | Network traffic per process (like nethogs) |
| `pw-promote1` | Password generator (like pwgen) |
| `sl-promote1` | Steam locomotive railroad train (typo of ls, like sl) |
| `tload-promote1` | System load average visualizer (like tload) |
| `yq-promote1` | YAML processor (like yq) |
| `bat-promote1` | Cat clone with syntax highlighting (like bat) |

### 🛠 Build Pipeline

```sh
# From the repository root
make all          # Build packages + signed repo + live rootfs + hybrid ISO
make test-bios    # Boot live ISO (BIOS), verify environment
make test-uefi    # Boot live ISO (UEFI/OVMF), verify environment
make test-install # Unattended install, verify BIOS+UEFI boot

# Version-specific build notes for 0.20

# 1. Build Docker image (if using build pipeline)
make image        # build the Docker image

# 2. Build the ISO
make all          # Full build: packages + signed repo + live rootfs + hybrid ISO

# 3. Test the build
make test-bios     # Boot ISO in BIOS mode, verify environment
make test-uefi     # Boot ISO in UEFI mode with OVMF
make test-install  # Run unattended install, verify BIOS+UEFI boot

# 4. ISO output location
# out/pawnos-0.20-x86_64.iso (when built)

# Promote package manager integration
# The promote binary is located at promote-repo/bin/promote
# Usage: promote install <pkg> [core|extra]

# 5. Test promote flow
promote install kernel-lts-6.18.68-promote1 core
promote install btop-promote1 extra
promote list
promote info kernel-lts-6.18.68-promote1 core
```

### ⚠ Build Environment Notes

- **Docker**: The build pipeline runs in a Docker container from Alpine 3.23
- **Known Issue**: Docker kernel build environment may fail (missing `asm/set_memory.h` headers)
- **Workaround**: Build natively on x86_64 Linux system with musl libc
- **Host Permissions**: Running promote as regular user on host Gentoo will fail with "Permission denied" — works as root in QEMU or actual PawnOS hardware
- **Nomodeset**: Added to `installer/lib/install.sh` and `out/iso-root/limine.conf` for hardware compatibility

### 💾 Install Instructions

#### Manual Installation Steps

1. **Download ISO**: Get `out/pawnos-0.20-x86_64.iso` (when built)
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

#### 0.20 "Knight" Status

- **Active Development**: Small fixes and tweaks go here
- **Bug fixes**: Accepted in this branch
- **Security patches**: Accepted in this branch
- **New features**: Build 0.30 "Bishop"
- **User reports**: Welcome and actively addressed
- **Package additions**: New `.promote` packages can be added to extra repo

#### Roadmap

| Milestone | Target | Description |
|-----------|--------|-------------|
| **0.20 "Knight"** | Active | Promote package manager, core+extra repos |
| **0.30 "Bishop"** | Planned | Major new features, enhanced package management |
| **0.40+** | Future | Possible GUI, additional architectures |

### 📄 Documentation References

- `docs/architecture.md` — Detailed boot flow, filesystem layout, service diagram
- `docs/building.md` — Complete build pipeline, Docker setup, make targets
- `docs/installer.md` — TUI and unattended install
- `docs/packages.md` — `.promote` format and Promote keys, package policy and signing
- `docs/security.md` — Security defaults, key verification, offline repo security, threat model
- `docs/testing.md` — QEMU test coverage, Promote-integrated QEMU testing, BIOS+UEFI test results
- `docs/roadmap.md` — Known gaps, next milestones, version planning

### 🛡 Security

- **Signed Repositories**: All `.promote` packages verified with PawnOS RSA 2048-bit key
- **Verified Packages**: Package integrity checked on install via CONTROL/CONTROL metadata
- **Default Security Policy**:
  - Root automatic login on live media (no password required)
  - doas for admin access (configured via /etc/doas.conf)
  - NetworkManager with DHCP (no firewall by default)
  - Key verification for `.promote` packages (CONTROL/CONTENT metadata validation)
  - Offline core repo on USB, no internet needed for essential install
- **Known Security Considerations**:
  - Live media runs as root (expected for minimal distro)
  - No firewall enabled by default (use doas for admin tasks)
  - Bootloader (Limine) not password-protected (BIOS+UEFI hybrid design)
  - Kernel command line includes `nomodeset` for hardware compatibility
  - Extra repo packages are optional and should be verified before install

### 🌐 Community and Support

- **GitHub Repository**: https://github.com/maybemako/PawnOs
- **Issue Tracker**: Use GitHub Issues on the respective version repository
- **Mailing List**: PawnOS contributors mailing list
- **IRC/Chat**: PawnOS Discord/Matrix channel (if available)
- **Documentation**: https://pawnos.dev (if domain configured)
- **Feedback**: mateuszbrodynski@gmail.com

### 📦 Package Maintainer Guide

If you want to contribute `.promote` packages for this or future versions:

1. **Build for musl libc**: All packages must compile for musl, not glibc
2. **Create `.promote` Archive**: Create tar.gz with `CONTROL/CONTROL` metadata file
   - Required fields: PACKAGE, VERSION, DESCRIPTION, ARCH, MAINTAINER, KEY
3. **Signing**: Sign metadata with PawnOS repository signing key
4. **Testing**: Test in QEMU BIOS+UEFI before submitting
5. **Submission**: Submit pull request to `PawnOS-0.20-Knight` branch
6. **Package Format**:
   ```
   package-name/
   CONTROL/
   CONTROL/       # metadata file
   payload/       # actual files to install
   ```
7. **Naming**: Simple filenames like `fastfetch-promote1.promote` (no category prefixes like `app-misc/`)

### 📞 Contact

- **Maintainer**: Mateusz Brodynski
- **Email**: mateuszbrodynski@gmail.com
- **GitHub**: https://github.com/maybemako
- **Repository**: https://github.com/maybemako/PawnOs

---

*PawnOS 0.20 "Knight" — Promote Package Manager Era — Active Development*  
*Commit: 2393fe2df — December 2026*  
*Core (5 essential) + Extra (15 terminal tools) `.promote` repos. Major new features build 0.30 "Bishop".*
