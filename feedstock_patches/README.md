# ROCm feedstock overlays

The download tasks check out the exact conda-forge commits in `pixi.toml` and
apply these patches with `recipes/prepare_feedstock.py`. Repeated downloads
recognize an applied patch. A conflicting local edit or a dirty checkout at a
different commit stops preparation and preserves the changes.

The PyTorch-related snapshots were refreshed on 2026-12-10 (libmagma on 2026-11-22):

| Feedstock | Recipe version | Upstream commit | Local build number |
| --- | --- | --- | --- |
| PyTorch | 2.15.0 | `57c14f00de1113816e57cd23ed9c03ab10592e03` | 6, plus upstream GPU/BLAS offsets |
| TorchCodec | 1.0.0 | `e9b5f92cd8ace1c490d4482b1ba9b3718f2aa1bc` | 3 |
| torchvision | 0.29.2 | `22b4df975c97264f7c822e507251e9747598d2c2` | 2 |
| Triton | 3.9.0 | `92bcda5f337fe29356281f718c238958243c689b` | 3 |
| libmagma | 2.10.0 | `fccc3688530114c35bd3fc7ce0f9e738c2ef54fb` | 3 |
| flash-attn | 2.8.3.post2 (package 2.8.3) | `f40147cbd352a8aefaa684724b754b36d4ac655c` | 8 |

PyTorch 2.15.0 requires Triton 3.9.0, the release built by the Triton task, so
the separate Triton 3.7.1 build used with PyTorch 2.14.1 has been removed.

PyTorch 2.15.0 uses CMake's native HIP language and C++20. The overlay supplies
the build environment's HIP compiler separately from the host ROCm prefix;
the old FindHIP patch no longer applies and has been removed. Both ROCm host
environments include `libamd-smi` for the distributed topology code's
`amd_smi/amdsmi.h` header and runtime library. The PyTorch task builds AMD SMI
first. The build dependency on sccache is pinned to 0.14.0 to match `pixi.lock`
and the CI action, keeping clients compatible with their shared server. The HIP
compiler launcher sets `SCCACHE_DIRECT=false` to bypass 0.14.0's include-path
parser failure on Flash Attention AOT preprocessor output; compilation caching
remains enabled, and the C/C++ launchers retain direct mode.

TorchCodec's ROCm package uses CPU media codecs with ROCm PyTorch. Its test
runner hides GPU devices and excludes NVIDIA-only tests, and isolates pytest's
configuration so the upstream Pillow/AVIF exclusions match their node IDs.
The C++ extension test loads Conda's `hip::host` target and uses C++20.
Its test environment includes the HIP compiler and ROCm development packages
required by Torch's installed `LoadHIP.cmake`, with `HIP_CLANG_PATH` pointing to
that environment's `bin` directory and architectures taken from compiler
activation instead of GPU detection.
The FFmpeg 9 AVI comparison exclusions were dropped: the upstream feedstock now
backports torchcodec's FFmpeg 9.1 test tolerance fix. CPU codec and extension
tests remain enabled.

flash-attn retains the existing ROCm fork's disabled build while adopting the
current upstream v1 recipe and its source version. Its former ROCm-specific
2.8.4.1 source tag is replaced by conda-forge's sdist. Enabling and validating
the ROCm backend remains separate work.

The local ONNX Runtime recipe is synchronized with
`conda-forge/onnxruntime-feedstock` at
`2313412bb8d031f6990cb0849499ea623c0521fd` (1.32.0), including its upstream
patches and split Python/C++ build scripts, with MIGraphX support added.
All ONNX Runtime outputs are temporarily skipped while its upstream GitHub
repository is offline and the source archive returns HTTP 404.

For a future refresh, update the pinned commit, port the overlay onto that
snapshot, and regenerate the patch with `git diff --text --full-index` against
that commit. The `--text` option keeps added source patches reviewable even
when a feedstock marks `*.patch` as binary in `.gitattributes`. Check that the
patch applies to a clean snapshot and that a second preparation is a no-op.
