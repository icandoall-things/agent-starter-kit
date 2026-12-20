---
name: markitdown
description: 读 PDF / Word / Excel / PPT / EPUB 等非纯文本文档时使用——尤其是数据手册、规格书、论文、报告这类 PDF。把文档转成结构化 Markdown 存到磁盘，再用 Grep 搜索定位、只读需要的片段，避免整份文档灌进上下文。当用户提到「数据手册」「datasheet」「规格书」「PDF」「这个文档里」「查一下手册」或给出 .pdf/.docx/.xlsx/.pptx/.epub 路径时使用。
---

# markitdown：文档转 Markdown + 低成本检索

## 为什么需要它

把整本 PDF 直接读进上下文又贵又乱，表格还会被压扁。正确做法是先用 markitdown 转成 Markdown 文件存到磁盘，再用 Grep 定位关键词，只读相关段落。

## 前提

安装 markitdown 命令行工具（Python 3.10+）：

```powershell
pip install "markitdown[all]" -i https://pypi.tuna.tsinghua.edu.cn/simple
```

验证：

```powershell
markitdown --help
```

## 标准工作流

### 第 1 步：转换成 Markdown，落盘到临时目录

```powershell
$out = Join-Path $env:TEMP "md-cache"
New-Item -ItemType Directory -Force $out | Out-Null
markitdown "源文件.pdf" -o "$out\源文件.md"
```

- 不要在终端直接裸跑 `markitdown x.pdf`，那会把全文打到屏幕上灌进上下文。
- 转换结果放在 `%TEMP%\md-cache\`，不要放到项目文件夹里。
- 转换失败或输出为空：可能是扫描件/图片型 PDF，告诉用户需要 OCR 或截图识别。

### 第 2 步：先搜索，再切片读

1. 用 Grep 在生成的 `.md` 里搜关键词（比如「引脚」「电气特性」「VIN」）。
2. 只读取命中位置前后的行，不要整篇读。
3. 需要引用原文时注明来自哪个文件、哪一节。

### 第 3 步：整理回答

把找到的信息整理成表格或要点，原文没有的内容明确写「未提及」，不要编造。

## 支持格式

PDF、Word（.docx）、Excel（.xlsx）、PowerPoint（.pptx）、EPUB、HTML、CSV、JSON 等。带图片的文档转成 Markdown 时图片会变成占位，需要看图时请用户截图或直接 Read 图片文件。