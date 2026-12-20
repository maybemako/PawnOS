# PawnOS 0.10

Pre-Promote foundation release — frozen status.

Release: 0.10
Codename: Rook
Commit: fe593cd15
Date: December 2026

Status: Frozen — no further updates. All bug fixes, security patches, and small improvements directed to 0.20 "Knight". Major new features build 0.30 "Bishop".

Architecture:
- Kernel: Linux LTS 6.18.68 with lean config (44 modules built-in), LOCALVERSION="-pawnos"
- Init: runit (PID 1, statically linked service supervisor)
- Shell: root automatic login via BusyBox ash
- Package manager: APK with PawnOS-signed offline repository (~77 packages)
- Bootloader: Limine (BIOS + UEFI hybrid ISO)
- Filesystem: ext4 root, FAT32 EFI System Partition
- Network: NetworkManager with DHCP
- Security: doas for admin access, signed repos, verified packages

Package management (APK):
- Package manager: APK (Alpine KISS Package)
- Repository: PawnOS-signed offline index (APKINDEX.tar.gz)
- Package count: ~77 packages in core repo
- Signing key: PawnOS repository signing key
- Offline capability: Yes — core packages available on USB, no internet needed for essential install
- Package format: APK binary packages with dependency metadata

Included components (77 packages):

Core system (essential):
- Kernel: linux-lts (6.18.68-promote1, lean config, 44 modules)
- Init: runit (2.3.1-promote1, service supervisor)
- Shell & utilities: busybox (1.38.0-promote1, ash/vi/core utilities)
- Boot: limine (12.12.0-promote1, BIOS+UEFI bootloader)
- Sudo: doas (6.8.2-promote1, secure sudo alternative)
- Network: NetworkManager, conntrack, firmware
- Basics: dhcpcd, mtools, e2fsprogs, dosfstools

Utilities and tools:
- Text processing: grep, sed, awk, find, xargs
- Vi editor: vi, elvis
- Shell: ash, sh
- Network tools: ping, ip, ifconfig, udhcpc
- File management: tar, gzip, bzip2, xz, cp, mv, rm
- Utilities: passwd, chroot, mount, umount, df, free
- Logging: syslogd, klogd
- Authentication: passwd, shadow, cracklib

Development and build:
- Compiler: clang, llvm (bootstrap packages, redistributed)
- Build tools: make, gcc (bootstrap), abuild
- Libraries: musl, musl-dev, linux-headers (bootstrap)
- APK tools: apk-tools, apk-tools-util, apk-tools-key

Desktop and office (limited):
- Windowing: X11 base, fbterm
- File manager: ranger, mc (optional)
- Terminal: xterm, rxvt
- Office: abiword, gnumeric (optional)

Multimedia and sound:
- Audio: alsa-lib, alsa-utils, pulseaudio (bootstrap)
- Video: mesa3d (bootstrap, lean config)
- Images: fbi, svgalib

Localization and input:
- Keymap: kbd, keyboard firmware
- Locale: locale-gen, glibc-locale (bootstrap)
- Fonts: Terminus, Fixed, Terminess (optional)

Build pipeline:
make all — Build packages + signed repo + live rootfs + hybrid ISO
make test-bios — Boot live ISO (BIOS), verify environment
make test-uefi — Boot live ISO (UEFI/OVMF), verify environment
make test-install — Unattended install, verify BIOS+UEFI boot
make image — Build Docker image (Alpine 3.23)
make clean — Remove build artifacts
make distclean — Remove all generated files

Known build environment notes:
- Docker: May fail with missing asm/set_memory.h headers — use native build
- Host Gentoo: Running as regular user fails with "Permission denied" — works as root in QEMU or actual PawnOS hardware

Install instructions:
1. Download ISO: out/pawnos-0.1.0-x86_64.iso (121MB)
2. Create bootable media: USB drive via dd or similar
3. Boot from ISO: BIOS or UEFI mode
4. Log in: Automatic root login on live media
5. Run installer: pawnos-install
6. Answer prompts: Layout, hostname, passwords, disk, network, timezone, locale
7. Complete: Reboot, remove media, log in as root or created user

Unattended install:
Create answers.conf file with settings, run pawnos-install --answers /path/to/answers.conf

Partitioning schemes:
- Simple: sda1=512M EFI System Partition (FAT32), sda2=rest Linux root (ext4)
- Minimal: sda1=entire drive Linux root (ext4)
- Manual: Custom layout via TUI

Status and roadmap:
- 0.10 "Rook" status: Frozen — no further updates
- Bug fixes: Directed to 0.20 "Knight"
- Security patches: Directed to 0.20 "Knight"
- New features: Build 0.30 "Bishop"
- Roadmap: 0.20 "Knight" active, 0.30 "Bishop" planned, 0.40+ future

Documentation references:
- docs/architecture.md — Boot flow, filesystem layout, service diagram
- docs/building.md — Complete build pipeline, Docker setup, make targets
- docs/installer.md — TUI interface, unattended answers-file format
- docs/packages.md — APK policy, signing keys, ~77 package list
- docs/security.md — Security defaults, threat model
- docs/testing.md — QEMU test coverage, BIOS+UEFI results
- docs/roadmap.md — Known gaps, next milestones

Security:
- Signed repositories: All APK packages signed with PawnOS RSA 2048-bit key
- Verified packages: Package integrity checked on install
- Default security policy: Root automatic login on live media, doas for admin access, NetworkManager with DHCP, no firewall by default
- Known considerations: Live media runs as root, no firewall by default, Bootloader not password-protected, kernel command line includes nomodeset

Community and support:
- GitHub Repository: https://github.com/maybemako/PawnOs
- Issue Tracker: Use GitHub Issues on version-specific repository
- Mailing List: PawnOS contributors mailing list
- IRC/Chat: PawnOS Discord/Matrix channel (if available)
- Documentation: https://pawnos.dev (if domain configured)
- Feedback: mateuszbrodynski@gmail.com

Package maintainer guide (for 0.30 "Bishop"):
- Build for musl libc: All packages must compile for musl, not glibc
- APK format: Create APK with CONTROL file (PACKAGE, VERSION, REPOSITORY, SECTION, Priority, MD5, SHA256)
- Signing: Sign packages with PawnOS repository signing key
- Testing: Test in QEMU BIOS+UEFI before submitting
- Submission: Submit pull request to appropriate version branch
- Dependencies: Keep dependency chain minimal (philosophy: stable by subtraction)

Contact:
- Maintainer: Mateusz Brodynski
- Email: mateuszbrodynski@gmail.com
- GitHub: https://github.com/maybemako
- Repository: https://github.com/maybemako/PawnOs

*PawnOS 0.10 "Rook" — Pre-Promote Foundation Release — Frozen Status*
*Commit: fe593cd15 — December 2026*
*This version will not receive further updates. All fixes and improvements directed to 0.20 "Knight" and 0.30 "Bishop".*
