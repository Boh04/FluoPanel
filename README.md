<p align="center"><img src="assets/logo.png" width="72" alt="FluoPanel"></p>
<h1 align="center">FluoPanel</h1>
<p align="center">Arrange fluorescence channels, matched close-ups and scale bars in one figure you can edit in PowerPoint.</p>
<table align="center">
<tr>
<th align="center"><a href="https://github.com/Boh04/FluoPanel/releases/download/v1.9/FluoPanel-1.9-Windows-x64.zip">Download for Windows</a></th>
<th align="center"><a href="https://github.com/Boh04/FluoPanel/releases/download/v1.9/FluoPanel-1.9-macOS-arm64.zip">Download for Mac</a></th>
</tr>
<tr>
<td align="center">1.9 Portable · 180 MiB<br>Windows x64</td>
<td align="center">1.9 Preview · 204 MiB<br>Apple Silicon · macOS 26+</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.9"><img src="https://img.shields.io/github/downloads/Boh04/FluoPanel/v1.9/FluoPanel-1.9-Windows-x64.zip?label=Windows+downloads&amp;color=166da5&amp;style=flat-square&amp;displayAssetName=false" alt="Windows downloads"></a></td>
<td align="center"><a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.9"><img src="https://img.shields.io/github/downloads/Boh04/FluoPanel/v1.9/FluoPanel-1.9-macOS-arm64.zip?label=Mac+downloads&amp;color=08776b&amp;style=flat-square&amp;displayAssetName=false" alt="Mac downloads"></a></td>
</tr>
</table>

<p align="center">
  <a href="https://boh04.github.io/FluoPanel/">Website</a> ·
  <a href="README_ZH.md">简体中文</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="docs/Guide_EN.md">User guide</a> ·
  <a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.9">Release &amp; checksum</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Boh04/FluoPanel/issues">Issues</a>
</p>

[Features](#key-features) · [Example figure](#example-figure) · [Interface](#interface) · [File formats](#file-formats) · [Citation](#suggested-citation)

**New to FluoPanel?** Click **Try Demo** and drag the yellow box on the merge to see each close-up follow it. Then [export a PPTX](#your-first-export) and move a scale bar in PowerPoint.

> [!IMPORTANT]
> **Reposting and publication:** You are welcome to share the link to this repository. Please obtain the author's permission before reposting or publishing FluoPanel, its installation packages, or posts introducing the software on social media or other websites. For permission, contact **@Boh1004** on Xiaohongshu.

**[New in 1.9](https://github.com/Boh04/FluoPanel/releases/tag/v1.9)** · Choose a Z slice or a max/mean projection for each field. Use ↑/↓ to switch fields and ←/→ to change the current slice. Select multiple fields with Ctrl (⌘ on Mac) or Shift and remove them in one undoable step. Export at native pixel dimensions or layout DPI.

![Moving the yellow box on the merge updates all four close-ups](assets/roi-sync.gif)

Move the box on the merged image to compare the same region across channels at 4× magnification. This animation uses simulated images. [View a separate three-field example](assets/example.png)

## Key features

- **Open Olympus VSI slides.** Select compatible fields of different sizes. Each keeps its own scale calibration. New images use the full intensity range by default. Auto Contrast shares display limits across fields for each channel and bit depth.
- **Arrange multiple fields.** Group files by channel suffix or select fields and one or all time points from a Leica LIF file. Display each channel in grayscale, original color or pseudocolor.
- **Match close-ups across channels.** Draw a region of interest (ROI) once on the merge. FluoPanel shows the same area in every channel, with separate scale bars for overviews and close-ups.
- **Edit in PowerPoint.** Export a PPTX with separate labels, images, boxes and scale bars. Revise a label or move a scale bar without exporting the figure again.

### Mark the same location across channels

Circle a feature on the merge to check the signal at that location in each channel. The animation uses simulated images.

![Three circles on the merge appear at matching positions in each channel](assets/linked-marks.gif)

## Example figure

[![Three simulated fields with DAPI, tdTomato, c-Fos and merged panels, each paired with a close-up](assets/example.png)](assets/example.png)

The images and group labels are simulated. Each row of close-ups shows the same yellow-boxed region across channels. Scale bars measure 20 μm in the overviews and 5 μm in the close-ups.

## Interface

![FluoPanel with field and channel controls, a figure preview and layout settings](assets/interface-en.png)

Switch between English and Simplified Chinese in the **FluoPanel** menu without losing your layout or ROIs. [View the Chinese interface](assets/interface.png)

## Quick start

**Windows x64 portable**

1. [Download the portable Windows ZIP](https://github.com/Boh04/FluoPanel/releases/download/v1.9/FluoPanel-1.9-Windows-x64.zip). The executable has no Authenticode signature. [Verify the SHA-256 checksum](docs/Guide_EN.md#verify-the-download). GitHub’s **Source code** archives contain only repository documentation and images.
2. Extract the entire ZIP. Open the `FluoPanel` folder and run `FluoPanel.exe`. Keep all accompanying files in place.

**Mac preview**

1. [Download the Mac ZIP](https://github.com/Boh04/FluoPanel/releases/download/v1.9/FluoPanel-1.9-macOS-arm64.zip) and [verify its SHA-256 checksum](docs/Guide_EN.md#mac-preview). Requires Apple Silicon and macOS 26 or later.
2. Extract the ZIP, move `FluoPanel.app` to Applications and open it. This preview is unsigned and not notarized. macOS may block launch.

### Your first export

Click **Export** and choose a folder. Select PNG for a flat preview or PPTX to edit labels, images, boxes and scale bars separately. When using your own images, check channel order and pixel size first. FluoPanel omits scale bars if spatial calibration is missing.

## File formats

| Task | Formats | Notes |
| --- | --- | --- |
| Microscope import | Leica LIF | Select fields with matching channel counts and one or all time points. Check channel order. |
| Microscope import | ZEISS CZI | Standard single-scene channels and Z planes. Reconstruct raw SIM phase data first. Split multi-scene files and complex mosaics before import. |
| Microscope import | Olympus VSI / ETS | Keep the companion ETS folder. Some standalone ETS files can be opened. Verify calibration and channel labels. |
| Microscope import | Olympus OIR | Single frame with one uncompressed 16-bit block per channel. [Olympus format notes](docs/Guide_EN.md#olympus-vsi-and-ets) |
| Microscope import | Nikon ND2 | Single scene. For multiple scenes or ambiguous axes, split the data and export lossless TIFFs with calibration records. |
| Image import | TIFF, PNG, JPEG | Register single-channel images before import. |
| Save a draft | `.merge` | Keep the original images unchanged at their original paths |
| Export raster images | PNG, TIFF | 8 bits per component |
| Other exports | SVG, PDF, PPTX | SVG is export-only |

Illustrator integration requires a separate Illustrator installation. **Use original data for quantification.** Check channel order, pixel size and scale bars before export. Check drafts and supporting files for private paths before sharing.

## Suggested citation

Tianhao Wang. *FluoPanel* (Version 1.9) [Computer software]. [GitHub](https://github.com/Boh04/FluoPanel)

In your Methods section, report the version you used. For example,

> We used FluoPanel 1.9 (Tianhao Wang, https://github.com/Boh04/FluoPanel) to merge fluorescence channels and arrange figure panels.

## Acknowledgements

We would like to express our sincere gratitude to everyone who has contributed to the development of FluoPanel through bug reports, software testing, feedback, and suggestions for improvement.

Special thanks to:

- **Shuai Chen** — Shenzhen Institute of Advanced Technology, Chinese Academy of Sciences
- **Hao Huang** — Huazhong University of Science and Technology
- **Bingdi Wei** — Guangzhou Medical University
- **Lodmyc** — The First Hospital of Jilin University
- **Zhi Qu** — Huazhong University of Science and Technology
- **Yangyang Yan** — Nanjing Agricultural University
- **Yinliang** — South China University of Technology

We also sincerely appreciate all users and contributors who have helped identify issues, improve usability, and shape the development of FluoPanel. Your feedback and suggestions are invaluable to the continued improvement of this project.

### Open-source software

We thank the developers and contributors of [Qt for Python](https://www.qt.io/qt-for-python), [NumPy](https://numpy.org/) and [imagecodecs](https://github.com/cgohlke/imagecodecs). Their work supports FluoPanel’s desktop interface, pixel processing and image decoding.

## Credits

**Boh** · Creator & Maintainer  
**ChatGPT (OpenAI)** · AI-assisted Development

Related project · [FluoQuant](https://github.com/Boh04/FluoQuant) for fluorescence quantification.

## License and feedback

Individuals and institutions may use FluoPanel free of charge. The application is closed source. Please link to this repository. Modification, resale and redistribution of the proprietary application require permission, subject to applicable law and third-party rights. See the [license in Chinese and English](LICENSE.txt) and [third-party notices](docs/NOTICE-Windows.txt).

For bug reports, include your operating system and FluoPanel versions, input format, steps and error message in [Issues](https://github.com/Boh04/FluoPanel/issues). Use synthetic examples and remove private paths or unpublished data before sharing.
