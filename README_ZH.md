<p align="center"><img src="assets/logo.png" width="72" alt="FluoPanel"></p>
<h1 align="center">FluoPanel</h1>
<p align="center"><a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.7"><img src="https://img.shields.io/github/downloads/Boh04/FluoPanel/v1.7/FluoPanel-1.7-Windows-x64.zip?style=flat-square&amp;label=v1.7%20downloads&amp;color=166da5" alt="1.7 便携版下载次数"></a></p>
<p align="center">将多通道荧光图像排成带标尺和局部放大图的组图，导出后仍可在 PowerPoint 中逐项编辑。</p>
<h3 align="center"><a href="https://github.com/Boh04/FluoPanel/releases/download/v1.7/FluoPanel-1.7-Windows-x64.zip">下载 FluoPanel 1.7 便携版 · Windows x64 · ZIP · 147 MB</a></h3>
<p align="center">免费使用 · 完整解压后运行 <code>FluoPanel.exe</code> · 无需安装 Python</p>
<p align="center">
  <a href="README.md">English</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="docs/Guide.md">使用指南</a> ·
  <a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.7">发布页与校验文件</a> ·
  <a href="CHANGELOG.md">版本记录</a> ·
  <a href="https://github.com/Boh04/FluoPanel/issues">问题反馈</a>
</p>

## 组图示例

[![模拟数据组图，依次展示 DAPI、tdTomato、c-Fos 和合并图，各视野下方为黄框区域的放大图](assets/example.png)](assets/example.png)

图像和组名均为模拟示例。每个视野下方展示同一黄框区域在各通道中的细节。全景标尺为 20 μm，局部标尺为 5 μm。

## 主要功能

- **多视野排版**　按文件名末尾的通道名分组，或从 Leica LIF 中选择多个视野和一个时间点。各通道可分别设置灰度、原色或伪彩。
- **同步放大**　在合并图中框选一次 ROI，即可对照各通道的相同区域。全景和局部图可分别设置标尺。
- **可编辑的 PowerPoint**　导出 PPTX 后，文字、图片、选框和标尺都是独立对象。修改图注或移动标尺时，无需重新导出整张图。

## 软件界面

![FluoPanel 中文界面，左侧为视野和通道，中间为组图预览，右侧为排版设置](assets/interface.png)

在左上角 **FluoPanel** 菜单切换简体中文和英文，当前排版和选框会保留。[查看英文界面](assets/interface-en.png)

## 快速上手

1. [下载 Windows 便携版](https://github.com/Boh04/FluoPanel/releases/download/v1.7/FluoPanel-1.7-Windows-x64.zip)。本版未签名，请按[下载校验说明](docs/Guide.md#下载校验)核对 SHA-256。GitHub 的 **Source code** 压缩包仅含仓库文档和图片。
2. 完整解压，进入 `FluoPanel` 文件夹，双击 `FluoPanel.exe`。请保留同目录下的所有文件。
3. 点击 **试用示例**，再点击 **导出**。选择 PNG 查看成图，或选择 PPTX 在 PowerPoint 中试着移动标尺。

## 文件格式

| 用途 | 格式 | 说明 |
| --- | --- | --- |
| 导入图像 | TIFF、PNG、JPEG、Leica LIF | 单通道图像请先配准 |
| 试验性导入 | CZI、ND2 | 仅支持单场景 |
| 保存草稿 | `.merge` | 请保留原图路径 |
| 导出位图 | PNG、TIFF | 每个颜色分量为 8 位 |
| 导出其他格式 | SVG、PDF、PPTX | 1.7 支持导出 SVG，暂不支持导入 SVG |

联动 Illustrator 需另行安装该软件。**定量分析请使用原始数据。** 导出前核对通道顺序、像素尺寸与标尺。分享草稿和辅助文件前请检查本机路径。

## 引用示例

可在论文方法部分注明实际使用的版本，例如

> 使用 FluoPanel 1.7（Boh，https://github.com/Boh04/FluoPanel ）完成荧光图像的通道合并与组图排版。

## 许可与反馈

FluoPanel 是免费闭源软件。个人与机构均可免费使用。请分享本仓库链接，未经授权请勿转载安装包、修改或销售主程序。详见[中英文免费使用许可](LICENSE.txt)和[第三方声明](docs/NOTICE-Windows.txt)。随包提供的第三方源码按各自许可授权。

遇到问题可在 [Issues](https://github.com/Boh04/FluoPanel/issues) 提交 Windows 版本、软件版本、文件格式、复现步骤和错误提示。请优先使用模拟数据，去除截图中的个人信息和未公开的实验内容。

