# FluoPanel

[English](README.md) · [中文主页](README_ZH.md)

## 1.8 · Windows x64 + macOS preview

- Filter by VSI or ETS in the file picker. When a folder also contains other images, you can import just the VSI slides and their companion data. Windows now handles more paths containing Chinese characters.
- 文件选择框可单独筛选 VSI 或 ETS。文件夹中同时有 VSI 和其他图片时，可选择只导入 VSI 及配套数据。Windows 改进了对中文路径的支持。
- Mac preview for Apple Silicon, macOS 26+. Mac 测试版仅适用于 Apple Silicon，需 macOS 26 或更高版本。

- Open Olympus VSI with companion ETS files and selected standalone ETS layouts. Combine compatible fields of different sizes, calibrate each field and apply shared channel display limits.
- 支持 Olympus VSI 与配套 ETS 及部分独立 ETS。可同时导入不同尺寸的兼容视野，逐行校准标尺。16 位 Olympus 图像默认开启自动对比度。
- [English guide](docs/Guide_EN.md#olympus-vsi-and-ets) · [中文指南](docs/Guide.md#olympus-vsi-与-ets)

## 1.7 · Windows x64

- Switch between English and Simplified Chinese without closing the figure. FluoPanel remembers the language for the next session.
- 通过左上角 FluoPanel 菜单切换语言，保留未保存的排版、ROI、通道设置与自定义名称。
- [English interface](assets/interface-en.png) · [English guide](docs/Guide_EN.md) · [中文指南](docs/Guide.md)

## 1.6 · Windows x64

- Leica LIF 可按规格筛选多个视野。时间序列每次选择一个时间点，再次添加同一文件可比较其他时间点。
- 在当前画布添加多行，沿用通道设置、间距和标尺。新增行的选框与标注默认留空。
- 1.6 和 1.7 均可打开含 LIF 视野或时间点选择的 1.6 草稿。旧版 `.fluo` 文件不受支持。

## Version notes

- Filter Leica LIF fields by acquisition settings. Select one time point per import and add the same file again to compare other time points.
- Append rows with the current channel settings, spacing and scale bars. New rows start without boxes or annotations.
- Versions 1.6 and 1.7 can reopen 1.6 drafts with LIF field or time point selections. Legacy `.fluo` files are unsupported.
