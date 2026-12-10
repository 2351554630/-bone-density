# 发布与接单材料包

本文件是给你自己看的操作手册，**不要**放进要发布的仓库（或放进仓库也删掉这一节）。

---

## 0. 目录约定

```
D:\BMDStudio\site\                ← 这个目录 = GitHub 仓库根 = GitHub Pages 站点
  index.html                      落地页（中英切换，纯静态）
  README.md                       仓库首页
  RELEASE_NOTES.md                Release 说明（发布时粘到 GitHub）
  LICENSE.txt                     许可 + RUO 免责
  .nojekyll                       让 Pages 不要跑 Jekyll
  assets\                         截图（从 dist 复制过来）
    screenshot_spine.png
    screenshot_forearm.png
    screenshot_hip.png

D:\BMDStudio\dist\
  BMDStudio_v1.0\                 解压即用的程序目录
  BMDStudio_v1.0_win64.zip        ← 上传到 GitHub Release 的文件（34 MB）
```

发布前必须替换的占位符（两处）：

| 位置 | 现在的内容 | 改成 |
|---|---|---|
| `index.html` 里 `id="dl"` 的 href | `https://github.com/USERNAME/BMDStudio/releases/latest` | 你的真实仓库地址 |
| `index.html` + `LICENSE.txt` 里的邮箱 / 作品集链接 | `your.email@example.com` / `Fiverr profile` / `Upwork profile` | 你的真实联系方式 |

---

## 1. 上传到 GitHub（约 10 分钟）

### 1.1 建仓库
1. 打开 https://github.com/new
2. Repository name 填 `BMDStudio`（或 `bmd-studio`）
3. 选 **Public**，**不要**勾 Add a README（本地已经有了）
4. Create repository

### 1.2 推本地代码

仓库根目录用 `D:\BMDStudio\site`。在终端里：

```powershell
cd D:\BMDStudio\site
git init
git add .
git commit -m "BMD Studio v1.0 - landing page, docs, screenshots"
git branch -M main
git remote add origin https://github.com/你的用户名/BMDStudio.git
git push -u origin main
```

第一次 push 会弹 VS Code / 浏览器授权，登录你自己的 GitHub 账号即可。

### 1.3 发 Release（放 34 MB 的 zip）
1. 仓库页 → 右侧 **Releases** → **Create a new release**
2. Tag: `v1.0`，Target: `main`，Title: `BMD Studio v1.0`
3. 描述框把 `RELEASE_NOTES.md` 的内容整段粘进去
4. 下方 **Attach binaries** → 选 `D:\BMDStudio\dist\BMDStudio_v1.0_win64.zip`
5. **Publish release**
6. 发布完成后，把 release 附件链接（右键 Download → 复制链接）填回 `index.html` 的 `#dl`，再 commit 一次

### 1.4 开 GitHub Pages（免费托管落地页）
1. 仓库 → **Settings** → **Pages**
2. Source: **Deploy from a branch** → Branch: `main` / `/ (root)` → Save
3. 等 1~2 分钟，访问 `https://你的用户名.github.io/BMDStudio/`

**这个 Pages 地址就是你要发出去的作品集链接。**

---

## 2. 发布页文案（可直接复制）

### 2.1 英文（GitHub Release / Fiverr gig 描述 / Reddit）

> **BMD Studio — bone density analysis for DXA and X-ray DICOM, on Windows**
>
> I kept running into the same problem: DXA scans arrive as sideways strips with an
> annotation line burnt into the pixels, and every general-purpose viewer turns the
> trabecular detail into grey mush. So I wrote a small offline tool that does one job.
>
> • Opens DICOM (uncompressed explicit-VR LE, 8/16-bit, MONOCHROME1/2, RGB) and PNG/JPG/BMP/TIF
> • Rotates DXA strips upright automatically
> • Percentile + auto-gamma windowing, so low-contrast scans stay readable
> • Bone enhancement: soft tissue suppressed, trabeculae boosted, cortex compressed
> • Keeps the source annotation line and recolours it green instead of redrawing it
> • Drag a box over one vertebra or the distal radius → bone pixels, area ratio, mean
>   attenuation, bone width, and a 0–100 BMD index
> • Exports an annotated PNG plus a text report
> • Single zip, no installer, no VC++ runtime, no network access at all
>
> Research use only — the index is a relative surrogate, not a clinical mg/cm² value.
>
> Windows 10/11 x64 · 34 MB · samples included (forearm / spine / hip)
>
> *If your data looks nothing like the samples, I do custom builds — send me one
> anonymised file and the measurement you need.*

### 2.2 中文（发给国内客户 / 朋友圈 / 群里）

> **BMD Studio —— 骨密度影像分析小工具(Windows)**
>
> 做 DXA / X 光骨密度分析的痛点是:图是横着存的,标注线糊在像素里,普通看图软件一放大就全是灰。
> 我写了个只干一件事的离线小工具:
>
> · 直接开 DICOM(非压缩 explicit-VR LE,8/16bit,MONOCHROME1/2,RGB)和 PNG/JPG/BMP/TIF
> · DXA 横图自动转正,也能手动 90° 旋转
> · 分位数 + 自适应 gamma 拉对比度,低对比度片子也看得清
> · 骨增强:软组织压制、骨小梁增强、皮质骨压缩
> · **保留原图标注线**,染成绿色叠加显示,不重画、不抹掉
> · 在图上拖一个框(某节椎体 / 桡骨远端),立刻给出骨像素数、面积比、平均衰减、骨宽度、0–100 BMD 指数
> · 导出带标注 PNG + 文本报告
> · 单压缩包,免安装、免 VC++ 运行库、**全程不联网**
>
> 仅供科研使用,BMD 指数是相对替代指标,不是临床 mg/cm² 值。
>
> Win10/11 x64 · 34 MB · 自带前臂/脊柱/髋部三个示例
>
> 你的数据跟示例差很多?可以按你的数据定制,给我一个脱敏样本和你要测的指标就行。

---

## 3. 60 秒录屏分镜脚本

工具建议:OBS(免费)或 Windows 自带 `Win + G`。分辨率 1280×720 以上,窗口最大化,鼠标移动放慢。

| 时间 | 画面 | 操作 | 字幕(建议中英各一行) |
|---|---|---|---|
| 0:00–0:04 | 桌面 | 双击 `BMDStudio.exe` | BMD Studio —— 一个只干一件事的工具 |
| 0:04–0:09 | 空界面 | 鼠标缓慢划过左侧参数区 | 打开即用，无需配置 |
| 0:09–0:15 | 点 **Spine** | 图像淡入，绿色标注线出现 | 自动转正 + 自动拉对比度 |
| 0:15–0:21 | 拖 **Soft-tissue cutoff** 滑块 | 从低往高拖，软组织一块块消失 | 一个滑块，骨与软组织分离 |
| 0:21–0:27 | 点 **Raw / Normalized / Enhanced** | 三个视图来回切 2 轮 | 原始 → 归一 → 增强，同一张图三种看法 |
| 0:27–0:35 | 在图像上拖框 | 从椎体左上拖到右下，橙框出现，右下数字跳变 | 框一下，只测你关心的那块 |
| 0:35–0:40 | 点 **Clear ROI** | 框消失，滑块回弹，数字恢复全图 | 一键恢复全图测量 |
| 0:40–0:47 | 点 **Forearm** 和 **Hip** | 各停 2 秒 | 脊柱 / 前臂 / 髋部，开箱即用 |
| 0:47–0:54 | 点 **Export PNG** | 弹出保存框，保存到桌面，回到程序 | 导出带标注图 + 文本报告 |
| 0:54–1:00 | 切到桌面看导出的 PNG | 双击 PNG | 报告直接能贴进 PPT / 论文 |

录完压成 mp4,放 GitHub Release 描述里(或单独传 YouTube unlisted / B 站),链接贴到落地页 `#hire` 区块。

---

## 4. 三张截图的使用说明

| 文件 | 内容 | 用在哪 |
|---|---|---|
| `screenshot_spine.png` | 脊柱,绿色标注线最完整、对比最强 | **第一张**,落地页首图、Fiverr gig 封面、Release 头图 |
| `screenshot_forearm.png` | 前臂桡骨远端 | 第二张,客户最熟的位置(骨质疏松筛查常规部位) |
| `screenshot_hip.png` | 髋部,无预画 ROI 自动分割 | 第三张,证明"没有标注线也能用" |

截图规范:
- 三张都保持**同一个窗口尺寸**,切换示例后立刻截,保证界面一致
- 不要让鼠标停在截图里(截图前把鼠标移出窗口)
- 首图不要裁掉右侧参数区,客户要看得到"可调"

重新截图的方法(程序开着的情况下):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "D:\BMDStudio\tools\shot_now.ps1"
```

---

## 5. 接单动作清单(发布完之后)

1. **GitHub Pages 链接** → 填进 Fiverr / Upwork 的 portfolio、知乎/小红书简介、微信群名片
2. **Fiverr gig** 标题模板:
   `I will build a custom DICOM / medical image analysis tool in C++`
3. **第一封外联信**(发给影像科医生 / 科研课题组 / 医疗器械小厂):
   > 你好,我做医学影像的小工具开发。附件里的 BMD Studio 是我做的一个样例(骨密度分析,离线,Win 可用)。
   > 如果你手上有需要"批量处理 / 自动测量 / 出报告"的影像数据,可以发我一个脱敏样本,我免费跑一遍给你看结果。
4. **定价参考**:单功能小工具 800–3000 元 / 批量脚本 500–1500 元 / 带 GUI 的完整工具 3000–8000 元,交期 3–7 天
