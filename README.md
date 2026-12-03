# guacamole-xnu

Patches and CI for building **XNU 12377.121.6** for macOS Tahoe (26.5) on the
OnePlus 7 Pro (`guacamole`, Qualcomm SM8150 / Snapdragon 855) as **plain
arm64** â€” no pointer authentication, no Apple SoC headers.

This repository contains only the kernel-side work: machine-config patches,
the build workflow, and the PAC/DSC analysis tools used to check the result.
The userland, shim, installer and the full project handoff live in the
umbrella repository (`ios-guacamole` on the same account).

## Why

macOS 26 ships arm64e only, and arm64e assumes `FEAT_PAuth`. Kryo 485
(Cortex-A76/A55, ARMv8.2-A) has no PAC, so the kernel must be built as arm64
and userland is rewritten statically (or emulated) separately. `SWEET.h`
deliberately does not define `CPU_HAS_APPLE_PAC`; combined with
`-arch arm64` this leaves `HAS_APPLE_PAC` undefined (`apple_arm64_common.h`)
and the whole kernel compiles without pointer authentication.

## Layout

```
patches/   0001..0030 applied in order; 0015-0019 trace early boot, 0020 disables unsupported Apple CPMU access, 0027 fixes the bootloader entropy request, 0028 traces the panic-log probe and the console/framebuffer setup, 0029 reuses the proven 2 MiB framebuffer window for the text console, 0030 forces the console geometry and records post-clear verdict marks
ci/        pac_count.py, dsc_hist.py, their tests and rule tables
.github/   tahoe-xnu.yml: pinned darwin-xnu-build (DXB) + macos-15-intel
```

### Patches

| # | file | what it does |
|---|---|---|
| 0001 | `makedefs/MakeInc.def` | registers `SWEET` in `SUPPORTED_ARM64_MACHINE_CONFIGS`, sets `-march=armv8.2-a+crypto`, keeps `ARCH_STRING` at `arm64` |
| 0002 | `pexpert/pexpert/arm64/SWEET.h` + `Makefile` | board header: no `CPU_HAS_APPLE_PAC`, `NO_MONITOR`, `NO_ECORE`, 16K pages, GICv3, vtimer INTID 19 |
| 0003 | `pexpert/pexpert/arm64/board_config.h` | `ARM64_BOARD_CONFIG_SWEET`: `MAX_L2_CLINE 6`, `MAX_CPUS 8`, `MAX_CPU_CLUSTERS 2`, `NO_XNU_PLATFORM_ERROR_HANDLER` |
| 0004 | `osfmk/arm64/proc_reg.h` | `MMU_I_CLINE`/`MMU_CLINE` = 6 for SWEET |
| 0005 | `pexpert/arm/pe_fiq.c` | GIC **Group 1 NS** for SWEET: Group 0 belongs to TrustZone, so the vtimer and IPIs would never arrive otherwise |
| 0006 | `SWEET.h` + `osfmk/arm64/cpc_arm64.c` | supplies `CPMU_PMC_COUNT` and marks the Apple CPMU unsupported: SM8150 has an ARM PMU, not Apple's |
| 0007 | `apple_arm64_cpu.h` | directly includes `apple_arm64_regs.h` for `MPIDR_CORETYPE_*` |
| 0008 | `makedefs/MakeInc.def` | skips the absent Apple KDK `libSWEET` archive |
| 0009 | `config/MASTER.arm64.MacOSX` | selects generic ARM64 `nos_arm_pmap` and `nos_arm_asm` sources for SWEET |
| 0010 | `osfmk/arm/pmap/pmap.c`, `osfmk/arm64/start.s` | guards Apple private PPL/tunables files for SWEET |
| 0011 | `osfmk/arm/pmap/pmap.c` | removes PPL-only calls from the non-monitor path |
| 0012 | `config/MASTER`, `osfmk/conf/files.arm64` | excludes Apple AMCC sources absent from public XNU and Qualcomm hardware |
| 0013 | arm64 runtime sources | supplies non-Apple fallbacks and skips arm64e-only Tightbeam startup on SWEET |
| 0014 | `config/Makefile`, `config/Private.SWEET.exports` | excludes Apple/KDK exports and export checks for SWEET; provides an empty SWEET private symbol list for plist generation |
| 0015 | `osfmk/arm64/start.s` | paints four 32-by-32 framebuffer blocks at `_start`, `start_first_cpu`, after bootstrap table setup, and before MMU enable; compiled in run 17 |
| 0016 | `osfmk/arm64/start.s` | maps the 32 MB framebuffer block in the early V=P table and paints post-MMU and post-SCTLR-check markers; LF-normalized and queued in run 19 |
| 0017 | `osfmk/arm64/pe_init.c`, `osfmk/console/video_console.c` | maps the physical framebuffer for SWEET and enables the early kernel text console |
| 0018 | `osfmk/arm64/arm_init.c` | paints C-level boot checkpoints around platform and CPU startup |
| 0019 | `osfmk/arm64/start.s`, `osfmk/arm64/cpu.c` | records ESR/ELR on the first synchronous exception and adds fine-grained `cpu_init()` checkpoints |
| 0020 | `osfmk/arm64/cpc_arm64.c`, `osfmk/kern/cpc.c` | honors `cpc_cpmu_supported=false` on SWEET: skips Apple CPMU operations and reports unavailable cycle counters as zero |
| 0021 | `config/MASTER.arm64.MacOSX` | sets `CPU_COUNTERS_BASE` empty for SWEET, matching the known macos27 kernel configuration |
| 0022 | `osfmk/arm64/cpu.c` | keeps SWEET `cpu_init()` framebuffer checkpoints 8 and 10 visible when `CONFIG_CPU_COUNTERS` is disabled |
| 0023 | osfmk/arm64/arm_vm_init.c | reserves worst-case VA padding for PTOV block-alignment gaps in the non-PPL physmap, including ARM_LARGE_MEMORY |
| 0024 | osfmk/arm64/arm_vm_init.c | paints SWEET row-2 marks immediately before and after `arm_vm_physmap_init()` to localize the 0023 device stop |
| 0025 | osfmk/arm64/arm_vm_init.c, locore.s, debug.c, pe_init.c | adds arm_vm_init stage marks, binary boot-arg rows, and a panic/exception trace row; diagnostics only |
| 0026 | osfmk/arm64/arm_vm_init.c | adds row-11 checkpoints through physical-memory sizing and physmap-slide setup; diagnostics only |
| 0027 | osfmk/prng/prng_random.c | SWEET asks the device tree for `SEED_SIZE` (64) bytes of bootloader entropy instead of `4*SEED_SIZE` and zero-fills the tail; removes the `early_random()` panic `Expected 256 seed bytes from bootloader, but got 64` |
| 0028 | osfmk/console/video_console.c, pexpert/arm/pe_init.c | adds row-3 checkpoints around `PE_create_console()` → `initialize_screen()` → `ml_io_map_unmappable()` → `gc_initialize()` → `kPETextScreen`, and row-4 checkpoints around `check_for_panic_log()` → `ml_io_map_wcomb(/pram)` → magic read → dcache clean → `bzero`; diagnostics only |
| 0029 | osfmk/console/video_console.c, pexpert/arm/pe_init.c | publishes the proven 2 MiB WCOMB framebuffer mapping as `sweet_fb_console_base` and makes `initialize_screen()` reuse it for the text console, clamping `v_height` to 364 scanlines so `vc_clear_screen()` stays inside the window; the single 17.9 MiB map is the prime suspect for the `initialize_screen()` hang. A map failure now marks black (`0xff000000`) instead of invisible red, and `sweetfb_fullmap=1` restores the old full-size mapping for diagnosis from a live console |
| 0030 | osfmk/console/video_console.c | after the 2 MiB window is chosen, forces the console geometry the shim actually programs (32 bpp, stride 5760, 1440x3120, base `sweet_fb_console_base`) and paints one row of post-clear verdict blocks (row 6, y=384, outside the cleared 364 scanlines): depth/stride/height/base match, the read-back of pixel 0 after `gc_enable(TRUE)`, and whether the splash pixel was present at the console base before the clear; also prints the raw and forced geometry with `kprintf`; diagnostics plus a fix attempt |

Run `44400572741` linked down to five missing symbols; patch 0013 adds the
non-Apple runtime paths. Run `44406649506` produced a kernel artifact but failed
in the Apple export checks; the acceptance report counted 10 non-hint PAC
instructions and its Mach-O check did not recognize the little-endian header.
Patch 0014 excludes the Apple/KDK export inputs from SWEET and supplies an empty
private export list. Run `44414383264` then failed while generating
`Private.symbolset.plist` because that list had no input file; patch 0014 now
includes `Private.SWEET.exports`. See [`patches/README.md`](patches/README.md)
for the build history.

Details, rationale and the exact compiler errors that produced 0005/0006 are
in [`patches/README.md`](patches/README.md).

## Build

The workflow is manual + on push to `patches/**`. It:

1. runs the tool unit tests (`ci/test_pac_count.py`, `ci/test_dsc_hist.py`);
2. fetches the pinned `darwin-xnu-build` commit and copies `patches/*.patch`
   into `dxb/patches/26.0` (the driver has no `patches/26.5`);
3. picks an explicit non-beta Xcode 26.x and refuses to continue unless the
   macOS SDK starts with `26`;
4. builds `DEVELOPMENT ARM64 SWEET` with `make -k`, tees `build.log`;
5. uploads `xnu-buildtree` (object tree, `build.log`, SDK platform headers)
   plus the kernel and `pac-count.json` when a kernel was produced.

## Acceptance criteria (enforced by CI)

| # | criterion |
|---|---|
| a | no `-fptrauth`, `-mbranch-protection`, `+pauth`; `-arch arm64e` only where unavoidable (KDK host-side tools), never for kernel sources |
| b | `CPU_HAS_APPLE_PAC` is defined nowhere |
| c | `lipo -info kernel.development.sweet` reports `arm64` |
| d | zero non-hint PAC instructions in the kernel (`ci/pac_count.py`), otherwise the list of functions |
| e | no compiler errors |
| f | a kernel artifact exists and the build has no linker or make failures |

## Status (2026-11-19)

- Run `44521215540`: kernel artifact is 24,879,760 bytes, `arm64`, SHA-256 `a32b89d60bed7deccf4d465be34340fda67ee68cfe0206e0dcc47e49dd9ff8d1`; PAC count is 0 non-hint instructions.
- Run `44521215540`: `libfirehose_kernel` was built for `x86_64 arm64`; no `arm64e` target or kernel link-command reference to `liblibfirehose_kernel.a` was present.
- Run `44520878510`: unit-test failure exposed that the DSC fast counter still used the old PAC-key match; fixed in `ci/dsc_hist.py` and confirmed by the successful run above.
- Patches `0001..0014` passed ordered `git apply --check` on clean XNU commit `ac9718fb1af618d5ce8678d0dc6e8a58f252216f`; run 17 built the kernel with patch `0015` applied.
- Run `44546255336` (run 17): kernel artifact is 24,880,032 bytes, `arm64`, SHA-256 `19a14fe5d19ed0b1a6782924f073a08183ea64ae47395b3c5ff6574deada0bb2`; all acceptance criteria passed and PAC count is 0.
- Run `44563569996` (run 18): kernel artifact is 24,880,032 bytes, `arm64`, SHA-256 `ed8bf394297983c86da5a29c1ee765c6f3aa6bc3fd1f8b267a996f862480aae0`; PAC count is 0, but `build.log` reports patch 0016 did not apply, so this artifact lacks the post-MMU markers.
- Run `44546255336` produced four early framebuffer checkpoints. Device test of `tahoe-firstboot-0015.img` showed blue, yellow and white markers; execution past the pre-MMU checkpoint is not confirmed.
- Run `44521215540` device test: shim printed `JUMP`; display stayed red. XNU execution past the handoff was not confirmed. That image did not contain patch `0015`.
- The run 17 kernel was wrapped locally as `tahoe-firstboot-0015.img` with the existing D22 ADT and shim. It has not been tested on-device.

No Apple binaries, IPSWs, KDKs or device dumps belong in this repository.

## iOS 27 P3 comparison and shim format audit

These are source-level audits only. No device boot was performed as part of
these checks.

### iOS 27 platform diffs

Compared the public `coreycusick/ios-guacamole` `ios27` XNU diffs with the
clean XNU base plus SWEET patches `0001..0014`. The diffs are incremental
changes against that project's SWEET/iOS 27 platform tree; they are not a
standalone patch series for clean XNU. The checked paths below are absent from
our current tree, so the diffs cannot be applied directly here. This is a
missing-base dependency, not evidence that the corresponding implementation
conflicts with a same-purpose patch in `0001..0014`.

| Area | iOS 27 source found | Directly applies to `0001..0014` | Relevant local patch/conflict |
|---|---|---|---|
| UART | No dedicated UART bring-up diff; `fb-hwscale` also changes serial-console code | No; its SWEET platform context is absent | None identified |
| Framebuffer | `xnu12377-fb-*.diff`, against `SweetFramebuffer.cpp` | No; `SweetFramebuffer.cpp` is absent | None identified |
| UFS | `xnu12377-disk0-nub.diff`; creates a disk0 media nub, expects the platform UFS driver | No; required SWEET files/context are absent | None identified |
| Touch | No touch-specific XNU diff found in `xnu/ios27` | N/A | None identified |
| PMIC | No PMIC-specific diff found; `psci-power.diff` concerns RTC/power startup | No; its SWEET RTC files/context are absent | None identified |
| Battery | No battery-specific XNU diff found | N/A | None identified |
| GPU | `xnu12377-gpu-*.diff`, against `SweetAccelerator.cpp` / `sweet_gpu.c` | No; those platform files are absent | None identified |

The iOS 27 repository has no root `LICENSE` file and its GitHub license
endpoint reports no detected license. Preserve Corey Cusick's attribution for
the audited diffs and check the origin/license of any copied component before
porting it; this audit does not establish a blanket license for the diff set.
The iOS 27 P3 tree is a useful same-device platform reference, but these
incremental diffs should not be bulk-applied to Tahoe or treated as a drop-in
replacement for the approximately 240-patch 8796 port.

### Mach-O to shim payload

The input was the artifact from run `44521215540`, parsed with
`ios-guacamole/tools/mkpayload.py`'s `parse_macho` and compared with its
`build()` implementation. `otool` is not installed in the Windows audit
environment, so this is a parser-based inspection rather than an `otool -l`
transcript.

| Check | Kernel result | Shim requirement/result |
|---|---|---|
| Mach-O | 64-bit little-endian, `MH_EXECUTE`, CPU type `arm64` (`0x0100000c`), subtype 0 | Parser accepts 64-bit Mach-O; no arm64e-only requirement |
| Entry | `LC_UNIXTHREAD` PC `0xfffffe0007572488`, inside `__TEXT_EXEC` | Used as `entry_va` in the payload header |
| Segments | 19 `LC_SEGMENT_64` commands; first is `__TEXT`, `fileoff=0` | Satisfies `build()`'s first-text-segment check |
| 16 KB granule | Non-empty segments have 16 KB-aligned `vmaddr`, `vmsize` and `fileoff` | Compatible with the shim's 16 KB page constant; file byte count need not be page-aligned (`__LINKEDIT` is not) |
| Chained fixups | No `LC_DYLD_CHAINED_FIXUPS` command | `apply_chained_fixups()` returns zero; no fixup rewrite is needed |
| Payload | The CI artifact is a raw Mach-O kernel; the local firstboot image wraps it as `SWEETXNU` | `tahoe-firstboot-0024.img` is the latest device-tested image; image 0025 is the next diagnostic build, with no macOS root filesystem |

The latest device result is for `tahoe-firstboot-0020.img`. The user reports
that all 11 row-5 `cpu_init()` markers appeared, including slot 10, so CPU
initialization returned. Row 1 shows all 11 `arm_init()` markers through entry
to `arm_vm_init()`. Row 2 shows only slot 0 (entry); slot 1 (return) is absent.
Rows 3–4 (ESR/ELR) are empty, and the shim text remains visible, so the video
console has not taken over. This places the stop inside `arm_vm_init()` without
an observed synchronous exception.
## Current boot blocker — physmap alignment in `arm_vm_init()`

CI run `45065068380` built patches 0001–0020 as plain arm64 with zero
non-hint PAC. The user then temporarily booted image 0020 and reported that
`cpu_init()` passed but `arm_vm_init()` did not return; the details are above.

The same-device macos27 bring-up records the matching `arm_vm_init()` failure:
`arm_vm_physmap_init()` can move PTOV regions by block alignment, but the
non-PPL `ARM_LARGE_MEMORY` path did not reserve corresponding virtual-address
space. Patch 0023 adapts that padding fix to Tahoe 26.5 and reserves the margin
in both the physmap bound and its L1 allocation. Patches 0021, 0022, and 0023
apply cleanly in order to the saved run-21 buildtree source. CI run `45074157167` built all 23 patches successfully: criteria a–h pass, plain arm64, zero non-hint PAC, and no linker errors. Kernel SHA-256: `36f711fa0000f8b7e6e1fff526c36ee23d845a39a9ca16d17501188871df7912`. Wrapper `tahoe-firstboot-0023.img` SHA-256: `c5f5a3a7707108c4b996021db91af53dc107a4dc251a06d1feeee32f8aca681f`. The user tested image 0023 by temporary fastboot boot and reports the same visible marks as 0020: `arm_vm_init` entry only; the return marker and ESR/ELR remain absent. Patch 0023 therefore has no observed boot-progress effect. Patch 0024 adds only before/after `arm_vm_physmap_init()` framebuffer marks to isolate that stage. CI run `45632605440` passed criteria a–h for all 24 patches; kernel SHA-256 `5275d0cf23e2286e398da0c97cf9799910941901ac0350389f6e7a456fa67b2b`; image `tahoe-firstboot-0024.img` SHA-256 `1b2c15f9592bae1b4c1127786ba4aa78930dd5db1c0858e0cd1f372f67c97349`. The user tested image 0024: row 2 shows only slot 0; slots 2 and 3 are absent, and ESR/ELR are empty. This places the observed stop before `arm_vm_physmap_init()` but does not identify its cause. Patch 0025 adds checkpoints there and at the requested page-table setup stages.

The first CI run with 0021–0022 built a kernel and passed arm64, PAC, compile,
link, and patch-application checks; criterion (h) caught two renamed marker
comments from 0019. The current 0022 preserves those source lines verbatim.
0025 acceptance follow-up: run `45645570586` built a plain-arm64 kernel with zero non-hint PAC and no compiler/linker errors, but collector criterion (h) failed because the first 0025 revision refactored lines added by patch 0018. The corrected 0025 keeps the original `sweet_fb_mark()` source lines verbatim for slots 0–11 and adds only an extended branch for slots 12–23. The corrected patch is awaiting CI; the failed artifact is not used as a device image.
