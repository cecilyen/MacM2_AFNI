# AFNI for Apple Silicon

Unofficial AFNI **26.3.16** binaries for Apple Silicon Macs running
**macOS 27.2 or later**. For an official build, see the
[AFNI macOS installation guide][afni-guide].

## Quick Install

### 1. Install the runtime libraries

With Apple Silicon [Homebrew](https://brew.sh/) at `/opt/homebrew`, run:

```zsh
brew install glib gsl libomp libxpm mesa-glu openmotif zlib-ng-compat
```

Homebrew pulls in the other linked libraries, including Mesa and
`jpeg-turbo`. Install [XQuartz](https://www.xquartz.org/) for the GUI and
Python 3 for AFNI's Python tools. R is needed only for R-based commands.
No compiler is needed to run the package.

### 2. Download and verify AFNI

From the [26.3.16 GitHub release][release], download both the
[AFNI archive (437 MiB)][archive] and its [SHA-256 checksum][checksum] to your
Downloads folder. In Terminal, run:

```zsh
cd "$HOME/Downloads"
pkg=macos_27_ARM.AFNI_26.3.16.arm64-clang.tgz
shasum -a 256 -c "$pkg.sha256"
```

Continue only if the checksum prints `OK`. Use the same Terminal window
for the next step.

### 3. Install or upgrade

**First install:** Extract into a new or empty `~/abin`.

```zsh
mkdir -p "$HOME/abin"
tar -xzf "$HOME/Downloads/$pkg" -C "$HOME/abin" --strip-components=1
```

**Upgrade:** For an existing directory dedicated to AFNI, use the
[updater][afni-updater] with a backup.

```zsh
"$HOME/abin/@update.afni.binaries" \
  -local_package "$HOME/Downloads/$pkg" \
  -bindir "$HOME/abin" -make_backup yes -no_recur
```

Check the version with `"$HOME/abin/afni" -ver`. To open the GUI, run
`"$HOME/abin/afni"` after installing XQuartz.

## Package and Build

The archive includes AFNI and SUMA, [dcm2niix v1.0.20261029][dcm2niix],
atlases, templates, refacer data, `libSUMA.a`, and other support files. It
omits the optional `R_io.so` and the vendored NiBabel test data. A test
upgrade from 26.2.01 preserved the backup, matched all 2,139 files, and
loaded all 49 registered GUI plugins.

[AFNI 26.3.16][afni-source] was built with Homebrew Clang and LLD 23.1.7,
using an M1 instruction baseline and M2 tuning:

```text
Compile: -O3 -arch arm64 -mcpu=apple-m1 -mtune=apple-m2 -flto=thin -pipe
Link:    -arch arm64 -mcpu=apple-m1 -mtune=apple-m2 -flto=thin -Wl,-dead_strip
         -fuse-ld=lld --ld-path=/opt/homebrew/opt/lld/bin/ld64.lld
```

OpenMP uses LLVM `libomp`, without GCC. The build uses Homebrew
`zlib-ng-compat` and `jpeg-turbo`, plus macOS Expat and `libiconv`.
`dcm2niix_afni` uses Apple's linker to retain its 16 MiB stack.
For the previous build, see the [26.2.01 release][previous-release] and
[installation notes][previous].

## License and Support

`3dsvm` and `plug_3dsvm.so` include
[SVM-Light](https://www.cs.cornell.edu/people/tj/svm_light/) by Thorsten
Joachims. See the archive's `licenses/` directory and
[the source and notices supplement][source-files] for the terms, source
revisions, and build files. Component licenses and data terms apply
individually.

Report packaging issues in [GitHub Issues][issues] and general AFNI questions
to the [AFNI forum](https://discuss.afni.nimh.nih.gov/).

[release]: https://github.com/cecilyen/MacM2_AFNI/releases/tag/v26.3.16-arm64-clang
[archive]: https://github.com/cecilyen/MacM2_AFNI/releases/download/v26.3.16-arm64-clang/macos_27_ARM.AFNI_26.3.16.arm64-clang.tgz
[checksum]: https://github.com/cecilyen/MacM2_AFNI/releases/download/v26.3.16-arm64-clang/macos_27_ARM.AFNI_26.3.16.arm64-clang.tgz.sha256
[source-files]: https://github.com/cecilyen/MacM2_AFNI/releases/download/v26.3.16-arm64-clang/afni-26.3.16-arm64-clang.build-files.tgz
[issues]: https://github.com/cecilyen/MacM2_AFNI/issues
[afni-guide]: https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/background_install/install_instructs/steps_macOS_12_Silicon.html
[afni-updater]: https://afni.nimh.nih.gov/pub/dist/doc/program_help/%40update.afni.binaries.html
[afni-source]: https://github.com/afni/afni/tree/7bc0cca870639e4de69e2f01004bcc271c5fc93f
[afni-license]: https://github.com/afni/afni/blob/7bc0cca870639e4de69e2f01004bcc271c5fc93f/LICENSE.txt
[dcm2niix]: https://github.com/rordenlab/dcm2niix/releases/tag/v1.0.20261029
[previous-release]: https://github.com/cecilyen/MacM2_AFNI/releases/tag/v26.2.01-arm64-clang.2
[previous]: https://github.com/cecilyen/MacM2_AFNI/blob/97896c3d0bf9a17f313471cf8fe23b8e581d23ed/README.md
