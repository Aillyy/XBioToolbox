# XBioToolbox

![Version](https://img.shields.io/badge/version-3.25-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Android-lightgrey)
![Languages](https://img.shields.io/badge/languages-zh--CN%20%7C%20zh--TW%20%7C%20en%20%7C%20ja-green)
![Offline](https://img.shields.io/badge/offline--first-yes-teal)

A single-file molecular biology toolbox that runs entirely in your browser — no install, no account, no data upload. The whole app (HTML, CSS, JavaScript, embedded libraries and reference data) ships as one self-contained `index.html`, plus a lightweight Android WebView wrapper around the same file.

- **Online** — <https://aillyy.github.io/XBioToolbox/>
- **Android** — [Download the APK](https://github.com/Aillyy/XBioToolbox/releases/latest)
- **Offline** — download `index.html` (13 MB) and open it in any modern browser

> **中文速览**
>
> - **在线版**：打开 <https://aillyy.github.io/XBioToolbox/>，无需安装。
> - **离线版**：下载 `index.html`（13 MB），用 Chrome / Edge / Firefox / Safari 打开。若浏览器在 `file://` 下限制剪贴板或本地存储，在该目录运行 `python -m http.server 8000`，再访问 `http://localhost:8000/index.html`。
> - **Android**：在 [Releases](https://github.com/Aillyy/XBioToolbox/releases) 下载 APK 侧载安装，升级时可直接覆盖安装。
> - 所有计算与文件解析都在本机完成；只有你主动按 ID 查询结构时才会访问公共数据库。

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Privacy and network access](#privacy-and-network-access)
- [Android app](#android-app)
- [Data sources and credits](#data-sources-and-credits)
- [Known limitations](#known-limitations)
- [Repository layout](#repository-layout)
- [Development](#development)
- [License](#license)
- [Disclaimer](#disclaimer)

## Features

| Module | What it does |
| --- | --- |
| Reverse complement | Reverse-complement and complement DNA/RNA sequences, with case and alphabet controls |
| Grouped format | Split nucleic acid or protein sequences into groups and lines with a custom separator |
| Oligo calculator | Single-sequence and batch FASTA analysis: Tm, MW, ε260, OD / nmol / µg, GC%, 5′/3′ modifications, IUPAC degenerate bases and inosine, per-record base composition, CSV export |
| Protein properties | Molecular weight, physicochemical properties and ε280, with selectable pKa sets |
| Mass / mole conversion | Convert between mass concentration, molar concentration and copy number for dsDNA, ssDNA, ssRNA and protein |
| Pairwise alignment | Global Needleman–Wunsch alignment with affine gap penalties and substitution matrices |
| Translation | DNA → protein and reverse translation, with reading frames and species-specific genetic codes |
| Colony counting | Image-based colony detection with region selection, preprocessing, thresholding, watershed splitting and particle filtering |
| RNA folding | Minimum-free-energy secondary structure prediction and drawing for RNA or DNA |
| PDB viewer | Load a structure by RCSB PDB ID or from a local `.pdb` / `.cif` file and inspect it with Mol\* |
| Solution recipes | Searchable offline buffer catalog with live mass / pH recalculation and preparation steps |
| PlasmidPop | Embedded plasmid editor: GenBank / FASTA / SnapGene `.dna` / AB1 / FASTQ, restriction digest, ORFs, primers, mutagenesis |
| Protocol library | Offline protocol and file library with IndexedDB storage and backup export |

Most modules include collapsible **Formulas and sources** and **Usage tips** cards; the oligo calculator also provides IUPAC code tables and reference lists.

## Quick start

### Online

Open <https://aillyy.github.io/XBioToolbox/> and pick a module from the tab bar. Use the menu in the top-right corner to switch between 简体中文 / 繁體中文 / English / 日本語.

### Offline (single file)

1. Get the file (13 MB): open [`index.html`](https://github.com/Aillyy/XBioToolbox/blob/main/index.html) and use **Download raw file**, or fetch it from a terminal:

   ```bash
   curl -L -o XBio.html https://raw.githubusercontent.com/Aillyy/XBioToolbox/main/index.html
   ```

   The file name does not matter — `XBio.html` is simply friendlier than `index.html` when you keep it on a desktop.
2. Open it in Chrome, Edge, Firefox or Safari. Everything except online structure lookups works without a network connection.

If your browser restricts `localStorage`, IndexedDB or the clipboard on `file://` URLs, serve the folder over HTTP instead:

```bash
python -m http.server 8000
# then open http://localhost:8000/index.html
```

The first load parses ~13 MB of HTML, so expect a few seconds before the interface appears.

### Android

Download `XBioToolbox-v3.25.apk` from [Releases](https://github.com/Aillyy/XBioToolbox/releases), allow installation from this source when prompted, and install. Verify the download first (see [Android app](#android-app)).

## Privacy and network access

- **No account, no backend, no analytics, no cookies.** The page loads with zero external requests — every script, style, font and data table is inlined.
- **Your data stays on your device.** Pasted sequences, uploaded images and structure files are processed in the browser and are never uploaded.
- **The only outbound requests** happen when you explicitly look something up in a public database: RCSB PDB (structures by ID), NCBI E-utilities, UniProt and AlphaFold DB. Offline, these lookups simply fail; every other module keeps working.
- A Content-Security-Policy in the page limits outbound connections to that short allowlist, so even a future rendering bug could not quietly ship your data elsewhere.
- The protocol library is stored in this browser's IndexedDB, and your language choice in `localStorage`. Export a backup before clearing site data — nothing syncs between devices, or between the web and Android builds.

## Android app

The APK wraps the same `index.html` in a minimal WebView shell.

| Item | Value |
| --- | --- |
| Application name | XBio |
| Package name | `XBioToolbox.app` |
| Version | 3.25 (`versionCode` 325) |
| Min / target SDK | 21 (Android 5.0) / 34 (Android 14) |
| Permissions | `INTERNET` (public database lookups); `WRITE_EXTERNAL_STORAGE` on Android 9 and below only (exports) |
| Signing certificate SHA-256 | `2F:D8:2C:F1:84:41:6C:09:BF:7A:FA:51:97:6E:4A:DB:AC:02:69:F1:93:2B:2E:45:EC:42:90:4F:9C:52:CB:FC` |
| APK SHA-256 | `aec811f1e7bf13bff2f6c7a86c5c9c600aa8855d3a1faafd3f7ca3250a44a9cb` |

Verify the file before installing:

```bash
# Linux
sha256sum XBioToolbox-v3.25.apk
# macOS
shasum -a 256 XBioToolbox-v3.25.apk
# Windows
certutil -hashfile XBioToolbox-v3.25.apk SHA256
```

On Android 10 and later, exports go to `Download/XBio` through MediaStore without a storage permission. Updates install in place as long as the package name and signing key stay the same.

## Data sources and credits

- **PlasmidPop 1.28.0** — BooneAndrews Lab, MIT licence; embedded offline, with only packaging and the interface shell adapted.
- **Mol\*** — 3D macromolecular viewer used by the PDB viewer.
- **Genetic codes** — NCBI translation tables, selectable per species.
- **Oligo thermodynamics** — nearest-neighbour parameters from SantaLucia (1998) and SantaLucia & Hicks (2004); full formulas are listed in the oligo calculator's **Formulas and sources** card.
- **Restriction enzymes** — ~130 common commercial enzymes with recognition sites and cut offsets in REBASE-compatible notation; a full REBASE table can be imported from the Enzymes panel.
- **Fluorescent proteins** — FPbase (Lambert, T. J. 2019, *Nature Methods* 16, 277–278); protein sequences come from the NCBI records cited with each entry.
- **File formats** — GenBank / FASTA / SnapGene `.dna` / AB1 / FASTQ readers and writers are implemented in this project, without third-party bioinformatics libraries.
- **Recipes** — an offline copy of the bundled buffer and reagent catalog, recalculated locally.

## Known limitations

- **Size.** The app is one 13 MB HTML file (~3.8 MB compressed over the network). That is the price of a single file that works offline; first load is noticeably slower on phones than on desktop.
- **PDB lookups need a network.** Structures loaded from a local `.pdb` / `.cif` file work offline.
- **Narrow screens.** Below 600 px the embedded PlasmidPop editor switches to its compact phone layout, which is workable but cramped; the rest of the toolbox adapts to phone widths.
- **Estimates, not measurements.** Tm, extinction coefficients, folding energies, digest fragments and pKa-dependent values are computed under the assumptions stated in each module. Verify critical values experimentally.
- **No sync.** Nothing leaves the device, so there is no account, no cloud backup and no cross-device sync; use the backup export to move a library.

## Repository layout

```text
.
├── index.html    # the entire app: HTML + CSS + JS + embedded libraries and data (~13 MB)
├── LICENSE
└── README.md
```

`index.html` is the source of truth: there is no build step, and the embedded libraries are minified in place.

## Development

- Edit `index.html` and reload the browser. No toolchain, bundler or package manager is required.
- The app is designed to run from `file://` as well as over HTTP; test both if you change anything that touches storage, clipboard or workers.
- The Android wrapper's build scripts are not part of this repository; the released APK is signed with a key that is kept offline.

## License

Released under the [MIT License](LICENSE).

Bundled third-party components keep their own licences — PlasmidPop and Mol\* are MIT, and the remaining libraries ship under MIT, Apache-2.0 or MPL-2.0 as noted in their headers. If you redistribute this file, keep those notices intact.

## Disclaimer

This project is not affiliated with any reagent vendor or database provider. Calculated values are estimates under stated assumptions; actual hybridisation and reaction behaviour depends on salt concentration, Mg²⁺, primer concentration, secondary structure and experimental conditions. Verify critical values experimentally before relying on them.

Bug reports and feature requests are welcome in [Issues](https://github.com/Aillyy/XBioToolbox/issues). Please include your browser and OS, and the steps that reproduce the problem.
