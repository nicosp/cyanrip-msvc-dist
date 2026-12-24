# Static cyanrip builds for Linux, macOS and Windows (MSVC and MinGW)

> **This is an experiment.** Besides publishing the binaries, its goal is
> to get every fix it needs into the upstream projects: cyanrip, libcdio,
> libcdio-paranoia and libmusicbrainz. Once they are all upstreamed, this
> repository will be archived or deleted. Build from the upstream projects
> then.

This repository builds static [cyanrip](https://github.com/cyanreg/cyanrip)
binaries for Linux (x86-64, musl), macOS (arm64) and Windows (x86-64, with
both MSVC and MinGW UCRT64). They're built from branches of cyanrip and
the libraries it needs, which carry the fixes not yet upstream
(libmusicbrainz's and cyanrip's, from forks; libcdio and libcdio-paranoia
are upstream's own). Among
them is complete pregap detection
([cyanrip#153](https://github.com/cyanreg/cyanrip/pull/153)), which
upstream's builds don't have yet. Each library is a submodule:

| Submodule | Branch | What it adds to upstream |
|---|---|---|
| `libcdio-C` | `main` | Nothing: upstream's `main` as it is, now that the export macros are merged |
| `libcdio-paranoia` | `master` | Nothing: upstream's `master` as it is, now that the Meson build is merged |
| `libmusicbrainz` | `msvc-fixes` | libcurl instead of neon (`curl-port`); MSVC fixes and export macros; static builds that link curl and libxml2 with their dependencies; DLLs installed in `bin` |
| `cyanrip` | `msvc` | Complete pregap detection; MSVC build, with Windows threads in place of pthreads4w; disc images ripped without paranoia; backslashes in paths; unreadable cover art not embedded; every track's ISRC; offset search and FIFO fixes; overreading without paranoia, and not into an Enhanced CD's first lead-out ([cyanrip#169](https://github.com/cyanreg/cyanrip/pull/169), by jonydevcode); `+npN` after the version |

## Testing

- **CI:** every build runs cyanrip's test suite, including rips of disc
  images. The release builds are static; the CI workflow also makes
  dynamic MSVC and MinGW builds, so that neither toolchain regresses.
- **Real discs:** before a release, the Linux build rips a CD in a real
  drive, and the Windows builds rip the same CD under Wine. The rips are
  compared sample for sample, and checked against AccurateRip.
- The macOS build is only built and tested in CI, not run on a real drive.

## Upstream status

As of 24 December 2026.

### Not yet proposed

Only in the branches here, so far:

- libmusicbrainz:
  - the MSVC fixes and export macros;
  - static linking of curl and libxml2 with their own dependencies.
- cyanrip:
  - the MSVC build, including its Windows threads in place of pthreads4w;
  - splitting paths at backslashes on Windows.

### Pending

Proposed upstream, waiting for review or a merge:

| Project | Change |
|---|---|
| libcdio | [libcdio-C#179](https://github.com/libcdio/libcdio-C/pull/179): checks of a CUE sheet's INDEX lines, and sheets that begin with a UTF-8 byte order mark, the fourth of six parts of [libcdio-C#150](https://github.com/libcdio/libcdio-C/pull/150), which has the whole change; still to come from it: sessions from `REM SESSION`, and EAC's Enhanced CD sheets |
| libcdio | [libcdio-C#176](https://github.com/libcdio/libcdio-C/pull/176): `mmc_read_data_sectors()` heeds the block size it is given |
| libcdio-paranoia | [libcdio-paranoia#77](https://github.com/libcdio/libcdio-paranoia/pull/77): report the re-reads that the drive's cache answered (a draft: rocky's two drives showed no cache hits, but neither has the problem, so it waits for testers whose drives do) |
| libmusicbrainz | [libmusicbrainz#22](https://github.com/metabrainz/libmusicbrainz/pull/22): replace libneon with libcurl, reuse connections, and set curl up on first use (the `msvc-fixes` branch is based on it) |
| cyanrip | [cyanrip#153](https://github.com/cyanreg/cyanrip/pull/153): complete pregap detection (the `msvc` branch is based on it) |
| cyanrip | [cyanrip#170](https://github.com/cyanreg/cyanrip/pull/170): rip disc images without paranoia by default |
| cyanrip | [cyanrip#171](https://github.com/cyanreg/cyanrip/pull/171): MinGW static build fixes: UCRT64, LAME 4.1 from MSYS2 and for the static build, curl with Schannel (cyanrip's own MinGW CI fails without them) |
| cyanrip | [cyanrip#172](https://github.com/cyanreg/cyanrip/pull/172): check the GitHub Actions for updates with Dependabot |
| cyanrip | [cyanrip#173](https://github.com/cyanreg/cyanrip/pull/173): don't embed cover art FFmpeg can't read |
| cyanrip | [cyanrip#174](https://github.com/cyanreg/cyanrip/pull/174): run the image tests in Python's UTF-8 mode |
| cyanrip | [cyanrip#175](https://github.com/cyanreg/cyanrip/pull/175): FIFO waits re-check their condition after waking |
| cyanrip | [cyanrip#176](https://github.com/cyanreg/cyanrip/pull/176): keep the drive offset search within its buffer and radius |
| cyanrip | [cyanrip#177](https://github.com/cyanreg/cyanrip/pull/177): read the ISRC of every track |
| cyanrip | [cyanrip#180](https://github.com/cyanreg/cyanrip/pull/180): overread the lead-in and lead-out without paranoia, which hangs with `-O` and an offset ([#179](https://github.com/cyanreg/cyanrip/issues/179)); in the `msvc` branch with cyanrip#169, its frames past an Enhanced CD's audio read the same way |

### Merged

In upstream now, so the branches no longer carry them as their own commits:

| Project | Change |
|---|---|
| libcdio | [libcdio-C#129](https://github.com/libcdio/libcdio-C/pull/129): keep Linux TOC reads within the track arrays |
| libcdio | [libcdio-C#132](https://github.com/libcdio/libcdio-C/pull/132): read a CD-Extra's TOC on Windows, and fail MMC commands the drive rejects |
| libcdio | [libcdio-C#131](https://github.com/libcdio/libcdio-C/pull/131): read the CD-TEXT that `cdrdao read-toc` writes |
| libcdio | [libcdio-C#133](https://github.com/libcdio/libcdio-C/pull/133): ask the drive for the last session, MCN and ISRCs, for Wine, which lacks or half-implements the ioctls |
| libcdio | [libcdio-C#128](https://github.com/libcdio/libcdio-C/pull/128): define `iso9660_find_fs_lsn` on every platform, and deprecate it |
| libcdio | [libcdio-C#130](https://github.com/libcdio/libcdio-C/pull/130): find a CUE sheet's files next to it on Windows |
| libcdio | [libcdio-C#135](https://github.com/libcdio/libcdio-C/pull/135): drop the redundant declarations, and warn about new ones (`-Wredundant-decls`) |
| libcdio | [libcdio-C#137](https://github.com/libcdio/libcdio-C/pull/137): a private struct per image driver |
| libcdio | [libcdio-C#139](https://github.com/libcdio/libcdio-C/pull/139): `fopen_utf8` renamed `cdio_fopen_utf8` and declared privately, so that a static libcdio links with libFLAC on Windows |
| libcdio | [libcdio-C#140](https://github.com/libcdio/libcdio-C/pull/140): check the GitHub Actions for updates with Dependabot, monthly |
| libcdio | [libcdio-C#141](https://github.com/libcdio/libcdio-C/pull/141): the types MSVC flags as mismatched in the drivers and MMC, and `flag_t` deprecated for `cdio_track_flag` |
| libcdio | [libcdio-C#142](https://github.com/libcdio/libcdio-C/pull/142): `iso9660_get_mode2form2_size()`, the size of a Mode 2 Form 2 file such as a Video CD's MPEG streams |
| libcdio | [libcdio-C#138](https://github.com/libcdio/libcdio-C/pull/138): a Meson build alongside autotools, as agreed in [#127](https://github.com/libcdio/libcdio-C/issues/127) |
| libcdio | [libcdio-C#146](https://github.com/libcdio/libcdio-C/pull/146): build and run `testisom2f2` with Meson too (#142 added it to autotools while #138 was open) |
| libcdio | [libcdio-C#151](https://github.com/libcdio/libcdio-C/pull/151): two warnings that fail a build with `-Werror`; the unused `get_mcn_linux()` is built only with `USE_LINUX_MCN` |
| libcdio | [libcdio-C#147](https://github.com/libcdio/libcdio-C/pull/147): mark the exported symbols in the headers (`CDIO_PUBLIC` and friends) instead of `.sym` files, so MSVC can build DLLs and static Windows builds don't re-export libcdio |
| libcdio | [libcdio-C#154](https://github.com/libcdio/libcdio-C/pull/154): free what `cdtext-raw` and the tools' `--version` leak |
| libcdio | [libcdio-C#149](https://github.com/libcdio/libcdio-C/pull/149): a multi-extent file's follow-up extents no longer copy their names into the first one's buffer, and an empty follow-up extent is refused |
| libcdio | [libcdio-C#163](https://github.com/libcdio/libcdio-C/pull/163): `cd_types.h`, `cdinfo-linux.c` and `libcdio.spec.in` in UTF-8, not Latin-1, which fixes MSVC's C4828 warning |
| libcdio | [libcdio-C#161](https://github.com/libcdio/libcdio-C/pull/161): with `default_library=both`, `dependency(..., static: true)` gives the static libraries (with `CDIO_STATIC` on Windows) and `static: false` the shared ones, as PCRE2's Meson build does, and the Meson build documented in `README-libcdio.md` |
| libcdio | [libcdio-C#164](https://github.com/libcdio/libcdio-C/pull/164): split paths with `strtok_r()` (`strtok_s()` with MSVC), so that threads can look up files in ISO 9660 and UDF images at once ([#162](https://github.com/libcdio/libcdio-C/issues/162)) |
| libcdio | [libcdio-C#165](https://github.com/libcdio/libcdio-C/pull/165): the Windows driver casts its device handle to `int` through `intptr_t`, for MSVC's C4311 warning |
| libcdio | [libcdio-C#166](https://github.com/libcdio/libcdio-C/pull/166): the macOS driver's compiler warnings fixed; its MMC commands return `DRIVER_OP_*` codes, and the sense data a failed one copies is marked valid |
| libcdio | [libcdio-C#171](https://github.com/libcdio/libcdio-C/pull/171): a MinGW build without iconv converts with the Win32 functions, as Visual Studio's does |
| libcdio | [libcdio-C#172](https://github.com/libcdio/libcdio-C/pull/172): BIN/CUE images with several FILEs, the first part of [libcdio-C#150](https://github.com/libcdio/libcdio-C/pull/150) |
| libcdio | [libcdio-C#173](https://github.com/libcdio/libcdio-C/pull/173): BIN/CUE images with WAVE and MOTOROLA files, the second part |
| libcdio | [libcdio-C#174](https://github.com/libcdio/libcdio-C/pull/174): `mmc_start_stop_unit()` heeds the timeout it is given |
| libcdio | [libcdio-C#175](https://github.com/libcdio/libcdio-C/pull/175): opening an ISO 9660 image fuzzily finds its Joliet names and frame size |
| libcdio | [libcdio-C#177](https://github.com/libcdio/libcdio-C/pull/177): a CUE sheet's PREGAP and POSTGAP read as silence, the third part of #150 |
| libcdio | [libcdio-C#178](https://github.com/libcdio/libcdio-C/pull/178): a drive's Mode 1 reads that work return 0 |
| libcdio-paranoia | [libcdio-paranoia#64](https://github.com/libcdio/libcdio-paranoia/pull/64): declare `getopt` with its prototype, for C23 compilers |
| libcdio-paranoia | [libcdio-paranoia#65](https://github.com/libcdio/libcdio-paranoia/pull/65): `jitter_read` doesn't use bytes the read didn't fill |
| libcdio-paranoia | [libcdio-paranoia#66](https://github.com/libcdio/libcdio-paranoia/pull/66): build with MSVC |
| libcdio-paranoia | [libcdio-paranoia#67](https://github.com/libcdio/libcdio-paranoia/pull/67): distribute the test data that `toc` and `check_paranoia.sh` use |
| libcdio-paranoia | [libcdio-paranoia#68](https://github.com/libcdio/libcdio-paranoia/pull/68): LF line endings on Windows, and `pod2c.pl` stripping CRLF |
| libcdio-paranoia | [libcdio-paranoia#72](https://github.com/libcdio/libcdio-paranoia/pull/72): drop the redundant declarations, and warn about new ones (`-Wredundant-decls`) |
| libcdio-paranoia | [libcdio-paranoia#74](https://github.com/libcdio/libcdio-paranoia/pull/74): two undersized buffers in paranoia (`verify_skip_case`'s root, the sort index) |
| libcdio-paranoia | [libcdio-paranoia#75](https://github.com/libcdio/libcdio-paranoia/pull/75): cd-paranoia's output buffer overflow, `-M` truncating files, and batch names |
| libcdio-paranoia | [libcdio-paranoia#76](https://github.com/libcdio/libcdio-paranoia/pull/76): fail to open a drive with no disc, as cdparanoia does (cd-paranoia no longer loops) |
| libcdio-paranoia | [libcdio-paranoia#79](https://github.com/libcdio/libcdio-paranoia/pull/79): check the GitHub Actions for updates with Dependabot, monthly |
| libcdio-paranoia | [libcdio-paranoia#82](https://github.com/libcdio/libcdio-paranoia/pull/82): a Meson build alongside autotools, with static linking under `prefer_static`, the exported symbols marked in the headers instead of `.sym` lists, and static and shared dependencies as in libcdio-C#161 |

## Getting the sources

```sh
git clone --recurse-submodules <this repository>
```

or, in an existing clone, `git submodule update --init`.

The submodules are pinned to commits known to build. To move them to the
tip of their branches:

```sh
git submodule update --remote
git commit -am "Update the submodules"
```

## Building with MSVC

From a Visual Studio developer PowerShell, with
[vcpkg](https://vcpkg.io) cloned and bootstrapped somewhere and `VCPKG_ROOT`
pointing at it. The vcpkg that comes with Visual Studio only works with
manifests, so it won't do.

```powershell
pip install meson ninja pkgconf
scripts\build-msvc.ps1
```

FFmpeg (with zlib, for PNG cover art), curl, libxml2, libqrencode (QR
codes for MusicBrainz submissions) and chromaprint (AcoustID fingerprints)
come from vcpkg. The first build of FFmpeg takes a while. The script builds the
libraries in `_build\msvc`, installs them in `_install\msvc`, builds
cyanrip against them and runs its tests. Options:

- `-BuildType debugoptimized` keeps debug information;
- `-SkipVcpkg` skips installing the vcpkg packages;
- `-SkipTests` skips the tests;
- `-Prefix` and `-BuildDir` choose other directories.

To run `cyanrip.exe` from `_install\msvc\bin`, put vcpkg's
`installed\x64-windows\bin` on `PATH`, which has the FFmpeg, curl and
libxml2 DLLs.

## Building with MinGW

From an MSYS2 UCRT64, MINGW64 or CLANG64 shell:

```sh
scripts/build-mingw.sh
```

It installs the packages it needs with pacman (skip that with
`INSTALL_DEPS=0`), then builds everything in `_build/<msystem>` and
installs it in `_install/<msystem>`. `BUILDTYPE`, `PREFIX`, `BUILD_DIR` and
`SKIP_TESTS=1` change the defaults.

## Static release binaries

`scripts/build-static.sh` builds one static `cyanrip` binary into `dist/`:

- **Linux:** run it on a musl system such as Alpine, for a fully static binary.
- **macOS:** only system libraries stay dynamic.
- **Windows:** run it from an MSYS2 UCRT64 or MINGW64 shell, for a fully static `.exe`.

It builds every library from source: the ones in the submodules, plus
curl, LAME, Ogg, Vorbis, Opus, FFmpeg, libqrencode and chromaprint. It uses
the versions and FFmpeg features of cyanrip's own release builds, then runs
cyanrip's tests.

`scripts\build-msvc.ps1 -Static` does the same with MSVC: vcpkg's
`x64-windows-static` triplet and the static CRT, giving
`dist\cyanrip-windows-x86_64-msvc.exe`, which needs no DLLs. It builds
FFmpeg from source with MSVC, with the same features as the other builds
(`scripts/ffmpeg-features.sh`), from MSYS2's bash; MSYS2 needs `make`,
`nasm` and `diffutils`.

`.github/workflows/release.yml` builds all four:

- `cyanrip-linux-x86_64`
- `cyanrip-darwin-aarch64`
- `cyanrip-windows-x86_64-ucrt64.exe`
- `cyanrip-windows-x86_64-msvc.exe`

It uploads them as artifacts and attaches them to the GitHub release
when one is published. Run it by hand to get the artifacts without a
release.

The macOS binary is signed ad hoc only, not with an Apple Developer ID.
When it's downloaded with a browser, macOS quarantines it, and Gatekeeper
then refuses to open it. To run it, mark it executable and remove the
quarantine attribute:

```sh
chmod +x cyanrip-darwin-aarch64
xattr -d com.apple.quarantine cyanrip-darwin-aarch64
```

## CI

`.github/workflows/build.yml` runs both scripts on GitHub's Windows
runners:

- MSVC;
- MinGW, under UCRT64 and MINGW64.

The vcpkg binary cache is kept between runs. Run the workflow by hand
with **latest** checked to build the tip of every branch instead of the
pinned commits.
