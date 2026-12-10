# BMD Studio

**A small Windows desktop tool for bone-density analysis of DXA / X-ray DICOM images.**
Open a scan → the tool auto-orients it, fixes the contrast, separates bone from soft
tissue, and lets you drag a box over any region to get numbers instead of a vague impression.

![Spine](assets/screenshot_spine.png)

## Download

Grab the latest build from **[Releases](../../releases/latest)** → `BMDStudio_v1.0_win64.zip` (34 MB).

Unzip anywhere and double-click `BMDStudio.exe`. No installer, no Visual C++ runtime required
(the OpenCV runtime is bundled and everything is statically linked).

```
BMDStudio.exe "path\to\scan.dcm"          # open a file
BMDStudio.exe --export "in.dcm" "out.png" # headless export
BMDStudio.exe --to-dcm "in.png" "out.dcm" # PNG -> DICOM
```

## What it does

| | |
|---|---|
| **Auto-orientation** | DXA strips are usually stored sideways; the scan is rotated upright automatically (manual 90° cycle also available). |
| **Adaptive windowing** | Percentile stretch + auto-gamma so low-contrast scans stay readable. |
| **Bone enhancement** | Soft tissue suppressed, trabecular detail boosted (multi-scale DoG), cortical bone compressed, CLAHE applied. |
| **Annotation preserved** | If the source image already carries an annotation line, it is recoloured green as an overlay instead of being recomputed or inpainted away. |
| **ROI measurement** | Drag a box over one vertebra / distal radius; the soft-tissue cutoff re-derives itself for that region. `Clear ROI` returns to the whole image. |
| **Metrics** | Bone pixel count, area ratio, mean attenuation, bone width, and a 0–100 BMD index. |
| **Export** | Annotated PNG + plain-text report. PNG→DICOM conversion keeps colour. |
| **Offline** | No network calls, no telemetry. |

## Supported input

* DICOM: uncompressed **Explicit-VR Little-Endian**, 8/16-bit, `MONOCHROME1`/`MONOCHROME2`,
  `RGB` with either planar configuration. JPEG-compressed and big-endian transfer syntaxes are rejected.
* Plain images: PNG, JPG, BMP, TIF (colour images become DICOM RGB).

## Built with

C++17 · Win32 (owner-drawn GDI+ controls, no Qt/MFC) · OpenCV 5.1 · MSVC 2019 · statically
linked (`/MT`). Browsing the source: `src/main.cpp` is the whole application, `build.bat` compiles it.

## Disclaimer

**Research use only (RUO).** The "BMD Index" is a 0–100 surrogate derived from image attenuation,
**not** a calibrated clinical bone mineral density value (mg/cm²). This software is not a medical
device and must not be used for diagnosis or treatment decisions.

## Licence

Free to try and evaluate. Commercial redistribution or OEM use requires written permission.
See `LICENSE.txt`.

---

## 中文简介

**BMD Studio** 是一个 Windows 桌面小工具,用来分析 DXA / X 光 DICOM 影像:自动转正、自适应拉对比度、
分离骨与软组织,在图上框选任意区域即可得到骨像素数、面积比、平均衰减、骨宽度和 0–100 的 BMD 指数,
并导出带标注的 PNG 和文本报告。全程离线,不需要 PACS,不需要安装运行库。

下载:[Releases](../../releases/latest) 里的 `BMDStudio_v1.0_win64.zip`,解压后双击 `BMDStudio.exe`。
程序自带 前臂 / 脊柱 / 髋部 三个示例。

> **仅供科研使用(RUO)。** “BMD 指数”是图像衰减推导的 0–100 替代指标,不是临床骨密度值,不得用于诊断。
