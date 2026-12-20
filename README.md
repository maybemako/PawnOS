# PawnOS 0.20

## Version Control and Navigation

This branch serves as the main overview and navigation hub for all PawnOS version branches. The repository contains three active version branches: 0.10 "Rook" (pre-Promote foundation, frozen), 0.20 "Knight" (Promote package manager era, active development), and planned future releases such as 0.30 "Bishop". Each branch exists as a dedicated named Git branch, allowing users to switch between versions, view version-specific documentation, and navigate the project's evolution.

### 🌿 Branch Architecture

The Git repository employs a named-branch strategy where each PawnOS version occupies its own branch. This structure enables:

- **Isolated development**: Each version can evolve independently without affecting others
- **Version switching**: Users can checkout any version branch and view its state
- **Historical preservation**: All version histories are preserved in their respective branches
- **Overview navigation**: The `main` branch serves as an entry point and overview of all available versions

#### Current Branch Structure

| Branch | Purpose | Status |
|--------|---------|--------|
| `main` | Overview and navigation between versions | Active |
| `PawnOS-0.10-Rook` | Pre-Promote foundation release (frozen) | Active |
| `PawnOS-0.20-Knight` | Promote package manager era (active development) | Active |

#### Branch Relationships

- `main` references and links to both `PawnOS-0.10-Rook` and `PawnOS-0.20-Knight`
- `PawnOS-0.10-Rook` is the foundation; all fixes directed to `0.20 "Knight"`
- `PawnOS-0.20-Knight` builds upon `fe593cd15` (PawnOS 0.1.0 initial commit) with Promote package manager additions
- Future versions (e.g., `0.30-Bishop`) will be added as additional branches

### 📋 Available Version Branches

#### `PawnOS-0.10-Rook` (Original Foundation — Pre-Promote)

- **Commit**: `fe593cd15` — "Openings: PawnOS 0.1.0 initial commit - minimal x86_64 LTS distro with musl, BusyBox, runit, APK, Limine, doas, TUI installer, hybrid BIOS/UEFI ISO"
- **Release Status**: **FROZEN** — No further updates will be made to this version. All bug fixes, security patches, and small improvements are directed to 0.20 "Knight". Major new features build 0.30 "Bishop".
- **Release Date**: December 2026
- **Package Manager**: APK with PawnOS-signed offline repository (~77 packages)
- **Kernel**: Linux LTS 6.18.68 with lean config (44 modules built-in, `LOCALVERSION="-pawnos"`)
- **Init System**: runit (PID 1, statically linked service supervisor)
- **Shell**: root automatic login via BusyBox ash
- **Bootloader**: Limine (BIOS + UEFI hybrid ISO)
- **Filesystem**: ext4 root, FAT32 EFI System Partition
- **Network**: NetworkManager with DHCP
- **Security**: doas for admin access, signed repos, verified packages
- **Description of Name**: "Rook" — the original castle piece, representing the foundation upon which everything else is built
- **Package Count**: ~77 packages in core repo
- **Offline Capability**: Yes — core packages available on USB, no internet needed for essential install
- **Links**:
  - [PawnOS-0.10-Rook on GitHub](https://github.com/maybemako/PawnOS/tree/PawnOS-0.10-Rook)
  - [PawnOS-0.10-Rook Tag](https://github.com/maybemako/PawnOs/tags/PawnOS-0.10-Rook)
  - [PawnOS-0.20-Knight on GitHub](https://github.com/maybemako/PawnOS/tree/PawnOS-0.20-Knight)
  - [PawnOS-0.30-Bishop upcoming](https://github.com/maybemako/PawnOs/tags/PawnOS-0.30-Bishop)

#### `PawnOS-0.20-Knight` (With Promote Package Manager — Post-Promote)

- **Commit**: `2393fe2df` — "Core: Add promote package manager with core+extra repos (20 packages)"
- **Release Status**: **ACTIVE DEVELOPMENT** — Small fixes and tweaks go here. Major new features build 0.30 "Bishop".
- **Release Date**: December 2026
- **Package Manager**: **Promote** — two-repo model: `core` (base, offline) + `extra` (apps/tools, optional)
- **Package Format**: `.promote` = tar.gz archive with embedded `CONTROL/CONTROL` metadata
- **Core Packages** (5 essential, offline): `kernel-lts`, `busybox`, `runit`, `doas`, `limine`
- **Extra Packages** (15 tools): `btop`, `htop`, `btp`, `cmatrix`, `dstat`, `fd`, `free`, `iostat`, `jq`, `nethogs`, `pw`, `sl`, `tload`, `yq`
- **Package Count**: 20 total (5 core + 15 extra)
- **Description of Name**: "Knight" — the knight piece moves in an L-shape, representing the enhanced Promote package manager that adds new capability to the foundation
- **Offline Capability**: Yes — core repo on USB, no internet needed for essential install
- **Nomodeset**: Kernel parameter added for hardware compatibility
- **Links**:
  - [PawnOS-0.10-Rook on GitHub](https://github.com/maybemako/PawnOS/tree/PawnOS-0.10-Rook)
  - [PawnOS-0.20-Knight on GitHub](https://github.com/maybemako/PawnOS/tree/PawnOS-0.20-Knight)
  - [PawnOS-0.30-Bishop upcoming](https://github.com/maybemako/PawnOs/tags/PawnOS-0.30-Bishop)
  - [PawnOS-0.10-Rook Tag](https://github.com/maybemako/PawnOs/tags/PawnOS-0.10-Rook)

#### `main` (Overview Branch)

- **Commit**: Current overview commit — repurposed from default branch to overview/navigation
- **Release Status**: **Overview** — Points to project foundation and version navigation
- **Description of Name**: "main" — historically the default branch, now repurposed as a project overview pointer to the 0.1.0 foundation and version navigation
- **Links**:
  - [main on GitHub](https://github.com/maybemako/PawnOS/tree/main)
  - [PawnOS-0.10-Rook Tag](https://github.com/maybemako/PawnOs/tags/PawnOS-0.10-Rook)

### 🧭 Quick Navigation Guide

#### How to Switch Between Versions

```sh
# Clone the repository
git clone https://github.com/maybemako/PawnOS.git
cd PawnOS

# To view the foundation (0.10 "Rook")
git checkout PawnOS-0.10-Rook
# README shows: Pre-Promote, APK, ~77 packages, frozen

# To view the Promote era (0.20 "Knight")
git checkout PawnOS-0.20-Knight
# README shows: Promote package manager, core+extra repos, active dev

# To view the overview (main)
git checkout main
# README shows: Version overview and navigation
```

#### Navigation Table

| Action | Branch/Version | When to Use |
|--------|---------------|-------------|
| Foundation install | `PawnOS-0.10-Rook` | Pre-Promote, APK packages, frozen — for legacy systems or learning |
| Promote package manager | `PawnOS-0.20-Knight` | Post-Promote, `.promote` repos, active development — for new usage |
| Overview and navigation | `main` | Switching between versions, getting bearings |
| Development | `main` | Working on the project, preparing future releases |

## 🏗 Build and Installation

### Build Instructions (All Versions)

```sh
# From the repository root
make all                    # Build packages + signed repo + live rootfs + hybrid ISO
make test-bios              # Boot live ISO (BIOS), verify environment
make test-uefi              # Boot live ISO (UEFI/OVMF), verify environment
make test-install           # Unattended install, verify BIOS+UEFI boot

# Version-specific build notes

# 0.10 "Rook" (Pre-Promote)
make image                  # Build Docker image (if using build pipeline)
make all                    # Full build: packages + signed repo + live rootfs + hybrid ISO
make test-bios              # Boot ISO in BIOS mode, verify environment
make test-uefi              # Boot ISO in UEFI mode with OVMF
make test-install           # Run unattended install, verify BIOS+UEFI boot
# ISO output: out/pawnos-0.1.0-x86_64.iso (121MB verified QEMU BIOS+UEFI)

# 0.20 "Knight" (Post-Promote)
make image                  # Build Docker image (if using build pipeline)
make all                    # Full build: packages + signed repo + live rootfs + hybrid ISO
make test-bios              # Boot ISO in BIOS mode, verify environment
make test-uefi              # Boot ISO in UEFI mode with OVMF
make test-install           # Run unattended install, verify BIOS+UEFI build
# Promote integration: promote-repo/bin/promote
# ISO output: out/pawnos-0.20-x86_64.iso (when built)
# Nomodeset: Added to installer/lib/install.sh and out/iso-root/limine.conf

# General build notes
# - Docker build environment may fail (missing asm/set_memory.h headers)
# - Native build recommended on x86_64 Linux with musl libc
# - Host Gentoo: Running promote as regular user fails with "Permission denied"
# - Works as root in QEMU or actual PawnOS hardware
```

### Installation Instructions

#### 0.10 "Rook" (Pre-Promote) Installation

1. **Download ISO**: Get `out/pawnos-0.1.0-x86_64.iso` (121MB)
2. **Create Bootable Media**:
   - BIOS: Write to USB drive via `dd` if=/path/to/iso of=/dev/sdX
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
6. **Answer Prompts** (TUI interface):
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

#### Unattended Install (0.10 and 0.20)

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
# Option 1: Simple (recommended)
#   sda1 = 512M = EFI System Partition (FAT32)
#   sda2 = rest = Linux root (ext4)
#   Result: Separate boot and root partitions

# Option 2: Minimal
#   sda1 = entire drive = Linux root (ext4)
#   (no separate EFI partition needed for BIOS-only boot)

# Using pawnos-install prompts
# The TUI will guide through partitioning selection
```

## 📊 Version Comparison Table

| Feature | 0.10 "Rook" | 0.20 "Knight" | Notes |
|---------|-------------|---------------|-------|
| **Release Era** | Pre-Promote | Post-Promote | Foundation vs. enhancement |
| **Package Manager** | APK | Promote | Different packaging systems |
| **Repo Model** | Single signed repo | Core (offline) + Extra (optional) | APK vs. Promote structure |
| **Package Format** | APKINDEX.tar.gz | `.promote` (tar.gz + CONTROL/CONTROL) | Different metadata formats |
| **Package Count** | ~77 packages | 20 total (5 core + 15 extra) | More in 0.10, focused in 0.20 |
| **Offline Capability** | Yes, via signed USB repo | Yes, core repo on USB | Both support offline install |
| **Status** | Frozen — no further updates | Active — small fixes go here | Different development states |
| **Major New Features** | Build 0.30 "Bishop" | Build 0.30 "Bishop" | Same next milestone |
| **Kernel Parameters** | Standard | `nomodeset` added for HW compat | 0.20 adds nomodeset |
| **Name Meaning** | "Rook" — foundation castle piece | "Knight" — enhanced capability | Chess piece metaphor |
| **Expiry** | No further updates | Active development | Different life cycles |

## 📄 Documentation References

### Core Documentation (All Versions)

- `docs/architecture.md` — Boot flow, filesystem, services (all versions)
- `docs/building.md` — Build pipeline and artifacts (all versions)
- `docs/installer.md` — TUI and unattended install (all versions)
- `docs/packages.md` — Package policy and signing
  - 0.10: APK policy and PawnOS key
  - 0.20: `.promote` format and Promote keys
- `docs/security.md` — Security defaults
  - 0.10: Signed repos, verified packages
  - 0.20: Key verification, offline repo security
- `docs/testing.md` — QEMU test coverage
  - 0.10: BIOS+UEFI live+installed verification
  - 0.20: Promote-integrated QEMU testing
- `docs/roadmap.md` — Known gaps and next milestones
  - 0.10: "Frozen, all fixes to 0.20, 0.30 Bishop in planning"
  - 0.20: "Small fixes, 0.30 Bishop development, Promote enhancements"

### Version-Specific Documentation

#### 0.10 "Rook" Specific

- Package list: ~77 APK packages in core repo
- Signing key: PawnOS RSA 2048-bit key
- Build: Docker from Alpine 3.23, native build alternative
- ISO: `out/pawnos-0.1.0-x86_64.iso` (121MB verified)
- Status: Frozen, no further updates

#### 0.20 "Knight" Specific

- Package format: `.promote` = tar.gz with CONTROL/CONTROL
- Core packages: 5 essential (offline)
- Extra packages: 15 terminal tools (optional)
- Promote binary: `promote-repo/bin/promote`
- Build: Same as 0.10 plus Promote integration
- ISO: `out/pawnos-0.20-x86_64.iso` (when built)
- Status: Active development, small fixes accepted

## 🛠 Philosophy and Design Principles

### 0.10 "Rook" Philosophy

PawnOS 0.10 is built on first principles: a lean base you can understand, and nothing you don't need. The philosophy can be summarized as:

- **Independent**: Not a derivative. Built from scratch with Linux LTS, musl, BusyBox, runit, Limine, APK.
- **Minimal**: No desktop, no browser, no office, no compiler in the default install. Install only what you add.
- **Understandable**: Every component is built, configured, and removable. The build pipeline runs in a Docker container from Alpine 3.23.
- **Stable by subtraction**: Fewer moving parts = fewer surprises. The base install includes kernel, BusyBox, runit, APK, NetworkManager, common firmware, console login.
- **Boot focus**: Verified booting in QEMU BIOS+UEFI (live+installed)
- **Package management**: APK with PawnOS-signed offline repository until native builds replace bootstrap packages

The philosophical core is that an operating system should consist of exactly what is needed and nothing more. This principle guides every design decision, from package selection to kernel configuration. The result is a system that is auditable, modifiable, and truly owned by the user.

### 0.20 "Knight" Philosophy

PawnOS 0.20 builds upon the foundation of 0.10 but introduces the **Promote** package manager with its two-repo model. The philosophy evolves as follows:

- **Independent**: Still not a derivative. Promote is a new package manager built from scratch.
- **Minimal**: Core repo (5 essential packages) stays minimal. Extra repo (15 tools) is optional — install only what you need.
- **Understandable**: Every `.promote` package is a tar.gz archive with embedded `CONTROL/CONTROL` metadata. The package manager is a shell script you can read and modify in minutes.
- **Stable by subtraction**: The core repo remains minimal (only bootable essentials). Extra packages add functionality without bloating the base.
- **Offline-first**: Core repo works offline on USB. Extra repo can be USB-local or HTTP-served.
- **Package management**: Promote — `promote install <pkg> [core|extra]`. Ultra-simple, 3-word command.

The Promote package manager represents a significant philosophical advancement: a package manager that is simple enough to understand, modify, and audit completely. Unlike APK, DNF, APT, or Pacman, Promote's source code is readable in minutes, not hours. The two-repo model (core/extra) simplifies the decision of what to install: core for essentials, extra for optional tools.

The overarching philosophy remains: independent, minimal, understandable, stable by subtraction. The Promote addition enhances rather than contradicts these principles.

### Package Management Comparison

| Aspect | APK (0.10) | Promote (0.20) |
|--------|-----------|----------------|
| **Command** | `apk add <pkg>` | `promote install <pkg> [core|extra]` |
| **Repo Model** | Single signed repository | Core (essential) + Extra (optional) |
| **Package Format** | APK binary with metadata | `.promote` = tar.gz + CONTROL/CONTROL |
| **Dependency Tracking** | Yes (APK deps) | Minimal (Promote simplifies) |
| **Offline Capability** | Yes, signed USB repo | Yes, core repo on USB |
| **Ease of Use** | `apk add` — standard | `promote install pkg [core|extra]` — 3 words |
| **Readability** | APK build scripts | Shell script, readable in minutes |
| **New Package Creation** | APK build recipes | tar.gz + CONTROL/CONTROL |
| **Philosophy** | Stable by subtraction | Stable by subtraction + simplicity |

## 🌐 Community and Support

### Communication Channels

- **GitHub Repository**: https://github.com/maybemako/PawnOs
- **Issue Tracker**: Use GitHub Issues on the respective version repository
  - 0.10: Report issues for frozen version, will be directed to 0.20 or 0.30
  - 0.20: Active issue tracking, fixes accepted
- **Mailing List**: PawnOS contributors mailing list
- **IRC/Chat**: PawnOS Discord/Matrix channel (if available)
- **Documentation**: https://pawnos.dev (if domain configured)

### Contribution Guidelines

#### Contributing to 0.10 "Rook" (Frozen)

- **Bug reports**: Welcome, but will be directed to 0.20 "Knight" or 0.30 "Bishop"
- **Security reports**: Will be evaluated case-by-case
- **Code contributions**: Not accepted for 0.10; contributions go to 0.20 or 0.30
- **Documentation updates**: Welcome if clarifying frozen status

#### Contributing to 0.20 "Knight" (Active)

- **Bug fixes**: Accepted via pull request
- **Small tweaks**: Accepted via pull request
- **New `.promote` packages**: Accepted via pull request
  - Must build for musl libc
  - Must include CONTROL/CONTROL metadata
  - Must follow naming conventions (simple filenames)
- **Documentation**: Accepted and encouraged
- **Testing**: QEMU BIOS+UEFI testing required before submission

#### Contributing to Future Versions (e.g., 0.30 "Bishop")

- **Major new features**: Discuss via GitHub Issues first
- **Package management enhancements**: Discuss design before implementing
- **All contributions**: Follow the philosophical guidelines (independent, minimal, understandable, stable by subtraction)

### Maintainer Contact

- **Maintainer**: Mateusz Brodynski
- **Email**: mateuszbrodynski@gmail.com
- **GitHub**: https://github.com/maybemako
- **Repository**: https://github.com/maybemako/PawnOs

### Support Policy

- **Security fixes**: Provided for active versions (0.20 "Knight")
- **Bug fixes**: Provided for active versions
- **Questions**: Answered on GitHub Issues for respective version
- **Deprecated features**: 0.10 "Rook" is frozen; no new features or fixes
- **End-of-life**: 0.10 "Rook" will not receive updates; migrate to 0.20 "Knight"

## ⚠ Known Limitations and Workarounds

### 0.10 "Rook" Limitations

- **Frozen status**: No further updates; all bug fixes and security patches directed to 0.20 "Knight"
- **Docker build failures**: Missing `asm/set_memory.h` headers — use native build
- **Host permissions**: Running as regular user fails — works as root in QEMU
- **Limited package set**: ~77 packages, no new packages accepted

### 0.20 "Knight" Limitations

- **Extra repo packages**: Binary-only for demonstration; real packages need musl compilation
- **Docker build failures**: Same as 0.10 — use native build
- **Host permissions**: Same as 0.10 — works as root in QEMU/actual hardware
- **Learning curve**: Promote package manager requires understanding of `.promote` format

### Workarounds for Both Versions

- **Native build**: Build outside Docker to avoid header issues
- **Root operation**: Run promote as root in QEMU or on actual hardware
- **USB offline**: Use core repo on USB for offline installation
- **Nomodeset**: Kernel parameter for hardware compatibility (0.20 only)

## 📜 License

PawnOS is released under the **MIT License**.

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Copyright (c) 2026 PawnOS Contributors
```

## 🙋‍♂️ Maintainer

- **Maintainer**: Mateusz Brodynski
- **Email**: mateuszbrodynski@gmail.com
- **GitHub**: https://github.com/maybemako
- **Repository**: https://github.com/maybemako/PawnOs

---

### Version History

| Version | Codename | Status | Release Date | Key Changes |
|---------|----------|--------|--------------|-------------|
| 0.10 | "Rook" | Frozen | December 2026 | Foundation release, APK package manager, ~77 packages |
| 0.20 | "Knight" | Active | December 2026 | Promote package manager, core+extra repos, 20 packages |
| 0.30 | "Bishop" | Planned | Future | Major new features, enhanced package management |

---

*Last updated: December 2026*  
*PawnOS Version Control and Navigation — main branch*
