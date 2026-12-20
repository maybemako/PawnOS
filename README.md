# PawnOS

Version branches.

PawnOS-0.10-Rook: Pre-Promote foundation, APK package manager, ~77 packages, frozen.
PawnOS-0.20-Knight: Promote package manager era, core (5 essential) + extra (15 terminal tools) .promote repos, active development.

## main

Overview branch. Links to PawnOS-0.10-Rook and PawnOS-0.20-Knight for version-specific details.

## PawnOS-0.10-Rook

Pre-Promote foundation release — frozen status. APK package manager, ~77 packages. No further updates; all small fixes go to 0.20 "Knight". Major new features build 0.30 "Bishop". Release: December 2026. Commit: fe593cd15. Based on Linux LTS 6.18.68 with lean config, runit init, BusyBox ash, Limine bootloader, ext4 root, FAT32 EFI, NetworkManager, doas. Package manager: APK with PawnOS-signed offline repository. Offline capability: Yes — core packages on USB, no internet needed.

## PawnOS-0.20-Knight

Promote package manager era — active development. Core (5 essential packages) + extra (15 terminal tools) .promote repos. Small fixes and tweaks go here. Major new features build 0.30 "Bishop". Release: December 2026. Commit: 2393fe2df. Package manager: Promote — two-repo model: core (base, offline) + extra (apps/tools, optional). Package format: .promote = tar.gz with CONTROL/CONTROL metadata. Core packages (5 essential, offline): kernel-lts-6.18.68-promote1, busybox-1.38.0-promote1, runit-2.3.1-promote1, doas-6.8.2-promote1, limine-12.12.0-promote1. Extra packages (15 terminal tools): btop-promote1, htop-promote1, btp-promote1, cmatrix-promote1, dstat-promote1, fd-promote1, free-promote1, iostat-promote1, jq-promote1, nethogs-promote1, pw-promote1, sl-promote1, tload-promote1, yq-promote1, bat-promote1.

