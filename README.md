# PawnOS 0.10

Pre-Promote foundation release — frozen status.

Release: 0.10 Codename: Rook Commit: fe593cd15 Date: December 2026

Status: Frozen — no further updates. All bug fixes, security patches, and small improvements directed to 0.20 "Knight". Major new features build 0.30 "Bishop".

Architecture: Kernel: Linux LTS 6.18.68 lean config (44 modules built-in) LOCALVERSION="-pawnos" Init: runit PID 1 service supervisor Shell: root auto login BusyBox ash Package manager: APK PawnOS-signed offline repo (~77 packages) Bootloader: Limine BIOS+UEFI hybrid ISO Filesystem: ext4 root FAT32 EFI Network: NetworkManager DHCP Security: doas admin access signed repos verified

Package management (APK): Manager: APK Alpine KISS Package Repo: PawnOS-signed offline index APKINDEX.tar.gz Count: ~77 packages core repo Key: PawnOS RSA 2048-bit offline capability: Yes core packages on USB no internet needed for essential install Format: APK binary packages with dependency metadata

Components (77 packages): Core system: Kernel linux-lts 6.18.68-promote1 Init runit 2.3.1-promote1 Shell busybox 1.38.0-promote1 Boot limine 12.12.0-promote1 Sudo doas 6.8.2-promote1 Network NetworkManager conntrack firmware Basics dhcpcd mtools e2fsprogs dosfstools Utilities: grep sed awk find xargs vi elvis ash sh ping ip ifconfig udhcpc tar gzip bzip2 xz cp mv rm passwd chroot mount umount df free syslogd klogd passwd shadow cracklib Build: clang llvm make gcc abuild musl musl-dev linux-headers apk-tools apk-tools-util apk-tools-key Desktop: X11 base fbterm File manager ranger mc terminal xterm rxvt Office abiword gnumeric Multimedia: Audio alsa-lib alsa-utils pulseaudio Video mesa3d lean config Images fbi svgalib Localization: Keymap kbd keyboard firmware Locale locale-gen glibc-locale Fonts Terminus Fixed Terminess

Build pipeline: make all — Build packages signed repo live rootfs hybrid ISO make test-bios — Boot ISO BIOS verify make test-uefi — Boot ISO UEFI OVMF verify make test-install — Unattended install verify BIOS+UEFI make image — Docker Alpine 3.23 make clean — Remove artifacts make distclean — Remove all generated files

Build notes: Docker may fail missing asm/set_memory.h headers use native build Host Gentoo regular user Permission denied works root QEMU or real PawnOS hardware

Install: 1 Download ISO out/pawnos-0.1.0-x86_64.iso 121MB 2 Create bootable media USB via dd 3 Boot ISO BIOS or UEFI 4 Log in automatic root login 5 Run installer pawnos-install 6 Answer prompts Layout hostname passwords disk network timezone locale 7 Complete Reboot remove media log in root or created user

Unattended: Create answers.conf run pawnos-install --answers /path/to/answers.conf

Partitioning: Simple sda1=512M EFI FAT32 sda2=rest ext4 Minimal sda1=entire drive ext4 Manual custom layout via TUI

Roadmap: 0.10 "Rook" Frozen no further updates Bug fixes directed to 0.20 "Knight" Security patches directed to 0.20 "Knight" New features build 0.30 "Bishop" Roadmap 0.20 "Knight" active 0.30 "Bishop" planned 0.40+ future

Documentation: docs/architecture.md boot flow filesystem service diagram docs/building.md build pipeline Docker make targets docs/installer.md TUI unattended answers-file format docs/packages.md APK policy signing keys ~77 package list docs/security.md security defaults threat model docs/testing.md QEMU test coverage BIOS+UEFI results docs/roadmap.md known gaps next milestones

Security: Signed repos All APK packages PawnOS RSA 2048-bit key Verified packages integrity on install Default policy Root auto login live media doas admin access NetworkManager DHCP no firewall Known: media runs as root no firewall by default bootloader not password-protected kernel nomodeset

Community: GitHub https://github.com/maybemako/PawnOs Issue tracker version-specific repo Mailing list PawnOS contributors IRC/Chat PawnOS Discord/Matrix if available Documentation https://pawnos.dev if configured Feedback mateuszbrodynski@gmail.com

Contact Maintainer Mateusz Brodynski Email mateuszbrodynski@gmail.com GitHub https://github.com/maybemako Repository https://github.com/maybemako/PawnOs



































































