# WS-PSNR

[![License](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](LICENSE)
[![Paper](https://img.shields.io/badge/IEEE%20SPL%202017-10.1109%2FLSP.2017.2720693-00629B.svg)](https://doi.org/10.1109/LSP.2017.2720693)

Reference C++ implementation of **WS-PSNR (Weighted-to-Spherically-Uniform Peak Signal-to-Noise Ratio)** for objective quality evaluation of 360-degree / omnidirectional video.

WS-PSNR weights pixel-wise distortion in a planar projection according to each pixel's corresponding spherical surface area, so that equal areas on the viewing sphere contribute equally to distortion measurement. The metric was proposed by Zhejiang University and adopted in ISO/IEC MPEG / JVET standardization for omnidirectional video evaluation.

![WS-PSNR Workflow](pic/003.PNG)

---

## Features

- Evaluates omnidirectional video quality in the spherical domain for **YUV 4:2:0** sequences (**8-bit** and **10-bit** per sample) where reference and reconstructed videos share the same projection format and resolution.
- Supports **8 common 360-degree projection formats**:
  - Equirectangular Projection (ERP)
  - Cubemap Projection (CMP): 3×2, 2×3, 6×1, 1×6, and T-shape layouts
  - Icosahedron Projection (ISP)
  - Octahedron Projection (OHP)
- Cross-platform C++ implementation with 64-bit file offset support for large high-resolution (4K/8K+) YUV sequences on **Linux**, **macOS**, and **Windows**.

---

## Build

### Linux / macOS

```bash
cd WS-PSNR
make
```

This compiles `WS-PSNR/WS-PSNR/main.cpp` and produces the executable `WS-PSNR/main`.

To clean build outputs:

```bash
make clean
```

### Windows (Visual Studio)

Open `WS-PSNR/WS-PSNR.sln` in Visual Studio (x64 configuration) and build `WS-PSNR.exe` / `main.exe`.

---

## Usage

Run `./main -help` to print CLI usage hints.

```bash
./main -w <width> -h <height> -n <frames> -o <original.yuv> -r <reconstructed.yuv> [-x <colorspace>] [-f <format>]
```

### Parameters

#### Mandatory

| Flag | Description |
| :--- | :--- |
| `-w` | Video width (pixels) |
| `-h` | Video height (pixels) |
| `-n` | Number of frames to evaluate |
| `-o` | Path to original (reference) YUV420 file |
| `-r` | Path to reconstructed (test) YUV420 file |

#### Optional

| Flag | Default | Description |
| :--- | :--- | :--- |
| `-x` | `1` | Bit depth / sample format: `1` = 8-bit/sample, `2` = 10-bit/sample |
| `-f` | `0` | Projection format index (see table below) |
| `-help` | — | Print parameter help and exit |

### Supported Projection Formats (`-f`)

| Index | Format |
| :---: | :--- |
| `0` | Equirectangular (ERP) *(default)* |
| `1` | Cubemap — 3×2 layout |
| `2` | Cubemap — 2×3 layout |
| `3` | Cubemap — 6×1 layout |
| `4` | Cubemap — 1×6 layout |
| `5` | Cubemap — T-shape layout |
| `6` | Icosahedron (ISP) |
| `7` | Octahedron (OHP) |

![Projection Formats](pic/004.PNG)

---

## Examples

### 1. Equirectangular (4096×2048, 100 frames, YUV 4:2:0 8-bit)

```bash
./main -w 4096 -h 2048 -n 100 -o A.yuv -r B.yuv
```

### 2. Cubemap 2×3 (2048×3072, 300 frames, YUV 4:2:0 10-bit)

```bash
./main -w 2048 -h 3072 -n 300 -x 2 -f 2 -o C.yuv -r D.yuv
```

> Additional projection formats can be integrated by adding the corresponding spherical area weighting formula in `getWeight()` inside [`WS-PSNR/WS-PSNR/main.cpp`](WS-PSNR/WS-PSNR/main.cpp).

---

## Citation

If you use WS-PSNR in your research or benchmark, please cite our IEEE Signal Processing Letters paper:

> Yule Sun, Ang Lu, and Lu Yu, **"Weighted-to-Spherically-Uniform Quality Evaluation for Omnidirectional Video,"** *IEEE Signal Processing Letters*, vol. 24, no. 9, pp. 1408–1412, Sept. 2017. DOI: [10.1109/LSP.2017.2720693](https://doi.org/10.1109/LSP.2017.2720693)

```bibtex
@article{sun2017wspsnr,
  author  = {Sun, Yule and Lu, Ang and Yu, Lu},
  title   = {Weighted-to-Spherically-Uniform Quality Evaluation for Omnidirectional Video},
  journal = {IEEE Signal Processing Letters},
  volume  = {24},
  number  = {9},
  pages   = {1408--1412},
  year    = {2017},
  month   = {sep},
  doi     = {10.1109/LSP.2017.2720693}
}
```

### Standardization Reference

- Yule Sun, Ang Lu, and Lu Yu, *"WS-PSNR for 360 video quality evaluation,"* ISO/IEC JTC1/SC29/WG11, MPEG2016/M38551, May 2016, Geneva, Switzerland.

---

## Authors

- **Yule Sun** — Zhejiang University (`sunyule@zju.edu.cn`)
- **Ang Lu** — Zhejiang University (`luangss@zju.edu.cn`)
- **Lu Yu** — Zhejiang University (`yul@zju.edu.cn`)

## License

This project is released under the [BSD 3-Clause License](LICENSE).
