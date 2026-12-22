# omarchy-dkms-audio-guard

An [Omarchy](https://omarchy.org/) shell service that watches the
dkms-built [`snd_hda_macbookpro`](https://github.com/davidjo/snd_hda_macbookpro)
speaker driver for Intel Macs with a Cirrus Logic CS8409 codec (built on
an iMac19,1, also covers the iMac18,3). The stock `snd_hda_codec_cs8409` driver finds no speakers on
these machines (`speaker_outs=0`), so the patched module has to be rebuilt
for every kernel update, and that rebuild can fail quietly:

- **headers missing** for the new kernel,
- the driver's `PRE_BUILD` step **can't download** the matching kernel
  sources from cdn.kernel.org (offline during the update),
- the patches **no longer apply** to a new kernel version.

The update itself still succeeds, and you only notice after the reboot,
when the speakers are silent again.

No bar icon, no UI. Every 10 minutes it checks every installed kernel,
including a freshly updated one you haven't booted yet. That way the
warning comes **before** the reboot. It sends one desktop notification per
boot if it finds a problem, pointing you at the bundled fix script. It
never runs the fix itself.

## What it detects

| Exit | Meaning |
|---|---|
| `0` | Build present for every installed kernel and loaded in the running one, or no codec here needs the driver |
| `1` | An installed kernel lacks the build (running or pending), or the stock codec module is loaded instead of the dkms one |
| `2` | The build was reinstalled during this boot; reboot to load it |
| `3` | This Mac's codec needs the driver, but it isn't registered with dkms (fresh install) |

## Supported iMacs

| | iMac18,3 (27", 2017) | iMac19,1 (27", 2019) |
|---|---|---|
| Codec subsystem ID | `0x106b1000` | `0x106b1000` |
| Driver | `snd_hda_macbookpro` | `snd_hda_macbookpro` |

Both use the same codec ID and the same driver code, so there is no
separate 2017 version of this plugin. On the iMac18,3 the check itself has
been run; the driver hasn't been installed there yet.

## Installing the driver

The plugin watches the driver but doesn't install it. As of 2026-12-22 the
driver's master branch (`1931615`) does **not** compile on recent kernels,
including `7.3.10-4-omarchy`: the kernel turned `codec->jacktbl` into a
linked list. This affects the 2017 and 2019 iMac alike. Until a fix is
merged, apply these open pull requests first:

- [#242](https://github.com/davidjo/snd_hda_macbookpro/pull/242) fixes the
  build. Testers there report working speakers on an iMac18,2 and, with an
  equivalent patch, an iMac19,1.
- [#261](https://github.com/davidjo/snd_hda_macbookpro/pull/261) makes a
  failed kernel source download stop the build.

```
sudo pacman -S --needed dkms wget patch linux-omarchy-headers
git clone https://github.com/davidjo/snd_hda_macbookpro.git ~/.local/src/snd_hda_macbookpro
cd ~/.local/src/snd_hda_macbookpro
git checkout 1931615
curl -fL https://github.com/davidjo/snd_hda_macbookpro/pull/242.diff | git apply
curl -fL https://github.com/davidjo/snd_hda_macbookpro/pull/261.diff | git apply
sudo ./install.cirrus.driver.sh -i
```

Pull requests can change, so read both diffs before applying them. Keep the
directory: dkms links to it for every later rebuild. Then reboot.

## The fix

```
sudo ~/.config/omarchy/plugins/dkms-audio-guard/bin/omarchy-dkms-audio-guard
```

Runs `dkms install snd_hda_macbookpro/<version> -k <kernel>` for every
installed kernel that lacks the build and tells you which headers package
to install if they're missing. `--force` reinstalls for every installed
kernel. It never unloads a live audio module; reboot afterward if the
running kernel was rebuilt.

Note: the driver's build downloads ~150 MB of kernel sources from
cdn.kernel.org.

Read-only check, no root needed:

```
~/.config/omarchy/plugins/dkms-audio-guard/bin/omarchy-dkms-audio-guard --check
```

## Install

```
omarchy plugin add https://github.com/Thomster/omarchy-dkms-audio-guard.git --enable
```

## Requirements

- `dkms` and `snd_hda_macbookpro` registered with it
- `wget`, which the driver's build uses to download the kernel sources
- the headers package for each installed kernel (e.g. `linux-omarchy-headers`)

To watch a different dkms codec driver, set `DKMS_AUDIO_NAME` (dkms package)
and `DKMS_AUDIO_KMOD` (module name as in `/sys/module`) when calling the
script.

## Related

Modeled on [omarchy-nvidia-dkms-guard](https://github.com/Thomster/omarchy-nvidia-dkms-guard),
which does the same for the NVIDIA DKMS driver.
[omarchy-amdgpu-guard](https://github.com/Thomster/omarchy-amdgpu-guard) uses the same
pattern to watch the AMD graphics stack.

## Changelog

Current version: **1.1.0**. See [CHANGELOG.md](CHANGELOG.md).

## How this came to be

This is a personal customization for my own Omarchy setup, built with the
help of [Claude Code](https://claude.com/claude-code) (Anthropic's AI coding
agent). I'm not a professional plugin developer — please read through the
source before installing, and open an issue if something looks off.

## License

MIT
