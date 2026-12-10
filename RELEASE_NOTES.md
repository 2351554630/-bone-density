# BMD Studio v1.0 — first public build

A Windows desktop tool for bone-density analysis of DXA / X-ray DICOM images.

## Highlights

- **Opens DICOM and plain images** — uncompressed explicit-VR LE, 8/16-bit, MONOCHROME1/2, RGB (any planar config); PNG/JPG/BMP/TIF.
- **Auto-orientation** — DXA strips are rotated upright automatically, with a manual `Rotate 90` cycle.
- **Adaptive windowing** — percentile stretch + auto-gamma, so low-contrast scans stay readable.
- **Bone enhancement** — soft-tissue suppression, multi-scale trabecular boost, cortical compression, CLAHE.
- **Annotation preserved** — existing annotation lines are recoloured green as an overlay, not recomputed or inpainted away.
- **Drag-to-measure ROI** — the soft-tissue cutoff re-derives itself for the selected region; `Clear ROI` restores the whole-image measurement.
- **Metrics** — bone pixels, area ratio, mean attenuation, bone width, 0–100 BMD index.
- **Export** — annotated PNG + plain-text report; PNG→DICOM keeps colour (8-bit RGB or 16-bit mono).
- **No install, no runtime** — statically linked, OpenCV bundled. Fully offline.

## Download

`BMDStudio_v1.0_win64.zip` (34 MB) — unzip, double-click `BMDStudio.exe`.

Three samples are included: Forearm, Spine, Hip.

## Changes since internal builds

- `Clear ROI` now visibly resets the measurement (slider snaps back to the whole-image cutoff) and is greyed out when no ROI is active.
- `Hip B` button removed; the sample row is now three equal-width buttons.
- Report panel scrolls again, and the on-canvas hint no longer gets clipped.

## Known limitations

- JPEG-compressed and big-endian DICOM transfer syntaxes are rejected on purpose (would need a JPEG decoder in the pipeline).
- The BMD index is a relative surrogate, **not** a calibrated clinical value. Research use only.

---

## 中文

**BMD Studio v1.0** 首个公开版本。打开 DXA / X 光 DICOM 后自动转正、自适应拉对比度、分离骨与软组织,
在图上框选即可得到骨像素数、面积比、平均衰减、骨宽度与 0–100 BMD 指数,并导出带标注 PNG 和文本报告。
免安装、免运行库、全程离线。压缩包内附 前臂 / 脊柱 / 髋部 三个示例。

本版改动:`Clear ROI` 现在会明显重置测量(滑块回弹到全图阈值),无 ROI 时自动置灰;移除 `Hip B`
按钮;报告面板恢复滚动,画布提示文字不再被裁切。

> 仅供科研使用(RUO),“BMD 指数”不是临床骨密度值,不得用于诊断。
