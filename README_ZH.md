<p align="center"><img src="assets/logo.png" width="72" alt="FluoPanel"></p>

<h1 align="center">FluoPanel</h1>

<p align="center">把多通道荧光图像排成一张带标尺和局部放大图的科研插图</p>
<p align="center">Windows x64 · 1.6 · 中文界面 · 免费使用 · Developed by Boh</p>

[English](README.md) · [下载与启动](#下载与启动) · [使用指南](docs/Guide.md) · [示例大图](assets/example.png) · [版本记录](CHANGELOG.md)

**1.7 预览** · 在左上角 FluoPanel 菜单切换简体中文和英文。[查看英文界面](assets/interface-en.png)。[当前公开下载](https://github.com/Boh04/FluoPanel/releases)仍为 1.6 中文版。

![FluoPanel 1.6 的排版界面，显示三个模拟视野、通道列表和布局设置](assets/interface.png)

上图使用内置模拟数据。每个视野的第一行依次显示 DAPI、tdTomato、c-Fos 和合并图，第二行放大黄框内的同一区域。组名仅用于演示。

## 下载与启动

1. 打开本仓库的 **Releases → FluoPanel 1.6 → Assets**，下载 `FluoPanel-1.6-Windows-x64.zip`（约 148 MiB）。GitHub 自动生成的 Source code 压缩包只含本仓库的说明和图片。
2. 将整个 ZIP 解压到本地，进入 `FluoPanel` 文件夹，双击 `FluoPanel.exe`。无需安装 Python，请保留同目录下的所有文件。
3. 点击 **试用示例**，再点击右上角的 **导出**，即可先用模拟图试做一张 PNG。

此版本未进行数字签名。请核对下载来源，按[校验说明](docs/Guide.md#下载校验)检查 SHA-256。

## 从导入到出图

| 任务 | 操作 |
| --- | --- |
| 同时排多个视野 | 用文件名末尾的通道名分组，或从 Leica LIF 中选择视野和时间点。 |
| 比较不同通道 | 切换灰度、原色或伪彩，调整显示范围，检查合并图。 |
| 展示局部细节 | 在 Merge 图框选 ROI，各通道显示对应区域。全景和局部图可分别设置标尺。 |
| 继续编辑 | 保存 `.merge` 草稿，或导出 PPTX，在 PowerPoint 中单独调整文字、图片、选框和标尺。 |

支持 TIFF、PNG、JPEG 和 Leica LIF。CZI、ND2 仅提供试验性的单场景读取。可导出 PNG、TIFF、SVG、PDF 和 PPTX。联动 Illustrator 需另行安装该软件。

**定量分析请使用原图。** 导出的 PNG 和 TIFF 每个颜色分量为 8 位。请核对通道顺序、像素尺寸与标尺。草稿和导出目录中的辅助文件可能含本机路径，分享前请检查。

## 许可与反馈

FluoPanel 是免费闭源软件。个人与机构均可免费使用。请分享本仓库链接，未经授权请勿转载安装包、修改或销售主程序。详见[免费使用许可](LICENSE.txt)和[第三方声明](docs/NOTICE-Windows.txt)。随包提供的第三方源码按各自许可授权。

遇到问题可在 Issues 提交 Windows 版本、软件版本、文件格式、复现步骤和错误提示。请优先使用模拟数据，去除截图中的个人信息和未公开的实验内容。
