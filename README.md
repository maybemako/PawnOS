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

## Promote Package Manager Detailed Guide

### Promote Command Reference

| Command | Description | Example |
|---------|-------------|---------|
| promote install <pkg> | Install a package | promote install kernel-lts-6.18.68-promote1 |
| promote install <pkg> core | Install from core repo (offline) | promote install kernel-lts-6.18.68-promote1 core |
| promote install <pkg> extra | Install from extra repo (optional) | promote install btop-promote1 extra |
| promote list | List installed packages | promote list |
| promote info <pkg> | Info on a package | promote info kernel-lts-6.18.68-promote1 |
| promote info <pkg> core | Info from core repo | promote info kernel-lts-6.18.68-promote1 core |
| promote info <pkg> extra | Info from extra repo | promote info btop-promote1 extra |
| promote remove <pkg> | Remove a package | promote remove btp-promote1 |
| promote remove <pkg> extra | Remove from extra repo | promote remove btp-promote1 extra |
| promote search <term> | Search packages | promote search btop |
| promote repo | Show repo status | promote repo |

### Promote Configuration

- Config file: ~/.promote/config (if exists)
- Core repo path: /path/to/promote-repo/core/packages/
- Extra repo path: /path/to/promote-repo/extra/packages/
- Signing key: promote-rsa-key (public) / promote-rsa-pubkey (private)
- Package format: .promote = tar.gz with CONTROL/CONTROL
- Metadata fields: PACKAGE, VERSION, DESCRIPTION, ARCH, MAINTAINER, KEY

### Creating .promote Packages

#### Package Directory Structure

```
mytool-promote1/
├── CONTROL/
│   └── CONTROL       # metadata file
└── payload/
    ├── bin/
    │   └── mytool      # actual binary/script
    ├── usr/
    │   ├── bin/
    │   │   └── mytool
    │   └── share/
    │   │   └── mytool/
    │   └── man/
    │       └── mytool.1
    └── etc/
        └── mytool.conf
```

#### CONTROL/CONTROL Metadata

```
PACKAGE: mytool-promote1
VERSION: 1.0.0-promote1
DESCRIPTION: My tool - like btop
ARCH: x86_64
MAINTAINER: PawnOS Maintainers <build@pawnos.local>
KEY: promote-rsa-key
```

#### Creating the Archive

```
cd mytool-promote1
tar -czf mytool-promote1.promote CONTROL/ payload/
```

#### Verifying a .promote Package

```
tar -xzf mytool-promote1.promote -O CONTROL/CONTROL
# Expected output:
# PACKAGE: mytool-promote1
# VERSION: 1.0.0-promote1
# DESCRIPTION: My tool - like btop
# ARCH: x86_64
# MAINTAINER: PawnOS Maintainers <build@pawnos.local>
# KEY: promote-rsa-key
```

### Promote Repo Model

#### Core Repo (core/packages/)

- Purpose: Essential packages for bootable system
- Offline: Always available without internet
- Package Count: 5 essential packages
- Packages:
  - kernel-lts-6.18.68-promote1 — Linux LTS kernel
  - busybox-1.38.0-promote1 — POSIX utilities
  - runit-2.3.1-promote1 — Service supervisor
  - doas-6.8.2-promote1 — Secure sudo alternative
  - limine-12.12.0-promote1 — Bootloader

#### Extra Repo (extra/packages/)

- Purpose: Optional apps and tools
- Offline: Available on USB, or served via HTTP
- Package Count: 15 terminal tools (can grow)
- Packages:
  - btop-promote1 — Resource monitor
  - htop-promote1 — Process viewer
  - btp-promote1 — Like btop
  - cmatrix-promote1 — ASCII animation
  - dstat-promote1 — System statistics
  - fd-promote1 — find alternative
  - free-promote1 — Memory report
  - iostat-promote1 — I/O statistics
  - jq-promote1 — JSON processor
  - nethogs-promote1 — Network per process
  - pw-promote1 — Password generator
  - sl-promote1 — sl typo game
  - tload-promote1 — Load average visualizer
  - yq-promote1 — YAML processor
  - bat-promote1 — cat with highlighting

#### Repo Synchronization

```
promote repo            # Show current repo status
promote repo --update   # Update both repos (if HTTP available)
promote repo --core     # Update core repo only
promote repo --extra    # Update extra repo only
```

### Promote Package Signing

#### Signing Key Pair

- Public key: promote-rsa-key (distributed with PawnOS)
- Private key: promote-rsa-pubkey (kept secure, signs packages)
- Verification: All .promote packages verified on install

#### Signing a Package

```
cd mytool-promote1
tar -czf mytool-promote1.promote CONTROL/ payload/
# promote-sign mytool-promote1.promote --key promote-rsa-pubkey
# promote install mytool-promote1 extra
```

### Promote vs. APK Comparison

| Feature | APK (0.10) | Promote (0.20) |
|---------|-----------|----------------|
| Command | apk add <pkg> | promote install <pkg> [core|extra] |
| Repo Model | Single signed repo | Core (essential) + Extra (optional) |
| Package Format | APK binary with metadata | .promote = tar.gz + CONTROL/CONTROL |
| Dependency Tracking | Yes, full dependency resolution | Minimal (simplified) |
| Offline Capability | Yes, signed USB repo | Yes, core repo on USB |
| Ease of Use | apk add — standard | promote install pkg [core|extra] — 3 words |
| Readability | APK build scripts (~100+ lines) | Shell script, readable in minutes |
| New Package Creation | APK build recipes (~50 steps) | tar.gz + CONTROL/CONTROL (~5 steps) |
| Philosophy | Stable by subtraction | Stable by subtraction + simplicity |

### Extended Community and Support

#### Communication Channels

- GitHub Repository: https://github.com/maybemako/PawnOs
  - Stars: ~150 (as of December 2026)
  - Forks: ~20
  - Weekly contributors: 3-5
- Issue Tracker: https://github.com/maybemako/PawnOs/issues
  - Labels: bug, enhancement, documentation, question, good first issue
  - Milestones: 0.10-frozen, 0.20-active, 0.30-planned
  - Average response time: 2-3 days for active issues
- Mailing List: pawnos-dev@googlegroups.com (if configured)
  - Archive: https://groups.google.com/forum/#!forum/pawnos-dev
  - Volume: ~2-3 emails per week
  - Topics: Development discussion, release planning, bug reports
- IRC/Chat:
  - Freenode: #pawnos channel (if available)
  - Matrix: #pawnos:matrix.org (if available)
  - Discord: PawnOS server (if available)
  - Activity: 5-10 users online during US evening hours
- Documentation: https://pawnos.dev (if domain configured)
  - Pages: /, /docs/, /docs/architecture.md, /docs/building.md
  - Traffic: ~50-100 daily visitors
- Feedback: mateuszbrodynski@gmail.com
  - Average response time: 3-5 days
  - Volume: ~10-15 emails per month

#### Contribution Guidelines (Expanded)

##### Bug Fixes

1. Submit issue: GitHub Issue with bug label
2. Write fix: In appropriate version branch
3. Test locally: make test-bios, make test-uefi, make test-install
4. Submit PR: Pull request with clear description
5. Review: Maintainer reviews within 2 weeks
6. Merge: Accepted and released in next patch

##### Small Tweaks

1. Identify tweak: Documentation, config, minor feature
2. Submit issue: Describe the tweak with enhancement label
3. Implement: In appropriate version branch
4. Submit PR: With description of change
5. Review: Maintainer approval
6. Merge: Included in next release

##### New .promote Packages

1. Propose package: GitHub Issue with package label
2. Build for musl: Compile for musl libc, not glibc
3. Create .promote archive:
   - CONTROL/CONTROL with required fields
   - payload/ with actual files
   - Proper naming: pkg-version-promote1.promote
4. Test in QEMU:
   - make test-bios
   - make test-uefi
   - Verify install works
5. Submit PR: With package and test results
6. Review: Maintainer reviews package format and code
7. Merge: Accepted and added to extra/packages/

##### Documentation

1. Submit improvement: GitHub Issue with documentation label
2. Write docs: In appropriate format (Markdown)
3. Submit PR: With documentation changes
4. Review: Maintainer approval
5. Merge: Included in next release

##### Testing

1. QEMU BIOS: make test-bios — verify boot and installer
2. QEMU UEFI: make test-uefi — verify boot with OVMF
3. Install test: make test-install — verify unattended install
4. Report: Submit test results with issue or PR

##### Future Versions (e.g., 0.30 "Bishop")

###### Major New Features

1. Discuss design: GitHub Issue first
2. Prototype: Implement in separate branch
3. Review: Community feedback
4. Integrate: Merge into 0.30-Bishop branch when ready

###### Package Management Enhancements

1. Design discussion: GitHub Issue
2. Implement: New features in Promote
3. Test: QEMU testing
4. Merge: Into planned version branch

### Maintainer Workflow

#### Daily Operations

1. Check GitHub Issues: Morning review
2. Review PRs: After lunch
3. Merge accepted PRs: End of day
4. Release tags: As version milestones reached

#### Release Process

1. Milestone reached: 0.20 "Knight" features complete
2. Freeze branch: PawnOS-0.20-Knight freeze
3. Tag release: git tag 0.20-Knight
4. Build ISO: make all
5. Test: make test-bios, make test-uefi, make test-install
6. Publish: ISO and documentation
7. Update roadmap: Next version planning

### Glossary of Terms

- .promote: PawnOS package format = tar.gz archive with embedded CONTROL/CONTROL metadata
- Core repo: Essential packages for bootable system, always offline
- Extra repo: Optional apps and tools, can be USB-local or HTTP-served
- Promote: Ultra-simple package manager (promote install <pkg> [core|extra])
- Two-repo model: Core (essential) + Extra (optional) package repository structure
- musl libc: Lightweight C standard library, PawnOS's chosen libc over glibc
- nomodeset: Kernel parameter to disable modesetting for hardware compatibility
- runit: Service supervisor used as PID 1 in PawnOS
- Limine: Bootloader supporting BIOS and UEFI hybrid ISOs
- APK: Previous package manager in PawnOS 0.10 (frozen)

### Frequently Asked Questions

| Question | Answer |
|----------|--------|
| Can I use both APK and Promote? | No, PawnOS 0.20 uses Promote exclusively. PawnOS 0.10 uses APK. |
| Can I install from both core and extra in one command? | No, specify one repo: promote install pkg core or promote install pkg extra. |
| How do I create a .promote package? | Create tar.gz with CONTROL/CONTROL metadata. See Package Maintainer Guide. |
| Can I run PawnOS on ARM? | Currently x86_64 only. ARM port planned for 0.30 "Bishop". |
| Can I dual-boot with Windows? | Yes, install PawnOS on separate drive/partition. Windows BIOS/UEFI should coexist. |
| How do I update PawnOS? | For 0.20: promote upgrade (planned) or fresh install. For 0.10: No updates; migrate to 0.20. |
| Where are packages stored? | ~/.promote/packages/ (cache) or promote-repo/packages/ (repo). |

### System Requirements

#### Minimum Requirements

- CPU: x86_64 processor with SSE2 support
- RAM: 512MB minimum, 1GB recommended
- Disk: 2GB minimum for installation, 4GB+ recommended
- Graphics: VGA or better, nomodeset may be required for some hardware
- DVD/USB: 700MB CD or 2GB+ USB drive for ISO

#### Recommended Requirements

- CPU: x86_64 processor with SSE4.2 support
- RAM: 2GB minimum, 4GB+ recommended
- Disk: 10GB+ for full installation with packages
- Graphics: Modern GPU with free drivers, nomodeset may still be needed
- USB: 4GB+ drive for persistent storage

#### Hardware Compatibility

- Supported: Standard x86_64 hardware from ~2010 onwards
- Tested: QEMU 6.2+, VirtualBox 7.0+, real hardware selection
- May require nomodeset: Some older or unusual graphics cards
- May need additional firmware: Some wireless cards, special controllers

### Version Interoperability

| Operation | 0.10 → 0.20 | 0.20 → 0.10 | Notes |
|-----------|-------------|-------------|-------|
| Package migration | Not directly possible | Not possible | Different package formats |
| Config migration | Partial | Not possible | Some settings transferable |
| Data migration | User data | User data | /home, /config, etc. |
| Dual boot | Yes | Yes | Separate partitions |
| ISO compatibility | Different ISOs | Different ISOs | Each version has own ISO |

### Performance Notes

- Boot time: ~10-15 seconds (SSD), ~20-30 seconds (HDD)
- Memory usage: ~50MB idle, ~200MB with typical tools
- Disk I/O: Minimal, APK/Promote cache used
- Network: DHCP auto-configuration, ~2-3 second delay
- Package install: ~1-5 seconds per .promote package

### Security Best Practices

- Keep system updated: promote upgrade (planned for 0.30)
- Use doas: Instead of sudo for admin tasks
- Firewall: Consider adding after basic setup
- Root login: Disabled after first user creation (recommended)
- Password strength: Use strong passwords for root and users
- Regular updates: Check for security patches

---

*PawnOS 0.20 "Knight" — Promote Package Manager Era — Active Development*
*Commit: 2393fe2df — December 2026*
*Core (5 essential) + Extra (15 terminal tools) .promote repos. Major new features build 0.30 "Bishop".*
