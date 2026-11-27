<p align="center">
  <img src="assets/branding/icon.png" alt="PolyFract icon" width="180">
</p>

<h1 align="center">PolyFract v1</h1>

<p align="center">
  Image analysis for the quantification of collagen in Picrosirius Red (PSR)-stained histological sections.
</p>

<p align="center">
  <a href="https://github.com/MohamedAhmedAhmedAbdelazizHegazi/PolyFract-v1/releases/latest">Downloads</a>
  &nbsp;·&nbsp;
  <a href="#try-the-demo-first">Try the demo</a>
  &nbsp;·&nbsp;
  <a href="#contact">Contact</a>
</p>

## Try The Demo First

**[Download PolyFract v1 Demo](https://github.com/MohamedAhmedAhmedAbdelazizHegazi/PolyFract-v1/releases/latest/download/PolyFract-v1-Demo-Setup.exe)** — Windows installer, no licence key, no account.

The demo analyses your own brightfield and polarized images, one image at a time. Images are read where they are on disk and are never copied. The analysis is the same one the full version performs, and it produces the same output: masks, heatmaps, RD scaling plots, and spreadsheets.

Two images also come with the demo, a human skin biopsy stained with Picrosirius Red, photographed in brightfield and again under polarized light, with thresholds already set. You can move the thresholds and watch the segmentation change before committing to a run, then put them back with one click.

Batch analysis of a whole slide set is available for academic research upon reasonable request — see [Contact](#contact).

## Overview

PolyFract measures the amount, spatial heterogeneity and box-counting geometry of collagen in PSR-stained sections, in brightfield and under polarized light, and exports the results as images and spreadsheets.

The current release includes:

- PSR brightfield analysis based on collagen segmentation in HSV space
- PSR polarized light analysis with red/green channel quantification
- Heatmap generation and hotspot localization
- Excel-based quantitative output export
- Protocol save/load support for consistent analyses across sessions and samples
- Images read in place from their own disk; previews and outputs kept in a local runtime folder

## Why PolyFract

PolyFract is built for users who need collagen quantification workflows that are practical, repeatable, and export-oriented.

It is intended to help:

- reduce subjective variation in the visual assessment of collagen
- standardize output generation across cases and batches
- support comparison across samples with consistent parameters
- produce structured files that are immediately usable for downstream review and analysis

## Key Features

- PSR brightfield segmentation workflow
- Polarized collagen signal quantification workflow
- Heatmap generation with hotspot localization
- Excel-ready quantitative result export
- Protocol save/load for reproducible parameter reuse
- Desktop installer with guided setup
- Direct local access from the desktop app home page

## Desktop Download

The demo installer and the quick start guide are published on the **[Releases page](https://github.com/MohamedAhmedAhmedAbdelazizHegazi/PolyFract-v1/releases/latest)**.

| File | Purpose |
| --- | --- |
| [`PolyFract-v1-Demo-Setup.exe`](https://github.com/MohamedAhmedAhmedAbdelazizHegazi/PolyFract-v1/releases/latest/download/PolyFract-v1-Demo-Setup.exe) | analyse your own images one at a time, or the two bundled samples |
| [`PolyFract_Quick_Start_Guide_EN.pdf`](https://github.com/MohamedAhmedAhmedAbdelazizHegazi/PolyFract-v1/releases/latest/download/PolyFract_Quick_Start_Guide_EN.pdf) | installation and first-use guide |

To use the demo:

1. Download the installer.
2. Download the quick start guide.
3. Run the installer.
4. Follow the guide during installation and first use.
5. Open the application and start the required analysis workflow.

Requires Windows 10 or 11, 64-bit. PolyFract runs locally and opens in your default web browser; no internet connection is needed.

**The full version is not distributed from this page.** It is provided directly to licensed users and collaborators; see [Requesting The Full Version](#requesting-the-full-version).

If you only want to use the application, you do not need to download or run the Python source code.

## Screenshots

### Homepage

![PolyFract homepage](assets/readme/homepage.png)

### Brightfield Workflow

![PolyFract brightfield workflow](assets/readme/brightfield.png)

### Polarized Workflow

![PolyFract polarized workflow](assets/readme/polarized.png)

## Scientific Relevance

PolyFract is intended for digital pathology workflows in which the amount and the spatial organization of collagen need to be measured in a repeatable way across samples and cohorts.

The platform is particularly suited for:

- quantification of Picrosirius Red (PSR)-stained sections in brightfield
- analysis of the birefringent collagen signal under polarized light
- comparative workflows requiring standardized output tables and reproducible parameter reuse

## Terms Used

Output names follow the terms of the accompanying paper:

| Term | Meaning |
| --- | --- |
| CPA | collagen proportionate area: collagen area as a percentage of tissue area |
| RD | relative dispersion: 100 × SD/mean of the per-quadrat CPA, on the whole frame or on tissue quadrats only |
| FD | box-counting fractal dimension of the collagen mask, with an adaptive fitting window or a fixed range |
| Local FD map | FD computed in each quadrat |
| CSR | collagen signal ratio: mean green intensity divided by mean red intensity of the thresholded pixels |

## Main Workflows

### PSR Brightfield

Brightfield analysis segments PSR-positive collagen and tissue with HSV thresholds.

Outputs include:

- `collagen_mask.png`, `tissue_analyzed.png`, `fd_source_mask.png`
- `cpa_heatmap.png`, `cpa_hotspot.png`, `cpa_heatmap_statistics.xlsx`
- `rd_scaling_heatmaps/`, `rd_scaling_statistics.xlsx`, `rd_scaling_plot.png`
- `fd_box_counting_plot.png`
- `local_fd_map.png`, `local_fd_map_statistics.xlsx`, `local_fd_map_scaling_heatmaps/`, `local_fd_map_rd_scaling_statistics.xlsx`, `local_fd_map_rd_scaling_plot.png`
- `collagen_quantification.xlsx`, with every descriptor below in one row

Computed descriptors include:

- `Collagen area (px)`, `Tissue area (px)`, `CPA (%)`
- `Quadrat CPA mean (%)`, `Quadrat CPA SD (%)`, `RD (%)`, `RD scaling slope`, `RD scaling R^2`
- `Tissue-only RD (%)`
- `FD adaptive` and `FD fixed range` (the fixed range is recommended when images are compared), each with its R² and box range
- `Local FD map RD (%)`

### PSR Polarized light

Polarized light analysis thresholds the red and green channels.

Outputs include `red_thresholded.png`, `green_thresholded.png`, `csr_map.png`, `csr_map_hotspot.png`, `csr_map_statistics.xlsx`, `RGB_statistics.xlsx` and `CSR_summary.xlsx`.

Computed descriptors include:

- red and green `Pixel Count`, `Min`, `Max`, `Mean`, `SD` and `RD (%)`
- `CSR`: it describes the birefringent signal, which depends on fibre thickness, packing and orientation, and does not measure collagen type; report it with the red and green thresholds used
- `CSR map mean`, `CSR map SD`, `CSR map RD (%)`, `CSR map valid boxes` and `CSR map grid size (n x n)`

## Protocol Reproducibility

PolyFract supports saving and loading protocol files directly from the analysis interface.

This allows you to:

- reuse the same thresholds and settings across sessions
- keep batch runs consistent
- standardize analysis settings across different datasets or projects

## Runtime Data

During source-code execution, the application writes temporary and generated files under `runtime/`.

In the installed Windows desktop build, runtime data is written under:

```text
%LOCALAPPDATA%\PolyFract v1\runtime
```

The demo keeps its own separate workspace, so the two editions never share runtime data and can be installed side by side:

```text
%LOCALAPPDATA%\PolyFract v1 Demo\runtime
```

This includes previews and outputs. Your images are not copied there: they are read from the disk where they are stored.

If the installed desktop application cannot start, PolyFract writes a startup traceback here:

```text
%LOCALAPPDATA%\PolyFract v1\runtime\crash\desktop_startup_error.log
```

If the application starts but an analysis fails later, inspect:

```text
%LOCALAPPDATA%\PolyFract v1\runtime\crash\app_runtime.log
```

## Citation And Collaborations

If you use PolyFract in research work, abstracts, posters, or manuscripts, cite the software name, version, repository, and access date.

Suggested citation format:

`PolyFract v1`, Mohamed A.A.A. Hegazi, GitHub repository: `MohamedAhmedAhmedAbdelazizHegazi/PolyFract-v1`, accessed on `[date]`.

For scientific collaborations, validation studies, or institutional use, please contact the developer directly.

## Contact

- **Developer**: Mohamed A.A.A. Hegazi
- **Official email**: polyfract@gmail.com
- **GitHub**: https://github.com/MohamedAhmedAhmedAbdelazizHegazi/PolyFract-v1

### Requesting The Full Version

To request the complete software, a demonstration, or a collaboration, contact any of the following addresses:

- lunamohamed75@gmail.com
- mohamed.ahmedahmedabdelazizhegazi@humanitasresearch.it
- fabio.grizzi@humanitasresearch.it
- histology@humanitasresearch.it

## Notes

- Use threshold preview before running the final analysis when tuning segmentation settings.
- Save protocol settings and reload them later to keep the same analysis configuration across runs.
- Keep the same quadrat count when comparing heatmap statistics across samples.
- Review `runtime/` regularly or use the Storage Manager page to clean generated files.
