# Bundled FFmpeg build (GPLv3)

The Opaldeck container image ships FFmpeg 9.0.2 as a separate child executable compiled under GNU General Public License version 3 (`--enable-gpl --enable-version3`, without `--enable-nonfree`).
CUDA filters compile with Clang (`--enable-cuda-llvm`) into PTX.

## Sources and checksums

| File | URL | SHA-256 |
| --- | --- | --- |
| `ffmpeg-9.0.2.tar.xz` | `https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz` | `8c3850283eb25fa026482078a04051e0be17347b09ef81a0849bec15a96e002e` |
| `ffmpeg-9.0.2.tar.xz.asc` | `https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz.asc` | `d617fd94ea354dadd2a8bb16243d37c44e1e9729b06b6ad58fe30bfb0fa943f2` |
| `ffmpeg-devel.asc` | `https://ffmpeg.org/ffmpeg-devel.asc` | `397b3becedcd5a98769967ff1ff8501ddc89f8368b8f766e4701377d7dbaabe5` |
| `nv-codec-headers-12.1.14.1.tar.gz` | `https://github.com/FFmpeg/nv-codec-headers/releases/download/n12.1.14.1/nv-codec-headers-12.1.14.1.tar.gz` | `043e46265517855f13bcb98b3a225b2761b2a83983b1645fa1d05876f1c3a781` |

Verify `ffmpeg-9.0.2.tar.xz` against `ffmpeg-9.0.2.tar.xz.asc` using release key fingerprint `FCF986EA15E6E293A5644F10B4322F04D67658D8`.

## Applied patches

The patches in [patches/ffmpeg-9.0.2/](patches/ffmpeg-9.0.2/) apply in order (`patch -p1`) to `ffmpeg-9.0.2`:

| Patch | SHA-256 |
| --- | --- |
| `0002-update-cuda-func-header.patch` | `0a6412f191006621324187312cf4ec6c2c6e778d822be2ed1d2894612e420006` |
| `0003-add-dither-matrix.patch` | `a127ab6a93d1c3b0c7f6674b71af9fa5c01ccd3ffbb7e5b672246e7b5118bcb7` |
| `0004-add-cuda-tonemap-impl.patch` | `61d37eb712bb7785e8e86ef2643f52eeb4627a447e8782147b801c86baf81735` |
| `0005-load-prebuilt-tonemap-cuda-kernels.patch` | `a29d6390fefae1649bf1a900d54baad76d19424479890795eedf0f036dd9f64b` |
| `0007-add-bt2390-eetf-and-code-refactor-to-opencl-tonemap.patch` | `c35e01d1d311dc0760085750074d9b28df59be6bcd92208c1d5ce2703a779bfe` |

## Configure flags

Built on Debian 13 (Trixie) with `nv-codec-headers` 12.1.14.1 installed to `/usr/local`:

```sh
./configure --prefix=/opt/ffmpeg \
  --libdir=/usr/lib/opaldeck-ffmpeg --shlibdir=/usr/lib/opaldeck-ffmpeg \
  --extra-ldflags="-Wl,-rpath,/usr/lib/opaldeck-ffmpeg" \
  --enable-gpl --enable-version3 --disable-debug --disable-doc --disable-ffplay \
  --enable-shared --disable-static \
  --enable-ffnvcodec --enable-cuda-llvm --enable-nvenc --enable-nvdec --enable-cuvid \
  --enable-opencl \
  --enable-vaapi --enable-libdrm \
  --enable-libzimg --enable-libass --enable-libfreetype --enable-libfontconfig \
  --enable-libfribidi --enable-libharfbuzz \
  --enable-libx264 --enable-libx265 --enable-libsvtav1 --enable-libdav1d \
  --enable-libvpx --enable-libopus --enable-libvorbis --enable-libmp3lame \
  --enable-chromaprint
make -j"$(nproc)"
make install
```

## Licenses

- [COPYING.GPLv3](licenses/COPYING.GPLv3)
- [COPYING.LGPLv3](licenses/COPYING.LGPLv3)
- [LICENSE.md](licenses/LICENSE.md)
