# Omarchy on iMac 5K

![Omarchy on iMac 5K: native 5120×2880, speakers and mic, P3 colour, Intel Quick Sync, full-range brightness](.github/social-preview.png)

Patches and configuration that let [Omarchy](https://omarchy.org) use all of the 2017 27-inch iMac (iMac18,3): the 5120×2880 panel as one display, the speakers and microphones, Display P3 colour, the Intel GPU that Apple firmware hides from everything but macOS, and the backlight over its full range.

One script, `imac-patcher`, applies everything. Each fix is a module you can apply or remove on its own. The patcher shows what is applied, asks before it changes anything, and backs up whatever it replaces.

> [!NOTE]
> This is a fork of [ahmadtv/omarchy-imac18-3](https://github.com/ahmadtv/omarchy-imac18-3), where nearly all of this work was done. The fork ports the 5K patches to Linux 7.3, the kernel current Omarchy ships, and is tested on Omarchy 4.6.1 with `linux-omarchy` 7.3.6.

## Install

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Koncobar/omarchy-imac18-3/main/install)
```

This clones the repository to `~/.local/share/omarchy-imac18-3` and opens the patcher's menu. Nothing changes until you choose something there. Run it as your normal user: the patcher calls `sudo` for the steps that need root, and only when it has a terminal to ask for the password in.

By hand:

```bash
git clone https://github.com/Koncobar/omarchy-imac18-3
cd omarchy-imac18-3
./scripts/imac-patcher                     # interactive menu
./scripts/imac-patcher --status            # what is applied
./scripts/imac-patcher --apply 5k audio    # apply modules by id ("safe" applies every safe one)
./scripts/imac-patcher --remove 5k         # undo a module
```

<img src="docs/patcher-menu.png" width="720" alt="imac-patcher's menu on an iMac18,3 running linux-omarchy 7.3.6">

## Hardware support

| Hardware | With the patcher | Module |
|---|---|---|
| Built-in display | Native 5120×2880 at 60 Hz, 10-bit, as a single display. The panel is two 2560×2880 tiles, and stock Linux never wakes the second one. The patch wakes it, presents both tiles to the compositor as one output, and genlocks them so they scan out in step with no seam under motion. | `5k` |
| Colour | Hyprland treats the panel as Display P3 instead of sRGB, which oversaturates everything. | `color` |
| Speakers, internal mic, headset jack | The in-kernel CS8409 driver finds no speakers on this board. Installs jackdanyell's DKMS driver with this repo's patch on top: internal and headset microphones, and switching between speakers and headset on plug and unplug. | `audio` |
| Apple EarPods remote | Tap the centre button for play/pause. Hold volume up or down and the volume keeps changing. Hold the centre button for `KEY_VOICECOMMAND`, free to bind to dictation or anything else. | `audio` |
| Intel HD 630 | Apple firmware hides the iGPU unless macOS is booting. The kernel's EFI stub already tells the firmware it is macOS on some MacBook Pros; this adds the iMac18,3 to that list. Apps that open the first render node (ffmpeg, GStreamer, Strata) then encode and decode on Quick Sync: H.264 about 3.7× faster than on the Radeon, plus 10-bit HEVC encode and VP9 decode. The Radeon keeps the display and all 3D. | `macos` |
| Backlight | Brightness control works over the panel's full 500-nit range. The firmware's ACPI table stops at 80%, the same gap Boot Camp users see; the module rebuilds it to reach 100%. The panel also powers on at the saved brightness, as on macOS. | `macos` |
| Ambient light sensor | Optional: wluma follows the room's light and learns from your manual adjustments. Needs `macos`. | `autobright` |
| Radeon video encoder | Carries AMD's fix for the VCE encoder hang Polaris cards have had since 7.1.6 on kernels that lack it, and two fixes that let a GPU reset recover. After a hang you are back at the login screen in about five seconds instead of at a frozen machine. | `5k`, `gpureset` |
| Screen recording | Omarchy's recorder runs at 1080p, the size the Radeon encodes at a full 60 fps with the webcam and audio on (4K manages about 29 fps). The webcam overlay asks for MJPEG and runs at 30 fps instead of 10. | `record` |

Wi-Fi, Bluetooth, Ethernet, the webcam, keyboard and trackpad, USB and Thunderbolt 3 work without patches. Omarchy applies the Broadcom Wi-Fi fix for Macs itself. Thunderbolt was tested with an OWC Thunderbolt 3 10GbE adapter; as on any Linux system, each device needs a one-time `boltctl enroll`.

### Other modules

| Module | What it does |
|---|---|
| `vram` | The Radeon exposes only 256 MiB of its memory to the CPU. ggml-based Vulkan tools (most local speech and LLM apps) can fill that window, and the machine then freezes at the Omarchy logo on reboot. Tells ggml to stay out of it. |
| `suspend` | Masks sleep and hibernate, which hard-hang this machine. |
| `boot` | Repairs two boot-menu faults: stray `limine.conf` copies that override the real one, so new snapshots never appear, and a UKI copied over the EFI fallback, so that boot path shows no menu. Installs a hook that keeps both fixed. |

`5k`, `macos` and `boot` change the GPU driver or the boot configuration. The menu flags them, prints recovery steps before it starts, and leaves them out of "Apply all safe patches".

## Known issues

- **SD card reader.** The card is detected, then every data read times out. Not fixed; the investigation so far is in [TODO.md](TODO.md#sd-card-reader).
- **Suspend and hibernate** hard-hang the machine, and only a power cycle recovers. The `suspend` module masks both.
- **EarPods mic.** After the audio chip has been idle for a while, the first ~0.3 s of a headset-mic recording contains a loud burst as the chip powers up. Nothing is played into the earpieces.
- **Audio on Linux 7.3.** Linux 7.3 turned the HDA jack table from an array into a linked list, and the pinned CS8409 driver does not build against it yet. On 7.3, `--apply audio` fails, and so does the DKMS rebuild when a working 7.2 install updates its kernel. The fix is a small change to the driver's `patch_cirrus/cirrus_apple.h`; it runs on the test machine but is not in the patcher yet.
- **5K on Linux 7.3.** The firmware handoff at reboot and shutdown has not been checked on 7.3 yet. Two parts of taprobane99's 7.3 patch are also left out; see [TODO.md](TODO.md#5k-on-kernel-73).

## Kernel updates

The 5K patch lives in the `amdgpu` module, which a kernel update replaces with the stock one. Build it for the new kernel before you reboot:

1. Update Omarchy. If it offers to reboot, don't yet.
2. Run the install command again. It updates the patcher, which sees the newly installed kernel and lists what is not built for it yet, usually just `5k`. Apply that.
3. Reboot.

The audio driver (DKMS) and macOS mode follow a new kernel on their own, and the patcher only checks them; the exception is the move to 7.3 described under [Known issues](#known-issues). If you reboot too early, you get one boot without 5K: run the patcher then.

The 5K module is built from the exact source of the installed kernel. For `linux-omarchy` that is the kernel.org release plus the omarchy-pkgs patch set at the commit that built the package, and the build refuses to install if its headers differ from the kernel's. A module built from plain kernel.org source loads, because the version string matches, and then hangs the boot on a black screen. The first build needs about 8 GB of disk and takes 20 to 40 minutes; later builds reuse the source tree.

Supported kernel series are 7.1, 7.2 and 7.3. A new series needs the patches ported by hand, so the patcher refuses it. If an update brings one, choose the pre-update entry under **Snapshots** in the boot menu.

If a new kernel boots to a black screen anyway, try `intel_iommu=off`. `linux-omarchy` enables the Intel IOMMU by default, and that stops several Intel Macs from booting ([omacom/omarchy#12119](https://github.com/omacom/omarchy/issues/12119)). This iMac is not one of them: with a correctly built module it boots with the IOMMU on.

## Safety

Every module backs up what it replaces and can be removed. To try a new `amdgpu` build without replacing the working one, `scripts/imac-alt-entry` boots it from its own hash-pinned Limine entry and leaves the default entry alone. The details are in [patches/README.md](patches/README.md).

## Documentation

| File | Contents |
|---|---|
| [patches/README.md](patches/README.md) | How native 5K works (wake, stitch, genlock), the patch files and the rules for building them |
| [igpu/README.md](igpu/README.md) | The hidden Intel GPU, the brightness fixes and the macOS-mode boot |
| [TODO.md](TODO.md) | Open problems, root-cause notes and approaches that were rejected |
| [CHANGELOG.md](CHANGELOG.md) | What changed, and when |

## Other distributions

The patcher targets Omarchy (Arch Linux with Hyprland), although the audio and colour fixes carry over to most distributions. Mark Pronkin maintains [imac5k-universal-linux-patcher](https://github.com/MarkPronkin/imac5k-universal-linux-patcher), a fork with automatic dependency installation and preliminary Fedora support.

## Upstream

Everything here that belongs in the kernel, the audio driver or Omarchy, and where it stands. A patch leaves this repository once its fix lands upstream. Last checked 2026-12-14.

| Where | What | Status |
|---|---|---|
| [drm/amd#4455](https://gitlab.freedesktop.org/drm/amd/-/issues/4455) | Native 5K on iMacs (community thread): the genlock fix, the first verified iMac18,3, and a lean mainline candidate in which the kernel exposes two tiles and the compositor stitches them | Open. taprobane99's slim 7.3 patch adopted the original author's review in full; AMD's Venemo began reviewing it on 2026-09-23, and mforce2 rebased it onto `amd-staging-drm-next`. On an iMac18,3 (2026-10-01) both tiles come up with correct tile properties, but Hyprland shows them as two monitors, so the stitch layer stays |
| [drm/amd#5810](https://gitlab.freedesktop.org/drm/amd/-/issues/5810) | GPU reset after a VCE hang: two fixes (a reset deadlock in `dm_suspend`, VCE suspend during reset), patches inline | Open, filed by the original author; waiting for AMD |
| [drm/amd#5595](https://gitlab.freedesktop.org/drm/amd/-/issues/5595) | The VCE encoder hang itself (Polaris, since 7.1.6) | Closed. Fixed upstream in `2ee9836545e6` (7.3) and in 7.2.15 via stable; the build skips the backport on kernels that already have it |
| [drm/i915#17042](https://gitlab.freedesktop.org/drm/i915/kernel/-/issues/17042) | Running the hidden HD 630 headless: an i915 quirk for iMacs with no outputs, then `iMac18,3` in the kernel's `set_os` list | Closed 2026-09-30. Intel won't add a quirk: the missing VBT is a firmware bug, and Apple won't update this model's firmware. The fix is the one the patcher ships, `i915.disable_display=1` plus an external VBT with no child devices |
| linux-efi mailing list | Add `iMac18,3` to `apple_match_product_name()` in `x86-stub.c` (the patcher makes the same change at build time) | Not sent. Without an i915 quirk, a stock kernel with this line would expose the iGPU with no VBT, and i915 would invent an eDP panel on port A, which blanked the internal panel on an iMac20,1. It only makes sense together with the external VBT |
| [jackdanyell/imac18-3-cs8409-linux-audio#5](https://github.com/jackdanyell/imac18-3-cs8409-linux-audio/pull/5) | Headset mic, live jack switching, mic gains, EarPods remote buttons | Open PR. Hold-to-repeat volume and the centre long press added 2026-09-22 after review |
| [omacom/omarchy#7205](https://github.com/omacom/omarchy/pull/7205) | The audio panel lists each jack's ports as separate outputs, as macOS and GNOME do | Open PR by another contributor. [#10985](https://github.com/omacom/omarchy/pull/10985), the same feature from the original author, was closed as its duplicate |
| [omacom/omarchy#8792](https://github.com/omacom/omarchy/pull/8792) | The webcam overlay asks for MJPEG, so UVC cameras run at 30 fps instead of raw YUYV at 10 | Open PR by another contributor, with hardware numbers from an iMac18,3. The `record` module's mpv profile goes once it lands |
| [omacom/omarchy#11508](https://github.com/omacom/omarchy/issues/11508) | Stopping a screen recording twice posts two "saved" notifications and a broken thumbnail | Closed 2026-10-31, fixed in Omarchy's development branch |
| [omacom/omarchy#11509](https://github.com/omacom/omarchy/issues/11509) | Menu extensions: overriding an entry resets its icon and label | Closed as a duplicate. The fix is in open PRs [#10007](https://github.com/omacom/omarchy/pull/10007) and [#12255](https://github.com/omacom/omarchy/pull/12255); after that, the `record` module can stop copying whole menu rows |
| [omacom/omarchy#12689](https://github.com/omacom/omarchy/pull/12689) | Draft: Omarchy would install a CS8409 driver on 2017-2019 iMacs under the same DKMS name as this patcher's driver, which could replace it on a kernel update | Open draft. Commented 2026-10-01 asking it to skip the install when a `snd_hda_macbookpro` DKMS build already exists; the patcher catches it either way (`--apply audio` keeps its own driver) |
| [omacom/omarchy#12119](https://github.com/omacom/omarchy/issues/12119) | `linux-omarchy` enables the Intel IOMMU by default, which black-screens Intel Macs with AMD graphics | Open. An iMac18,3 report was added 2026-09-22, then corrected: with a correctly built module it boots with the IOMMU on |
| [omacom/omarchy#11464](https://github.com/omacom/omarchy/pull/11464) | Omarchy's Mac support page lists the 2017 iMac 5K, its known issues on stock Omarchy, and a link to the original project | Merged 2026-11-03 |
| [lgse/strata#127](https://github.com/lgse/strata/issues/127) | GPU hang while Strata generated a video preview | Closed; the cause was the VCE bug (drm/amd#5595) |

## Contributing

If you have an iMac18,3 and found a bug or improved something, [open an issue or a pull request](https://github.com/Koncobar/omarchy-imac18-3/issues).

## Credits

The original project, including the genlock fix, the first verified iMac18,3, the audio patch, the Intel GPU work and the patcher itself, is [ahmadtv/omarchy-imac18-3](https://github.com/ahmadtv/omarchy-imac18-3). Native 5K builds on community work in [drm/amd#4455](https://gitlab.freedesktop.org/drm/amd/-/issues/4455): mforce2 (tile wake), erik2 (stitch) and taprobane99 (the 7.2 port and the slim 7.3 patch), with guidance from AMD's Alex Deucher. The CS8409 driver is [jackdanyell](https://github.com/jackdanyell/imac18-3-cs8409-linux-audio)'s. @netzton contributed the cold-boot tile-wake retries.

MIT licensed; see [LICENSE](LICENSE).
