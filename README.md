# scoop-apps

[![Tests](https://github.com/moneymonkey11/scoop-apps/actions/workflows/ci.yml/badge.svg)](https://github.com/moneymonkey11/scoop-apps/actions/workflows/ci.yml) [![Excavator](https://github.com/moneymonkey11/scoop-apps/actions/workflows/excavator.yml/badge.svg)](https://github.com/moneymonkey11/scoop-apps/actions/workflows/excavator.yml)

Personal [Scoop](https://scoop.sh) bucket for Windows applications, with automated updates via GitHub Actions (Excavator).

## Usage

```pwsh
scoop bucket add apps https://github.com/moneymonkey11/scoop-apps
scoop install apps/ibis-office
```

## Included Apps

- `ibis-office`: Next-gen Office suite built with Rust & GPUI for DOCX, XLSX, and PPTX
