# scoop-apps

[![Tests](https://github.com/moneymonkey11/scoop-apps/actions/workflows/ci.yml/badge.svg)](https://github.com/moneymonkey11/scoop-apps/actions/workflows/ci.yml) [![Excavator](https://github.com/moneymonkey11/scoop-apps/actions/workflows/excavator.yml/badge.svg)](https://github.com/moneymonkey11/scoop-apps/actions/workflows/excavator.yml)

Personal [Scoop](https://scoop.sh) bucket for Windows applications, with automated updates via GitHub Actions (Excavator).

## Usage

```pwsh
scoop bucket add apps https://github.com/moneymonkey11/scoop-apps
scoop install apps/ibis-office
```

## Included Apps

- `hatchzip`: In-place archive extractor for ZIP, 7z, RAR, tar and split archives (desktop app and CLI)
- `ibis-office`: Next-gen Office suite built with Rust & GPUI for DOCX, XLSX, and PPTX
- `magpie-experimental`: Experimental Magpie fork with DLSS, FSR, XeSS, Frame Generation, DLSSNR, RTX Video, OKLab color grading, HDR & VRR frame sync
- `mocreak`: One-click tool to automatically download, install, and deploy genuine Windows and Office
- `redotter`: AMD Radeon graphics toolbox (formerly OptiScalerNR / dlss-5-amd-project) for OptiScaler, DLSSNR-AMD, OtterRR, OpenSR, CameraFilters and RedRT
