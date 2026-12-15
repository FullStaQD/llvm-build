# llvm-build

Prebuilt LLVM for [qcc](https://github.com/FullStaQD/qcc): LLVM and MLIR with qcc's patches, configured with qcc's CMake
presets. For qcc's CI, releases and devcontainer, so that they don't have to build LLVM themselves.

This repo only holds the workflow. A qcc commit defines what gets built, in its `third-party/llvm/`: the LLVM base
revision (`base.rev`), the patches and the CMake presets. See qcc's
[`third-party/llvm/README.md`](https://github.com/FullStaQD/qcc/blob/main/third-party/llvm/README.md) for these files
and for how qcc uses the archives.

## Running the workflow

You need write access to this repo. Either use "Run workflow" under "Build LLVM" in the Actions tab, or:

```shell
gh workflow run build.yml -R FullStaQD/llvm-build -f qcc-commit=<full SHA> -f publish=true
```

- `qcc-commit`: the full SHA of the qcc commit to build from. A PR's commit works too, so a PR that changes the LLVM
  inputs gets its LLVM before it merges.
- `publish`: off by default, so the archives stay workflow artifacts of the run. With `-f publish=true`, a successful
  run ends with a published release. Releases are public and permanent, so only publish what you mean to.

A run takes several hours. Its result for qcc is the pin of the new release, see [Releases](#releases).

## Changing the workflow

Changes go through reviewed PRs to `main`. Only runs on `main` can publish: the Publish job runs in the environment
`release`, which admits `main` only. To try a change before it merges, run it on its branch:

```shell
gh workflow run build.yml -R FullStaQD/llvm-build --ref <branch> -f qcc-commit=<full SHA>
```

## Releases

The tag is `qcc-llvm-<llvm-version>-g<base-commit>-r<N>`, e.g. `qcc-llvm-23.1.0-gea7d852-r1`:

- `<llvm-version>`: LLVM's own version, e.g. `24.0.0git` for a commit on LLVM's `main`.
- `<base-commit>`: the abbreviated LLVM commit that `base.rev` names.
- `<N>`: counts the builds on the same base commit.

Each release has one archive per platform and variant, named `<tag>-<os>-<arch>-<variant>.tar.xz`:

| Platform      | `<os>-<arch>`   | Built with                                                |
| ------------- | --------------- | --------------------------------------------------------- |
| Linux x86_64  | `linux-x86_64`  | GCC in a `manylinux_2_28` container: runs on glibc ≥ 2.28 |
| Linux aarch64 | `linux-aarch64` | GCC in a `manylinux_2_28` container: runs on glibc ≥ 2.28 |
| macOS arm64   | `macos-arm64`   | Apple Clang                                               |

The variants `assertions` (for qcc development and CI) and `release` (for qcc releases) differ only in
`LLVM_ENABLE_ASSERTIONS`.

An archive contains one top-level directory named like the archive: the LLVM install plus `qcc-llvm-build-info.txt`,
which records the tag, the input hash, the base commit, the platform, the variant, the compiler, the runner, the qcc
commit and the workflow run. The release notes repeat the build infos of all archives.

Besides the archives, each release has:

- `<tag>.pin`: the pin for qcc, with the tag, the input hash and the checksums of the archives. qcc keeps a copy of it
  to record which release it uses, see "Updating LLVM" in qcc's `third-party/llvm/README.md`. The release notes show it
  too.
- `SHA256SUMS`: the checksums of the archives and of the pin.

Releases are immutable. To check that an archive or the pin comes from this repo's workflow:

```shell
gh attestation verify <file> --repo FullStaQD/llvm-build
```
