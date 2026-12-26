# XBioToolbox

![Version](https://img.shields.io/badge/version-3.25-blue)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Android-lightgrey)
![Languages](https://img.shields.io/badge/languages-zh--CN%20%7C%20zh--TW%20%7C%20en%20%7C%20ja-green)
![Offline](https://img.shields.io/badge/offline--first-yes-teal)

A self-contained molecular biology toolkit: one HTML file that runs offline in any modern browser, plus a lightweight Android WebView app wrapping the same file. All computations happen locally — no account, backend, or data upload.

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Android app](#android-app)
- [Building the APK](#building-the-apk)
- [Project layout](#project-layout)
- [Data sources](#data-sources)
- [Disclaimer](#disclaimer)

## Features

| Module | Description |
| --- | --- |
| Reverse complement | Reverse-complement and complement DNA/RNA sequences with case and alphabet controls |
| Grouped format | Split nucleic acid or protein sequences into groups and lines with a custom separator |
| Oligo Calculator | Single-sequence and batch FASTA analysis: Tm, MW, ε260, OD / nmol / µg, GC%, 5′/3′ modifications, IUPAC degenerate bases and inosine, per-record base composition, and CSV export |
| Protein properties | Molecular weight, physicochemical properties, and ε280 with selectable pKa sets |
| Mass / mole conversion | Convert between mass concentration, molar concentration, and copy number for dsDNA, ssDNA, ssRNA, and protein |
| Pairwise alignment | Global Needleman–Wunsch alignment with affine gap penalties and substitution matrices |
| Translation / reverse translation | DNA → protein and protein → DNA, with reading frames and species-specific genetic codes |
| Plate colony counting | Image-based colony detection with region selection, preprocessing, thresholding, watershed splitting, and particle filtering |
| RNA folding | Minimum free energy secondary-structure prediction and visualization for RNA or DNA |
| PDB Viewer | Load a PDB ID from RCSB or a local `.pdb` / `.cif` file and inspect structures with Mol* |
| Solution Recipes | Searchable offline buffer catalog with live mass / pH recalculation and preparation steps |
| PlasmidPop | Embedded PlasmidPop 1.28.0 plasmid editor: GenBank / FASTA / SnapGene `.dna` / AB1 / FASTQ, restriction digest, ORFs, primers, mutagenesis |
| Protocol favorites | Embedded offline protocol and file library with IndexedDB storage and backup export |

Each module includes collapsible **Formulas and sources** and **Usage tips** notes where applicable. The Oligo Calculator also provides IUPAC code tables and reference lists.

## Quick start

1. Open [`Xbio.html`](Xbio.html) in a modern browser (Chrome, Edge, Firefox, or Safari).
2. Pick a language in the top-right menu: 简体中文 / 繁體中文 / English / 日本語.
3. Choose a module from the top tab bar and paste a sequence, upload an image or structure file, or browse the recipe catalog.

The HTML file is fully self-contained — libraries, embedded modules, and data are inlined. No internet connection is required except when fetching a structure from RCSB in the PDB Viewer.

If your browser restricts `localStorage` or IndexedDB on `file://` URLs, serve the folder over HTTP:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/Xbio.html`.

> **Note:** On screens ≤ 600 px wide, the embedded PlasmidPop editor is read-only by upstream design. Widen the window or use a tablet in landscape to edit.

## Android app

[`XBioToolbox-v3.25.apk`](XBioToolbox-v3.25.apk) wraps the same HTML file in a minimal WebView shell.

| Item | Value |
| --- | --- |
| Application name | XBio |
| Package name | `XBioToolbox.app` |
| Version | 3.25 (`versionCode` 325) |
| Min / target SDK | 21 (Android 5.0) / 34 (Android 14) |
| Signature | RSA 2048, SHA-256withRSA; cert SHA-256 `2fd82cf1…52cbfc` |

**Permissions**

- `INTERNET` — fetching PDB IDs from RCSB; all other features work offline.
- `WRITE_EXTERNAL_STORAGE` (Android 9 and below only) — exporting files. On Android 10+, exports go through MediaStore to `Download/XBio` without a storage permission.

<details>
<summary>Native JavaScript bridge (<code>window.AndroidXBio</code>)</summary>

- `saveFile(name, base64, cbId)` — writes an exported CSV, PNG, or other file to `Download/XBio`.
- `fetchText(url, cbId)` — performs remote reads natively so `file://` origin and CORS do not block PDB ID loading.

</details>

**Install & upgrade**

Copy the APK to your phone and open it, allowing installation from this source if prompted. Future updates will install in place as long as the package name `XBioToolbox.app` and the signing certificate stay the same. This package name differs from earlier `com.workbuddy.molbio` builds, so it installs as a separate app and can coexist with the older one.

## Building the APK

Requires Python 3 plus a JDK 17, Android SDK platform 34, and Android build-tools 34 (no Android Studio needed). The release keystore is kept in `apk_build/keystore/molbio.jks`.

Place the toolchain under `apk_build/tools/` or pass its directory with `--tools`:

```bash
python apk_build/build_apk.py \
  --tools /path/to/android-tools \
  --html Xbio.html \
  --out XBioToolbox-v3.25.apk
```

Expected toolchain layout: `bin/java.exe`, `bin/javac.exe`, `bin/keytool.exe`, `android.jar`, `aapt2.exe`, `zipalign.exe`, `lib/d8.jar`, and `lib/apksigner.jar` somewhere under `--tools`.

The script compiles resources with `aapt2`, compiles Java and converts to DEX with `d8`, aligns with `zipalign`, signs with `apksigner`, and verifies the signature, alignment, embedded HTML, and launcher icons.

> **Keep `apk_build/keystore/molbio.jks` safe.** Losing the private key means future builds cannot upgrade existing installations of this package; you would need to change the package name and publish a separate app. If publishing this repository publicly, consider moving the keystore out of the repo (or into a secret store) while keeping the same key for upgrades.

## Project layout

```text
.
├── Xbio.html                  # Self-contained web app (HTML + CSS + JS + embedded modules)
├── XBioToolbox-v3.25.apk      # Signed Android package
├── README.md
└── apk_build/
    ├── build_apk.py           # APK build & verification script
    ├── keystore/molbio.jks    # Release signing key
    ├── project/               # AndroidManifest.xml, WebView activity, resources, launcher icons
    ├── build/                 # Generated intermediates (gitignored)
    └── out/                   # Locally signed APK (gitignored)
```

Add `apk_build/build/` and `apk_build/out/` to `.gitignore`.

## Data sources

- **PlasmidPop 1.28.0** — BooneAndrews Lab, MIT licence; embedded offline with only packaging and interface shell adapted.
- **Mol\*** — embedded 3D macromolecular viewer for the PDB Viewer.
- **Restriction enzymes** — ~130 common commercial enzymes with recognition sites and cut offsets from supplier catalogues in REBASE-compatible notation; a full REBASE table can be imported from the Enzymes panel.
- **Genetic codes** — NCBI translation tables, selectable per species.
- **File formats** — GenBank / FASTA / SnapGene `.dna` / AB1 / FASTQ readers and writers implemented in-project without third-party bioinformatics libraries.
- **Oligo thermodynamics** — nearest-neighbour stacks (SantaLucia 1998; SantaLucia & Hicks 2004); full formulas and references are listed in the Oligo Calculator's **Formulas and sources** card.
- **Recipes** — offline copy of the bundled buffer and reagent catalog, recalculated locally.

Sequence data, images, and uploaded files are processed locally and never uploaded. Autosaves stay in the local browser database; export a backup before clearing browser data.

## Disclaimer

Calculated values (Tm, extinction coefficients, folding energies, digest fragments, pKa-dependent properties, etc.) are estimates under stated assumptions. Actual hybridization and reaction behaviour depends on salt concentration, Mg²⁺, primer concentration, secondary structure, and experimental conditions. Verify critical values experimentally.
