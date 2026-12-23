# FluoPanel quick guide

[Home](../README.md) · [中文详细指南](Guide.md)

## Language in 1.8

Open **FluoPanel → English** in the upper left. To switch back, choose **FluoPanel → 简体中文**. On first launch, Chinese system locales default to Simplified Chinese. Other locales default to English. FluoPanel remembers your choice and keeps your figure, field names and channel labels intact. Native file dialogs may follow the operating system language.

Both the Windows portable build and the Mac preview include both languages.

| Action | English (1.8) | 中文 |
| --- | --- | --- |
| Load simulated data | Try Demo | 试用示例 |
| Import files | Select Images | 选择图片 |
| Append to the figure | Add Fields | 添加多行 |
| Draw an inset | Draw ROI | 框选 ROI |
| Verify calibration | Scale Bar | 标尺 |
| Save work | Save Draft | 保存草稿 |
| Create files | Export | 导出 |

## Verify the download

Download the Windows ZIP and `SHA256SUMS.txt` from the [1.8 release](https://github.com/Boh04/FluoPanel/releases/tag/v1.8). In PowerShell, open the download folder and run

```powershell
Get-FileHash -Algorithm SHA256 .\FluoPanel-1.8-Windows-x64.zip
```

Compare all 64 hash characters, ignoring case. If they differ, stop and check the source and version. A matching checksum confirms file consistency. This build has no digital signature.

## Mac preview

Requires Apple Silicon and macOS 26 or later. Download the Mac ZIP and `SHA256SUMS.txt` from the same release. In Terminal, open the download directory and run `shasum -a 256 FluoPanel-1.8-macOS-arm64.zip`. Compare the result with the Mac entry.

Extract the ZIP, move `FluoPanel.app` to Applications and open it. This build is unsigned and unnotarized. macOS may block launch. Windows drafts store absolute paths, so reimport the original images when moving to Mac.

## Shortcuts and Illustrator files

| Action | Windows | Mac |
| --- | --- | --- |
| Add fields in the editor | Ctrl+I | ⌘I |
| Open a draft | Ctrl+O | ⌘O |
| Save a draft | Ctrl+S | ⌘S |
| Show or hide the sidebar | Ctrl+B | ⌘B |

If Illustrator does not open automatically, choose **File → Scripts → Other Script** in Illustrator. Open `Layout.jsx` in the folder for your export, then save the document under a new name.

- Windows — enter `%LOCALAPPDATA%\FluoPanel` in the File Explorer address bar.
- Mac — press ⇧⌘G in Finder and enter `~/Library/Application Support/FluoPanel/`.

## Try the demo

On Windows, extract the full ZIP and run `FluoPanel.exe`. On Mac, open `FluoPanel.app`. Click **Try Demo** on the home screen. The left panel lists fields and channels. The right panel controls layout, colors and scale bars. Click **Export** to export to a folder.

![Simulated fields and matching close-ups exported from FluoPanel](../assets/example.png)

All fields and group names are synthetic. The overview bars represent 20 µm and the detail bars represent 5 µm.

## Load your images

1. Use registered channels. For separate channel files, match pixel dimensions, pixel spacing and Z depth across fields, and bit depth within each channel.
2. Select all files together. The last underscore separates the field and channel names. For example, `Mouse01_CA1_DAPI.tif` and `Mouse01_CA1_GFP.tif` form one row. Add the equivalent Mouse02 files for a second row.
3. If TIFF axes are missing, specify channels or Z planes according to the acquisition record. Z starts at 1. Use 0 for a maximum intensity projection per channel. RGB images keep their original colors by default.
4. Use **Add Fields** (Ctrl+I / ⌘I) in the editor to append rows. Importing from the home screen starts a new layout.
5. Check channel order, colors and display limits. Additive merging can clip bright areas. Confirm µm/px for the current image under **Scale Bar**. The scale calculation assumes square pixels.
6. Choose the ROI tool below the canvas and drag on the overview merge. Select a layout with close-ups. Adjust overview and detail scale bars separately.

For Leica LIF, select fields with matching acquisition settings. Choose one time point per import, starting at T = 1. Append the same file again to select a different time point. Check channel order because matching uses channel indices. For complex mosaics or multi-scene CZI and ND2, split the files in the acquisition software first.

## Olympus VSI and ETS

Filter by VSI or ETS in the file picker. When a folder also contains other images, you can import just the VSI slides and their companion data. Windows now handles more paths containing Chinese characters. If opening fails, try an ASCII-only path and keep the slide and its matching folder together.

1. Open the `.vsi` file with the adjacent `_filename_` folder and its ETS files in place. **Select all compatible scenes** groups scenes with matching channel names and order, bit depth and Z count. Pixel dimensions can differ. Verify calibration separately for each scene.
2. For 16-bit images, auto contrast pools preview pixels across the selected fields. Each channel uses its own 0.1st and 99.9th percentiles as display limits. Export uses these limits and can clip extremes. For a dark figure, choose **Auto contrast · all channels**. To use full-resolution peaks for the current Z plane or projection, choose **Scan full images for shared Max**. Recalculate after adding fields if needed.
3. Synchronized ROIs keep their pixel dimensions and relative centers. Different pixel sizes can give different physical areas. Confirm µm/px for each field.
4. Only some standalone ETS layouts can be read. Verify channel identity and enter missing calibration from the acquisition record. FluoPanel omits scale bars without calibration. OIR, OIB and OIF are unsupported.

An 11-plane VSI stack was tested for plane selection and maximum intensity projection. Single and multiple time point imports have only been tested with simulated time series. Use original files for measurements.

## Save and share

Ctrl+S / ⌘S saves a `.merge` draft. Ctrl+O / ⌘O reopens it. FluoPanel 1.8 can reopen 1.6 drafts with Leica LIF field and time point selections. Keep the original files at the same absolute paths. Legacy `.fluo` drafts are unsupported.

Choose PPTX to edit labels and scale bars separately. If a figure is too large, export one field at a time. If the effective resolution is low, reduce the printed size or use a higher-resolution original. Increasing export DPI cannot recover missing detail.

PNG and TIFF exports use 8 bits per component. Use originals for measurements. Before sharing, inspect drafts, JSON files, reports and Illustrator scripts for private paths.
