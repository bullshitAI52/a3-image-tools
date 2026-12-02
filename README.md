# a3-image-tools（A3 / 图片处理工具集）

面向试卷与图片处理的浏览器工具集（导航页标题为「智能图像处理工坊」），包含三个独立小工具和一套 Python 切图后端。

## 主要功能

- **A3 试卷拆分为 A4**（`exam-slice.html`）：把 A3 幅面的试卷图片拆成可打印的 A4 页面。
- **图片拼图 & 切割**（`image-slice.html`）：图片拼接与按需切割。
- **PDF 精细切割**（`pdf-slice.html`）：对 PDF 页面做精细切割，切割配置可保存与加载。
- **工具导航页**（`index.html`）：三个工具的入口汇总。
- 附带 Python 后端：`skill/` 与 `skill_backend/`（含 OpenCV 切图脚本），供技能化调用时处理图片与 PDF。

## 使用方式

用浏览器打开 `index.html` 进入工具集，再打开各工具页面使用；网页工具在浏览器本地处理，不用装服务器。

## 文件说明

`index.html` 为工具导航页，`exam-slice.html` / `image-slice.html` / `pdf-slice.html` 分别为试卷拆分、图片拼切、PDF 切割工具，`skill/` 与 `skill_backend/` 为 Python 切图后端脚本。
