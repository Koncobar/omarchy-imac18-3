# Native 5K: how the patches work, and the rules for using them

The native-5K stack for the iMac18,3's internal tiled panel. Three layers, all
inside the `amdgpu` module:

1. **Second-tile wake.** A DPCD `0x4F1` root-latch pulse powers up the hidden
   right-tile DP link. Community work from
   [drm/amd#4455](https://gitlab.freedesktop.org/drm/amd/-/issues/4455) and
   [mcirsta/linux-imac-5k](https://github.com/mcirsta/linux-imac-5k), rebased to
   7.2.x by taprobane99.
2. **Single-display stitch.** Presents both 2560×2880 tiles to userspace as one
   5120×2880 output, so a compositor without tile support (Hyprland) works
   unmodified. erik2's commits, ported by hand.
3. **Genlock.** Enables the per-frame CRTC reset for the Apple tile pair, so both
   halves scan out in lockstep (`sync_enabled=1`) and the panel stays seamless
   under motion. This fills a standing TODO in mainline and is the original
   project's own contribution.

On top of that, a clean firmware handoff at reboot (atomic shutdown, slave
registers cleared, panel powered off before the handoff), so Apple's firmware
doesn't draw a skewed logo on a warm reboot.

Boot parameter once installed: `amdgpu.tiled_stitch=1`

## Install without a second kernel

```bash
sudo scripts/patch-imac5k-amdgpu.sh                  # build and swap the amdgpu module
sudo scripts/patch-imac5k-amdgpu.sh --kernel latest  # build for a kernel you have not booted yet
sudo scripts/patch-imac5k-amdgpu.sh --restore        # undo everything
```

The script rebuilds only the `amdgpu` module and swaps it in, backing up the
stock module first. It fetches the matching kernel source itself: kernel.org
for Arch's kernel, kernel.org plus the omarchy-pkgs patch set for
`linux-omarchy`. You supply nothing.

A kernel update reverts you to stock, so re-run it after one. `--kernel` lets
that happen *before* the reboot: the new kernel's headers and module tree are
already on disk, so the patched module can be built and installed for it while
you are still on the old kernel, and 5K works on its first boot. The old
kernel keeps its own patched module, so it remains a working fallback.

The build is reproducible: run in `--build-only` mode from a pristine tarball in
an empty directory, it produces a module with the same srcversion as a normal
install.

## The patch files

The installer applies these in order to pristine kernel source. The display
patches exist in two sets, one for 7.1/7.2 and one for 7.3 (`*-7.3.x.patch`),
because 7.3 split `amdgpu_dm.c` and the connector-side hunks moved to
`amdgpu_dm_connector.c`. The script picks the set for the target kernel.

- **`imac5k-lean-core-7.2.x.patch`** (7.3: `imac5k-lean-core-7.3.x.patch`): the
  mainline candidate. The panel-ID quirk, tile-peer wiring, `0x4F1` latch
  pulse, slave AUX pre-detect, source-table revision, stream-enable latch, root
  EDID re-read, deterministic genlock, the reboot handoff, and a fix so the
  driver's own latch write is not mistaken for a hotplug. Posted upstream in
  drm/amd#4455. With this alone the kernel exposes two proper tiles, and a
  tile-aware compositor (Mutter, KWin) stitches them.
- **`imac5k-stitch-layer-7.x.patch`** (7.3: `imac5k-stitch-layer-7.3.x.patch`):
  erik2's single-display stitch (`amdgpu.tiled_stitch`) on top of the core, plus
  its two boot fixes: an early modeset so the disk-password prompt is full
  width, and a settle-and-resync after tiled commits. Needed only for
  compositors without tile support, such as Hyprland. Upstream will not take
  this layer.
- **`imac5k-stitch-hide-slave.patch`** (7.3: `imac5k-stitch-hide-slave-7.3.x.patch`):
  with the stitch on, the slave tile's connector reports disconnected, so
  compositors and settings panels see one display instead of offering the tile
  as a second output.

Then three fixes that aren't about 5K, carried in the same module build:

- **`amdgpu-vce3-ring-align-mask.patch`**: backport of upstream `2ee9836545e6`
  (drm/amd#5595). Since 7.1.6 the VCE 3 encoder can hang the GPU during screen
  recording or H.264 export. The fix is in 7.3 and in 7.2.15 via stable; the
  build notices when the kernel already has it and skips the backport.
- **`amdgpu-hpd-skip-during-reset.patch`** (7.3: `amdgpu-hpd-skip-during-reset-7.3.x.patch`)
  and **`amdgpu-vce-suspend-in-reset.patch`**: make a GPU reset actually
  recover. The hotplug worker no longer deadlocks against `dm_suspend()`, and
  VCE suspend no longer aborts the reset. Reported with the patches as
  [drm/amd#5810](https://gitlab.freedesktop.org/drm/amd/-/issues/5810).

```bash
# 7.1.x and 7.2.x
patch -p1 < patches/imac5k-lean-core-7.2.x.patch
patch -p1 < patches/imac5k-stitch-layer-7.x.patch
patch -p1 < patches/imac5k-stitch-hide-slave.patch
patch -p1 < patches/amdgpu-hpd-skip-during-reset.patch
patch -p1 < patches/amdgpu-vce-suspend-in-reset.patch
patch -p1 < patches/amdgpu-vce3-ring-align-mask.patch

# 7.3.x
patch -p1 < patches/imac5k-lean-core-7.3.x.patch
patch -p1 < patches/imac5k-stitch-layer-7.3.x.patch
patch -p1 < patches/imac5k-stitch-hide-slave-7.3.x.patch
patch -p1 < patches/amdgpu-hpd-skip-during-reset-7.3.x.patch
patch -p1 < patches/amdgpu-vce-suspend-in-reset.patch
patch -p1 < patches/amdgpu-vce3-ring-align-mask.patch   # skip if the kernel already has the fix
```

Audio is separate. Two patches go on top of jackdanyell's CS8409 driver, in
this order: **`cs8409-headset-capture.patch`** (automatic mic switching, Apple
EarPods buttons) and **`cs8409-jacktbl-7.3.patch`**, which follows 7.3's change
of the HDA jack table from an array to a linked list. The second is guarded by
`LINUX_VERSION_CODE`, so the same tree builds on 7.1, 7.2 and 7.3. The
patcher's `audio` module applies both and builds the result with DKMS.

## Trying a build without risking the working one

```bash
sudo scripts/imac-test-entry stage <known-good-amdgpu.ko.zst>   # current UKI becomes "/Test - 5K boot fixes"
sudo scripts/imac-test-entry promote                            # the test build becomes the default
sudo scripts/imac-test-entry drop                               # remove the test entry
sudo scripts/imac-alt-entry add <name> path/to/amdgpu.ko        # a named entry with its own UKI
sudo scripts/imac-alt-entry list
```

Install the new module, then `stage` it: the image you just built becomes the
test entry and the known-good module goes back into the default, so the default
never runs anything untested. `imac-alt-entry` instead builds a separate UKI
from a private copy of the module tree, for entries that need their own
command line (an extra kernel parameter, say). Both refuse a module whose
vermagic does not match the running kernel.

## The rules

- **Version gate.** The 7.1/7.2 set is verified against both series (the same
  diff applies to each). The 7.3 set applies without fuzz to `linux-omarchy`
  7.3.6-17, builds against its headers, and has been booted on the iMac18,3
  (5120×2880, both tiles up, no errors). The script refuses any other series:
  the amdgpu display code changes between versions, and a mis-applied patch
  means a broken GPU module. Each new series needs a port by hand first;
  re-running the script is not enough.

- **Try a new build safely.** A new amdgpu build never has to replace the
  working one to be tested: boot it from its own `imac-alt-entry`, or try it
  first on a spare bootable install. A bad module means software rendering
  until `--restore`. That is recoverable, but not something to discover on
  your only machine.

- **The vermagic must match.** The script checks that the built kernelrelease
  equals the kernel it is building for (the running one, or the `--kernel`
  target) and refuses otherwise. If it refuses, it is working as designed.

- **Temporary by design.** The goal is upstream, tracked in drm/amd#4455. Once
  that is merged, stock kernels do all of this and these patches go away.

## Known-good configurations

- **Kernel 7.2.3** with the 7.1/7.2 set, `amdgpu.tiled_stitch=1`, Omarchy with
  Hyprland: 5120×2880 as one display, both tiles at HBR2 ×4, 10 bpc,
  genlocked, seamless under motion, no GPU faults.
- **`linux-omarchy` 7.3.6-17** with the 7.3 set, `amdgpu.tiled_stitch=1`,
  Omarchy 4.6.1: 5120×2880 at 59.98 Hz as one display, both tiles at HBR2 ×4,
  10-bit, no flip or link errors, no seam shear or flicker.
- A hardware limit unrelated to this patch: YouTube 4K is decoded on the CPU,
  because Polaris has no VP9 or AV1 decoder.
