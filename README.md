<p align="center"><img src="assets/logo.png" width="72" alt="FluoPanel"></p>

<h1 align="center">FluoPanel</h1>

<p align="center">From fluorescence images to publication-ready figures.</p>
<p align="center">Stable 1.6 · Windows x64 · Chinese interface · Free to use · Developed by Boh</p>

[简体中文](README_ZH.md) · [Download](#download) · [Quick guide](docs/Guide_EN.md) · [Full-size example](assets/example.png) · [Release history](CHANGELOG.md)

**1.7 preview** · Switch between English and Simplified Chinese from the FluoPanel menu. The screenshot below shows the English interface with simulated data. The [current public download](https://github.com/Boh04/FluoPanel/releases) is 1.6 and uses Chinese only.

![FluoPanel showing three simulated fields with channel controls and layout settings](assets/interface-en.png)

Each overview shows DAPI, tdTomato, c-Fos and the merged image. The row below magnifies the same yellow box across all four panels. All images and group names are illustrative.

## Download

[Get the stable Windows release](https://github.com/Boh04/FluoPanel/releases/latest)

1. Open **Releases → FluoPanel 1.6 → Assets** in this repository. Choose `FluoPanel-1.6-Windows-x64.zip` (about 148 MiB). GitHub’s automatic Source code archives contain the documentation and images only.
2. Extract the entire ZIP. Open the FluoPanel folder and run `FluoPanel.exe`. Keep all accompanying files in place. Python is included.
3. Click **试用示例** (demo), then **导出** (export) to try a PNG without loading your own files.

This build is unsigned. Check the download source and [verify the SHA-256 checksum](docs/Guide_EN.md#verify-the-download).

## Building a figure

- Group single-channel files by name or choose fields and a time point from a Leica LIF file.
- Compare grayscale, original color and pseudocolor panels alongside a merge.
- Select an area on the merge to show corresponding details across channels. Set separate scale bars for overviews and close-ups.
- Save a `.merge` draft or export PNG, TIFF, SVG, PDF or PPTX. PowerPoint keeps labels, images, boxes and scale bars as separate objects. Illustrator integration requires a separate installation.

Inputs include TIFF, PNG, JPEG and Leica LIF. Single-scene CZI and ND2 support is experimental. Check channel order and calibration before export. PNG and TIFF outputs use 8 bits per component. Use the original data for quantification.

## License and feedback

Individuals and institutions may use FluoPanel free of charge. The application is closed source. Please link to this repository. Modification, resale and redistribution of the proprietary application require permission, subject to applicable law and third-party rights. See the [original license in Chinese](LICENSE.txt) and [third-party notices](docs/NOTICE-Windows.txt).

For bug reports, include the Windows and FluoPanel versions, input format, steps and error message in Issues. Use synthetic examples and remove private paths or unpublished data before sharing.
