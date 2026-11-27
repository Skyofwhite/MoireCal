# MoireCal

Camera–display capture dataset associated with **Learning-Based Patch Selection for Moiré-Based Camera Extrinsic Parameter Estimation**.

MoireCal contains camera photographs of displayed content and calibration patterns, organized by camera, display setup and file format.

## Dataset download

**Google Drive: link to be added.**

<!-- GOOGLE_DRIVE_URL: Replace the line above with [Download MoireCal.zip](YOUR_GOOGLE_DRIVE_URL) after the upload is complete. -->

| Item | Details |
| --- | --- |
| Archive | `MoireCal.zip` |
| Download size | Approximately **134.24 GB** |
| Extracted size | Approximately **141.83 GB** |
| Exposures | **2,562** |
| Image files | **5,124** — 2,562 JPG files and 2,562 DNG files |

A JPG and its corresponding DNG represent the **same exposure**, rather than two independent samples. The iPhone JPG inputs were extracted from the embedded JPEGs used in processing, without re-encoding.

## Capture composition

| Camera | Display setup | Exposures | JPG | DNG |
| --- | --- | ---: | ---: | ---: |
| Galaxy S26 | SM — monitor | 634 | 634 | 634 |
| Galaxy S26 | EP — Epson projector | 384 | 384 | 384 |
| Galaxy S26 | XP — xtrmVISION projector | 384 | 384 | 384 |
| iPhone 17 Pro | SM — monitor | 346 | 346 | 346 |
| iPhone 17 Pro | EP — Epson projector | 339 | 339 | 339 |
| iPhone 17 Pro | XP — xtrmVISION projector | 475 | 475 | 475 |
| **Total** | | **2,562** | **2,562** | **2,562** |

## Archive structure

```text
MoireCal/
├── Galaxy_S26/
│   ├── SM/
│   │   ├── JPG/
│   │   └── DNG/
│   ├── EP/
│   │   ├── JPG/
│   │   └── DNG/
│   └── XP/
│       ├── JPG/
│       └── DNG/
├── iPhone_17_Pro/
│   ├── SM/
│   │   ├── JPG/
│   │   └── DNG/
│   ├── EP/
│   │   ├── JPG/
│   │   └── DNG/
│   └── XP/
│       ├── JPG/
│       └── DNG/
├── README_KO.md
├── SOURCES_AND_TERMS.md
├── manifest.csv
├── manifest.json
└── checksums.sha256
```

The manifests record relative paths, file sizes and SHA-256 checksums. Use `checksums.sha256` to check extracted file integrity.

This download is a **photograph archive**. Implementation code, annotations, geometric metadata, source mappings and manuscript evaluation splits are separate research materials and are not included in this ZIP.

## Associated manuscript

**Learning-Based Patch Selection for Moiré-Based Camera Extrinsic Parameter Estimation**  
Jimin Park and Deokwoo Lee

Publication and citation details will be added when available.

## Source acknowledgement and usage conditions

Displayed content includes material sourced from UHDM:

> Yu et al. *Towards Efficient and Scale-Robust Ultra-High-Definition Image Demoireing*. ECCV 2022.  
> [DOI: 10.1007/978-3-031-19797-0_37](https://doi.org/10.1007/978-3-031-19797-0_37)

- [UHDM project page](https://xinyu-andy.github.io/uhdm-page/)
- [UHDM repository](https://github.com/CVMI-Lab/UHDM)
- [Sources and distribution status](SOURCES_AND_TERMS.md)

The archive contains author-captured photographs and extracted iPhone JPEG inputs. Original UHDM digital source files are distributed separately under their original conditions. Dataset usage and redistribution conditions will be specified with the download release; no dataset license is assigned by this repository.

---

**한국어 안내:** MoireCal 촬영 데이터셋의 소개 페이지입니다. Google Drive 업로드가 완료되면 위 **Dataset download** 항목에 다운로드 주소를 추가할 예정입니다.
