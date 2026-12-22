# FluoPanel quick guide

[Home](../README.md) · [中文详细指南](Guide.md)

## Language in the 1.7 preview

Open **FluoPanel → English** in the upper left. To switch back, choose **FluoPanel → 简体中文**. On first launch, Chinese system locales default to Simplified Chinese. Other locales default to English. FluoPanel remembers your choice and keeps your figure, field names and channel labels intact. Native file dialogs may follow the operating system language.

Each platform has one bilingual package. The Apple Silicon preview requires macOS 26 or later. It is unsigned, has not been notarized or tested on Mac hardware, and may be blocked by macOS. Use Command in place of Ctrl on Mac.

| Action | English (1.7) | 中文 |
| --- | --- | --- |
| Load simulated data | Try Demo | 试用示例 |
| Import files | Select Images | 选择图片 |
| Append to the figure | Add Fields | 添加多行 |
| Draw an inset | Draw ROI | 框选 ROI |
| Verify calibration | Scale Bar | 标尺 |
| Save work | Save Draft | 保存草稿 |
| Create files | Export | 导出 |

## Verify the download

Download the Windows ZIP and `SHA256SUMS.txt` from the same release. In PowerShell, open the download folder and run

```powershell
Get-FileHash -Algorithm SHA256 .\FluoPanel-1.6-Windows-x64.zip
```

Compare all 64 hash characters, ignoring case. If they differ, stop and check the source and version. A matching checksum confirms file consistency. This build has no digital signature.

## Try the demo

Extract the entire archive and run `FluoPanel.exe`. Click **试用示例** to open the demo. The left panel lists fields and channels. The right panel controls layout, colors and scale bars. Click **导出** to export to a folder.

![Simulated fields and matching close-ups exported from FluoPanel](../assets/example.png)

All fields and group names are synthetic. The overview bars represent 20 µm and the detail bars represent 5 µm.

## Load your images

1. Use registered channels. Match pixel dimensions, pixel spacing and Z depth across fields, and bit depth within each channel.
2. Select all files together. The last underscore separates the field and channel names. For example, `Mouse01_CA1_DAPI.tif` and `Mouse01_CA1_GFP.tif` form one row. Add the equivalent Mouse02 files for a second row.
3. If TIFF axes are missing, specify channels or Z planes according to the acquisition record. Z starts at 1. Use 0 for a maximum intensity projection per channel. RGB images keep their original colors by default.
4. Use **添加多行** (Ctrl+I) in the editor to append rows. Importing from the home screen starts a new layout.
5. Check channel order, colors and display limits. Additive merging can clip bright areas. Confirm µm/px for the current image under **标尺**. The scale calculation assumes square pixels.
6. Choose the ROI tool below the canvas and drag on the overview merge. Select a layout with close-ups. Adjust overview and detail scale bars separately.

For Leica LIF, select fields with matching acquisition settings. Choose one time point per import, starting at T = 1. Append the same file again to select a different time point. Check channel order because matching uses channel indices. For complex mosaics or multi-scene CZI and ND2, split the files in the acquisition software first.

## Save and share

Ctrl+S saves a `.merge` draft. Ctrl+O reopens it. Keep the original files at the same absolute paths. Legacy `.fluo` drafts are unsupported.

Choose PPTX to edit labels and scale bars separately. If a figure is too large, export one field at a time. If the effective resolution is low, reduce the printed size or use a higher-resolution original. Increasing export DPI cannot recover missing detail.

PNG and TIFF exports use 8 bits per component. Use originals for measurements. Before sharing, inspect drafts, JSON files, reports and Illustrator scripts for private paths.
