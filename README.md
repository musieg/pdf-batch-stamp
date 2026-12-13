# PDF 批量加盖图章工具 / PDF Batch Stamp Tool

一款纯前端运行的 PDF 批量盖章工具：导入多个 PDF，加载你自己的图章 / 公章图片，拖拽定位后批量导出盖章后的 PDF（ZIP 打包，附导出日志）。所有文件处理都在浏览器本地完成，PDF 与印章图片不会上传到任何服务器。

A purely front-end PDF batch-stamping tool: import multiple PDFs, load your own stamp / seal images, position them by dragging, then export the stamped PDFs in batch (as a ZIP with an export log). All processing happens locally in your browser — your PDFs and seal images are never uploaded to any server.

> **重要 / Important**
>
> - 本工具**不内置任何印章图片**，也不生成印章文字。图章与公章图片均由使用者自行提供（推荐透明背景 PNG，也支持 JPG）。
> - This tool ships with **no seal image built in** and does not generate seal text. You supply your own stamp/seal images (transparent PNG recommended; JPG also works).
> - 请仅对你有权处理的文件加盖你有权使用的印章。图片式盖章不是密码学数字签名，不具备防篡改效力。
> - Only stamp documents you are authorized to process, with seals you are authorized to use. An image stamp is not a cryptographic digital signature and provides no tamper-evidence.

## 功能 / Features

- **批量导入 PDF**：一次导入多个 PDF（按钮选择或拖拽到页面），左侧文件列表切换，页面缩略图导航。
  Batch-import multiple PDFs (file picker or drag-and-drop), with a file list and page-thumbnail navigation.
- **图章 + 公章双章独立管理**：两套印章各自独立加载图片、设置位置、大小、旋转与透明度，互不干扰。
  Two independent stamps (e.g. a general stamp and an official seal), each with its own image, position, size, rotation, and opacity.
- **拖拽定位、所见即所得**：在预览画布上直接拖拽印章移动，拖拽四角手柄或用滑块 / 鼠标滚轮调整大小；预览缩放（10%–400%）不影响导出结果。
  Drag stamps directly on the preview canvas; resize via corner handles, sliders, or the mouse wheel. Preview zoom (10%–400%) does not affect the exported result.
- **智能空白区域检测（自动定位）**：分析页面像素白度，把印章放到较干净的空白区域，避开文字密集区与页面边缘；公章定位时会避开图章已占区域并偏向右下角。支持当前页定位与全部页面批量定位，结果建议人工复核微调。
  Smart blank-area detection: analyzes page whiteness to place stamps in clean blank areas, avoiding dense text and page margins; the seal avoids the stamp's area and prefers the bottom-right. Works for the current page or all pages at once; manual fine-tuning afterwards is recommended.
- **纸张物理尺寸一致模式（A3 / A4 / 自定义）**：切换纸张模式时自动换算印章相对比例，保证打印到 A3 或 A4 纸上时印章的实际物理尺寸（毫米）保持不变（默认约 44.6 mm）。
  Paper physical-size mode (A3 / A4 / Custom): switching paper size rescales the stamp ratio automatically so its printed physical size in millimetres stays the same (about 44.6 mm by default).
- **大小同步到全部**：一键把当前印章大小同步到所有文件的所有页面。
  One-click sync of the current stamp size to every page of every file.
- **随机旋转**：每个页面在设定范围内（±0°–30°）独立随机偏转，预览中可见、导出使用相同角度，模拟真实盖章的不完全对齐。
  Random rotation: each page gets an independent random tilt within the set range (±0°–30°); the preview shows it and export uses the same angle, mimicking real hand-stamping.
- **透明度与真实盖章效果**：透明度 30%–100% 可调；可开启油墨噪点 + 压力渐变效果，模拟油墨渗透与压力不均。
  Adjustable opacity (30%–100%) plus an optional realistic effect (ink noise + pressure gradient) simulating ink bleed and uneven pressure.
- **重叠检测**：图章与公章重叠时给出警告，导出日志中也会记录。
  Overlap detection warns when the two stamps overlap, and records it in the export log.
- **批量导出 ZIP**：导出全部文件或仅当前文件，ZIP 内含盖章后的 PDF（文件名加 `_stamped` 后缀）与一份导出日志（记录每页旋转角度、重叠警告等）。导出支持页面旋转（0° / 90° / 180° / 270°）自适应定位。
  Batch-export all files or just the current one as a ZIP containing the stamped PDFs (`_stamped` suffix) and an export log (per-page rotation angles, overlap warnings, etc.). Export adapts to page rotation (0° / 90° / 180° / 270°).
- **键盘快捷键**：`←` / `→` 上一页 / 下一页，`Home` / `End` 第一页 / 最后一页。
  Keyboard shortcuts: `←` / `→` for previous/next page, `Home` / `End` for first/last page.

详细用法见 [manual.html](manual.html)（中文使用说明，含纸张模式原理、常见问题）。
See [manual.html](manual.html) for the full user manual (in Chinese), including how the paper-size mode works and an FAQ.

## 技术栈 / Tech Stack

纯静态页面，无后端、无构建步骤。依赖库通过 CDN（cdnjs）加载：

Static pages only — no backend, no build step. Libraries are loaded from the cdnjs CDN:

| 库 / Library | 版本 / Version | 用途 / Purpose |
| --- | --- | --- |
| [pdf.js](https://mozilla.github.io/pdf.js/) | 3.11.174 | PDF 渲染预览、缩略图 / PDF rendering, preview, thumbnails |
| [pdf-lib](https://pdf-lib.js.org/) | 1.17.1 | PDF 读取、印章嵌入与导出 / Reading PDFs, embedding stamps, export |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | 批量导出 ZIP 打包 / ZIP packaging for batch export |
| [FileSaver.js](https://github.com/eligrey/FileSaver.js) | 2.0.5 | 触发浏览器下载 / Triggering browser downloads |

因为依赖库走 CDN，首次打开页面需要联网加载这些库；库加载完成后，PDF 与印章图片的处理全部在本地浏览器内完成，不会发送到任何服务器。加密或受保护的 PDF 可能无法处理。

Because the libraries come from a CDN, the first page load needs an internet connection to fetch them. After that, all PDF and seal-image processing happens locally in your browser and nothing is sent to any server. Encrypted or protected PDFs may not be processable.

## 如何运行 / How to Run

方式一：直接用浏览器打开 `index.html`（需联网加载 CDN 库，推荐 Chrome / Firefox / Edge 最新版）。

Option 1: Open `index.html` directly in your browser (internet needed for the CDN libraries; latest Chrome / Firefox / Edge recommended).

方式二：起一个本地静态服务器（更接近部署环境）：

Option 2: Serve it with a local static server (closer to a deployed setup):

```bash
cd pdf-batch-stamp
python3 -m http.server 8000
# 然后打开 http://localhost:8000/
# then open http://localhost:8000/
```

使用步骤简述：导入 PDF → 加载你自己的图章 / 公章图片 → 自动定位或手动拖拽微调 → 选择纸张模式 → 批量导出 ZIP。

Quick start: import PDFs → load your own stamp/seal images → auto-position or drag to fine-tune → pick a paper mode → batch-export the ZIP.

## 文件结构 / Files

```
.
├── index.html    # 工具主体（界面 + 全部逻辑）/ The tool itself (UI + all logic)
├── manual.html   # 中文使用说明 / User manual (Chinese)
├── README.md     # 本文件 / This file
├── LICENSE       # MIT 许可证 / MIT License
└── .gitignore
```

## 截图 / Screenshots

<!-- TODO: 在此添加界面截图 / Add UI screenshots here -->
_截图待补充。/ Screenshots to be added._

## 许可证 / License

[MIT](LICENSE) © Yan

第三方库（pdf.js、pdf-lib、JSZip、FileSaver.js）通过 CDN 加载，版权归其各自作者所有，遵循其各自的开源许可证。
Third-party libraries (pdf.js, pdf-lib, JSZip, FileSaver.js) are loaded via CDN and remain under their respective open-source licenses.
