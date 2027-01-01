# Termux / Android ARM64

This port targets 64-bit Termux on Android, including Android 8 / API 26.

## Native build

The release workflow now has an `android-arm64` target. It uses the Android NDK
and links against API 26, so the resulting executable uses Android's Bionic
libc rather than glibc. The package name is:

```text
ocd-<tag>-android-arm64.tar.gz
```

A direct build on the phone is not reliable yet. The local Rust toolchain and
Clang are usable, and compiling a Ring C translation unit directly succeeds,
but Ring's Cargo build script is terminated with SIGSYS under the Android app's
seccomp filter. The cross-build in GitHub Actions is the current build route.
The GitHub Actions cross-build has now succeeded. The test executable was downloaded
and run on the Android 8 / ARM64 phone.

## Bun plugin runtime on Android 8

OCD's plugin host uses Bun. The installed Termux Bun executable on this Android
8 device currently aborts at startup because it references a Bionic symbol
(`getrandom`) that the device does not provide. Do not assume that finding
`bun` on PATH means it is runnable.

The workaround is to run the Linux ARM64 Bun release inside the Reroot Debian
guest. The `scripts/termux-bun-reroot` wrapper does that while binding the
Termux home directory at the same absolute path inside the guest, preserving
plugin paths and the working directory.

A checksum-verified Bun 1.4.4 Linux ARM64 executable is installed at
`~/.local/share/ocd/bun/bun`. To use it, configure OCD:

```sh
export OCD_BUN_PATH="$HOME/projects/pebleboard/ocd/scripts/termux-bun-reroot"
```

The wrapper can use a different executable by setting
`OCD_TERMUX_BUN_LINUX_PATH`.

The wrapper requires `proqkit` and an installed Debian guest named `debian`.
It forwards the plugin process environment, while replacing Android loader
variables and the guest's `PATH` / `TMPDIR`.

## Current status

- [x] Android ARM64 release platform identifier.
- [x] Release workflow configured for NDK API 26.
- [x] Android Bun lookup avoids selecting a broken host binary.
- [x] Reroot Bun wrapper smoke-tested with Bun 1.4.4 (version and JS execution).
- [x] GitHub Actions Android ARM64 build and ELF interpreter verification.
- [x] Downloaded test binary; `ocd --version`, `--help`, MCP and plugin CLI smoke tests pass on Android 8.
- [x] HTTP server starts, applies database migrations, and responds on localhost.
- [x] Reroot Bun wrapper starts Bun 1.4.4 on the phone.
- [ ] Plugin host end-to-end test with a real plugin through the Reroot wrapper.
- [ ] Service, PTY, filesystem and upgrade integration tests on Android.
