<p align="center"><img src="assets/logo.png" width="72" alt="FluoPanel"></p>
<h1 align="center">FluoPanel</h1>
<p align="center"><a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.7"><img src="https://img.shields.io/github/downloads/Boh04/FluoPanel/v1.7/FluoPanel-1.7-Windows-x64.zip?style=flat-square&amp;label=v1.7%20downloads&amp;color=166da5" alt="v1.7 portable ZIP downloads"></a></p>
<p align="center">Arrange fluorescence channels, matched close-ups and scale bars in one figure you can edit in PowerPoint.</p>
<h3 align="center"><a href="https://github.com/Boh04/FluoPanel/releases/download/v1.7/FluoPanel-1.7-Windows-x64.zip">Download FluoPanel 1.7 Portable · Windows x64 · ZIP · 147 MB</a></h3>
<p align="center">Free to use · Extract the entire ZIP and run <code>FluoPanel.exe</code> · Python included</p>
<p align="center">
  <a href="README_ZH.md">简体中文</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="docs/Guide_EN.md">User guide</a> ·
  <a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.7">Release &amp; checksum</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Boh04/FluoPanel/issues">Issues</a>
</p>

## Example figure

[![Three simulated fields with DAPI, tdTomato, c-Fos and merged panels, each paired with a close-up](assets/example.png)](assets/example.png)

The images and group labels are simulated. Each row of close-ups shows the same yellow-boxed region across channels. Scale bars measure 20 μm in the overviews and 5 μm in the close-ups.

## Key features

- **Arrange multiple fields.** Group files by channel suffix or select fields and a time point from a Leica LIF file. Display each channel in grayscale, original color or pseudocolor.
- **Match close-ups across channels.** Draw a region of interest (ROI) once on the merge. FluoPanel shows the same area in every channel, with separate scale bars for overviews and close-ups.
- **Edit in PowerPoint.** Export a PPTX with separate labels, images, boxes and scale bars. Revise a label or move a scale bar without exporting the figure again.

## Interface

![FluoPanel with field and channel controls, a figure preview and layout settings](assets/interface-en.png)

Switch between English and Simplified Chinese in the **FluoPanel** menu without losing your layout or ROIs. [View the Chinese interface](assets/interface.png)

## Quick start

1. [Download the portable Windows ZIP](https://github.com/Boh04/FluoPanel/releases/download/v1.7/FluoPanel-1.7-Windows-x64.zip). This build is unsigned. [Verify the SHA-256 checksum](docs/Guide_EN.md#verify-the-download). GitHub’s **Source code** archives contain only repository documentation and images.
2. Extract the entire ZIP. Open the `FluoPanel` folder and run `FluoPanel.exe`. Keep all accompanying files in place.
3. Click **Try Demo**, then **Export**. Choose PNG to preview the figure or PPTX to try moving a scale bar in PowerPoint.

## File formats

| Task | Formats | Notes |
| --- | --- | --- |
| Import images | TIFF, PNG, JPEG, Leica LIF | Register single-channel images before import |
| Experimental import | CZI, ND2 | Single scenes only |
| Save a draft | `.merge` | Keep the original image paths |
| Export raster images | PNG, TIFF | 8 bits per component |
| Other exports | SVG, PDF, PPTX | Version 1.7 supports SVG export only |

Illustrator integration requires a separate Illustrator installation. **Use original data for quantification.** Check channel order, pixel size and scale bars before export. Check drafts and supporting files for private paths before sharing.

## Suggested citation

In your Methods section, give the version you used. For example,

> We used FluoPanel 1.7 (Boh, https://github.com/Boh04/FluoPanel) to merge fluorescence channels and arrange figure panels.

## License and feedback

Individuals and institutions may use FluoPanel free of charge. The application is closed source. Please link to this repository. Modification, resale and redistribution of the proprietary application require permission, subject to applicable law and third-party rights. See the [license in Chinese and English](LICENSE.txt) and [third-party notices](docs/NOTICE-Windows.txt).

For bug reports, include the Windows and FluoPanel versions, input format, steps and error message in [Issues](https://github.com/Boh04/FluoPanel/issues). Use synthetic examples and remove private paths or unpublished data before sharing.

