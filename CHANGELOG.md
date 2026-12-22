# Changelog

All notable changes to omarchy-dkms-audio-guard. Versions follow [Semantic Versioning](https://semver.org/).
Versions before the release of 2026-09-30 were assigned retroactively from the commit history.

## 1.1.0 – 2026-12-22

### Added

- iMac18,3 (27", 2017) covered. It has the same codec subsystem ID as the iMac19,1 (`0x106b1000`), so no separate version is needed.
- Exit 3 and a notification when a Mac's CS8409 codec needs the driver but it isn't registered with dkms. The check used to report "Nothing to check" there.
- The fix stops with a clear message if `wget` is missing.
- README: installing the driver, including the patches it needs on recent kernels.

## 1.0.1 – 2026-09-30

### Changed

- Author set to "Claude Code / Thomas Alt" (was "Omarchy"); display name "DKMS Audio Guard"; README: Changelog section; this CHANGELOG.

## 1.0.0 – 2026-09-30

### Added

- Initial release: checks every installed kernel for the snd_hda_macbookpro DKMS build and that the loaded module is that build; notifies once per boot; bundled fix runs `dkms install` for kernels missing it.
