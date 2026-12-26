<p align="center"><img src="assets/logo.png" width="72" alt="FluoPanel"></p>
<h1 align="center">FluoPanel</h1>
<p align="center">Arrange fluorescence channels, matched close-ups and scale bars in one figure you can edit in PowerPoint.</p>
<table align="center">
<tr>
<th align="center"><a href="https://github.com/Boh04/FluoPanel/releases/download/v1.8/FluoPanel-1.8-Windows-x64.zip">Download for Windows</a></th>
<th align="center"><a href="https://github.com/Boh04/FluoPanel/releases/download/v1.8/FluoPanel-1.8-macOS-arm64.zip">Download for Mac</a></th>
</tr>
<tr>
<td align="center">1.8 Portable · 178 MiB<br>Windows x64</td>
<td align="center">1.8 Preview · 195 MiB<br>Apple Silicon · macOS 26+</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.8"><img src="https://img.shields.io/github/downloads/Boh04/FluoPanel/v1.8/FluoPanel-1.8-Windows-x64.zip?label=Windows+downloads&amp;color=166da5&amp;style=flat-square" alt="Windows downloads"></a></td>
<td align="center"><a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.8"><img src="https://img.shields.io/github/downloads/Boh04/FluoPanel/v1.8/FluoPanel-1.8-macOS-arm64.zip?label=Mac+downloads&amp;color=08776b&amp;style=flat-square" alt="Mac downloads"></a></td>
</tr>
</table>

<p align="center">
  <a href="README_ZH.md">简体中文</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="docs/Guide_EN.md">User guide</a> ·
  <a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.8">Release &amp; checksum</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Boh04/FluoPanel/issues">Issues</a>
</p>

[Features](#key-features) · [Example figure](#example-figure) · [Interface](#interface)
> [!IMPORTANT]
> **转载与发布：** 欢迎分享本仓库链接。未经作者授权，请勿将 FluoPanel 软件、安装包或相关介绍搬运、转载或发布至社交平台及其他网站。如需转载或发布，请先联系小红书 **@Boh1004**。感谢理解与支持。<br><br> **Reposting and publication:** You are welcome to share the link to this repository. Please obtain the author's permission before reposting or publishing FluoPanel, its installation packages, or posts introducing the software on social media or other websites. For permission, contact **@Boh1004** on Xiaohongshu.

**New in 1.8 · [Open Olympus VSI slides](docs/Guide_EN.md#olympus-vsi-and-ets)** with their companion ETS folders. Arrange compatible fields of different sizes together and calibrate each field separately.

![Moving the yellow box on the merge updates all four close-ups](assets/roi-sync.gif)

Move the box on the merged image to compare the same region across channels at 4× magnification. This animation uses simulated images. [View a separate three-field example](assets/example.png)

## Key features

- **Open Olympus VSI slides.** Select compatible fields of different sizes. Each keeps its own scale calibration. For 16-bit images, auto contrast applies one display range per channel across the selected fields.
- **Arrange multiple fields.** Group files by channel suffix or select fields and a time point from a Leica LIF file. Display each channel in grayscale, original color or pseudocolor.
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

1. [Download the portable Windows ZIP](https://github.com/Boh04/FluoPanel/releases/download/v1.8/FluoPanel-1.8-Windows-x64.zip). This build is unsigned. [Verify the SHA-256 checksum](docs/Guide_EN.md#verify-the-download). GitHub’s **Source code** archives contain only repository documentation and images.
2. Extract the entire ZIP. Open the `FluoPanel` folder and run `FluoPanel.exe`. Keep all accompanying files in place.

**Mac preview**

1. [Download the Mac ZIP](https://github.com/Boh04/FluoPanel/releases/download/v1.8/FluoPanel-1.8-macOS-arm64.zip) and [verify its SHA-256 checksum](docs/Guide_EN.md#mac-preview). Requires Apple Silicon and macOS 26 or later.
2. Extract the ZIP, move `FluoPanel.app` to Applications and open it. This preview is unsigned, unnotarized and untested on Mac hardware. macOS may block launch.

**Your first export**

Click **Try Demo**, then **Export**. Choose PNG to preview the figure or PPTX to try moving a scale bar in PowerPoint.

## File formats

| Task | Formats | Notes |
| --- | --- | --- |
| Import images | TIFF, PNG, JPEG, Leica LIF | Register single-channel images before import |
| Olympus slides | VSI with ETS, selected standalone ETS layouts | Keep companion folders intact. Verify calibration and channel labels |
| Experimental import | CZI, ND2 | Single scenes only |
| Save a draft | `.merge` | Keep the original image paths |
| Export raster images | PNG, TIFF | 8 bits per component |
| Other exports | SVG, PDF, PPTX | Version 1.8 supports SVG export only |

Illustrator integration requires a separate Illustrator installation. **Use original data for quantification.** Check channel order, pixel size and scale bars before export. Check drafts and supporting files for private paths before sharing.

## Suggested citation

Tianhao Wang. *FluoPanel* (Version 1.8) [Computer software]. [GitHub](https://github.com/Boh04/FluoPanel)

In your Methods section, report the version you used. For example,

> We used FluoPanel 1.8 (Tianhao Wang, https://github.com/Boh04/FluoPanel) to merge fluorescence channels and arrange figure panels.

## Acknowledgements

We thank the developers and contributors of [Qt for Python](https://www.qt.io/qt-for-python), [NumPy](https://numpy.org/) and [imagecodecs](https://github.com/cgohlke/imagecodecs). Their work supports FluoPanel’s desktop interface, pixel processing and image decoding. We also thank the testers who shared feedback on channel display and microscopy file imports.

## Credits

**Boh** · Creator & Maintainer  
**ChatGPT (OpenAI)** · AI-assisted Development

Related project · [FluoQuant](https://github.com/Boh04/FluoQuant) for fluorescence quantification.

## License and feedback

Individuals and institutions may use FluoPanel free of charge. The application is closed source. Please link to this repository. Modification, resale and redistribution of the proprietary application require permission, subject to applicable law and third-party rights. See the [license in Chinese and English](LICENSE.txt) and [third-party notices](docs/NOTICE-Windows.txt).

For bug reports, include your operating system and FluoPanel versions, input format, steps and error message in [Issues](https://github.com/Boh04/FluoPanel/issues). Use synthetic examples and remove private paths or unpublished data before sharing.
