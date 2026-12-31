# Sheikh Mehraan

I'm Sheikh Mehraan, a developer from Kashmir. Most of my work is around MediaTek bootloaders, bare-metal payloads, Android ROM porting, Rust flashing tools, and utilities, mostly for the Infinix GT 20 Pro (X6871 / MT6895).

## Public repos

### Bootloader, kernel, and ROM porting
- [fenrir-rewrite](https://github.com/sheikhmehraann/fenrir-rewrite) - Standalone MediaTek LittleKernel container toolkit, AArch64 and ARMv7/Thumb-2 binary patch engine, `vbmeta` wrapper, 15 ARMv8 device profiles, and bare-metal ARM64 and ARM32 (`kaeru`) payloads.
- [Fenrir-X6871-A16](https://github.com/sheikhmehraann/Fenrir-X6871-A16) - MediaTek LittleKernel payload injector, ASN.1 DER `cert2` override builder, and AVB/TEE Root of Trust patcher for Infinix GT 20 Pro (X6871) on Android 16.
- [X6871-Fenrir-A15](https://github.com/sheikhmehraann/X6871-Fenrir-A15) - Patched LittleKernel (`lk`) and clean boot logo images for Infinix GT 20 Pro (X6871) on XOS 14 and XOS 15.
- [X6871-OrangeFox-Rust](https://github.com/sheikhmehraann/X6871-OrangeFox-Rust) - Pure-Rust rewrite of the Infinix GT 20 Pro (X6871, kernel 6.12) OrangeFox `fox_16.0` recovery tooling, `vendor_init` property handler, `mtk-plpath-utils`, and `.ko` patcher.
- [X6871-COS-17-Fixes](https://github.com/sheikhmehraann/X6871-COS-17-Fixes) - Porting fixes, native AIDL HALs, AW8692x RichTap O-Haptics, Goodix FOD/AOD patches, and SELinux Enforcing policies for Hybrid ColorOS 17 (Android 17) on Infinix GT 20 Pro (X6871).
- [X6871-ONEUI9-Fixes](https://github.com/sheikhmehraann/X6871-ONEUI9-Fixes) - Minimal boot fixes, cgroup v2 and VINTF updates, and SELinux Enforcing precompilation for porting OneUI 9.0 (Android 17) onto Infinix GT 20 Pro (X6871).
- [X6871-HakiOS-Staging](https://github.com/sheikhmehraann/X6871-HakiOS-Staging) - Board configuration, `mtkloader` startup code, UFS DSU overlay, and macOS GitHub Actions build workflow for XNU / HakiOS on Infinix GT 20 Pro (X6871 / MT6895).
- [gki-5.10-kernel-builder](https://github.com/sheikhmehraann/gki-5.10-kernel-builder) - GitHub Actions workflow that compiles Android GKI 5.10.270 with APatch root and packages an AnyKernel3 zip.

### Flashing and MediaTek tools
- [Penumbra](https://github.com/sheikhmehraann/Penumbra) - Rust MediaTek flash tool (`antumbra` TUI/CLI and `penumbra-mtk` core) supporting BROM/Preloader exploits, DA/SLA auth, partition readback, and flashing.
- [Newbies-Flasher](https://github.com/sheikhmehraann/Newbies-Flasher) - Pure-Rust recovery-flashable ZIP builder and static ARM64 `update-binary` with zero-copy `payload.bin` and sparse decoding, multi-threaded ZSTD, 32-connection downloader, and GoFile upload.
- [Transsion-Flashable-Maker](https://github.com/sheikhmehraann/Transsion-Flashable-Maker) - Pure-Rust pipeline that unpacks Transsion stock firmware (`super.img` via zero-copy `liblp`), merges regional overrides, audits ROMs, and packs dual-slot A/B flashable ZIPs.

### Mods, apps, and utilities
- [KPatch-Next-Module](https://github.com/sheikhmehraann/KPatch-Next-Module) - Standalone KernelPatch (`0xd09`) KPM loader and boot image patcher for KernelSU, rewritten as static ARM64 Rust binaries (`kpatch`, `kpctl`) with a Vite WebUI.
- [OnePeek](https://github.com/sheikhmehraann/OnePeek) - Dual-flavor Xposed module (API 82/93 universal and libxposed API 102) for Google One with a 296-SKU Play Billing scanner, multi-account binding, trial stacking, Plan A flow, and diagnostics.
- [cloud-peek](https://github.com/sheikhmehraann/cloud-peek) - Next.js and TypeScript streaming front end with Stremio addons, sandboxed web plugins, torrent and local media playback, on-the-fly MKV remuxing, and a signed HLS/DASH proxy.
- [GoFile-Rust](https://github.com/sheikhmehraann/GoFile-Rust) - Pure-Rust CLI and `eframe` desktop GUI for uploading local trees, transferring Drive/MediaFire/SourceForge/direct URLs, and copying GoFile links with regional endpoint probing.
- [IOS-Emoji-Font](https://github.com/sheikhmehraann/IOS-Emoji-Font) - Magisk, KernelSU, and APatch module replacing Android system fonts with Apple SF Pro and iOS emoji, with metric patch tools for Indian and RTL scripts.
- [WinMemoryCleaner](https://github.com/sheikhmehraann/WinMemoryCleaner) - Modified fork of Igor Mundstein's WinMemoryCleaner with extra Windows tweaks, minimize-to-tray behavior, and a compact settings layout.
- [Antigravity-Jailbreak](https://github.com/sheikhmehraann/Antigravity-Jailbreak) - System prompt profiles and a Python/Batch switcher for Google Antigravity `AGENTS.md` files.

## What I use

Rust, C, C++, Python, TypeScript, Kotlin, JavaScript, ARM64 and ARM32 assembly, Shell, and C#. Most of the low-level work deals with LittleKernel, BROM/DA, AVB/VBMeta, AIDL HALs, SELinux, KernelPatch, EROFS, `liblp`, `payload.bin`, OrangeFox, KernelSU/Magisk, LSPosed, and GitHub Actions.

## Where to find me

- Site: [sheikhmehraann.github.io](https://sheikhmehraann.github.io)
- GitHub: [github.com/sheikhmehraann](https://github.com/sheikhmehraann) (`@sheikhmehraann`)
- Telegram: [t.me/mehraann19](https://t.me/mehraann19) (`@mehraann19`)
- Email: mehraann.19@gmail.com
