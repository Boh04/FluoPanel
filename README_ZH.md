<p align="center"><img src="assets/logo.png" width="72" alt="FluoPanel"></p>
<h1 align="center">FluoPanel</h1>
<p align="center">将多通道荧光图像排成带标尺和局部放大图的组图，导出后仍可在 PowerPoint 中逐项编辑。</p>
<table align="center">
<tr>
<th align="center"><a href="https://github.com/Boh04/FluoPanel/releases/download/v1.8/FluoPanel-1.8-Windows-x64.zip">下载 Windows 版</a></th>
<th align="center"><a href="https://github.com/Boh04/FluoPanel/releases/download/v1.8/FluoPanel-1.8-macOS-arm64.zip">下载 Mac 版</a></th>
</tr>
<tr>
<td align="center">1.8 便携版 · 178 MiB<br>Windows x64</td>
<td align="center">1.8 测试版 · 195 MiB<br>Apple Silicon · macOS 26+</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.8"><img src="https://img.shields.io/github/downloads/Boh04/FluoPanel/v1.8/FluoPanel-1.8-Windows-x64.zip?label=Windows+downloads&amp;color=166da5&amp;style=flat-square" alt="Windows 下载次数"></a></td>
<td align="center"><a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.8"><img src="https://img.shields.io/github/downloads/Boh04/FluoPanel/v1.8/FluoPanel-1.8-macOS-arm64.zip?label=Mac+downloads&amp;color=08776b&amp;style=flat-square" alt="Mac 下载次数"></a></td>
</tr>
</table>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="docs/Guide.md">使用指南</a> ·
  <a href="https://github.com/Boh04/FluoPanel/releases/tag/v1.8">发布页与校验文件</a> ·
  <a href="CHANGELOG.md">版本记录</a> ·
  <a href="https://github.com/Boh04/FluoPanel/issues">问题反馈</a>
</p>

**1.8 新增 [Olympus VSI 导入](docs/Guide.md#olympus-vsi-与-ets)**。保留配套 ETS 目录，打开 VSI 主文件，即可将尺寸不同的兼容视野排在一起，分别校准标尺。

![移动合并图中的黄框，四张局部图同步更新](assets/roi-sync.gif)

在合并图上移动黄框，下排就会显示各通道中同一位置的细节。动图使用模拟图像，展示 4 倍局部放大效果。[另看三视野组图示例](assets/example.png)

## 主要功能

- **Olympus 切片**　可将不同尺寸的兼容 VSI 视野放在同一张画布上，分别校准标尺。16 位图像默认开启自动对比度，所选视野按通道共用显示范围。
- **多视野排版**　按文件名末尾的通道名分组，或从 Leica LIF 中选择多个视野和一个时间点。各通道可分别设置灰度、原色或伪彩。
- **同步放大**　在合并图中框选一次 ROI，即可对照各通道的相同区域。全景和局部图可分别设置标尺。
- **可编辑的 PowerPoint**　导出 PPTX 后，文字、图片、选框和标尺都是独立对象。修改图注或移动标尺时，无需重新导出整张图。

### 跨通道同步圈注

在合并图上圈出一个位置，就能对照各单通道在该处的信号。下图为模拟演示。

![左侧合并图上的三个圈注依次出现在各单通道的对应位置](assets/linked-marks.gif)

## 组图示例

[![模拟数据组图，依次展示 DAPI、tdTomato、c-Fos 和合并图，各视野下方为黄框区域的放大图](assets/example.png)](assets/example.png)

图像和组名均为模拟示例。每个视野下方展示同一黄框区域在各通道中的细节。全景标尺为 20 μm，局部标尺为 5 μm。

## 软件界面

![FluoPanel 中文界面，左侧为视野和通道，中间为组图预览，右侧为排版设置](assets/interface.png)

在左上角 **FluoPanel** 菜单切换简体中文和英文，当前排版和选框会保留。[查看英文界面](assets/interface-en.png)

## 快速上手

**Windows x64 便携版**

1. [下载 Windows 便携版](https://github.com/Boh04/FluoPanel/releases/download/v1.8/FluoPanel-1.8-Windows-x64.zip)。本版未签名，请按[下载校验说明](docs/Guide.md#下载校验)核对 SHA-256。GitHub 的 **Source code** 压缩包仅含仓库文档和图片。
2. 完整解压，进入 `FluoPanel` 文件夹，双击 `FluoPanel.exe`。请保留同目录下的所有文件。

**Mac 测试版**

1. [下载 Mac ZIP](https://github.com/Boh04/FluoPanel/releases/download/v1.8/FluoPanel-1.8-macOS-arm64.zip)，按[Mac 校验说明](docs/Guide.md#mac-测试版)核对 SHA-256。仅适用于 Apple Silicon 和 macOS 26 或更高版本。
2. 解压后将 `FluoPanel.app` 拖入“应用程序”并打开。测试版未经 Apple 开发者签名和公证，系统可能阻止启动。尚未在 Mac 真机验证。

**首次导出**

点击 **试用示例**，再点击 **导出**。选择 PNG 查看成图，或选择 PPTX 在 PowerPoint 中试着移动标尺。

## 文件格式

| 用途 | 格式 | 说明 |
| --- | --- | --- |
| 导入图像 | TIFF、PNG、JPEG、Leica LIF | 单通道图像请先配准 |
| Olympus 切片 | VSI 与配套 ETS、部分独立 ETS | 保留配套目录，核对通道名称和像素尺寸 |
| 试验性导入 | CZI、ND2 | 仅支持单场景 |
| 保存草稿 | `.merge` | 请保留原图路径 |
| 导出位图 | PNG、TIFF | 每个颜色分量为 8 位 |
| 导出其他格式 | SVG、PDF、PPTX | 1.8 支持导出 SVG，暂不支持导入 SVG |

联动 Illustrator 需另行安装该软件。**定量分析请使用原始数据。** 导出前核对通道顺序、像素尺寸与标尺。分享草稿和辅助文件前请检查本机路径。

## 引用示例

Tianhao Wang. *FluoPanel*（1.8 版）[计算机软件]。[GitHub](https://github.com/Boh04/FluoPanel)

论文方法部分可参考以下写法，请注明实际使用的版本。

> 使用 FluoPanel 1.8（Tianhao Wang，https://github.com/Boh04/FluoPanel ）完成荧光图像的通道合并与组图排版。

## 致谢

感谢 [Qt for Python](https://www.qt.io/qt-for-python)、[NumPy](https://numpy.org/) 和 [imagecodecs](https://github.com/cgohlke/imagecodecs) 的开发者与贡献者。FluoPanel 借助这些项目构建桌面界面、处理像素数组并解码图像。感谢为显微镜文件导入和通道显示提供反馈的测试者。

## 署名

**Boh** · 创建与维护  
**ChatGPT (OpenAI)** · AI 辅助开发

配套定量分析工具 [FluoQuant](https://github.com/Boh04/FluoQuant)

## 许可与反馈

FluoPanel 是免费闭源软件。个人与机构均可免费使用。请分享本仓库链接，未经授权请勿转载便携包、修改或销售主程序。详见[中英文免费使用许可](LICENSE.txt)和[第三方声明](docs/NOTICE-Windows.txt)。随包提供的第三方源码按各自许可授权。

遇到问题可在 [Issues](https://github.com/Boh04/FluoPanel/issues) 提交操作系统版本、软件版本、文件格式、复现步骤和错误提示。请优先使用模拟数据，去除截图中的个人信息和未公开的实验内容。
