# XBioToolbox

![Version](https://img.shields.io/badge/version-3.25-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Android-lightgrey)
![Languages](https://img.shields.io/badge/languages-zh--CN%20%7C%20zh--TW%20%7C%20en%20%7C%20ja-green)
![Offline](https://img.shields.io/badge/offline--first-yes-teal)

A single-file molecular biology toolbox that runs entirely in your browser — no install, no account, no data upload. The whole app (HTML, CSS, JavaScript, embedded libraries and reference data) ships as one self-contained `index.html` (about 15.7 MB), plus a lightweight Android WebView wrapper around the same app.

- **Online** — <https://aillyy.github.io/XBioToolbox/>
- **Android** — [Download the APK](https://github.com/Aillyy/XBioToolbox/releases/latest) (`XBioToolbox-v3.25.apk`, 4.16 MiB)
- **Offline** — download `index.html` (15.7 MB) and open it in any modern browser

> **中文速览**
>
> - **在线版**：打开 <https://aillyy.github.io/XBioToolbox/>，无需安装。
> - **离线版**：下载 `index.html`（约 15.7 MB），用 Chrome / Edge / Firefox / Safari 打开。若浏览器在 `file://` 下限制剪贴板或本地存储，在该目录运行 `python -m http.server 8000`，再访问 `http://localhost:8000/index.html`。
> - **Android**：在 [Releases](https://github.com/Aillyy/XBioToolbox/releases) 下载 `XBioToolbox-v3.25.apk` 侧载安装；安装前建议按下方校验值核对文件。升级需使用同一签名密钥；若之前装过不同证书签名的旧版，请先卸载再安装。
> - 所有计算与文件解析都在本机完成；只有你主动按 ID 查询结构或序列时才会访问公共数据库。

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Privacy and network access](#privacy-and-network-access)
- [Android app](#android-app)
- [Build the Android app from source](#build-the-android-app-from-source)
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

1. Get the file (15.7 MB): open [`index.html`](https://github.com/Aillyy/XBioToolbox/blob/main/index.html) and use **Download raw file**, or fetch it from a terminal:

   ```bash
   curl -L -o XBio.html https://raw.githubusercontent.com/Aillyy/XBioToolbox/main/index.html
   ```

   The file name does not matter — `XBio.html` is simply friendlier than `index.html` when you keep it on a desktop.
2. Open it in Chrome, Edge, Firefox or Safari. Everything except online structure lookups works without a network connection.
3. If your browser restricts `localStorage`, IndexedDB or the clipboard on `file://` URLs, serve the folder over HTTP instead:

   ```bash
   python -m http.server 8000
   # then open http://localhost:8000/index.html
   ```

The first load parses ~15.7 MB of HTML, so expect a few seconds before the interface appears.

### Android

Download `XBioToolbox-v3.25.apk` (4.16 MiB) from [Releases](https://github.com/Aillyy/XBioToolbox/releases), allow installation from this source when prompted, and install. Verify the download first (see [Android app](#android-app)).

## Privacy and network access

- **No account, no backend, no analytics, no cookies.** The web page loads with zero external requests — every script, style, font and data table is inlined.
- **Your data stays on your device.** Pasted sequences, uploaded images and structure files are processed in the browser and are never uploaded.
- **The only outbound requests** happen when you explicitly look something up in a public database: RCSB PDB (structures by ID), NCBI E-utilities, UniProt and AlphaFold DB. Offline, these lookups simply fail; every other module keeps working.
- The web build ships a Content-Security-Policy that restricts outbound connections to that short allowlist, so even a future rendering bug could not quietly ship your data elsewhere. In the Android build, file export and PDB lookups go through a small native bridge instead of browser `fetch`.
- The protocol library is stored in this browser's IndexedDB, and your language choice in `localStorage`. Export a backup before clearing site data — nothing syncs between devices, or between the web and Android builds.

## Android app

The APK wraps the same self-contained app in a minimal WebView shell (only the web-specific meta tags differ).

| Item | Value |
| --- | --- |
| Application name | XBio |
| Package name | `XBioToolbox.app` |
| Version | 3.25 (`versionCode` 325) |
| Min / target SDK | 21 (Android 5.0) / 34 (Android 14) |
| Permissions | `INTERNET` (public database lookups); `WRITE_EXTERNAL_STORAGE` on Android 9 and below only (exports) |
| Signing certificate SHA-256 | `B8:23:D5:18:34:F0:15:30:4C:99:AF:F1:38:44:11:0A:1B:19:E2:A3:DF:EF:97:E6:B2:DD:2C:E3:5C:C6:00:EF` |
| APK SHA-256 | `af574b95a9c5188ed16a216f80838d7354645fa0e55b35241554a220faf2b046` |
| APK size | 4,363,107 bytes (4.16 MiB) |

Verify the file before installing:

```bash
# Linux
sha256sum XBioToolbox-v3.25.apk
# macOS
shasum -a 256 XBioToolbox-v3.25.apk
# Windows
certutil -hashfile XBioToolbox-v3.25.apk SHA256
```

The APK is signed with a self-signed release key (`CN=Aillyy`). Updates install in place as long as the package name and signing key stay the same. If you installed an earlier v3.25 build signed with a different certificate, uninstall it first — Android will refuse to upgrade across signing keys.

On Android 10 and later, exports go to `Download/XBio` through MediaStore without a storage permission.

## Build the Android app from source

The Android wrapper's source is published as Release assets (the repository itself only holds the web app):

- `XBioToolbox-v3.25-java-source.zip` — `AndroidManifest.xml`, `MainActivity.java`, `build_apk.py`, `res/values/*.xml` and the launcher icons
- `MainActivity.java` and `build_apk.py` — the same two files as standalone downloads

To build, you need:

- JDK 17
- Android SDK platform 34 (`android.jar`) and build-tools 34 (`aapt2`, `d8`, `zipalign`, `apksigner`)
- the self-contained `index.html` from this repository
- your own release keystore (signing credentials are **not** stored in this repository or in the release assets)

```bash
export XBIO_KEYSTORE=/secure/path/release.jks
export XBIO_KEY_ALIAS=your_alias
export XBIO_STORE_PASS=your_password
# optional, only if the key password differs from the keystore password
# export XBIO_KEY_PASS=your_key_password

python build_apk.py --tools /path/to/android-tools --html /path/to/index.html --out XBioToolbox-v3.25.apk
```

The script copies the HTML to `assets/tool.html`, signs and aligns the APK, then verifies that the embedded HTML matches the input and that the required entries are present. If `--html` is omitted it looks for `Xbio.html` or `index.html` next to the script or one level up. Password arguments are redacted from the build log.

To create a new release key (keep the `.jks` file and password outside the repository):

```bash
keytool -genkeypair -alias <alias> -keyalg RSA -keysize 2048 -validity 10000 \
  -keystore /secure/path/release.jks
```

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

- **Size.** The web app is one 15.7 MB HTML file (~4.3 MB gzip over the network). That is the price of a single file that works offline; first load is noticeably slower on phones than on desktop.
- **PDB lookups need a network.** Structures loaded from a local `.pdb` / `.cif` file work offline.
- **Narrow screens.** Below 600 px the embedded PlasmidPop editor switches to its compact phone layout, which is workable but cramped; the rest of the toolbox adapts to phone widths.
- **Estimates, not measurements.** Tm, extinction coefficients, folding energies, digest fragments and pKa-dependent values are computed under the assumptions stated in each module. Verify critical values experimentally.
- **No sync.** Nothing leaves the device, so there is no account, no cloud backup and no cross-device sync; use the backup export to move a library.

## Repository layout

```text
.
├── index.html    # the entire web app: HTML + CSS + JS + embedded libraries and data (~15.7 MB)
├── LICENSE
├── README.md
└── .nojekyll     # serve files as-is on GitHub Pages (no Jekyll build)
```

`index.html` is the source of truth for the web app: there is no build step, and the embedded libraries are minified in place. The Android wrapper source and build script live in Release assets, not in this repository.

## Development

- Edit `index.html` and reload the browser. No toolchain, bundler or package manager is required.
- The app is designed to run from `file://` as well as over HTTP; test both if you change anything that touches storage, clipboard or workers.
- For the Android wrapper, see [Build the Android app from source](#build-the-android-app-from-source).

## License

Released under the [MIT License](LICENSE).

Bundled third-party components keep their own licences — PlasmidPop and Mol\* are MIT, and the remaining libraries ship under MIT, Apache-2.0 or MPL-2.0 as noted in their headers. If you redistribute this file, keep those notices intact.

## Disclaimer

This project is not affiliated with any reagent vendor or database provider. Calculated values are estimates under stated assumptions; actual hybridisation and reaction behaviour depends on salt concentration, Mg²⁺, primer concentration, secondary structure and experimental conditions. Verify critical values experimentally before relying on them.

Bug reports and feature requests are welcome in [Issues](https://github.com/Aillyy/XBioToolbox/issues). Please include your browser and OS, and the steps that reproduce the problem.
